# Supported Features

## Type System

| Swift Feature | C# Projection | Notes |
|---------------|---------------|-------|
| **Classes** | C# class with `IDisposable` | ARC via SafeHandle. Constructors, properties, methods all projected. A non-`Equatable` class keys `Equals`/`GetHashCode` on the live Swift handle, so two wrappers for the same instance compare equal and stay findable in `Dictionary`/`HashSet` even after `Dispose`. An `Equatable`-conforming class gets Swift-dispatched value equality instead. `open` members are `virtual`, and Swift calls a C# override of a simple synchronous `open` member (see [How Bindings Map — Subclassing a Swift class](How-Bindings-Map#subclassing-a-swift-class)). |
| **Structs (frozen)** | C# struct or class | Blittable frozen structs → C# struct. Non-blittable (contains ref types) → C# class with buffer. |
| **Structs (non-frozen)** | C# class with SafeHandle | Opaque payload — size not known at compile time. |
| **Enums** | C# `enum` (simple/raw-value) or class (payload) | Simple and raw-value enums (Int and frozen String) project as C# `enum` value types. String raw-value enums get `ToRawValue`/`FromRawValue` extension helpers. Enums with associated values project as C# classes with static factory methods. |
| **Protocols** | C# interface + proxy class | Interface for calling Swift, proxy class for implementing from C#. Inheritance hierarchies preserved (C# interfaces inherit from parent protocol interfaces). |
| **Generics** | Bound generics | `Array<Int>`, `Optional<String>`, generic classes/enums. Unbound type parameters in properties/methods/constructors. |
| **Actors** | C# class | `@MainActor`-isolated members emit as **synchronous** C# APIs (you manage thread affinity, with main-thread checks in `DEBUG` builds). Custom `actor` types and custom global-actor-isolated members run on the actor's executor and surface as `Task` / `Task<T>` (`IncrementAsync()`). Properties isolated to those actors are read with `Get{Name}Async()` and have no setter, and their subscripts are not bound. `nonisolated` constructors project as regular constructors, and isolated constructors project as async factories. Actor isolation is not enforced at compile time. |
| **Existential containers** | `any Protocol` → interface | Protocol composition types supported. Concrete types can be boxed into existentials via `IExistentialBoxable` — including a **resilient (non-`@frozen`) struct**, whose payload the runtime has to box out of line, passed as a constructor argument. That shape is exercised by the runtime tests on both Mono (Simulator) and NativeAOT (device). Existentials are also carried **inside generic containers** in both directions — `Array<any Protocol>`, `Dictionary<String, any Protocol>`, and containers of containers — as parameters, returns, stored properties, subscript results, and protocol requirements that Swift dispatches back into a C# implementation. An `any Protocol` whose protocol is declared in a **sibling binding** resolves to that module's interface rather than degrading to `object`. The exception is an existential of an `@objc` protocol — see [Known Limitations](Known-Limitations#objc-protocol-existentials-outside-plain-positions). |
| **KeyPaths** | `AnyKeyPath` / `PartialKeyPath<T>` / `KeyPath<T,V>` / `WritableKeyPath<T,V>` / `ReferenceWritableKeyPath<T,V>` | Swift's five-class KeyPath hierarchy projects as a matching C# class hierarchy. KeyPath values returned from or passed to Swift round-trip through an opaque handle. See [KeyPaths](#keypaths) for the C#-origination limitation. |
| **SIMD vectors** | C# struct | `SIMD2`/`SIMD3`/`SIMD4`/… and the `simd_*` typealiases project as blittable structs and round-trip as values and inside containers. |
| **Noncopyable types** (`~Copyable`) | C# class with SafeHandle | Methods with `consuming` self move the value and mark the C# handle consumed (a use-after-consume throws, matching Swift's move checker); `borrowing` self reads through a true borrow. |

## Members

| Swift Feature | C# Projection | Notes |
|---------------|---------------|-------|
| **Methods** | Instance and static methods | Naming follows C# conventions (verb prefix for actions). |
| **Properties** | C# properties | Getters and setters. Witness dispatch for protocol properties. |
| **Constructors** | C# constructors | Including failable `init?` → `TryCreate()` factory method. A root, non-failable, non-generic class initializer whose only unusual argument is a *sync* nested closure binds as a real constructor. Other closure-taking initializers are still dropped — see [Known Limitations](Known-Limitations#unsupported-swift-patterns). |
| **Async methods** | `Task<T>` / `Task` | Via Swift wrapper generation with `@_cdecl` callback. Plain `throws` and `async throws` surface as `SwiftException<TError>` carrying the original Swift error type. |
| **AsyncSequence / AsyncThrowingStream** | `IAsyncEnumerable<T>` | Swift `AsyncSequence`-typed properties and returns lower to `IAsyncEnumerable<T>` — `await foreach` works directly. A throwing `AsyncThrowingStream<T>` surfaces Swift errors at the `await foreach`, and disposing the C# enumerator early task-cancels the suspended Swift producer and frees its context handle. |
| **Sendable** | Surfaced as metadata | Swift `Sendable` conformance is preserved as binding metadata. |
| **Operators** | C# operator overloads | Arithmetic (`+` `-` `*` `/` `%`), comparison (`==` `!=` `<` `>` `<=` `>=`), bitwise (`&` `|` `^` `<<` `>>`), unary (`!` `~`). Automatic pair synthesis for `==`/`!=`, `<`/`>`, `<=`/`>=`. **`OptionSet` types** also get `|` `&` `^` `~` and membership when the type actually emitted `RawValue` plus `init(rawValue:)` over an integral raw type — generic OptionSets are declined. An operator declared on a **class** compiles but does not round-trip at runtime — see [How Bindings Map — Operators](How-Bindings-Map#operators). |
| **Subscripts** | C# indexers (`this[key]`) | |
| **Inout parameters** | `ref` parameters | Includes `inout` protocol requirements — `ref` flows across the interface, the proxy stubs, and the reverse-dispatch receivers. |
| **Deprecation** | `[Obsolete]` attribute | Swift `@available(*, deprecated)` types and members emit C# `[Obsolete("...")]`. |
| **Unicode identifiers** | Escaped C# identifiers | Swift types and functions with Unicode names are projected correctly. |
| **Closures** | `Action<T>` / `Func<T>` | `@escaping`, `@convention(c)`, async, and throwing closures. Primitive, frozen struct, and complex enum args via Cdecl expansion. Non-primitive return types (String, Optional, arrays, classes) supported. |
| **Tuples** | `ValueTuple` | 1–7 elements; named elements preserved. Which element types work depends on the **position** — see [Tuple element types by position](#tuple-element-types-by-position). Shapes outside those sets are skipped with a reason, not emitted. |

## Type Conversions

Method signatures are automatically converted to idiomatic C# types:

| Swift Type | C# Type | Notes |
|------------|---------|-------|
| `String` | `string` | Automatic marshalling at the boundary |
| `Array<T>` | `IReadOnlyList<T>` (return/getter) / `IEnumerable<T>` (param/setter) | Driven by `ArrayProjection` + `ProjectionContext.IsParameter` (see `TypeProjectionFactory.cs`). Properties use `IsParameter=false` for their declared type (getter direction); method params and property setters use the param direction. |
| `Optional<T>` | `T?` | C# nullable syntax |
| `Int` / `Int32` / `Int64` | `nint` / `int` / `long` | .NET numeric types |
| `Bool` | `bool` | Direct mapping (uses `MarshallingHelpers.IsBoolType` for P/Invoke) |
| `Float` / `Double` | `float` / `double` | Direct mapping |
| `URL` | `NSUrl` | Foundation type (via Apple type remapping) |
| `Date` | `DateTimeOffset` | .NET date type |
| `UUID` | `Guid` | .NET GUID |
| `Set<T>` | `IReadOnlySet<T>` (both directions) | Uniqueness is part of the C# type — passing a `List<T>` would silently dedupe in the wrapper. Convert with `.ToHashSet()` if you have an `IEnumerable<T>`. |
| `Dictionary<K,V>` | `IReadOnlyDictionary<K,V>` (return/getter) / `IDictionary<K,V>` (param/setter) | A returned dictionary cannot be handed straight to a dictionary parameter (`IReadOnlyDictionary` is not an `IDictionary`). Copy into a `Dictionary<K,V>` first. |
| `Data` | `byte[]` | Foundation binary data |
| `Decimal` | `Foundation.NSDecimalNumber` | Swift `Decimal` is an ObjC-bridged value type, same pattern as `URL` → `NSUrl`. Not BCL `decimal`. |
| `UnsafePointer<T>`, `OpaquePointer` | `IntPtr` | All Swift pointer types |
| `UnsafeMutableRawBufferPointer`, `UnsafeRawBufferPointer` | `Span<byte>` / `ReadOnlySpan<byte>` | Buffer pointers project as spans for direct, allocation-free byte access |

> Both properties (via `PropertyHandler` + projection with `IsParameter=false`) and methods use idiomatic C# types. Marshalling (`SwiftString` ↔ `string`, `SwiftArray<T>` ↔ `IReadOnlyList<T>`) lives in the getter/setter/method bodies. Array setters and method `in` params use the `IEnumerable<T>` shape; `Set<T>` stays `IReadOnlySet<T>` in both directions; `Dictionary<K,V>` uses `IDictionary<K,V>` on the way in.

## Convenience Overloads

When two Swift members would collapse onto one C# name, they are renamed from their argument labels and then their parameter types — never `Foo2`. Overloads that nothing distinguishes are refused. The rules, including the case-only `url` / `URL` → `Url` / `Url2` carve-out, are in [How Bindings Map — How names are chosen](How-Bindings-Map#how-names-are-chosen).

Alongside the faithful projection of a member, the generator adds overloads that make the common call sites read naturally in C#. These are **additive** — the faithful primary overload is still emitted alongside them.

- **`string` for a `Foundation.URL` parameter** — a member taking a scalar `URL` also gets an overload taking `string`, which constructs the `NSUrl` for you. This is Swift's `URL(string:)` ergonomics without the ceremony:

  ```csharp
  // Swift: func download(_ url: URL)
  obj.Download(new NSUrl("https://example.com/a.png"));   // primary
  obj.Download("https://example.com/a.png");              // convenience overload
  ```

  Parameters only — a `URL` *return* still comes back as `NSUrl`. Optional (`URL?`) and `inout` parameters don't get the overload.

- **`int` / `uint` for Swift's native-width integers** — Swift's `Int` and `UInt` project faithfully to `nint` / `nuint`, and members taking them get an additional `int` / `uint` overload so you don't have to cast a literal. This includes **enum-case factory methods** with native-integer payloads:

  ```csharp
  // Swift: case success(Int)
  var a = Outcome.Success((nint)42);   // primary
  var b = Outcome.Success(42);         // convenience overload
  ```

  Only `Int` / `UInt` qualify — the fixed-width types (`Int32`, `Int64`, …) already map to exact C# types and need no overload.

- **Truncated overloads for an unbindable trailing default** — when the *only* thing blocking a method or constructor is a trailing parameter that both has a Swift default value and can't be bound, the member is recovered as an overload that omits that tail and lets Swift supply the default — so the member is available at the reduced arity instead of being absent. The full-arity signature is still recorded as skipped in the report, so the report and the surface can disagree in your favour here; the generated member list in `{Module}.api-surface.md` reflects what was actually emitted.

## Protocol Support

Protocols are projected as C# interfaces. You can:

1. **Call Swift protocol members** through the generated interface
2. **Implement Swift protocols from C#** using the generated proxy class

```csharp
// Implement a Swift protocol in C#
public class MyProcessor : IImageProcessing
{
    public string Identifier => "my-processor";
    public UIImage? Process(UIImage image) => image;
}

// Pass it to Swift code that expects the protocol
var proxy = new ImageProcessingProxy(new MyProcessor());
```

Closure-bearing protocol methods and nested protocols (e.g., `ImagePipeline.IDelegate`) dispatch correctly through the proxy. `@objc optional` protocol members lower to C# default interface methods, with `Task.FromResult` bodies for async DIMs — implementers can override them or accept the default.

### Witness Table Dispatch

Protocol properties and methods on Swift-pure protocols are dispatched through Swift's witness table mechanism (implemented in `WitnessDispatchEmitter.cs` + `ProtocolProxyEmitter.SwiftObject.cs`):

- **Blittable types** (Int, Bool, Double, etc.) — fully supported for getters and setters
- **String types** — fully supported via UTF-8 slice marshalling (`SBW_Utf8Slice`)
- **Collection returns** (`Array<T>`, `Dictionary<K,V>`, `Set<T>`) — fully supported via heap-allocated pointer dispatch (BoundGenericReturn path)
- **Optional existential returns** (`Optional<any Protocol>`) — fully supported via `if let` pattern dispatch (ExistentialReturn)
- **Class and non-frozen struct returns** — supported (ARC via `Unmanaged.passRetained`, indirect buffers)
- **Throwing members** — supported via error out-parameter pattern for several dispatch kinds
- **Mutating methods** — emitted when the signature is otherwise dispatchable (witness accessors always load with `var existential` and call the requirement; no hard `IsMutating` gate in `ClassifyMethodDispatch`). Support for mutating requirements on *value-type* (struct) conformers exercised through `any Protocol` existentials has thin dedicated test coverage. Value-type generic conformers remain a broader blocked item in the roadmap.
- **Async members on Swift-pure protocols** — *calling* a Swift protocol's `async` requirement from C# through witness dispatch is not supported. *Implementing* one from C# is supported (see [Implementing async protocol requirements from C#](#implementing-async-protocol-requirements-from-c) below). `@objc optional` async default interface methods work independently of the witness table.

See `MethodDispatchKind` enum and `EmitWitnessDispatchPInvokes` for the full decision matrix. The `binding-report.json` `UnsupportedSignature` / `GenericProtocolConstraint` entries capture remaining protocol-related skips.

### Implementing async protocol requirements from C#

When you implement a Swift `async` protocol requirement in C#, the Swift caller suspends until your `Task` completes, without blocking its thread. The value your `Task` returns goes back to Swift. For an `async throws` requirement, an exception reaches Swift as an error carrying its message, a canceled `Task` reaches Swift as `CancellationError`, and canceling the Swift task cancels the `CancellationToken` your method receives. A plain `async` requirement has no way to report an error, so an exception from your method terminates the app with a message naming the member.

A requirement with a typed error (`throws(E)`), an `inout` parameter or a noncopyable parameter still blocks the calling Swift thread until your `Task` completes, and the generated interface member says why.

## Async Support

Swift async methods are projected as C# `Task<T>` / `Task`:

```csharp
// Swift: func loadImage(_ url: URL) async -> UIImage
var image = await pipeline.LoadImageAsync(url);
```

The generator creates a Swift wrapper function that bridges the async boundary using a `@_cdecl` callback. The C# side uses `TaskCompletionSource<T>` to convert the callback into a standard .NET `Task`.

Supported async return types: `void`, primitives, `String`, `Array<T>`, classes, enums, structs, and opaque-existential returns (`async -> some Protocol` / `async throws -> some Protocol`), which surface as the protocol's C# interface.

## Closures

Closures are projected as `Action<T>` (void return) or `Func<T, R>` (with return):

```csharp
// Swift: func onComplete(_ handler: @escaping (Int, Bool) -> Void)
obj.OnComplete((count, success) => {
    Console.WriteLine($"Done: {count}, success: {success}");
});
```

- **`@convention(c)` closures** — direct Cdecl mapping
- **`@escaping` closures with primitive, frozen struct, class, String, and complex enum args** — Cdecl expansion via `@_cdecl` wrappers
- **Non-primitive return types** — closures returning `String`, `Optional<String>`, arrays, and class instances via indirect return buffer
- **Synchronous throwing closures** — callback-based bridging
- **`async throws` closure parameters** — 0–4 args returning a blittable primitive or `String`, plus a zero-arg `Foundation.Data` return, bridged through a `CheckedThrowingContinuation` on the Swift side. C# exceptions surface as `SwiftBindingsBridgeError` on the Swift side. The **carrying member** must itself be `async` and `@_cdecl`-wrapped — a sync method with an async closure parameter is not in this set.
- **`async` (non-throwing) closure parameters** — 0–4 args returning a blittable primitive; C# exceptions terminate the process via `Environment.FailFast` (matches Swift's no-error contract). A non-throwing `async` closure returning **`Void`** is *not* in this set — see below. Same carrier-must-be-async rule.

Async closure shapes outside those two sets are **not silently degraded to synchronous dispatch**. Where the rest of the member is bindable, it still appears on the surface, with the closure parameter projected as `object?`, an `[Obsolete]` marker carrying diagnostic **`SB0005`**, and a body that throws `NotSupportedException` — so you see the API exists and is not yet bridgeable, at compile time, instead of finding out at runtime. Where the member isn't otherwise bindable it is skipped as usual. A closure nested inside a collection (`[(Int) -> Void]`, `Set`, `Dictionary`) is skipped outright with reason `UnsupportedClosure` — a collection of closures has no sound marshalling path.

## Tuple element types by position

Swift tuples project to C# `ValueTuple` with named elements preserved, up to 7 elements (C#'s native `ValueTuple` arity — an 8-element tuple is skipped everywhere). Beyond arity, what an element may *be* differs by where the tuple appears, because each position has a different transport across the boundary:

| Position | Element types carried |
|---|---|
| **Return** from a method | The widest set — scalars, `String`, classes, structs (frozen and non-frozen), enums, and supported protocol existentials. Not nested tuples, not closures. |
| **Method / constructor parameter** | Blittable scalars (`Int`, the sized integer types, `Float`, `Double`, `Bool`, `CGFloat`), `String`, pure Swift **classes**, and **composition** existentials (`any A & B`). |
| **Subscript** index or return | Blittable scalars only — not even `String`. |
| **Property** type | A **bare** tuple-typed property is still skipped (`UnsupportedType` — there is no type record for a `TupleTypeSpec`). What binds is a tuple **inside a resolvable generic wrapper**, e.g. `Optional<(Int, Int)>`. Nested tuples, closures, and `Any` elements skip the whole property. |

An element outside its position's set makes the whole member skip with `UnsupportedSignature` and a reason naming the element, rather than emitting a member that can't work. The parameter and subscript boundaries are narrower than they were in earlier releases: a frozen non-primitive struct element (`Foundation.Data`, a custom `@frozen` struct) in a tuple *parameter*, and any non-scalar element in a *subscript* tuple, used to be emitted — and either failed to compile in the consumer's project or mismatched the ABI at call time. Those members are now honestly absent from the binding and listed in the skip report. If you need one, the workaround is a small Swift shim that flattens the tuple into separate parameters.

## KeyPaths

Swift's five-class KeyPath hierarchy projects as a matching C# class hierarchy in the `Swift` namespace, preserving the subtype relationships:

| Swift | C# |
|-------|----|
| `AnyKeyPath` | `Swift.AnyKeyPath` |
| `PartialKeyPath<Root>` | `Swift.PartialKeyPath<TRoot>` |
| `KeyPath<Root, Value>` | `Swift.KeyPath<TRoot, TValue>` |
| `WritableKeyPath<Root, Value>` | `Swift.WritableKeyPath<TRoot, TValue>` |
| `ReferenceWritableKeyPath<Root, Value>` | `Swift.ReferenceWritableKeyPath<TRoot, TValue>` |

As in Swift, `WritableKeyPath<T,V>` *is a* `KeyPath<T,V>` and `ReferenceWritableKeyPath<T,V>` *is a* `WritableKeyPath<T,V>` via C# inheritance — so a read-only `KeyPath` parameter accepts a writable one, but not vice versa. Equality and hashing are **value-based** (they dispatch to Swift's `AnyKeyPath.==` / `hashValue`), not pointer identity, so a KeyPath compares equal to a value-equal KeyPath produced anywhere.

There are two directions, and they behave differently:

- **OUT (KeyPath flows from Swift to C#)** — a KeyPath returned from a method or read from a property round-trips as an opaque handle. You can hold it, compare it, and pass it back into other Swift APIs.
- **IN (C# supplies the KeyPath)** — Swift's runtime exposes no API to *construct* a KeyPath from raw components, so **C# cannot originate a KeyPath at runtime.** Instead, the generator emits typed singletons for the closed conformers it can see at generation time — one `static readonly` field per `(Root, property, Value)` — backed by a Swift trampoline that holds the `\.path` literal. You select from those rather than building one:

```csharp
// Swift: request.filter(matching: \.title, contains: "love")
request.Filter(AlbumLibraryFilterKeyPaths.Title, contains: "love");   // generated typed singleton
```

The generated singleton container is named `{Conformer}{Bag}KeyPaths` (e.g. `AlbumLibraryFilterKeyPaths`), with one `static readonly` field per property.

> **C#-origination limitation.** Because the IN path depends on generator-emitted singletons, KeyPaths only work for properties on conformers the generator can enumerate **at binding-generation time**. Conformer enumeration does not cross assembly boundaries: a KeyPath-keyed API on a generic Swift type only gets singletons for conformers bound *in the same package*. If your own C# types need KeyPath-keyed Swift APIs, the conformer must be co-bound — there is no runtime fallback. See [Known Limitations — KeyPath origination from C#](Known-Limitations#keypath-origination-from-c).

## Enum Support

How a Swift enum projects depends on whether it has payloads:

- **Simple enums** (no associated values) → C# `enum` value type.
- **`Int` raw-value enums** → C# `enum` with `long` underlying type. The enum's value *is* the raw value.
- **Frozen `String` raw-value enums** → C# `enum` plus `ToRawValue`/`FromRawValue` extension helpers that bridge to the underlying strings.
- **Enums with associated values** → C# class with static factory methods (one per case), a nested `CaseTag` enum exposed through a `Tag` property, and a `TryGetXxx(out value)` extractor for each payload-carrying case.
- **`Equatable` / `Hashable`** — Swift `Equatable` enums emit real `Equals`/`==`; explicit `Hashable` conformance gates a real `GetHashCode` so hash-based collections work. Conditional generic `Equatable` propagates its constraint into C# so `Equals` only compiles where Swift can dispatch.

```csharp
// Swift: @frozen enum LogLevel: String { case debug, error }
LogLevel level = LogLevel.Debug;
string raw = level.ToRawValue();          // "debug"
LogLevel? parsed = LogLevelExtensions.FromRawValue("error");

// Swift: enum Result<T> { case success(T); case failure(Error) }
var result = Result<int>.Success(42);
if (result.IsSuccess) { int value = result.SuccessValue; }
```

See [How Bindings Map — Enums](How-Bindings-Map#enums) for full examples.

## Objective-C Frameworks

The generator auto-detects pure ObjC frameworks and runs the ObjC pipeline, emitting standard `ApiDefinition.cs` + `StructsAndEnums.cs` binding definitions. No flags needed — drop any xcframework and the correct pipeline runs.

### ObjC Binding Features

| Feature | Notes |
|---------|-------|
| **Doc comments** | Rich `<summary>` and `<param>` XML tags from ObjC header documentation |
| **Enum handling** | Type prefix stripping, explicit values, correct backing types (`int`, `long`, `ulong`) with `[Native]` |
| **[Protocol, Model]** | Delegate protocols emit `[Model]` with `WeakDelegate`/`Wrap` pattern |
| **@optional / @required** | `[Abstract]` only on `@required` members |
| **ArgumentSemantic** | `Copy`, `Assign`, `Weak`, `Strong` preserved from ObjC property attributes |
| **[Bind] custom getters** | `isXxx` getter selectors emitted as `[Bind("isXxx")]` |
| **Typed arrays** | `NSArray<NSString *>` → `string[]`, `NSDictionary<K,V>` type hints preserved |
| **Pointer/out-params** | `_Bool *` → `out bool`, `CGPoint *` → `out CGPoint` |
| **Variadic methods** | `[Internal]` + `IsVariadic = true` for ObjC `...` methods |
| **Foreign-type categories** | `[Category]` extension methods on platform types (`NSNull`, `UIButton`, etc.) |
| **Platform availability** | `API_AVAILABLE` / `API_DEPRECATED` / `API_UNAVAILABLE` / `NS_AVAILABLE_*` / `__attribute__((availability))` recovered from the header and emitted as `[SupportedOSPlatform]` / `[UnsupportedOSPlatform]` / `[ObsoletedOSPlatform]`, so the `CA1416` analyzer covers ObjC APIs the same way it covers Swift ones |
| **[DesignatedInitializer]** | Detected from `NS_DESIGNATED_INITIALIZER` |
| **[DisableDefaultCtor]** | Detected from `NS_UNAVAILABLE` and `__attribute__((unavailable))` |
| **Struct layout safety** | Bitfields and anonymous unions detected and skipped with diagnostics |
| **NS_SWIFT_NAME / Swift-import names** | Types the Swift half actually references are emitted under the name Swift imports them under (`FBSDKAccessToken` → `AccessToken`). A type no Swift member mentions keeps its raw Objective-C name. See [How Bindings Map — Objective-C bindings](How-Bindings-Map#objective-c-bindings). |
| **NS_REFINED_FOR_SWIFT** | Captured as metadata |
| **Diagnostic report** | Skipped symbols documented with structured reasons |

### ObjC Known Limitations

| Limitation | Reason |
|-----------|--------|
| Category protocol conformance stripped | MAUI bgen compiles `[Category]` as static classes — can't implement interfaces |
| Category instance properties skipped | Static extension classes can't have instance members |
| Category init methods skipped | MAUI `[Category]` can't have constructors |
| Variadic C functions skipped | `va_list` incompatible with P/Invoke |

## Real-World Coverage

The generator produces a compiling binding — full or partial — across a broad suite of production libraries — Nuke, Alamofire, Kingfisher, CryptoSwift, Lottie, BlinkID, GRDB, RxSwift, the full Stripe family, Mappedin, Mixpanel, Realm (ObjC), Stripe3DS2 (ObjC), the Firebase/Google SDK family, SDWebImage, CocoaLumberjack, MBProgressHUD, Quick (mixed ObjC+Swift), and more. Unsupported corners are withdrawn and recorded, not left to fail in your build. See [Known Limitations](Known-Limitations). This includes Swift enums with closure/function-payload cases (e.g. Alamofire's `URLEncoding.ArrayEncoding`), RealityKit/RealityFoundation `simd` types, and mixed ObjC+Swift frameworks that reference unbindable ObjC types — the emitter drops the unbindable declarations to a fixpoint so the rest of the binding still compiles. Both the source xcframeworks and the generated Swift wrapper xcframeworks compile cleanly across the suite.

In addition, a growing set of **Apple system frameworks** bind end-to-end on every platform Apple ships them on (iOS, macOS, Mac Catalyst, tvOS where applicable) — StoreKit 2, CryptoKit, MusicKit, WeatherKit, RoomPlan, WorkoutKit, TipKit, LiveCommunicationKit, FamilyControls, Translation, ProximityReader, RealityKit, RealityFoundation, Matter, MatterSupport, and ActivityKit (Live Activities, iOS). MusicUnderstanding binds on iOS 27 and tvOS 27 with Xcode 27.2 or later. Pre-built NuGet packages ship as `SwiftBindings.Apple.{Framework}` — see [Apple Frameworks](Apple-Frameworks). Supporting these are Foundation conveniences carried by the shared `SwiftBindings.Apple` supplement: `AttributedString` / `LanguageIdentifier` value types (UTF-8 byte-buffer ABI) and key-value observing — Swift `@objc dynamic` properties get generated `Observe{Property}(…)` helpers that bridge KVO change notifications to C# callbacks.

Several libraries have dedicated iOS Simulator test apps with end-to-end runtime validation in the [swift-dotnet-packages](https://github.com/justinwojo/swift-dotnet-packages) repo, covering Nuke (pipeline, caching, async image loading), Lottie (animation playback, view bridging, modifiers), BlinkID (recognizer setup, result handling) and BlinkID UX (overlay, delegate callbacks), and Stripe (payment intent, SDK configuration).

The generator also includes a comprehensive runtime test suite that runs on both iOS Simulator (Mono JIT) and physical device (NativeAOT), exercising the full interop surface — classes, structs, enums, protocols, closures, async, tuples, generics, SwiftUI bridging, cross-module dependencies, and ownership lifecycle.

Skipped members are primarily exotic patterns. Authoritative per-run data lives in `binding-report.json` (and `binding-emission-report.json`) in the generator output directory. Common skip reasons observed in the test suite and validation libraries:

- `SwiftUIConstraint` (by design — View types excluded)
- `UnsupportedSignature` / `UnsupportedType` (placeholder types, unresolved cross-module, etc.)
- `GenericProtocolConstraint` (PATs / Self requirements — see Known Limitations)
- `AnyTypeFallback`, `UnsupportedExistential`, `UnsupportedClosure`
- `DuplicateSignature`, `AsyncProperty` (rare)
- Operator skips for compound assignment (`+=` etc.) and overflow shifts (`&<<`)

The generated C# also includes inline `// Unsupported: {reason}` comments at each skip point for traceability.

---

## Next Steps

- **[SwiftUI Interop](SwiftUI-Interop)** — How SwiftUI views are bridged to .NET
- **[Known Limitations](Known-Limitations)** — What's not supported yet
- **[Architecture](Architecture)** — How the generator handles all of this internally
