# Known Limitations

This is preview-quality software. The generator has been validated against 46 real-world libraries (90 framework targets — 56 Swift, 34 Objective-C) and achieves 88–99% member coverage. NativeAOT device testing across 15 libraries shows 373/390 tests passing (14/15 libraries fully passing, 0 crashes). The sections below document what doesn't work yet and why.

## Platform Requirements

- **macOS only** — the generator requires Apple platform tools (`swift-frontend`, `swiftc`, `xcodebuild`)
- **Xcode required** — for both binding authors and app builders (this is a .NET Apple platform requirement, not specific to Swift Bindings)
- **.NET 10.0** — targets `net10.0-ios`, `net10.0-macos`, `net10.0-maccatalyst`, and `net10.0-tvos`
- **Dynamic xcframeworks only** — static libraries (`.a` archives) are not supported
- **Apple platforms only** — no Windows/Linux support (these are Apple-specific frameworks)
- **tvOS** — generator, SDK, and workload support are complete; runtime test infrastructure is in progress

## Build Requirements for Swift Libraries

The xcframework you're binding must be built with **`BUILD_LIBRARY_FOR_DISTRIBUTION=YES`**. This enables the stable Swift ABI and generates the `.swiftinterface` files the generator needs.

If your library wasn't built this way, the generator will either produce no types or crash with an empty module name. This is the most common cause of "my library generates 0 types." If you control the library, rebuild it with this flag. If you're consuming a pre-built xcframework, check with the library author.

## Calling Convention Architecture

The generator routes each P/Invoke through one of three mechanisms, tried in priority order: native ARM64 thunks, @_cdecl Swift wrappers, or direct `CallConvSwift` as a last resort.

### Native ARM64 Thunks (tried first)

For synchronous, non-generic methods with blittable signatures, the generator emits ARM64 assembly thunks — tiny bridging functions that translate from `CallConvCdecl` to the Swift calling convention at the register level. These are compiled into the wrapper xcframework and require no Swift compiler involvement.

Thunks are ineligible for: async methods, generics, closures, inout parameters, non-frozen struct accessors, typed throws, and methods with types that can't be lowered to registers.

### @_cdecl Swift Wrappers (fallback for complex patterns)

When a method isn't thunk-eligible, the generator emits a Swift wrapper function with `@_cdecl` that presents a C-compatible signature (`CallConvCdecl`) to .NET, then internally calls the real Swift function using the full Swift ABI. The primary drivers are:

**1. Non-blittable type marshalling** (~50% of all wrappers)

.NET's `CallConvSwift` requires all P/Invoke parameters and returns to be blittable. The runtime hard-rejects `SafeHandle`, managed strings, and any type with GC pointers. Since almost every real-world Swift API touches `String`, `Optional<T>`, `Array<T>`, or class instances somewhere in its signature, this is the single largest driver of @_cdecl usage.

| Non-blittable pattern | Example |
|---|---|
| String parameters/returns | `func name() -> String` |
| Optional parameters/returns | `func find(_ id: Int) -> User?` |
| Array/Dictionary/Set | `func items() -> [Item]` |
| Class instances (SafeHandle) | `func create() -> MyClass` |
| Non-frozen structs (opaque payload) | Instance methods on library-evolution structs |
| ValueTuple (StructLayout.Auto) | `func pair() -> (Int, String)` |

**2. Swift ABI patterns inexpressible in C# P/Invoke** (~15% of all wrappers)

These patterns would need @_cdecl wrappers regardless of non-blittable type support — C# P/Invoke fundamentally cannot express them:

| Pattern | Why C# P/Invoke can't handle it |
|---|---|
| Non-final class methods (Tj dispatch thunks) | Swift uses vtable indirection — C# can't express vtable dispatch through P/Invoke |
| Static class methods | Swift passes a hidden `@thick Self.Type` metatype parameter that doesn't appear in the function signature |
| Closure parameters | Swift closures are a (function pointer + context) pair with capture semantics — no P/Invoke mechanism to bridge C# delegates to this |

**3. .NET runtime bugs** (~5% of all wrappers)

A small number of wrappers work around specific bugs in the Mono and NativeAOT runtimes:

| Bug | Runtime | Detail |
|---|---|---|
| Custom struct float/double fields in wrong registers | NativeAOT | The struct lowering correctly identifies float fields, but the JIT places them in GPR instead of FPR. System types like `CGRect` are unaffected. |
| Custom integer structs > 16 bytes | NativeAOT | SIGSEGV on multi-register integer structs (pointer vs register confusion) |
| Protocol metatype dispatch | Mono | `unsafeBitCast` to `any Protocol.Type` inside generic wrappers triggers `jit-info.c:918` JIT assertion |

### Direct CallConvSwift (last resort)

Methods that can't receive either a thunk or @_cdecl wrapper fall back to direct `CallConvSwift` (annotated with `SB0001`):

| Category | Why |
|----------|-----|
| Method-level generics | No parent type to extend with protocol-based dispatch |
| Optional\<existential\> | Needs protocol proxy conversion in wrapper marshalling |
| `@_silgen_name` wrappers | These keep Swift calling convention by design |
| Cross-module extensions | Can't emit wrappers in a different module's namespace |

### Distribution across real-world libraries

The ratio depends on the library's API surface. Simple value-type APIs have higher thunk ratios; generic/async-heavy APIs rely more on @_cdecl.

| Library | Thunks | @_cdecl | CallConvSwift |
|---------|--------|---------|---------------|
| Nuke (image loading) | 17% | 79% | 4% |
| Lottie (animations) | 22% | 72% | 6% |
| BlinkID (document scanning) | 6% | 89% | 5% |
| Stripe (payments, 14 modules) | 11% | 87% | 2% |

Across all 46 validated libraries (10,600+ P/Invokes): ~15% thunks, ~76% @_cdecl wrappers, ~9% direct CallConvSwift. The `CallConvSwift` in the runtime itself (VWT operations, metadata accessors, ARC helpers) is separate and not counted here.

## Unsupported Swift Patterns

These Swift language features cannot currently be represented in the generated bindings:

| Pattern | Why | Workaround |
|---------|-----|------------|
| **Protocols with Associated Types (PATs)** | Associated types create open-ended generic requirements that don't map to C# interfaces | Use concrete types directly instead of the protocol |
| **Protocols with Self requirements** | `Self` in protocol signatures requires the conforming type to be known at compile time | Use the concrete conforming type |
| **Typed throws (`throws(ErrorType)`)** | Synchronous typed throws works for most patterns; async typed throws wrappers may fail Swift compilation | Untyped `throws` and synchronous typed throws methods work; a small number of async typed throws methods are skipped |
| **Custom actors (deep isolation)** | Custom actor isolation model doesn't map to .NET threading | Actor methods are callable but without isolation enforcement |
| **Combine / `@Published`** | Reactive paradigm mismatch | Use async/await patterns instead |
| **8+ element tuples** | C# `ValueTuple` nesting complexity | Restructure the API |
| **`async throws` closures at runtime** | Binding generation works; a small number of async typed throws patterns fail wrapper compilation | Most async methods work; see async callback limitations in generator test suite |
| **Deep SwiftUI state** | `@State`/`@Binding`/`@Environment` don't map to C# | Use the bridge for presentation only |

## SafeHandle in Async P/Invoke (Mono Only)

On the Mono runtime (iOS Simulator), `SafeHandle` references may not be preserved across async continuation boundaries — the GC can collect the handle while the Swift async operation is still in flight. This does **not** affect NativeAOT (device builds).

The generator works around this with singleton detection and `IntPtr` + manual ARC retain/release for async instance methods. This is transparent to consumers.

## Generator Limitations

These are specific gaps in what the generator can represent, even for otherwise supported types:

### String enum raw values

Swift enums with `String` or `Int` raw values (e.g., `enum ErrorCode: Int`) generate correctly as C# enums, but the **raw values use case names instead of the actual values**. The compiled ABI JSON and `.swiftinterface` files don't include per-case raw values — they're compiled away. This means `ErrorCode.notFound` might map to `0` in C# instead of its actual Swift raw value.

**Impact**: Affects libraries like GRDB (`ResultCode`) and CryptoSwift. Enum cases are usable for pattern matching but raw value comparisons may be incorrect.

### `UnsafePointer<T>` parameters

Swift methods that take `UnsafePointer<T>`, `UnsafeMutablePointer<T>`, or similar unsafe pointer types fall back to an opaque `object` type in C#. The generator can't project concrete pointer element types.

**Impact**: Methods with pointer parameters are skipped. This is uncommon in public library APIs but appears in performance-oriented code (e.g., buffer manipulation).

### Optional protocol types in closures

Closures that take or return `Optional<any Protocol>` are skipped. The runtime marshalling layer can't currently unwrap optional existential containers inside closure callbacks.

**Impact**: Affects a small number of callback-heavy APIs. Non-optional protocol parameters in closures work.

### Existential arguments in generic containers

Methods taking parameters like `Array<any Protocol>` or `Dictionary<String, any Protocol>` — a protocol existential nested inside a generic container — are skipped. Each existential in a container needs per-element boxing that the marshalling layer doesn't yet support.

**Impact**: ~26 methods across libraries like Nuke and Lottie. Non-generic existential parameters (`any Protocol` directly) work.

### Primitive types in generic constraints

When a Swift generic is instantiated with `Int`, `Bool`, `Double`, `String`, or `URL`, the C# binding fails because these map to .NET primitives (`long`, `bool`, `double`) or Foundation types (`NSUrl`) that can't implement the required `ISwiftObject` interface.

**Impact**: ~5 methods across tested libraries. Rare in practice.

## Coverage Gaps

The generator achieves 88–99% member coverage across tested libraries. Beyond the generator limitations above, methods are also skipped for:

- **Unsupported operators** — compound assignment (`+=`, `-=`) and overflow shift (`&<<`, `&>>`) have no C# equivalent
- **Generic protocol closure signatures** — closures parameterized by a protocol's associated types
- **Unresolved type references** — types the generator can't resolve (e.g., types from modules not included in the generation pass and not covered by cross-module extension handling) fall back to `object`
- **Internal methods** — correctly excluded; Swift's `@usableFromInline internal` members aren't accessible from the wrapper

The binding report (`binding-report.json`) in the output directory documents exactly which members were skipped and why. The generator summary also prints skip counts grouped by reason.

## Dispose and Destroy Behavior

### Finalization behavior varies by type and runtime

Swift class instances (`SwiftClassHandle<T>`) call `swift_release` from the GC finalizer during normal garbage collection, which triggers the Swift deinitializer if the reference count drops to zero. During process exit, the release is skipped to avoid calling into a potentially torn-down Swift runtime.

Swift struct instances (`SwiftSafeHandle<T>`) are destroyed via the **Value Witness Table (VWT) Destroy** function. On the explicit dispose path (user thread), VWT Destroy is called directly via the type's metadata. On the finalizer path (GC thread), a `CallConvCdecl` trampoline in `SwiftBindingsRuntime.dylib` is used instead — avoiding JIT compilation on the finalizer thread. On Mono, VWT Destroy is skipped on the finalizer thread during process exit; the managed buffer is still freed. Always use `using` or `Dispose()` for struct bindings to ensure deterministic cleanup.

For deterministic cleanup regardless of runtime, **use `using` declarations** or explicit `Dispose()` calls:

```csharp
using var pipeline = ImagePipeline.Shared;
// Swift deinitializer runs at scope exit via Dispose()
```

The `SB1001` analyzer warns on undisposed `ISwiftObject` locals. Follow its guidance.

See [Ownership](Ownership) for the full set of boundary ownership rules.

---

## Non-Goals

These are explicitly out of scope to maintain focus:

| Non-Goal | Rationale |
|----------|-----------|
| **C# → Swift bindings** | Reverse direction (calling C# from Swift) is a separate problem |
| **Windows/Linux support** | Apple platforms only — these are Apple-specific frameworks |
| **Objective-C improvements** | ObjC pipeline handles pure ObjC frameworks; remaining gaps (category protocol conformance, category instance properties) are MAUI bgen platform limitations |
| **Deep SwiftUI state management** | `@State`/`@Binding`/`@Environment` semantics don't map to C#; the auto-generated bridge covers View instantiation |

---

## Next Steps

- **[Troubleshooting](Troubleshooting)** — Solutions for specific errors
- **[Supported Features](Supported-Features)** — What does work
- **[Architecture](Architecture)** — How the generator handles these constraints
