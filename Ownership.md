# Ownership at the Swift/C# Boundary

The @_cdecl wrapper layer mediates ownership between Swift's ARC and .NET's GC. These 10 rules govern every generated P/Invoke boundary. Violating any of them causes leaks, use-after-free, or double-free crashes.

---

## The 10 Boundary Ownership Rules

### 1. Class inputs are always borrowed

When C# passes a class instance to Swift, the wrapper uses `takeUnretainedValue()` — never `takeRetainedValue()`. The caller retains ownership. Swift borrows the reference for the duration of the call.

### 2. Class outputs are always owned

When Swift returns a class instance to C#, the wrapper uses `passRetained().toOpaque()`. C# receives exactly one ownership unit and is responsible for releasing it (via `Dispose()` or the destructor release path).

### 3. Non-C-representable returns use explicit result buffers

Types that can't be returned directly through the C calling convention (structs with non-trivial layout, enums with payloads, existential containers) are returned via a caller-allocated buffer passed as an `UnsafeMutableRawPointer` parameter. The Swift wrapper writes into this buffer; the C# side owns the buffer's lifecycle.

### 4. Every heap allocation in generated Swift must have one clear consumer/free site

Generated wrapper code that allocates heap memory (e.g., closure context buffers, enum payload buffers) must have exactly one consumer that frees the allocation. The free site is either in the wrapper itself (for transient allocations) or in a companion `_free` function called from C# via `NativeMemory.Free`.

### 5. Every explicit retain on C# side must have one terminal release path

If C# code calls `Arc.Retain()` or equivalent, there must be exactly one release that fires on every possible exit path — success, error, and cancellation. Leaking a retain causes the Swift object to never deallocate.

### 6. Destroy wrappers are semantic destroy only

The `@_cdecl` destroy wrapper calls Swift `deinitialize(count: 1)` to run the type's deinitializer. The .NET side separately frees the outer managed buffer. The wrapper does not free memory — it only runs Swift-side cleanup.

### 7. Async handoff must extend liveness beyond the P/Invoke frame

When an async P/Invoke hands off a reference to a Swift async continuation, the reference must remain alive until the continuation completes. The C# async machinery ensures this by preventing GC collection of the handle until the `Task` completes.

### 8. Optional reference = nullable-pointer ABI; optional value type = buffer ABI

`Optional<ClassType>` is represented as a nullable `IntPtr` (null = `.none`). `Optional<StructType>` or `Optional<EnumType>` uses a buffer with a tag byte. These two representations must never be mixed — the wrapper layer ensures the correct ABI for each type category.

### 9. Wrapper-library routing is all-or-nothing per member

A given method either routes entirely through the wrapper library (`@_cdecl` + `CallingConvention.Cdecl`) or entirely through direct P/Invoke (`CallConvSwift`). Partial routing (some parameters through wrappers, others direct) is not supported. The generator decides at emission time.

### 10. Proxy/existential bridge objects must be explicitly disposable and idempotent

C#-implemented protocol proxies and existential bridge objects hold native resources (witness tables, existential containers). They implement `IDisposable` and must tolerate multiple `Dispose()` calls without crashing. The `SB1001` analyzer warns on undisposed instances.

---

## For Binding Authors

**Always use `using` declarations** for Swift objects returned from bindings:

```csharp
using var image = ImagePipeline.Shared.GetImage(url);
// image.Dispose() called automatically at scope exit
```

If you can't use `using` (e.g., the object outlives the current scope), call `Dispose()` explicitly when done. The `SB1001` analyzer will warn on undisposed `ISwiftObject` locals.

**GC finalization does NOT call Swift deinitializers.** If you drop a Swift object without disposing it, the .NET GC reclaims the managed wrapper, but Swift-side cleanup (file handles, network connections, caches) won't run. This is by design — calling into Swift from a GC finalizer thread is unsafe.

## For Contributors

When adding new emission paths or modifying marshalling code, verify each rule against the generated Swift wrapper output. The most common violations are:

- **Rule 2**: Forgetting `passRetained()` on a class return path (causes use-after-free)
- **Rule 4**: Allocating a buffer in Swift without a corresponding free path (causes leak)
- **Rule 5**: Adding `Arc.Retain()` without a matching release on the error path (causes leak)
- **Rule 8**: Using pointer ABI for an optional value type (causes memory corruption)
