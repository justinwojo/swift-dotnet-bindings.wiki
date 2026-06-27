# Known Limitations

The generator has been validated against a broad suite of real-world Swift and Objective-C libraries with high member coverage. The full runtime test suite passes identically on both iOS Simulator (Mono JIT) and physical device (NativeAOT). The sections below document what doesn't work yet and why.

## Platform Requirements

- **macOS only** — the generator requires Apple platform tools (`swift-frontend`, `swiftc`, `xcodebuild`)
- **Xcode required** — for both binding authors and app builders (this is a .NET Apple platform requirement, not specific to Swift Bindings)
- **.NET 10.0** — targets `net10.0-ios`, `net10.0-macos`, `net10.0-maccatalyst`, and `net10.0-tvos`
- **CPU architectures** — both `arm64` (Apple Silicon) and `x86_64` (Intel Macs, Rosetta, x64 simulators); see [CPU Architectures](#cpu-architectures-apple-silicon-and-intel-x86_64) below for the one `x86_64` caveat
- **Dynamic xcframeworks only** — static libraries (`.a` archives) are not supported
- **Apple platforms only** — no Windows/Linux support (these are Apple-specific frameworks)
- **tvOS** — generator, SDK, workload, and end-to-end runtime test infrastructure are complete

## CPU Architectures (Apple Silicon and Intel x86_64)

The toolchain supports both `arm64` (Apple Silicon) and `x86_64` (Intel) across four `x86_64` runtime identifiers: `osx-x64` (Intel Macs — runs natively on CoreCLR on Intel hardware, and under Rosetta on an Apple Silicon host, which is how it's validated end-to-end), `maccatalyst-x64`, `iossimulator-x64`, and `tvossimulator-x64`. The native thunk emitter produces SysV AMD64 thunks alongside the ARM64 ones, and six stdlib generic-collection mutating operations route through clang `swiftcall` C wrappers because their `CallConvSwift` signatures aren't blittable through .NET on x64.

**Which packages actually ship an `x86_64` slice:**

- **Pre-built Apple framework packages** (`SwiftBindings.Apple.*`) ship both `arm64` and `x86_64` slices, so they work on Intel and Apple Silicon with no consumer configuration — Apple's SDK slices always include `x86_64`.
- **Your own third-party bindings** follow the SDK's default `auto` architecture selection (`SwiftTargetArchitectures`): the generated wrapper is a fat `arm64+x86_64` wrapper **when the source `.xcframework` includes an `x86_64` slice**, and `arm64`-only when the source is `arm64`-only. If you consume an `arm64`-only binding from an `x86_64` runtime identifier, the build fails loud (the slicer reports the platform matched but the CPU arch is missing) rather than silently mismatching. To cover Intel, ensure the source xcframework includes an `x86_64` slice for the relevant platform.

> **Mac Catalyst on `x86_64` defaults to the Mono interpreter.** The Mono **x64** JIT has confirmed crashes during Swift interop on the `maccatalyst-x64` runtime identifier (tracked upstream as `upstream-issue-04`; the same code runs cleanly on `osx-x64` under the same Rosetta layer). To keep `net10.0-maccatalyst` apps stable on Intel/Rosetta, every binding package's `.targets` defaults `MtouchInterpreter` and `UseInterpreter` to interpreter mode on this RID — you'll see a build message announcing it. The other RIDs use the normal JIT path. To opt `maccatalyst-x64` back into the JIT (not recommended — it will crash until the upstream fix lands), set:
>
> ```xml
> <PropertyGroup>
>   <SwiftBindingsMacCatalystX64UseJit>true</SwiftBindingsMacCatalystX64UseJit>
> </PropertyGroup>
> ```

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

**1. Non-blittable type marshalling** (the largest driver of @_cdecl usage)

.NET's `CallConvSwift` requires all P/Invoke parameters and returns to be blittable. The runtime hard-rejects `SafeHandle`, managed strings, and any type with GC pointers. Since almost every real-world Swift API touches `String`, `Optional<T>`, `Array<T>`, or class instances somewhere in its signature, this is the single largest driver of @_cdecl usage.

| Non-blittable pattern | Example |
|---|---|
| String parameters/returns | `func name() -> String` |
| Optional parameters/returns | `func find(_ id: Int) -> User?` |
| Array/Dictionary/Set | `func items() -> [Item]` |
| Class instances (SafeHandle) | `func create() -> MyClass` |
| Non-frozen structs (opaque payload) | Instance methods on library-evolution structs |
| ValueTuple (StructLayout.Auto) | `func pair() -> (Int, String)` |

**2. Swift ABI patterns inexpressible in C# P/Invoke**

These patterns would need @_cdecl wrappers regardless of non-blittable type support — C# P/Invoke fundamentally cannot express them:

| Pattern | Why C# P/Invoke can't handle it |
|---|---|
| Non-final class methods (Tj dispatch thunks) | Swift uses vtable indirection — C# can't express vtable dispatch through P/Invoke |
| Static class methods | Swift passes a hidden `@thick Self.Type` metatype parameter that doesn't appear in the function signature |
| Closure parameters | Swift closures are a (function pointer + context) pair with capture semantics — no P/Invoke mechanism to bridge C# delegates to this |

**3. .NET runtime bugs** (a small remainder)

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

The ratio depends on the library's API surface. Simple value-type APIs lean on thunks; generic/async-heavy APIs rely more on @_cdecl. Across the validated suite, the great majority of P/Invokes route through `CallConvCdecl` (thunks plus @_cdecl wrappers), with direct `CallConvSwift` reserved for the patterns where neither mechanism applies. The `CallConvSwift` in the runtime itself (VWT operations, metadata accessors, ARC helpers) is separate.

## Unsupported Swift Patterns

These Swift language features cannot currently be represented in the generated bindings:

| Pattern | Why | Workaround |
|---------|-----|------------|
| **Protocols with Associated Types (PATs)** | Associated types create open-ended generic requirements that don't map to C# interfaces | Use concrete types directly instead of the protocol |
| **Protocols with Self requirements** | `Self` in protocol signatures requires the conforming type to be known at compile time | Use the concrete conforming type |
| **Async explicit typed throws (`async throws(ErrorType)`)** | The explicit typed-throws Swift form (`throws(ErrorType)`) is bridgeable synchronously, but async wrappers for that form may fail Swift compilation in a small number of patterns | Plain `throws` and `async throws` (including Swift's implicit typed errors) surface as `SwiftException<TError>` carrying the original error type. Synchronous explicit typed throws also works. A small number of methods using `async throws(ErrorType)` explicitly are skipped. |
| **Actor isolation enforcement** | Swift's compiler-enforced isolation model doesn't map to .NET threading | Custom actors and custom global actors bind: `nonisolated` constructors project as regular constructors, isolated constructors project as async factories, and instance members are callable. Isolation guarantees from the Swift side aren't propagated to C# — the consumer is responsible for thread affinity, just like with `@MainActor`. |
| **Combine / `@Published`** | Reactive paradigm mismatch | Use async/await patterns instead |
| **8+ element tuples** | C# `ValueTuple` nesting complexity | Restructure the API |
| **`async throws` closure parameters (wider shapes)** | The async-closure bridge supports throwing 0–3 args with primitive returns plus zero-arg `Foundation.Data` returns, and non-throwing 0–3 args with primitive returns. Argument-bearing `Data` returns, non-throwing `Data` returns, and other complex return shapes (String, classes, optionals, structs) in async closures are not yet wired through the bridge. | Use one of the supported shapes; for unsupported shapes, expose the Swift API as a non-async callback or refactor to a primitive return. |
| **Constructors taking a `@convention(c)` or `async -> Void` closure** | These initializer shapes can't be marshalled correctly, so rather than emitting a wrapper that fails to compile or crashes at the call site, the generator **drops the constructor** at generation time and records the reason in `binding-report.json`. | Construct the object through another initializer or factory, or wrap the Swift API in a companion shim that takes a supported closure shape. |
| **Deep SwiftUI state** | `@State`/`@Binding`/`@Environment` don't map to C# | Use the bridge for presentation only |
| **Swift variadic parameter packs** (`each T`) | No C# equivalent | Permanent. Affects a handful of WeatherKit query overloads — use the array-shaped overload instead. |
| **Result-builder DSLs marked `@_alwaysEmitIntoClient`** | No binary symbol exists to bind against | Permanent. Affects a small number of TipKit DSL items (`@RuleBuilder`, etc.); the rest of TipKit is bound. |
| **ActivityKit: app-defined per-app `ActivityAttributes` types** | A *C#-defined* attributes struct can't cross the boundary as `Activity<T>`'s generic parameter — the Swift compiler must synthesize its `Codable & Hashable` witnesses at compile time, which it can't do for a type it never saw | The framework **ships** (`SwiftBindings.Apple.ActivityKit`): Live Activities work through a **fixed, Swift-defined attributes type** that carries your data as JSON — see [Live Activities](https://github.com/justinwojo/swift-dotnet-packages/wiki/ActivityKit). What remains unavailable is *distinct, strongly-typed* attributes structs authored per-app in C#; for those, declare the `ActivityAttributes` in a Swift companion target and call into it via a narrow `@_cdecl` shim. |

**Reality check on "not yet" vs permanent:** PATs/Self requirements, variadic packs, `@_alwaysEmitIntoClient` result builders, and per-app C#-defined `Activity<T>` attributes types are effectively permanent (architectural/ABI) — though Live Activities themselves ship via a fixed attributes type, see [Live Activities](https://github.com/justinwojo/swift-dotnet-packages/wiki/ActivityKit). Wider async-closure shapes, certain SIMD by-value register layouts (the `[Skip]` tests in `SimdProjectionTests.cs` — SIMD and `ClosedRange` *container* round-tripping itself now works), and non-frozen failable inits are active work items. Many generator skips surface as `GenericProtocolConstraint`, `UnsupportedSignature`, or `SwiftUIConstraint` in `binding-report.json`.

## SafeHandle in Async P/Invoke (Mono Only)

On the Mono runtime (iOS Simulator), `SafeHandle` references may not be preserved across async continuation boundaries — the GC can collect the handle while the Swift async operation is still in flight. This does **not** affect NativeAOT (device builds).

The generator works around this with singleton detection and `IntPtr` + manual ARC retain/release for async instance methods. This is transparent to consumers.

## Generator Limitations

These are specific gaps in what the generator can represent, even for otherwise supported types:

### Optional protocol types in closures

Closures that take or return `Optional<any Protocol>` are skipped. The runtime marshalling layer can't currently unwrap optional existential containers inside closure callbacks.

**Impact**: Affects a small number of callback-heavy APIs. Non-optional protocol parameters in closures work.

### Existential arguments in generic containers

Methods taking parameters like `Array<any Protocol>` or `Dictionary<String, any Protocol>` — a protocol existential nested inside a generic container — are skipped. Each existential in a container needs per-element boxing that the marshalling layer doesn't yet support (see `ExistentialHandler`, `ConstrainedExistentialBridge.cs`, and `ExistentialBypassEmitter` for the direct-existential paths that *do* work).

**Impact**: A handful of methods across libraries like Nuke and Lottie. Non-generic existential parameters (`any Protocol` directly) work.

### Primitive types in generic constraints

C# primitives (`Int` → `nint`, `Bool` → `bool`, `Double` → `double`) and frozen value types can now be used as generic arguments to PAT- or `Self`-constrained Swift types (e.g. `IntentParameter<Int>`, `EquatableContainer<Int>`) — the generator drops its `where T : ISwiftObject` seed when the type's conformances all resolve through Swift's descriptor-symbol metadata path. A generic parameter that genuinely needs a Swift *class* witness object (a method-`Self`-only protocol) still can't take a primitive or value-type argument, and `URL` → `NSUrl` still can't satisfy `ISwiftObject`.

**Impact**: Rare in practice; the common `IntentParameter<Int>`-style shapes bind.

### KeyPath origination from C#

Swift's five KeyPath types (`AnyKeyPath`, `PartialKeyPath`, `KeyPath`, `WritableKeyPath`, `ReferenceWritableKeyPath`) are bound — see [Supported Features](Supported-Features#keypaths). A KeyPath *returned* from Swift round-trips as an opaque handle. A KeyPath *originated in C#* (to pass into a Swift API) cannot be constructed at runtime — Swift exposes no public runtime KeyPath constructor — so the generator emits typed singleton fields (`{Conformer}{Bag}KeyPaths.PropertyName`, e.g. `AlbumLibraryFilterKeyPaths.Title`) over generator-emitted Swift trampolines for the closed conformers it can see at generation time. **Those conformer types must live in the same binding/library as the generated code**: an `AppEntity`/`AppIntent`-style conformer defined in a *separate* consumer assembly that references a pre-built binding is not visible to singleton emission.

**Impact**: KeyPath-keyed APIs (e.g. MusicKit `MusicLibraryRequest` filter/sort) work when the relevant conformers are co-bound. App-defined conformers in a downstream assembly are not.

## Coverage Gaps

The generator covers the great majority of member surface across tested libraries. Beyond the generator limitations above, methods are also skipped for:

- **Unsupported operators** — compound assignment (`+=`, `-=`) and overflow shift (`&<<`, `&>>`) have no C# equivalent (enforced in `OperatorHandler.IsSupportedOperator` + parser `_operators` set)
- **Generic protocol closure signatures** — closures parameterized by a protocol's associated types
- **Unresolved type references** — types the generator can't resolve (e.g., types from modules not included in the generation pass and not covered by cross-module extension handling) fall back to `object`
- **Internal methods** — correctly excluded; Swift's `@usableFromInline internal` members aren't accessible from the wrapper (see `IsNodeModuleInternal`, `SwiftInterfaceAccessParser`)

**Fail closed, not silently narrowed.** When the generator can't bind something faithfully it now prefers to **drop the member with a diagnostic** over emitting code that won't compile or crashes at runtime. Degraded inputs (dropped members, downgraded marshalling, unresolved dependencies) raise distinct `SWIFTBIND` diagnostics, and a protocol existential that can only degrade to `object` is emitted with an `[UnsupportedSwiftType]` marker and a `SWIFTBIND023` warning so the loss of fidelity is visible at the call site rather than discovered at runtime. Passing `--strict-inputs` turns any of these degradations into a non-zero generator exit instead of a quietly narrowed binding — see [Troubleshooting](Troubleshooting#msbuild-sdk-errors) for the full diagnostic list and [Customization](Customization) for the flag.

The binding report (`binding-report.json`) in the output directory documents exactly which members were skipped and why, with `Reason`, `Details`, source location, and recommended workaround. The generator summary also prints skip counts grouped by reason. Cross-reference [`src/docs/roadmap.md`](https://github.com/justinwojo/swift-dotnet-bindings/blob/main/src/docs/roadmap.md) (Low / Medium / Blocked sections) for deeper context on what's planned versus permanent.

## Dispose and Destroy Behavior

### Finalization behavior varies by type and runtime

Swift class instances (`SwiftClassHandle<T>`) call `swift_release` from the GC finalizer during normal garbage collection, which triggers the Swift deinitializer if the reference count drops to zero. During process exit, the release is skipped to avoid calling into a potentially torn-down Swift runtime.

Swift struct instances (`SwiftSafeHandle<T>`) are destroyed via the **Value Witness Table (VWT) Destroy** function. On the explicit dispose path (user thread), VWT Destroy is called directly via the type's metadata. On the finalizer path (GC thread), a `CallConvCdecl` trampoline in the `SwiftBindings.Runtime` native helper (which ships as the signed `SwiftBindingsRuntime.xcframework`) is used instead — avoiding JIT compilation on the finalizer thread. On Mono, VWT Destroy is skipped on the finalizer thread during process exit; the managed buffer is still freed.

Disposal is **never required for correctness** — the GC finalizer handles cleanup safely on both Mono and NativeAOT. Use `using` declarations or explicit `Dispose()` calls when you want **deterministic** cleanup of scarce resources (file handles, caches, network connections):

```csharp
using var pipeline = ImagePipeline.Shared;
// Swift deinitializer runs at scope exit via Dispose()
```

The `SB1001` analyzer reports an **info-level** diagnostic on undisposed `ISwiftObject` locals — a gentle reminder, not a warning. Disposal is never required for correctness (the GC finalizer handles cleanup safely on both Mono and NativeAOT); use `using` only when you want deterministic cleanup of scarce resources.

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
