# Ownership and Disposal

Swift Bindings uses .NET's standard `IDisposable` pattern. If you're familiar with `FileStream`, `HttpClient`, or Xamarin's `NSObject`, you already know how ownership works.

---

## For Most Users: Classes Just Work

Swift class instances are ARC-bridged — the GC finalizer calls `swift_release` automatically, just like Xamarin's ObjC binding finalizer calls `release`. You don't need to think about disposal for ordinary usage:

```csharp
var pipeline = ImagePipeline.Shared;
var image = await pipeline.GetImageAsync(url);
imageView.Image = image.ToUIImage();
// GC handles cleanup — Swift deinit runs on finalization
```

Use `Dispose()` when you want **deterministic** cleanup of scarce resources (file handles, network connections, caches) — the same reason you'd use `Dispose()` on any .NET object:

```csharp
using var handle = FileHandle.Create(path);
handle.Write(data);
// Deterministic close at scope exit — same pattern as FileStream
```

The `SB1001` analyzer reports an **Info**-level diagnostic for undisposed Swift class locals — a gentle reminder, not a warning.

### How to inspect the generated bindings for ownership rules

When you need to understand exactly what the generator decided for a particular type, look in the emitted `.cs` (usually under `obj/.../swift-binding/` for SDK users):

```bash
# In the generated binding source
grep -n "class .* : ISwiftObject, IDisposable" MyLib.cs
grep -n "struct .* : ISwiftStruct" MyLib.cs
grep -n "SafeHandle\|SwiftClassHandle\|SwiftSafeHandle" MyLib.cs | head -20
```

Typical patterns you will see:

- `public partial class Foo : ISwiftObject, IDisposable` → ARC class, `SwiftClassHandle<Foo>` under the hood.
- `public partial struct Bar : ISwiftStruct` + no `Dispose` → pure frozen blittable struct (value copy, no cleanup).
- `public partial class Baz : IDisposable` with an internal buffer + `SwiftSafeHandle` → frozen struct containing ref types (String, arrays, etc.).
- `public partial class Qux : ISwiftObject` with no public `Dispose` (or `Dispose` is explicit) → the type is reference-counted but the generator decided users rarely need deterministic release.

Protocol proxies always implement `IDisposable` (they hold a GCHandle + the Swift witness table reference).

---

## For Performance-Sensitive Code: SwiftDisposeScope

When creating many Swift objects in a loop or batch operation, use `SwiftDisposeScope` for efficient deterministic cleanup:

```csharp
using (new SwiftDisposeScope())
{
    foreach (var url in urls)
    {
        var image = await pipeline.GetImageAsync(url);
        ProcessImage(image);
    }
    // ALL images disposed deterministically at scope exit
}
```

Objects created within a scope are automatically tracked and disposed in reverse order (LIFO) when the scope exits. No need to `using` each variable individually.

### Escaping a scope

If you need an object to outlive its scope, detach it:

```csharp
ImageResult result;
using (new SwiftDisposeScope())
{
    var img1 = pipeline.GetImage(url1);
    var img2 = pipeline.GetImage(url2);
    result = processor.Process(img1).DetachFromScope();  // Survives scope exit
    // img1, img2 disposed; result lives on
}
```

You can also move an object to the parent scope:

```csharp
using (new SwiftDisposeScope())           // outer
{
    using (new SwiftDisposeScope())       // inner
    {
        var obj = CreateObject();
        obj.MoveToParentScope();          // Moves from inner → outer
    }
    // obj still alive — disposed when outer scope exits
}
```

---

## For Struct Bindings Projected as Classes

Some Swift structs are projected as C# **classes** rather than structs — specifically non-frozen structs and frozen structs with reference fields (e.g., `String` properties). Like Swift class bindings, the GC finalizer handles cleanup automatically — disposal is **optional**:

```csharp
// Works fine — GC finalizer runs VWT Destroy automatically
var config = ImagePipeline.Configuration();
config.MaxConcurrentDownloads = 4;

// Also fine — deterministic cleanup at scope exit
using var config2 = ImagePipeline.Configuration();
config2.MaxConcurrentDownloads = 4;
```

Use `using` when you want deterministic cleanup of scarce resources — the same reason you'd use `using` on a `FileStream`.

The `SB1001` analyzer reports an **Info**-level diagnostic for undisposed struct locals — a gentle reminder, not a warning.

**Frozen blittable structs** (projected as C# `struct`) need **no disposal at all** — they're pure value types with empty `Dispose()` bodies.

### How to tell which type you have

| Swift Type | C# Projection | Implements | Disposal |
|------------|---------------|------------|----------|
| `class` | `class` | `ISwiftObject` | Optional (GC handles it) |
| `struct` (non-frozen) | `class` | `ISwiftStruct` | Optional (GC handles it) |
| `struct` (frozen, has reference fields) | `class` | `ISwiftStruct` | Optional (GC handles it) |
| `struct` (frozen, all value fields) | `struct` | `ISwiftObject` | Not needed |
| `enum` | `class` | `ISwiftObject` | Optional (GC handles it; singleton cases skip disposal) |
| Protocol existential (`any P`, `any A & B`) | `class` (protocol proxy) | `ISwiftObject` | Recommended (holds native witness tables; an owned return adopts the container's +1) |
| `any Error` | `Swift.Foundation.AnyError` (`class`) | `ISwiftObject` | Recommended (owns the boxed error's +1; `(any Error)?` → `AnyError?`, a nullable reference) |

---

## Summary

| Scenario | What to do |
|----------|-----------|
| Swift class or struct binding, normal usage | Nothing — GC handles it |
| Scarce resources (file handles, caches) | `using` or `Dispose()` for deterministic cleanup |
| Many Swift objects in a loop | `SwiftDisposeScope` |
| Frozen blittable struct | Nothing needed |

---

## Advanced: The 11 Boundary Ownership Rules

For binding authors and contributors working on the generator or runtime, the full ownership rules are documented below. These govern every generated P/Invoke boundary. Application developers do not need to know these.

### 1. Class inputs are always borrowed

When C# passes a class instance to Swift, the wrapper uses `takeUnretainedValue()` — never `takeRetainedValue()`. The caller retains ownership. Swift borrows the reference for the duration of the call.

### 2. Class outputs are always owned

When Swift returns a class instance to C#, the wrapper uses `passRetained().toOpaque()`. C# receives exactly one ownership unit. `SwiftClassHandle<T>` manages this via ARC-bridged `Arc.Release` in its finalizer.

### 3. Non-C-representable returns use explicit result buffers

Types that can't be returned directly through the C calling convention (structs with non-trivial layout, enums with payloads, existential containers) are returned via a caller-allocated buffer passed as an `UnsafeMutableRawPointer` parameter.

### 4. Every heap allocation in generated Swift must have one clear consumer/free site

Generated wrapper code that allocates heap memory (closure context buffers, enum payload buffers) must have exactly one consumer that frees the allocation.

### 5. Every explicit retain on C# side must have one terminal release path

If C# code calls `Arc.Retain()`, there must be exactly one release that fires on every possible exit path — success, error, and cancellation.

### 6. VWT Destroy is for structs/enums only

Struct and enum disposal calls the Value Witness Table (VWT) Destroy function to run Swift's deinitializer (`deinitialize(count: 1)`). On the explicit dispose path (user thread), VWT Destroy is called directly via the type's cached metadata. On the finalizer path (GC thread), a `CallConvCdecl` trampoline in `SwiftBindingsRuntime.dylib` handles the call — avoiding JIT compilation on the finalizer thread. The .NET side separately frees the outer managed buffer. Classes don't need VWT Destroy — `SwiftClassHandle<T>` calls `Arc.Release` directly via its SafeHandle finalizer.

### 7. Async handoff must extend liveness beyond the P/Invoke frame

When an async P/Invoke hands off a reference to a Swift async continuation, the reference must remain alive until the continuation completes.

### 8. Optional reference = nullable-pointer ABI; optional value type = buffer ABI

`Optional<ClassType>` is represented as a nullable `IntPtr` (null = `.none`). `Optional<StructType>` or `Optional<EnumType>` uses a buffer with a tag byte.

### 9. Wrapper-library routing is all-or-nothing per member

A given method routes through exactly one mechanism: `@_cdecl` wrapper (`CallingConvention.Cdecl`), native ARM64 thunk (`CallingConvention.Cdecl`), or direct P/Invoke (`CallConvSwift`).

### 10. Proxy/existential bridge objects must be explicitly disposable and idempotent

C#-implemented protocol proxies and existential bridge objects hold native resources (witness tables, existential containers). They implement `IDisposable` and must tolerate multiple `Dispose()` calls.

### 11. Owned existential and wire-carrier returns adopt and release the payload's +1

A Swift function returning an existential (`any P`, `any A & B`, or `any Error`) or a wire-carrier copy-out collection (`Array`, `Dictionary`, `Set`, `Optional`, `Result`) transfers its payload at +1. The generated wrapper adopts that retain and releases it exactly once: existential proxies and `Swift.Foundation.AnyError` release on `Dispose`/finalize — a value-witness `Destroy` through the container's own metadata, or `swift_errorRelease` for the single boxed reference behind `any Error` — and collection elements are copied into self-owning C# values as they are marshalled out, so each escapes the wire buffer owning its own retain. Borrowed existential *parameters* — receiver-callback arguments that live only for the duration of the call — stay non-owning, so the C# side never over-releases a value it does not own.

---

## Practical Notes for Application Developers

**Retain cycles**: The generator cannot break Swift retain cycles for you. If your Swift library has a classic delegate or parent/child cycle, you are responsible for the same weak-reference or explicit cleanup patterns you would use in pure Swift.

**Process exit / finalizer thread**: On normal process exit the .NET finalizer thread may be suppressed. `SwiftExitGuard` (inside the runtime) detects this and skips the expensive VWT Destroy / Arc.Release calls that would otherwise run during shutdown. This is why you sometimes see "leaked" objects in crash dumps from `dotnet test` or unit test runners — they are not real leaks in a long-running app.

**ISwiftStruct vs SwiftSafeHandle**: If the generated C# type is a `class` that implements `ISwiftStruct` and contains an internal `SwiftSafeHandle` or raw buffer, it came from a frozen struct that contained reference-type fields. The disposal path runs the VWT Destroy on the buffer contents. Pure value structs are projected as C# `struct` and have no-op `Dispose()`.

These three distinctions (class vs struct projection, SafeHandle vs raw buffer, VWT Destroy vs Arc.Release) cover 95% of the "why is this thing not being freed when I expect?" questions.
