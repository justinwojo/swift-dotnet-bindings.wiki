# Supported Features

## Type System

| Swift Feature | C# Projection | Notes |
|---------------|---------------|-------|
| **Classes** | C# class with `IDisposable` | ARC via SafeHandle. Constructors, properties, methods all projected. |
| **Structs (frozen)** | C# struct or class | Blittable frozen structs → C# struct. Non-blittable (contains ref types) → C# class with buffer. |
| **Structs (non-frozen)** | C# class with SafeHandle | Opaque payload — size not known at compile time. |
| **Enums** | C# `enum` (simple/raw-value) or class (payload) | Simple and raw-value enums (Int and frozen String) project as C# `enum` value types. String raw-value enums get `ToRawValue`/`FromRawValue` extension helpers. Enums with associated values project as C# classes with static factory methods. |
| **Protocols** | C# interface + proxy class | Interface for calling Swift, proxy class for implementing from C#. Inheritance hierarchies preserved (C# interfaces inherit from parent protocol interfaces). |
| **Generics** | Bound generics | `Array<Int>`, `Optional<String>`, generic classes/enums. Unbound type parameters in properties/methods/constructors. |
| **Actors** | C# class | `@MainActor`-isolated members emitted as synchronous C# APIs (consumer manages thread affinity). Custom actors and custom global actors are bound: `nonisolated` constructors project as regular constructors, isolated constructors project as async factory methods, and non-init members (properties, methods) on resolvable actor types are emitted via `CallConvSwift`. Isolation is not enforced at the C# boundary. |
| **Existential containers** | `any Protocol` → interface | Protocol composition types supported. Concrete types can be boxed into existentials via `IExistentialBoxable`. |

## Members

| Swift Feature | C# Projection | Notes |
|---------------|---------------|-------|
| **Methods** | Instance and static methods | Naming follows C# conventions (verb prefix for actions). |
| **Properties** | C# properties | Getters and setters. Witness dispatch for protocol properties. |
| **Constructors** | C# constructors | Including failable `init?` → `TryCreate()` factory method. |
| **Async methods** | `Task<T>` / `Task` | Via Swift wrapper generation with `@_cdecl` callback. |
| **Operators** | C# operator overloads | Arithmetic (`+` `-` `*` `/` `%`), comparison (`==` `!=` `<` `>` `<=` `>=`), bitwise (`&` `^` `<<` `>>`), unary (`!` `~`). Automatic pair synthesis for `==`/`!=`, `<`/`>`, `<=`/`>=`. |
| **Subscripts** | C# indexers (`this[key]`) | |
| **Inout parameters** | `ref` parameters | |
| **Deprecation** | `[Obsolete]` attribute | Swift `@available(*, deprecated)` types and members emit C# `[Obsolete("...")]`. |
| **Unicode identifiers** | Escaped C# identifiers | Swift types and functions with Unicode names are projected correctly. |
| **Closures** | `Action<T>` / `Func<T>` | `@escaping`, `@convention(c)`, async, and throwing closures. Primitive, frozen struct, and complex enum args via Cdecl expansion. Non-primitive return types (String, Optional, arrays, classes) supported. |
| **Tuples** | `ValueTuple` | 1–7 elements. Named elements preserved. |

## Type Conversions

Method signatures are automatically converted to idiomatic C# types:

| Swift Type | C# Type | Notes |
|------------|---------|-------|
| `String` | `string` | Automatic marshalling at the boundary |
| `Array<T>` | `IReadOnlyList<T>` (return) / `IEnumerable<T>` (param) | .NET collection interfaces |
| `Optional<T>` | `T?` | C# nullable syntax |
| `Int` / `Int32` / `Int64` | `nint` / `int` / `long` | .NET numeric types |
| `Bool` | `bool` | Direct mapping |
| `Float` / `Double` | `float` / `double` | Direct mapping |
| `URL` | `NSUrl` | Foundation type |
| `Date` | `DateTimeOffset` | .NET date type |
| `UUID` | `Guid` | .NET GUID |
| `Set<T>` | `IReadOnlySet<T>` (return) / `IEnumerable<T>` (param) | .NET collection interfaces |
| `Dictionary<K,V>` | `IReadOnlyDictionary<K,V>` (return) / `IEnumerable<KeyValuePair<K,V>>` (param) | .NET collection interfaces |
| `Data` | `byte[]` | Foundation binary data |
| `Decimal` | `decimal` | Foundation decimal type |
| `UnsafePointer<T>`, `OpaquePointer` | `IntPtr` | All Swift pointer types |
| `UnsafeMutableRawBufferPointer`, `UnsafeRawBufferPointer` | `Span<byte>` / `ReadOnlySpan<byte>` | Buffer pointers project as spans for direct, allocation-free byte access |

> Both properties and methods use idiomatic C# types. Marshalling between Swift and C# types (`SwiftString` ↔ `string`, `SwiftArray<T>` ↔ `IReadOnlyList<T>`) is handled automatically in the getter/setter/method bodies.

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

### Witness Table Dispatch

Protocol properties and methods are dispatched through Swift's witness table mechanism:
- **Blittable types** (Int, Bool, Double, etc.) — fully supported for getters and setters
- **String types** — fully supported via UTF-8 slice marshalling
- **Collection returns** (`Array<T>`, `Dictionary<K,V>`, `Set<T>`) — fully supported via heap-allocated pointer dispatch
- **Optional existential returns** (`Optional<any Protocol>`) — fully supported via `if let` pattern dispatch
- **Mutating methods, async** — not yet supported through witness dispatch

## Async Support

Swift async methods are projected as C# `Task<T>` / `Task`:

```csharp
// Swift: func loadImage(_ url: URL) async -> UIImage
var image = await pipeline.LoadImageAsync(url);
```

The generator creates a Swift wrapper function that bridges the async boundary using a `@_cdecl` callback. The C# side uses `TaskCompletionSource<T>` to convert the callback into a standard .NET `Task`.

Supported async return types: `void`, primitives, `String`, `Array<T>`, classes, enums, structs.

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
- **`async throws` closure parameters** — 0–3 args with primitive return, plus zero-arg `Foundation.Data` return, bridged through `AsyncClosureHelper` / `DataAsyncClosureHelper` (`CheckedThrowingContinuation` on the Swift side). C# exceptions surface as `SwiftBindingsBridgeError` on the Swift side.
- **`async` (non-throwing) closure parameters** — 0–3 args with primitive return; C# exceptions terminate the process via `Environment.FailFast` (matches Swift's no-error contract).

## Enum Support

How a Swift enum projects depends on whether it has payloads:

- **Simple enums** (no associated values) → C# `enum` value type.
- **`Int` raw-value enums** → C# `enum` with `long` underlying type. The enum's value *is* the raw value.
- **Frozen `String` raw-value enums** → C# `enum` plus `ToRawValue`/`FromRawValue` extension helpers that bridge to the underlying strings.
- **Enums with associated values** → C# class with static factory methods (one per case) plus `IsXxx`/`XxxValue` accessors for each payload.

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
| **Platform availability** | `[iOS(x,y)]`, `[Deprecated]`, `[Obsoleted]` from ObjC annotations |
| **[DesignatedInitializer]** | Detected from `NS_DESIGNATED_INITIALIZER` |
| **[DisableDefaultCtor]** | Detected from `NS_UNAVAILABLE` and `__attribute__((unavailable))` |
| **Struct layout safety** | Bitfields and anonymous unions detected and skipped with diagnostics |
| **NS_SWIFT_NAME** | Captured as metadata (not auto-applied — avoids Swift/C# naming divergence) |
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

The generator produces 0 errors across a broad suite of production libraries — Nuke, Alamofire, Kingfisher, CryptoSwift, Lottie, BlinkID, GRDB, RxSwift, the full Stripe family, Mappedin, Mixpanel, Realm (ObjC), Stripe3DS2 (ObjC), the Firebase/Google SDK family, SDWebImage, CocoaLumberjack, MBProgressHUD, and more. Both the source xcframeworks and the generated Swift wrapper xcframeworks compile cleanly across the suite.

In addition, a growing set of **Apple system frameworks** bind end-to-end on every platform Apple ships them on (iOS, macOS, Mac Catalyst, tvOS where applicable) — StoreKit 2, CryptoKit, MusicKit, WeatherKit, RoomPlan, WorkoutKit, TipKit, LiveCommunicationKit, FamilyControls, Translation, ProximityReader, ActivityKit, RealityKit, and RealityFoundation. Pre-built NuGet packages ship as `SwiftBindings.Apple.{Framework}` — see [Apple Frameworks](Apple-Frameworks).

Several libraries have dedicated iOS Simulator test apps with end-to-end runtime validation in the [swift-dotnet-packages](https://github.com/justinwojo/swift-dotnet-packages) repo, covering Nuke (pipeline, caching, async image loading), Lottie (animation playback, view bridging, modifiers), BlinkID (recognizer setup, result handling) and BlinkID UX (overlay, delegate callbacks), and Stripe (payment intent, SDK configuration).

The generator also includes a comprehensive runtime test suite that runs on both iOS Simulator (Mono JIT) and physical device (NativeAOT), exercising the full interop surface — classes, structs, enums, protocols, closures, async, tuples, generics, SwiftUI bridging, cross-module dependencies, and ownership lifecycle.

Skipped members are primarily exotic patterns: existential arguments in bound generics, Combine publishers, unsatisfied generic constraints, and compound assignment operators with no C# equivalent. The binding report (`binding-report.json`) documents exactly which members are skipped and why, broken down by member kind (methods, properties, operators, subscripts). The generated C# also includes inline `// Unsupported: {reason}` comments at each skip point.

---

## Next Steps

- **[SwiftUI Interop](SwiftUI-Interop)** — How SwiftUI views are bridged to .NET
- **[Known Limitations](Known-Limitations)** — What's not supported yet
- **[Architecture](Architecture)** — How the generator handles all of this internally
