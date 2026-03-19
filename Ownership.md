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

Some Swift structs are projected as C# **classes** rather than structs — specifically non-frozen structs and frozen structs with reference fields (e.g., `String` properties). These **do require** `using`/`Dispose()`:

- Swift's deinitializer must run to release ref-counted fields
- On NativeAOT (production/device), the finalizer provides a safety net via direct VWT Destroy call
- On Mono (simulator), VWT Destroy is skipped on the finalizer thread — always use `using` in development builds

```csharp
// Non-frozen struct — always use 'using' or SwiftDisposeScope
using var config = ImagePipeline.Configuration();
config.MaxConcurrentDownloads = 4;
```

The `SB1001` analyzer reports a **Warning** for undisposed struct locals.

**Frozen blittable structs** (projected as C# `struct`) need **no disposal at all** — they're pure value types with empty `Dispose()` bodies.

### How to tell which type you have

Check the C# type: if it's a `struct`, no disposal needed. If it's a `class`, check whether it implements `ISwiftStruct` — those need disposal. Swift classes (`ISwiftObject` without `ISwiftStruct`) are handled by the GC.

| Swift Type | C# Projection | Implements | Disposal |
|------------|---------------|------------|----------|
| `class` | `class` | `ISwiftObject` | Optional (GC handles it) |
| `struct` (non-frozen) | `class` | `ISwiftStruct` | **Required** — use `using` or scope |
| `struct` (frozen, has reference fields) | `class` | `ISwiftStruct` | **Required** — use `using` or scope |
| `struct` (frozen, all value fields) | `struct` | `ISwiftObject` | Not needed |
| Protocol proxy | `class` | `ISwiftObject` | Recommended (holds native witness tables) |

---

## Summary

| Scenario | What to do |
|----------|-----------|
| Swift class, normal usage | Nothing — GC handles it |
| Swift class, scarce resources | `using` or `Dispose()` for deterministic cleanup |
| Many Swift objects in a loop | `SwiftDisposeScope` |
| Struct binding (`ISwiftStruct`) | Always `using` or `Dispose()` |
| Frozen blittable struct | Nothing needed |

---

## Advanced: The 10 Boundary Ownership Rules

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

Struct and enum disposal calls the Value Witness Table (VWT) Destroy function via `delegate* unmanaged[Swift]` to run Swift's deinitializer (`deinitialize(count: 1)`). The .NET side separately frees the outer managed buffer. Classes don't need VWT Destroy — `SwiftClassHandle<T>` calls `Arc.Release` directly via its SafeHandle finalizer.

### 7. Async handoff must extend liveness beyond the P/Invoke frame

When an async P/Invoke hands off a reference to a Swift async continuation, the reference must remain alive until the continuation completes.

### 8. Optional reference = nullable-pointer ABI; optional value type = buffer ABI

`Optional<ClassType>` is represented as a nullable `IntPtr` (null = `.none`). `Optional<StructType>` or `Optional<EnumType>` uses a buffer with a tag byte.

### 9. Wrapper-library routing is all-or-nothing per member

A given method either routes entirely through the wrapper library (`@_cdecl` + `CallingConvention.Cdecl`) or entirely through direct P/Invoke (`CallConvSwift`).

### 10. Proxy/existential bridge objects must be explicitly disposable and idempotent

C#-implemented protocol proxies and existential bridge objects hold native resources (witness tables, existential containers). They implement `IDisposable` and must tolerate multiple `Dispose()` calls.
