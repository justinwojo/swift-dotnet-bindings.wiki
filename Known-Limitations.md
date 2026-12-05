# Known Limitations

The generator has been validated against a broad suite of real-world Swift and Objective-C libraries with high member coverage. The full runtime test suite passes identically on both iOS Simulator (Mono JIT) and physical device (NativeAOT). The sections below document what doesn't work yet and why.

## Platform Requirements

- **macOS only** — the generator requires Apple platform tools (`swift-frontend`, `swiftc`, `xcodebuild`)
- **Xcode required** — for both binding authors and app builders (this is a .NET Apple platform requirement, not specific to Swift Bindings)
- **.NET 10 or .NET 11** — targets `net10.0-ios`, `net10.0-macos`, `net10.0-maccatalyst`, and `net10.0-tvos`, or the matching `net11.0-*` targets. .NET 10 works with Xcode 26 or 27, and .NET 11 with Xcode 27 (currently 27.2). See [Choosing .NET and Xcode](Choosing-a-Toolchain). On .NET 11, Mono is not available, and the minimum OS is macOS 14 and Mac Catalyst 17
- **CPU architectures** — both `arm64` (Apple Silicon) and `x86_64` (Intel Macs, Rosetta, x64 simulators); see [CPU Architectures](#cpu-architectures-apple-silicon-and-intel-x86_64) below for the one `x86_64` caveat
- **Dynamic xcframeworks only** — static libraries (`.a` archives) are not supported
- **Apple platforms only** — no Windows/Linux support (these are Apple-specific frameworks)
- **tvOS** — generator, SDK, workload, and end-to-end runtime test infrastructure are complete

## CPU Architectures (Apple Silicon and Intel x86_64)

The toolchain supports both `arm64` (Apple Silicon) and `x86_64` (Intel) across four `x86_64` runtime identifiers: `osx-x64` (Intel Macs — runs natively on CoreCLR on Intel hardware, and under Rosetta on an Apple Silicon host, which is how it's validated end-to-end), `maccatalyst-x64`, `iossimulator-x64`, and `tvossimulator-x64`. The native thunk emitter produces SysV AMD64 thunks alongside the ARM64 ones (x64 declines some register-spilling shapes that ARM64 can thunk, and those fall back to `@_cdecl`). Separately, six stdlib generic-collection mutating operations always route through clang `swiftcall` C wrappers — on **every** architecture, including arm64 — because the Mac Catalyst-x64 Mono trampoline corrupts `self` on the `sret` + intermediate integer args + `SwiftSelf` shape. The same managed call passes on macOS-x64 CoreCLR and on arm64; the wrappers exist so Mono never sees that CallConvSwift shape.

**Which packages actually ship an `x86_64` slice:**

- **Pre-built Apple framework packages** (`SwiftBindings.Apple.*`) ship both `arm64` and `x86_64` slices, so they work on Intel and Apple Silicon with no consumer configuration — Apple's SDK slices always include `x86_64`.
- **Your own third-party bindings** follow the SDK's default `auto` architecture selection (`SwiftTargetArchitectures`): the generated wrapper is a fat `arm64+x86_64` wrapper **when the source `.xcframework` includes an `x86_64` slice**, and `arm64`-only when the source is `arm64`-only. If you consume an `arm64`-only binding from an `x86_64` runtime identifier, the build fails loud (the slicer reports the platform matched but the CPU arch is missing) rather than silently mismatching. To cover Intel, ensure the source xcframework includes an `x86_64` slice for the relevant platform.

> **Mac Catalyst on `x86_64` defaults to the Mono interpreter.** The Mono **x64** JIT has confirmed crashes during Swift interop on the `maccatalyst-x64` runtime identifier (tracked upstream as `upstream-issue-04`; the same code runs cleanly on `osx-x64` under the same Rosetta layer). To keep `net10.0-maccatalyst` apps stable on Intel/Rosetta, every binding package's `.targets` defaults `MtouchInterpreter` and `UseInterpreter` to interpreter mode on this RID — you'll see a build message announcing it. The other RIDs use the normal JIT path. This applies to .NET 10 only: .NET 11 Mac Catalyst apps run on CoreCLR, so no interpreter default is applied there. To opt `maccatalyst-x64` back into the JIT (not recommended — it will crash until the upstream fix lands), set:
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

The generator routes each P/Invoke through one of three mechanisms, tried in priority order: native thunks (ARM64 and SysV AMD64), @_cdecl Swift wrappers, or direct `CallConvSwift` as a last resort.

### Native Thunks (tried first)

For synchronous, non-generic methods with blittable signatures, the generator emits assembly thunks — tiny bridging functions that translate from `CallConvCdecl` to the Swift calling convention at the register level. ARM64 and SysV AMD64 both ship; x64 coverage is not 1:1 with ARM64 (register-spilling shapes decline and fall back to `@_cdecl`). These are compiled into the wrapper xcframework and require no Swift compiler involvement.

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
| **Async closure parameters (wider shapes)** | The async-closure bridge supports **throwing** 0–4 args returning a blittable primitive or `String`, plus a zero-arg `Foundation.Data` return; and **non-throwing** 0–4 args returning a blittable primitive. Everything else — argument-bearing or non-throwing `Data` returns, non-throwing `async -> Void`, and returns of classes, optionals, or structs — is outside the bridge. Rather than degrade to synchronous dispatch, these now surface as a **visible-but-uninvokable member**: the closure parameter projects as `object?`, the member carries `[Obsolete]` with diagnostic `SB0005`, and calling it throws `NotSupportedException`. | Use one of the supported shapes; for unsupported shapes, expose the Swift API as a non-async callback or refactor to a primitive return. The `SB0005` marker tells you at compile time which members are affected. |
| **Closures nested inside a collection** | A parameter, return, or property whose type puts a closure under `Array`, `Set`, or `Dictionary` (e.g. `[(Int) -> Void]`) has no sound marshalling path — the wire carrier would be an illegal generic argument, and the runtime cannot rebuild a C# delegate from a collection element. The member is skipped with reason `UnsupportedClosure`. | Pass the closures as separate parameters, or wrap each in a Swift type that the collection can carry. |
| **Most constructors taking a closure** | Failable, throwing, async, struct, and enum initializers whose argument is a closure, `@convention(c)` closures, `async -> Void` closures, and every `MethodClosureBridge` constructor are **dropped** at generation time and recorded in `binding-report.json`. **One carve-out:** a root, non-failable, non-generic, non-ObjC-rooted, non-isolated **class** initializer with no defaulted parameters and *sync* nested closures binds as a real C# constructor. | Use the recovered class initializer when it applies. Otherwise construct through another initializer or factory, or wrap the Swift API in a companion shim that takes a supported closure shape. |
| **Deep SwiftUI state** | `@State`/`@Binding`/`@Environment` don't map to C# | Use the bridge for presentation only |
| **Swift variadic parameter packs** (`each T`) | No C# equivalent | Permanent. Affects a handful of WeatherKit query overloads — use the array-shaped overload instead. |
| **Result-builder DSLs marked `@_alwaysEmitIntoClient`** | No binary symbol exists to bind against | Permanent. Affects a small number of TipKit DSL items (`@RuleBuilder`, etc.); the rest of TipKit is bound. |
| **ActivityKit: app-defined per-app `ActivityAttributes` types** | A *C#-defined* attributes struct can't cross the boundary as `Activity<T>`'s generic parameter — the Swift compiler must synthesize its `Codable & Hashable` witnesses at compile time, which it can't do for a type it never saw | The framework **ships** (`SwiftBindings.Apple.ActivityKit`): Live Activities work through a **fixed, Swift-defined attributes type** that carries your data as JSON — see [Live Activities](https://github.com/justinwojo/swift-dotnet-packages/wiki/ActivityKit). What remains unavailable is *distinct, strongly-typed* attributes structs authored per-app in C#; for those, declare the `ActivityAttributes` in a Swift companion target and call into it via a narrow `@_cdecl` shim. |

**Reality check on "not yet" vs permanent:** PATs/Self requirements, variadic packs, `@_alwaysEmitIntoClient` result builders, and per-app C#-defined `Activity<T>` attributes types are effectively permanent (architectural/ABI) — though Live Activities themselves ship via a fixed attributes type, see [Live Activities](https://github.com/justinwojo/swift-dotnet-packages/wiki/ActivityKit). Wider async-closure shapes, certain SIMD by-value register layouts (the `[Skip]` tests in `SimdProjectionTests.cs` — SIMD and `ClosedRange` *container* round-tripping itself now works), and non-frozen failable inits are active work items. Many generator skips surface as `GenericProtocolConstraint`, `UnsupportedSignature`, or `SwiftUIConstraint` in `binding-report.json`.

## SafeHandle in Async P/Invoke (Mono Only)

On the Mono runtime (iOS Simulator), `SafeHandle` references may not be preserved across async continuation boundaries — the GC can collect the handle while the Swift async operation is still in flight. This does **not** affect NativeAOT (device builds).

The generator works around this with singleton detection and `IntPtr` + manual ARC retain/release for async instance methods. This is transparent to consumers.

## `Enum.GetValues` on an enum nested in a generic class (Mono Only)

On Mono (the iOS and tvOS simulators, Mac Catalyst on .NET 10, and Mono AOT on device), `Enum.GetValues` throws `InvalidCastException` for any C# enum declared inside a generic class. Both `Enum.GetValues<T>()` and `Enum.GetValues(typeof(T))` throw. Plain C# code fails the same way, so this is not specific to bindings. CoreCLR and NativeAOT are not affected.

In bindings, this affects only the `CaseTag` of a Swift enum that is generic or declared inside a generic Swift type, such as `Result<T>.CaseTag` (see [How Bindings Map — Enums with associated values](How-Bindings-Map#enums-with-associated-values)) or `Box<T>.State.CaseTag`. `Tag`, comparisons, `switch`, `ToString()`, and `Enum.GetNames` all work. Only enumerating the values fails.

**Workaround:** read the values as their underlying type, which works on every runtime:

```csharp
var cases = ((uint[])Enum.GetValuesAsUnderlyingType<Result<int>.CaseTag>())
    .Select(v => (Result<int>.CaseTag)v)
    .ToArray();
```

`CaseTag` is always backed by `uint`.

## Generator Limitations

These are specific gaps in what the generator can represent, even for otherwise supported types:

### Protocol existentials wrapped in another type inside a closure

A closure whose parameter or return type is a protocol existential *wrapped in something else* — `Optional<any Protocol>` or `Array<any Protocol>` — is not bridgeable, so the member taking that closure is skipped with reason `UnsupportedClosure`. A plain `any Protocol` argument in a closure works, and Swift's error existential is special-cased: a completion handler taking `(any Error)?` binds (projecting as `Action<AnyError>`), including in the trailing slot of a multi-argument callback.

**Impact**: Affects a small number of callback-heavy APIs whose completion handler hands back an optional or array of a *user* protocol. Plain existential closure arguments, and the common `(any Error)?` error slot, are fine.

### `@objc` protocol existentials outside plain positions

An existential of a pure-Swift protocol **is** carried through generic containers, in both directions and through nested containers: `Array<any Protocol>`, `Dictionary<String, any Protocol>`, containers of containers, as parameters, returns, stored properties, subscript results, and protocol requirements that Swift dispatches back into a C# implementation. That includes existentials of a protocol declared in a *sibling* binding — a cross-assembly `any Protocol` resolves to the interface in the module that declares it.

The exception is an existential of an **`@objc`** protocol. That existential has a different ABI — a bare 8-byte Objective-C object pointer with no witness table — so it is only bridgeable as a plain `any P` or `Optional<any P>` in a synchronous parameter, return, or property position. Wrapped in a container, a tuple, or a closure, or returned from an `async` method, it is dropped at generation time rather than routed through a carrier that doesn't describe it.

**Impact**: Rare — it needs a protocol marked `@objc` *and* a container/tuple/closure/async position. Pure-Swift protocol existentials in containers are supported, and exercised by the runtime test suite on both Mono and NativeAOT.

### `AnyObject` inside optionals, collections and closures

A bare `AnyObject` parameter, return or property binds as `object` (see [How Bindings Map — `AnyObject`](How-Bindings-Map#anyobject)). Wrapped shapes are not bound yet: `AnyObject?`, `[AnyObject]`, `[String: AnyObject]`, `Set<AnyObject>`, and closures that take or return `AnyObject`. A member whose signature uses one is left out of the binding, and `binding-report.json` lists it. The workaround is a small Swift shim that takes or returns a bare `AnyObject`, or a concrete class type, in place of the wrapped shape.

### `[String: Any]` and other `Any`-typed containers

Swift's `Any` is a type-erased box whose contents are only knowable at runtime, and the generator has no faithful C# projection for it inside a container. A parameter or return of `[String: Any]` (or `[Any]`, or `Any?`) is therefore recorded as `AnyTypeFallback` and the member is dropped rather than projected as, say, `Dictionary<string, object>` — a C# `object` would have to be unboxed back into a Swift existential on the other side, and the generator cannot know what to unbox it to. This is a deliberate scope boundary, not a defect: it is the same reasoning behind the other `Any`-family drops in `binding-report.json`.

The shape shows up most in "bag of arbitrary values" APIs — appending free-form parameters to a share or analytics payload, or reading/writing deep-link extras carried as a `[String: Any]` dictionary. Those members are absent from the binding.

**Impact**: If a member you expect is missing and its signature mentions `Any` inside a dictionary, array, or optional, this is the likely cause — `binding-report.json` will name it with reason `AnyTypeFallback`. The practical workaround is a small Swift shim that takes the concrete types you actually pass (or a JSON string you decode Swift-side) and builds the `[String: Any]` there, so the erased type never has to cross the boundary.

### Primitive types in generic constraints

C# primitives (`Int` → `nint`, `Bool` → `bool`, `Double` → `double`) and frozen value types can now be used as generic arguments to PAT- or `Self`-constrained Swift types (e.g. `IntentParameter<Int>`, `EquatableContainer<Int>`) — the generator drops its `where T : ISwiftObject` seed when the type's conformances all resolve through Swift's descriptor-symbol metadata path. A generic parameter that genuinely needs a Swift *class* witness object (a method-`Self`-only protocol) still can't take a primitive or value-type argument, and `URL` → `NSUrl` still can't satisfy `ISwiftObject`.

**Impact**: Rare in practice; the common `IntentParameter<Int>`-style shapes bind.

### Closures in generic / constrained extensions

A `[UnmanagedCallersOnly]` closure reverse-thunk cannot be emitted inside a generic C# type, so closure-taking methods that live on a generic parent are handled by shape:

- **Now bound** — escaping closures inside an *inheritance-constrained extension on a generic class*, e.g. `extension Wrapper where Base: ConcreteClass { func load(scaleBy: Int32, onDone: @escaping (Int32) -> Void) }`. The generator monomorphizes the closed receiver `Wrapper<ConcreteClass>` (a fully concrete type) and emits a non-generic `@_cdecl` wrapper plus a C# extension method on `Wrapper<ConcreteClass>`. Supported when the non-closure parameters are blittable primitives and the closure parameters are escaping, non-optional, and take blittable-primitive arguments.
- **Still skipped** — completion handlers whose closure argument is an `Optional` and/or a structured `Result<Success, ConcreteError>` (the common `setImage(with:completionHandler:)` / `setBackgroundImage` family, e.g. Kingfisher, takes `((Result<RetrieveImageResult, KingfisherError>) -> Void)?`); closures with `String`, struct, or existential argument types in these extensions; and closures on an *open-generic* parent, where there is no concrete class to close the instantiation on.

**Impact**: The concrete-anchor completion-callback shape binds; optional/`Result`-closure completion handlers and open-generic-parent closures remain skipped with reason `GenericTypeCallback`. The method is surfaced only on the exact closed receiver `Wrapper<ConcreteClass>` — a subclass instantiation `Wrapper<Subclass>` is not covered because C# generics are invariant.

### A `borrowing` parameter of generic type consumes the C# value

Swift's `borrowing` modifier says the callee does not take ownership of the argument. When the parameter's type is a generic parameter (a `T` of a generic method or generic type), the binding has no way to lend the value, so it moves the value out of the C# object into the call. Your object is then marked consumed, just as after a `consuming` call, and using it again throws. The Swift declaration promises the value survives the call, so this can be surprising.

Parameters of a concrete type marked `borrowing` are not affected, and a `borrowing self` receiver reads through the handle without moving it (see [Supported Features](Supported-Features)).

**Impact**: Rare. Applies only when passing a value to a `borrowing` parameter whose type is a generic parameter of the method or type. **Workaround**: Treat the call as consuming and pass a fresh value, or wrap the generic call in a small non-generic Swift function that borrows the concrete type.

### Calling a shorter `base` overload from an override calls the override again

When a Swift method has a parameter with a default value, the binding also gives you a shorter C# overload that leaves that argument out. The shorter overload is not `virtual`. It calls the full method through Swift, and Swift sends the call to the most-derived implementation, which is your override. So inside an override of the full method, `base.Render(text)` with the defaulted argument left out comes back into your own override instead of reaching Swift's implementation. If the override always does that, it recurses until the stack overflows.

**Impact**: Only an override that Swift calls (see [How Bindings Map — Subclassing a Swift class](How-Bindings-Map#subclassing-a-swift-class)) of a method with a defaulted parameter, when the override calls `base` without that argument. **Workaround**: Pass every argument when calling `base`, for example `base.Render(text, size)`. That call reaches Swift's own implementation.

### Apple SDK types the .NET bindings don't expose

A Swift library's public surface routinely mentions types from Apple's own SDKs. Those bind by being mapped onto the corresponding .NET Apple binding (`URL` → `NSUrl`, and so on). Where no such .NET type exists, the member is **withdrawn rather than emitted against a type that isn't there** — an emitted reference to a missing type would fail to compile in your project. Two distinct cases show up in the report:

- **`NetUnavailableType`** — the owning framework is supported but this individual type has no .NET equivalent yet (e.g. `Foundation.Predicate`, or `Foundation.LocalizedStringResource` in a container or closure position).
- **`AbsentFrameworkType`** — the type has no .NET binding at all, and it is provably a Swift value type, so there is nothing to point a reference at.

**Impact — the bound surface can shift with your installed tooling.** The generator checks these names against the **`Microsoft.iOS` / `Microsoft.macOS` / `Microsoft.tvOS` / `Microsoft.MacCatalyst` reference assembly that is actually installed on the machine doing the generation** (the newest installed version of the relevant pack). A newer Apple workload that adds a binding for a previously-missing type will therefore bind *more* members from the same unchanged Swift library, and an older one will bind fewer. If you ship a binding package, generate it on a pinned toolchain so the surface your consumers get is reproducible — and re-check `binding-report.json` after a workload bump rather than assuming the surface is identical. When no Apple workload is installed at all the generator falls back to name synthesis instead of withdrawing, so this check is only as strong as the installed SDK.

### Apple SDK integer enums must be known to the generator

Apple integer enums that the generator's Apple type registry describes bind as real C# enum value types — bare, inside `Optional`, and inside arrays and other collections — carrying the full 64-bit `NSInteger` value. `PKPaymentButtonType`, `HKWorkoutActivityType`, `WKWebView.FullscreenState` and `UIAccessibilityCustomRotor.Direction` are among the registered set.

The registry is a **curated list baked into the generator**, not something discovered at generation time and not something a binding author can extend from their project. An Apple enum that isn't described there stays unresolved, and members mentioning it are dropped even if the .NET Apple binding does expose the enum.

**Impact**: if a member you expect is missing and its signature mentions an Apple SDK enum, this is the likely cause — check `binding-report.json` and [open an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) naming the enum so it can be added. The workaround in the meantime is a Swift shim that takes the enum's raw integer value.

### KeyPath origination from C#

Swift's five KeyPath types (`AnyKeyPath`, `PartialKeyPath`, `KeyPath`, `WritableKeyPath`, `ReferenceWritableKeyPath`) are bound — see [Supported Features](Supported-Features#keypaths). A KeyPath *returned* from Swift round-trips as an opaque handle. A KeyPath *originated in C#* (to pass into a Swift API) cannot be constructed at runtime — Swift exposes no public runtime KeyPath constructor — so the generator emits typed singleton fields (`{Conformer}{Bag}KeyPaths.PropertyName`, e.g. `AlbumLibraryFilterKeyPaths.Title`) over generator-emitted Swift trampolines for the closed conformers it can see at generation time. **Those conformer types must live in the same binding/library as the generated code**: an `AppEntity`/`AppIntent`-style conformer defined in a *separate* consumer assembly that references a pre-built binding is not visible to singleton emission.

**Impact**: KeyPath-keyed APIs (e.g. MusicKit `MusicLibraryRequest` filter/sort) work when the relevant conformers are co-bound. App-defined conformers in a downstream assembly are not.

## Coverage Gaps

The generator covers the great majority of member surface across tested libraries. Beyond the generator limitations above, methods are also skipped for:

- **Unsupported operators** — compound assignment (`+=`, `-=`) and Swift's overflow/masking family (`&<<`, `&>>`, `&+`, `&-`, `&*`) have no C# equivalent. The supported set is arithmetic (`+` `-` `*` `/` `%`), comparison (`==` `!=` `<` `>` `<=` `>=`), bitwise (`&` `|` `^` `<<` `>>`) and unary (`!` `~`). Separately, an operator declared on a **class** compiles but does not round-trip at runtime yet — see [How Bindings Map — Operators](How-Bindings-Map#operators)
- **Static protocol requirements differing only by argument label** — two `static` requirements on the same protocol with the same name and parameter *types*, differing only in their argument labels, collapse to a single C# member; the second is recorded as `DuplicateSignature`. This shouldn't silently mis-dispatch a call: a protocol with any static requirement has no reverse-dispatch conformance at all, so the surviving member throws `NotSupportedException` when invoked through the proxy. Call the static member on the concrete conforming type instead
- **Generic protocol closure signatures** — closures parameterized by a protocol's associated types
- **Unresolved type references** — a type the generator genuinely can't resolve falls back to `object`. Dependency modules don't have to be listed by hand for this: the generator walks the framework's native link list and its interface imports to a fixed point, so a module reachable only *through* a dependency — including one pulled in by a re-export — is discovered and bound alongside it. What still falls back are types from a framework that isn't present in the generation inputs at all
- **Internal methods** — correctly excluded; Swift's `@usableFromInline internal` members aren't accessible from the wrapper (see `IsNodeModuleInternal`, `SwiftInterfaceAccessParser`)

**Fail closed, not silently narrowed.** When the generator can't bind something faithfully it now prefers to **drop the member with a diagnostic** over emitting code that won't compile or crashes at runtime. In standalone generation (`--xcframework`) there is a mechanism behind that intent: the generator **compiles the C# it emitted**, withdraws whatever fails and re-emits without it until the remainder compiles clean, and fails the whole run (writing `binding-failure-report.json`) rather than publishing an emission it hasn't compiled. That is the partial-success contract — the aim is a library with unsupported corners yielding a *compiling* binding with those members withdrawn and recorded, instead of one that breaks the consumer's build. Under the MSBuild SDK the wrapper and C# are compiled by the project build rather than inside the generator, so the same check lands there. A few shapes are deliberately kept **visible but uninvokable** instead of absent, marked `[Obsolete]` with a diagnostic ID and throwing `NotSupportedException`, where knowing at compile time that the API exists and isn't bridgeable yet is more useful than silence. Degraded inputs (dropped members, downgraded marshalling, unresolved dependencies) raise distinct `SWIFTBIND` diagnostics, and a protocol existential that can only degrade to `object` is emitted with an `[UnsupportedSwiftType]` marker and a `SWIFTBIND023` warning so the loss of fidelity is visible at the call site rather than discovered at runtime. Passing `--strict-inputs` turns any of these degradations into a non-zero generator exit instead of a quietly narrowed binding — see [Troubleshooting](Troubleshooting#msbuild-sdk-errors) for the full diagnostic list and [Customization](Customization) for the flag.

The binding report (`binding-report.json`) in the output directory documents exactly which members were skipped and why, with `Reason`, `Details`, source location, and recommended workaround. The generator summary also prints skip counts grouped by reason. For deeper context on what's planned versus permanent, see the [repository's docs](https://github.com/justinwojo/swift-dotnet-bindings/tree/main/src/docs).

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

## Reverse-dispatch-inert protocols (`SB0010`)

A Swift protocol you implement from C# is only useful if Swift can call back into your implementation. When every requirement falls out of reverse dispatch — all skipped, or all `@objc optional` with nothing left to fill — the generated interface's vtable has **zero slots**. Implementing `: ISomeDelegate` compiles, and Swift never calls you.

0.19.0 marks that interface `[Obsolete(DiagnosticId = "SB0010")]` and does not register it for reverse dispatch. Partially-dispatchable protocols are untouched.

A known hole: an all-`@objc optional` protocol can still register an empty table with **no** `SB0010`, because the check keys off "all requirements were skipped" and an `@objc optional` requirement counts as present. If you implement an interface, get no warning, and never see a callback, this is the likely cause — poll the Swift type instead. See [Troubleshooting — Binding Diagnostic IDs](Troubleshooting#binding-diagnostic-ids).

---

## Writing to a Swift struct through a property

A Swift struct is a value type, and a generated property that returns one hands back a **copy**. Writing to a member of that copy therefore updates the copy, and the copy is discarded at the end of the statement — the original is unchanged. This is the same shape as C#'s own "cannot modify the return value of a property" rule, except that the generated struct projects as a class, so the compiler has no reason to object and the write is simply lost.

```csharp
// The write lands on a temporary copy and is discarded.
config.Viewport.Width = 100;
```

The `SB1003` analyzer reports a **warning** on this shape. It fires on plain assignment, compound assignment (`+=`), increment/decrement (`++`, `--`) and indexer targets, and it looks through parentheses, casts and `!` on the receiver.

The supported idiom is to take the copy into a local, write to it, and assign it back:

```csharp
var viewport = config.Viewport;
viewport.Width = 100;
config.Viewport = viewport;   // the write reaches the original
```

Calling a **mutating** Swift method through a property has the same shape. The method mutates the copy the property returned, so the effect is lost unless the copy is assigned back:

```csharp
var viewport = config.Viewport;
viewport.Expand(by: 10);      // mutating func on the copy
config.Viewport = viewport;
```

Two boundaries worth knowing:

- The analyzer stays silent when the receiver is a **generated protocol interface**. Those types are implementable from C#, so firing there would flag a consumer's own implementation, where the write is perfectly valid. A lost write through a protocol-typed receiver is therefore not diagnosed — the local-copy idiom above still applies.
- It also stays silent for local, field, parameter and plain-C# receivers, which are ordinary C# and behave as you would expect.

Nothing leaks when a copy is discarded: the payload is a `SafeHandle`, so the native buffer is reclaimed. What is deferred is *when* — reclamation and any Swift `deinit` side effects happen on the finalizer rather than at the statement, and at process exit the buffer is freed without running `deinit`. A `using` declaration makes that deterministic.

---

## Non-Goals

These are explicitly out of scope to maintain focus:

| Non-Goal | Rationale |
|----------|-----------|
| **C# → Swift bindings** | Generating Swift that calls an arbitrary C# library is a separate problem. **Implementing a Swift protocol from C#** (reverse dispatch) is supported and has shipped for years — see [Supported Features](Supported-Features#protocol-support). |
| **Windows/Linux support** | Apple platforms only — these are Apple-specific frameworks |
| **Objective-C improvements** | ObjC pipeline handles pure ObjC frameworks; remaining gaps (category protocol conformance, category instance properties) are MAUI bgen platform limitations |
| **Deep SwiftUI state management** | `@State`/`@Binding`/`@Environment` semantics don't map to C#; the auto-generated bridge covers View instantiation |

---

## Next Steps

- **[Troubleshooting](Troubleshooting)** — Solutions for specific errors
- **[Supported Features](Supported-Features)** — What does work
- **[Architecture](Architecture)** — How the generator handles these constraints
