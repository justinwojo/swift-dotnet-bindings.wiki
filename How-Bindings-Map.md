# How Bindings Map

Side-by-side examples of Swift declarations and the C# they generate. These are real patterns from the test suite and validated libraries.

## Classes

```swift
// Swift
public class ImagePipeline {
    public static var shared: ImagePipeline { get }
    public var configuration: ImagePipeline.Configuration { get }

    public init(configuration: ImagePipeline.Configuration)
    public func loadImage(_ request: ImageRequest) async -> UIImage
}
```

```csharp
// Generated C#
public partial class ImagePipeline : ISwiftObject, IDisposable
{
    public static ImagePipeline Shared { get; }
    public ImagePipeline.Configuration Configuration { get; }

    public ImagePipeline(ImagePipeline.Configuration configuration) { ... }
    public Task<UIImage> LoadImageAsync(ImageRequest request, CancellationToken cancellationToken = default) { ... }
}
```

Classes use `SafeHandle`-based ARC. `retain` on creation, `release` on `Dispose()` *and* on the GC finalizer — so disposal is **optional**. Use `using` when you want deterministic cleanup of scarce resources (file handles, caches), the same reason you'd use `using` on a `FileStream`. See [Ownership](Ownership).

A Swift class returned to C# comes back as its most-derived bound type, so a cast to the real subclass works. An object you created from your own C# subclass comes back as that same object.

### Subclassing a Swift class

The `open` members of a Swift class are `virtual` in C#, so a C# subclass can override them. Members that aren't `open` are not `virtual`, so overriding one fails with `CS0506`. The one exception is a member that another class in the same library overrides.

Swift calls your override when the member is a synchronous, non-throwing, non-generic `open` method or property whose parameters and result are numbers, `Bool`, `String`, classes from the same library, or optionals of those. Your subclass must also call a synchronous, non-failable, non-throwing base constructor that takes only those parameter types. For any other override, Swift's own calls still run Swift's implementation, and the analyzer reports an `SB1004` warning.

```csharp
class LoudLabeler : Labeler          // Labeler is an open Swift class
{
    public override string Label(string text) => base.Label(text).ToUpperInvariant();
}
```

Swift reaches the override only while the C# object is alive. If Swift may still call it after your code drops its last reference, keep a reference, or call `SwiftOverrides.KeepAliveUntilDisposed(obj)` and dispose the object when Swift is done with it. If the object is collected without being disposed and Swift calls an override, the app terminates with a message naming the member. After `Dispose()`, Swift's calls run Swift's own implementation.

When an override calls `base`, pass every argument. See [Known Limitations — Calling a shorter `base` overload](Known-Limitations#calling-a-shorter-base-overload-from-an-override-calls-the-override-again).

---

## Structs

### Frozen structs → C# structs

```swift
// Swift
@frozen public struct CGPoint {
    public var x: Double
    public var y: Double
}
```

```csharp
// Generated C#
public partial struct CGPoint : ISwiftObject
{
    public double X { get; set; }
    public double Y { get; set; }
}
```

Frozen structs with only blittable fields become C# `struct` with matching memory layout.

### Non-frozen structs → C# classes

```swift
// Swift
public struct Configuration {
    public var maxConcurrentTasks: Int
    public var isProgressiveDecodingEnabled: Bool
}
```

```csharp
// Generated C#
public partial class Configuration : ISwiftObject, IDisposable
{
    public nint MaxConcurrentTasks { get; set; }
    public bool IsProgressiveDecodingEnabled { get; set; }
}
```

Non-frozen structs become C# `class` with a `SafeHandle` payload — their size isn't known at compile time.

---

## Enums

### Simple enums

```swift
// Swift
@frozen public enum Direction {
    case north, south, east, west

    public func opposite() -> Direction
}
```

```csharp
// Generated C#
public enum Direction : int
{
    North = 0, South = 1, East = 2, West = 3,
}

public static partial class DirectionExtensions
{
    public static Direction Opposite(this Direction self) { ... }
}
```

C# lets an enum hold any value of its underlying type, such as `(Direction)7` or a value read from storage. Passing a value that matches no Swift case throws `ArgumentOutOfRangeException` before the call reaches Swift.

### Enums with associated values

```swift
// Swift
public enum Result<T> {
    case success(T)
    case failure(Error)
}
```

```csharp
// Generated C#
public partial class Result<T> : ISwiftObject, IDisposable
{
    public enum CaseTag : uint { Success = 0, Failure = 1 }

    public static Result<T> Success(T value) { ... }
    public static Result<T> Failure(SwiftError error) { ... }

    public CaseTag Tag { get; }
    public bool TryGetSuccess([MaybeNullWhen(false)] out T value) { ... }
    public bool TryGetFailure([MaybeNullWhen(false)] out SwiftError value) { ... }
}
```

Switch on `Tag` to branch by case, or call the `TryGet…` extractor for the case you expect. It returns `false` (and a default `value`) when the instance holds a different case. Cases without a payload get a static instance instead of a factory method. On Mono, `Enum.GetValues` throws for a `CaseTag` nested in a generic class such as `Result<T>`. See [Known Limitations](Known-Limitations#enumgetvalues-on-an-enum-nested-in-a-generic-class-mono-only) for the workaround.

### Raw representable enums

Frozen raw-value enums (both `Int` and `String`) project as C# `enum` value types. `String` raw-value enums get a pair of helpers (`ToRawValue`/`FromRawValue`) that bridge to and from the underlying string values:

```swift
// Swift
@frozen public enum LogLevel: String {
    case debug, info, warning, error
}
```

```csharp
// Generated C#
public enum LogLevel
{
    Debug,
    Info,
    Warning,
    Error,
}

public static partial class LogLevelExtensions
{
    public static string ToRawValue(this LogLevel self) { ... }
    public static LogLevel? FromRawValue(string rawValue) { ... }
}
```

`Int`-raw-value enums map directly to a C# `enum` with a `long` underlying type (matching Swift's 64-bit `Int`) and don't need the `ToRawValue`/`FromRawValue` helpers — the enum's underlying value *is* the raw value.

---

## Protocols

```swift
// Swift (pure Swift protocol — uses witness table dispatch for callers)
public protocol ImageProcessing {
    var identifier: String { get }
    func process(_ image: UIImage) -> UIImage?
}

// Swift consumer expecting the protocol existential
public func runPipeline(_ processor: any ImageProcessing) -> UIImage? {
    processor.process(UIImage())
}
```

```csharp
// Generated C# — interface (for consuming Swift implementations)
public interface IImageProcessing
{
    string Identifier { get; }
    UIImage? Process(UIImage image);
}

// Generated C# — proxy (for providing C# implementations to Swift)
public partial class ImageProcessingProxy : IImageProcessing, ISwiftObject, IDisposable
{
    public ImageProcessingProxy(IImageProcessing implementation) { ... }
}
```

**Consuming a Swift implementation (witness dispatch path):**

```csharp
// Assume Swift code returns an existential or you receive one via API
IImageProcessing processor = /* obtained from Swift, e.g. via factory or property */;
string id = processor.Identifier;                 // getter → witness dispatch
UIImage? result = processor.Process(someImage);   // method → witness dispatch (blittable/String/collection paths)
```

**Providing a C# implementation to Swift:**

```csharp
public class MyProcessor : IImageProcessing
{
    public string Identifier => "my-processor";
    public UIImage? Process(UIImage image) => image;   // or more complex work
}

var proxy = new ImageProcessingProxy(new MyProcessor());
// Pass proxy to any Swift API expecting `ImageProcessing`
```

Closure-bearing protocol methods, nested protocols, and `@objc optional` members (DIMs) are all supported. Witness dispatch P/Invokes are emitted only for dispatchable signatures (see `WitnessDispatchEmitter.ClassifyMethodDispatch` and Supported Features for the matrix).

---

## Type Conversions

Both method signatures and properties use idiomatic C# types.

| Swift | C# |
|-------|----|
| `String` | `string` |
| `Array<T>` | `IReadOnlyList<T>` (return) / `IEnumerable<T>` (param) |
| `Set<T>` | `IReadOnlySet<T>` (both directions) |
| `Dictionary<K,V>` | `IReadOnlyDictionary<K,V>` (return) / `IDictionary<K,V>` (param) |
| `Optional<T>` | `T?` |
| `Int` | `nint` |
| `Bool` | `bool` |
| `URL` | `NSUrl` |
| `Date` | `DateTimeOffset` |
| `UUID` | `Guid` |
| `Data` | `byte[]` |
| `Decimal` | `Foundation.NSDecimalNumber` |
| `UnsafeMutableRawBufferPointer` | `Span<byte>` (sync parameters; not returns or escaping/async positions) |
| `UnsafeRawBufferPointer` | `ReadOnlySpan<byte>` (same scope) |
| `AnyObject` | `object` (see [`AnyObject`](#anyobject) below) |
| `any Encodable` / `any Decodable` | `ISwiftEncodable` / `ISwiftDecodable` (see below) |

```swift
// Swift
public func search(_ query: String, limit: Int) -> [Result]
public var title: String { get }
```

```csharp
// Generated C#
public IReadOnlyList<Result> Search(string query, nint limit) { ... }
public string Title { get; }
```

### `AnyObject`

A parameter, return value, property, or subscript typed as `AnyObject` (or `AnyObject & Sendable`) binds as `object` in C#, including initializer parameters. You can pass:

- An instance of a generated Swift class, or a C# class that derives from one.
- An Objective-C object (any `NSObject`).
- A value returned by an `AnyObject` member.

Anything else throws `ArgumentException` before the call reaches Swift, including a plain C# object, a `string`, a generated Swift struct, and a Core Foundation wrapper such as a `CGColor`. `null` throws `ArgumentNullException`, and a disposed object throws `ObjectDisposedException`.

A returned `AnyObject` is an opaque `object` that holds the Swift reference. It is not an instance of the generated class, so it can't be cast to one. Pass it back to any `AnyObject` member, and Swift receives the same instance. Dispose it when you are done with it:

```csharp
object item = cache.Lookup("key");
try { other.Store(item); }
finally { (item as IDisposable)?.Dispose(); }
```

`AnyObject?` and collections or closures of `AnyObject` are not bound yet. See [Known Limitations](Known-Limitations#anyobject-inside-optionals-collections-and-closures).

### `any Encodable` and `any Decodable`

A Swift `any Encodable` or `any Decodable` value comes back as `ISwiftEncodable` or `ISwiftDecodable`. It holds the value Swift created, and passing it back to Swift hands over that same value. A bound Swift type that conforms to `Encodable` or `Decodable` can be passed as itself. Your own C# implementation of either interface can't be, because Swift would need to call its `encode(to:)` or `init(from:)`, so passing one throws `NotSupportedException` before the call.

---

## Closures

```swift
// Swift
public func onComplete(_ handler: @escaping (Int, Bool) -> Void)
public func transform(_ fn: @escaping (String) -> String) -> String
```

```csharp
// Generated C#
public void OnComplete(Action<nint, bool> handler) { ... }
public string Transform(Func<string, string> fn) { ... }
```

Closures marshal through `GCHandle` pinning. The generated code handles the delegate lifecycle automatically.

### Throwing closures (simplified)

```swift
// Swift
public func attempt(_ action: @escaping () throws -> String)
```

```csharp
// Generated C# — simplified overload (user-facing)
public void Attempt(Func<string> action) { ... }

// Generated C# — raw overload (hidden via EditorBrowsable)
public void Attempt(Func<SwiftResult<SwiftString, SwiftError>> action) { ... }
```

The simplified overload wraps your `Func` in a try/catch and converts exceptions to `SwiftResult` automatically.

---

## Async Methods

```swift
// Swift
public func loadImage(_ url: URL) async -> UIImage
public func validate() async throws
```

```csharp
// Generated C#
public Task<UIImage> LoadImageAsync(NSUrl url, CancellationToken cancellationToken = default) { ... }
public Task ValidateAsync(CancellationToken cancellationToken = default) { ... }
```

Async methods are emitted with the standard `CancellationToken cancellationToken = default` trailing parameter — including on members that come from a cross-module extension. The generator creates a Swift wrapper function that bridges the async boundary using a `@_cdecl` callback. The C# side uses `TaskCompletionSource<T>` to convert the callback into a standard .NET `Task`. Throwing variants surface `SwiftException<TError>`. Implementing a Swift `async` protocol requirement *from C#* is also supported for primitive shapes — see [Supported Features](Supported-Features#implementing-async-protocol-requirements-from-c).

A Swift method that reports its result through a completion handler can also get a `…Async` overload that returns a `Task`, including when the handler reports an error. A reported error faults the `Task` with the same `SwiftException<TError>` a thrown error would. A handler whose value is valid only while the callback runs gets no `Task` overload, so use the callback form for that one.

### Cancellation semantics

Canceling the token **asks Swift to cancel**. The returned `Task` then reports what the Swift call actually did:

- If Swift stops and throws `CancellationError`, the `Task` is **`Canceled`** and `await` throws `OperationCanceledException` carrying your token.
- If Swift finishes anyway, the `Task` completes with its result. A purchase that went through is reported as a purchase, not as a cancellation.
- If Swift throws another error, the `Task` faults with that error.

Swift's cancellation is cooperative, so a Swift function stops early only where it checks `Task.isCancelled` or calls `Task.checkCancellation()`, just as it would when called from Swift. To stop waiting as soon as the token fires, whatever Swift does, use `WaitAsync`:

```csharp
using var cts = new CancellationTokenSource();
var call = obj.LoadImageAsync(url, cts.Token);

try { var image = await call.WaitAsync(cts.Token); }
catch (OperationCanceledException) { /* stopped waiting. call still settles on its own */ }
```

A token that is already canceled when you call the method returns a `Canceled` `Task` without calling Swift at all.

A `Task` overload for a Swift **completion-handler** method works the same way, except that the method gives Swift no task to cancel. The token is checked only before the call, so canceling it later has no effect on Swift, and the `Task` still reports what the completion handler delivers. The generated XML doc on the `cancellationToken` parameter says which kind you have.

---

## Throws

```swift
// Swift
public enum LoadError: Error { case notFound, denied(reason: String) }
public func load(_ id: Int) throws -> Data
public func loadAsync(_ id: Int) async throws -> Data
```

```csharp
// Generated C# — throws bridge to SwiftException<TError>
try
{
    var data = obj.Load(id);
}
catch (SwiftException<LoadError> ex)
{
    // ex.Error is the original Swift error value, not a stringified message
    if (ex.Error.IsNotFound) { /* ... */ }
}

try
{
    var data = await obj.LoadAsync(id);
}
catch (SwiftException<LoadError> ex) { /* ... */ }
```

Plain `throws` and `async throws` surface as `SwiftException<TError>` where `TError` is the Swift error type. Both the error's **identity** and its **description** round-trip: `ex.Error` is the original typed value when extraction succeeds — pattern-match on case tags and read associated values instead of parsing strings (it falls back to `default`/`null` only in the rare case Swift's typed-error cast fails) — and `ex.Message` carries Swift's `localizedDescription` / `String(describing:)`. A caught error no longer collapses to a message-only exception.

---

## Errors as values (`any Error`)

A *thrown* error becomes a `SwiftException<TError>` (above). An error that crosses the boundary as a **value** — `any Error`, returned or passed rather than thrown — is different: it surfaces as `Swift.Foundation.AnyError`, a disposable reference type wrapping the boxed Swift error.

```swift
// Swift
public func lastError() -> (any Error)?
public func describe(_ error: any Error) -> String
```

```csharp
// Generated C#
using AnyError? err = obj.LastError();      // (any Error)? → AnyError? (nullable reference)
if (err is not null)
    Console.WriteLine(err.LocalizedDescription);
```

The same type carries an error inside another type: a `Result<T, any Error>` handed to a callback and an `[any Error]` array both use `AnyError`. Each `AnyError` holds its own copy of the error, so it stays valid after the `Result` or array it came from is gone.

`AnyError` owns the boxed error's retain and releases it on `Dispose()`/finalization, so dispose it (or use `using`) when you take ownership of a returned error — the same rule as any other owned Swift value. Two things to note if you used an earlier preview: `(any Error)?` is a **nullable reference** (`AnyError?`), so test with `is null` / `is not null`, not `.HasValue`/`.Value`; and `AnyError` is `IDisposable`, so the `SB1001` analyzer flags an undisposed owned local.

---

## AsyncSequence

```swift
// Swift
public var updates: AsyncStream<Update> { get }
public static var currentEntitlements: Transaction.Transactions { get }  // AsyncSequence
```

```csharp
// Generated C#
public IAsyncEnumerable<Update> Updates { get; }
public static IAsyncEnumerable<VerificationResult<Transaction>> CurrentEntitlements { get; }

// Consume with await foreach
await foreach (var entitlement in Transaction.CurrentEntitlements)
{
    // ...
}
```

Swift `AsyncSequence`-typed members lower to `IAsyncEnumerable<T>` so `await foreach` works directly.

### Throwing streams

A throwing `AsyncThrowingStream<T>` binds the same way, with two additions: a Swift error thrown by the producer surfaces at the `await foreach` (catch it like any async throw), and disposing the C# enumerator early — `break`ing out of the loop, or disposing the `IAsyncEnumerator<T>` — task-cancels the suspended Swift producer and frees its context handle.

```csharp
// Swift: public var events: AsyncThrowingStream<Event, Error> { get }
try
{
    await foreach (var ev in obj.Events)
    {
        if (ShouldStop(ev)) break;   // cancels the Swift producer, frees its context handle
    }
}
catch (SwiftException ex)
{
    // the Swift producer threw — ex.Message carries the error's description
}
```

---

## Failable Initializers

```swift
// Swift
public init?(name: String)
```

```csharp
// Generated C#
public static bool TryCreate(string name, out MyType result) { ... }
```

Failable `init?` becomes a `TryCreate` factory with `out` parameter. Returns `false` when Swift returns `.none`.

For raw representable enums specifically, the pattern is `FromRawValue`:

```csharp
public static LogLevel? FromRawValue(string rawValue) { ... }
```

---

## Subscripts

```swift
// Swift
public subscript(index: Int) -> Element { get }
public subscript(key: String) -> Value? { get set }
```

```csharp
// Generated C#
public Element this[nint index] { get; }
public Value? this[string key] { get; set; }
```

---

## Operators

```swift
// Swift
public static func == (lhs: MyType, rhs: MyType) -> Bool
public static func + (lhs: MyType, rhs: MyType) -> MyType
```

```csharp
// Generated C#
public static bool operator ==(MyType lhs, MyType rhs) { ... }
public static bool operator !=(MyType lhs, MyType rhs) { ... }  // auto-synthesized
public static MyType operator +(MyType lhs, MyType rhs) { ... }
```

Comparison operators auto-synthesize their complement (`==`/`!=`, `<`/`>`, `<=`/`>=`).

An operator's result may be a value type, a **class**, an enum, or a bridged type such as `String` — the result is marshalled to the projected C# type rather than handed back as a raw pointer.

> **Operators declared on a class do not round-trip at runtime yet.** An operator whose parent is a **frozen struct** gets a C-convention wrapper and works on both runtimes. An operator whose parent is a **class** compiles, but the class operands cross as handles under the Swift calling convention, which both Mono and NativeAOT reject before the call runs. Until class parents get their own wrappers, call the equivalent named method if the library offers one, or add a Swift shim that takes the operands as parameters. Operators on structs are unaffected.

---

## How names are chosen

C# names are derived from the Swift (or Objective-C) declaration by a fixed sequence of rules rather than authored by hand. This section is the one place those rules are written down; per-library guides link here instead of restating them.

The starting point is a plain transliteration — Swift's `lowerCamelCase` members become PascalCase, and a type keeps the name it was declared under. Every rule below fires only when that starting point is unusable: two members would land on the same C# identifier, the name collides with something else already in scope, or .NET spells that shape differently from Swift.

### Name shapes at a glance

| Swift shape | C# name | Detail |
|---|---|---|
| Member `loadImage` | `LoadImage` | plain PascalCase |
| `init?` / `init!` | `TryCreate` factory with an `out` parameter | [Failable Initializers](#failable-initializers) |
| `async` member | `…Async`, plus a trailing `CancellationToken cancellationToken = default` | [Async Methods](#async-methods) |
| `protocol Foo` | interface `IFoo` | [Protocols](#protocols) |
| Enum with associated values | class, one static factory per case, `Is…` / `…Value` accessors | [Enums with associated values](#enums-with-associated-values) |
| Non-frozen struct | class over a Swift-owned buffer | *Non-frozen structs → C# classes*, above |
| Extension members on an enum | `{Enum}Extensions` static class | [Simple enums](#simple-enums) |

### Async members

The `Async` suffix is appended after the collision rules below have run, so it never hides a collision. One rename runs after it rather than before: a member whose name would collide with a type parameter of its declaring type is resolved on the *final* name, suffix included — so on a `Box<T>`, an async `t()` is already unique as `TAsync` and is left alone, while a type parameter literally spelled `TAsync` still forces the rename.

- A zero-argument, noun-shaped async member reads as a getter and takes the `Get` prefix — `func data() async -> T` binds as `GetDataAsync()`. The same member with a parameter keeps the bare name (`WeatherAsync(…)`).
- A `mutating` async member is not treated as a getter, so an iterator's `next()` stays `NextAsync`.
- A leading Swift `async` prefix is dropped rather than doubled: `asyncGetString()` binds as `GetStringAsync()`.
- The trailing `CancellationToken` is part of the member's identity, so a Swift type declaring both `func foo() async` and `func fooAsync()` keeps both — one as `Task<T> FooAsync(…, CancellationToken)`, the other as the synchronous `FooAsync(…)`.

### Overloads: when two members would take the same C# name

Swift distinguishes overloads by argument label; C# does not. When a family of members would collapse onto one C# name, four rungs are tried in order, and the first that separates the whole family wins.

**1 — Bare-name ownership.** If exactly one member of the family is label-less and reaches the contested spelling naturally, it keeps the bare name and its siblings move on to the next rung. If none or several qualify, nobody owns it.

**2 — Argument labels**, appended Objective-C-selector style:

```swift
// Swift
public func render(alpha: Int32)
public func render(beta: Int32)
public func render(gamma: Int32)
```

```csharp
// Generated C#
public void RenderAlpha(int alpha) { ... }
public void RenderBeta(int beta) { ... }
public void RenderGamma(int gamma) { ... }
```

The same rung names delegate-style protocol requirements, where the receiver is the unlabelled first parameter — `conversationManager(_:didActivate:)` and `conversationManager(_:didDeactivate:)` become `ConversationManagerDidActivate` and `ConversationManagerDidDeactivate`.

**3 — Swift parameter types**, when the labels do not discriminate. The token is built from the *Swift* type, not the projected C# one:

```swift
// Swift
public func transform(_ value: RefBox)
public func transform(_ value: RefBox?)
```

```csharp
// Generated C#
public void TransformWithRefBox(RefBox value) { ... }
public void TransformWithOptionalRefBox(RefBox? value) { ... }
```

**4 — Refusal.** When the parameter lists are genuinely identical — members differing only by return type, or true duplicates — there is no faithful name to assign. The later member is dropped rather than numbered, and the binding report records both Swift signatures under `DuplicateSignature` so you can see what was lost.

Two consequences worth knowing:

- **Overload disambiguation never falls back to a number.** The ladder has no numeric rung — it runs out of ideas and refuses instead — and a build gate reads the resolver's own assignment records and fails the build if a numbered overload name ever appears. **This is a statement about overloads, not about every name in a binding.** Numbers still reach a name through the separate de-collision layer described below, which is not the overload resolver and which the gate does not read: scheme 3 there resolves two Swift names differing only by case (`url` / `URL` → `Url` / `Url2`) with a digit on purpose, because a case-only pair carries no semantic difference to derive a token from. If you see a trailing digit, check which layer produced it before reading it as a disambiguated overload.
- **A name is derived from its whole family**, so adding or removing an overload upstream can move a sibling onto a different rung and change its C# name. Treat an overload set's names as tied to the library version you built against.

### Overloads with default arguments

When a call matches two overloads, Swift picks the one that needs fewer default values. C# reports the same call as ambiguous (`CS0121`). So when two overloads would both accept a call once their optional arguments are left out, one of them makes those parameters required, and you pass them explicitly.

Usually the longer overload is the one that loses its defaults. When one of the two was added in a newer SDK than the other, the newer one loses them instead, and the older one keeps the defaults it had, so code written against the older SDK still compiles. A shorter call that only one overload accepts stays available.

### Collisions with something else in scope

A name can also collide with a nested type, a sibling property, its own enclosing type, a type parameter of its declaring type, or a member inherited from the BCL. The token tells you which side of the collision moved:

- **Type-side tokens** — `Kind`, `Info`. Seeing one means the *type* was renamed and the member kept its natural name.
- **Member-side tokens** — `Value`, `Method`, `With`, `Get`, `Swift`. Seeing one means the *member* was renamed and the type kept its natural name.

The two sets are deliberately disjoint. Six schemes cover the type-vs-member shapes, applied in this order because renaming a type changes what every later rule sees:

| # | Shape | What moves | Example |
|---|---|---|---|
| 1 | A nested type collides with a sibling property of that type | the **type**, with a kind-aware suffix — `Kind` for an enum, `Info` for a struct or class | `Transaction.Offer` (struct) → `OfferInfo`; `Transaction.OfferType` (enum) → `OfferTypeKind` |
| 2 | A type's name differs from a sibling *namespace* only by case | the **type**, same kind-aware suffix; the namespace keeps its spelling | `SCANKit` beside namespace `ScanKit` → `SCANKitInfo` |
| 3 | Two sibling members' Swift names differ only by case | the **later member**, numerically | `url` / `URL` → `Url` / `Url2` |
| 4 | A property's name equals its enclosing type's name | the **property**, `Value` suffix | `Config.config` → `ConfigValue` |
| 5 | A method reads as a getter, or equals its enclosing type's name | the **method**, `Get` prefix | `Checksum.checksum()` → `GetChecksum()` |
| 6 | A method's name equals a sibling property's name | the **method**, `Method` suffix — or a `With` prefix when the method returns `Self`, so a fluent builder stays fluent | `count()` beside `Count` → `CountMethod()`; `equalToSuperview()` beside `EqualToSuperview` → `WithEqualToSuperview()` |

Scheme 5 runs before scheme 6 on purpose: an async getter colliding with a property reads `GetStatusAsync`, not `StatusMethodAsync`.

Scheme 3 is the only one whose *first* answer is a number. Two Swift spellings that differ only by case carry no semantic difference to draw a token from, so declaration order decides: the first keeps the natural identifier and later siblings escalate. Two other schemes can end in a digit, but only after their semantic answer is itself taken: the type-side renames (1 and 2) and the property `Value` rename (4) escalate to the next free `OfferInfo2` / `ConfigValue2` rather than leave the collision unresolved. The method-side renames (5 and 6) have no numeric escalation — they produce one name and stop. When the pair is declared on a *protocol*, the protocol resolves first and conforming types adopt the names the protocol was emitted under — so an interface reference and a concrete reference agree even where the conformer declares its properties in the opposite order.

Two further member-side renames sit outside that table, in the name shaper rather than the de-collision pass, and both can apply on top of a name the table already produced:

- **`Swift` suffix** — the member collides with something the generated C# class inherits rather than with a sibling. A generated class inherits `Dispose()`, so a Swift `dispose()` binds as `DisposeSwift()`.
- **Type-parameter collision** — the member's name equals a type parameter of its declaring type, which C# forbids. It takes the same `Method`/`With` shapes as scheme 6, and is resolved on the final name, after any `Async` suffix.

Two more renames keep the members of one type apart. A `static` protocol requirement that shares its name with an instance requirement binds as `Static{Name}`. A subclass method that differs from an inherited method only by its argument labels includes the labels in its name, so `scale(times:)` binds as `ScaleTimes`.

Renames that a downstream binding needs are carried in the module database rather than recomputed by the consumer: class instance methods persist their full emitted identity, name and parameter types together, and renamed properties carry their own ledger entry. That is what keeps a cross-module reference agreeing with the name the producing module actually emitted.

### Objective-C bindings

Bindings generated from an Objective-C umbrella header follow the conventions an Apple-platform developer reads, rather than transcribing the C symbol:

- **Enum case prefixes are stripped**, all-or-nothing across the case set. The enum's own type name is tried first (`MLNSourceKindTiler` → `Tiler`); failing that, the module's acronym tag — inferred from the module's own extern constants, not guessed from a common prefix — is stripped at a token boundary (`MLNMapTiler` → `MapTiler`). If any case does not carry the prefix, the whole set keeps its original spelling.
- **Delegate method names keep the semantics the first selector part carries.** The receiver token is peeled off and the rest is kept, so `mapViewDidFailLoadingMap:withError:` on `MLNMapViewDelegate` binds as `DidFailLoadingMapWithError` rather than as its last keyword. Where the first part *is* only the receiver, it drops entirely — `mapView:didSelectAnnotation:` binds as `DidSelectAnnotation`.
- **Types adopt the name Swift imports them under**, where the framework's own Swift half references them — `FBSDKAccessToken` binds as `AccessToken`, with the original name preserved for Objective-C runtime registration. Coverage here is partial by construction: the mapping is read out of the Swift ABI, which can only name a type its own members reference. A public Objective-C type that no Swift member mentions keeps its raw name, and a pure-Objective-C binding has no mapping to read at all. That has a consequence worth planning for — when an upstream release adds the *first* Swift reference to a previously unreferenced type, that type's C# name changes from the raw spelling to the Swift-import one. A rename that would collide is declined rather than disambiguated — never numbered. If the imported name is already taken by a declaration in the module, the rename simply does not happen and that type keeps its raw name. If two raw names import to the *same* Swift name, the raw names are sorted so the outcome follows the source rather than dictionary order: the first takes the imported name and the second keeps its raw one.

To find a member by its selector, search the generated `ApiDefinition.cs` for `[Export("selector")]` — the export always carries the original selector.

### Surprising, but correct

- **Argument order follows the Objective-C selector, not intuition.** A validator declared `validationStateForExpirationYear:inMonth:` binds as `ValidationState(string year, string month)` — year first. Both parameters are strings, so a swapped call compiles and validates the wrong value. When a bound method's argument order reads oddly, check the `[Export]` selector before assuming a marshalling bug.
- **A flattened Apple platform type is not a rename.** `UIKit.UIView.ContentMode` surfaces as `UIViewContentMode` because that is the spelling Apple's own .NET bindings use. Nothing collided; the name is mapped through, not de-collided.
- **A `Get` prefix on a zero-argument method is a naming rule, not a hint about cost.** It marks a noun-shaped method that would otherwise read as a property.
- **A trailing digit is usually the library's, not ours.** Most digits in a bound name were transcribed from the Swift or Objective-C declaration. The generator does add one, but only where it has run out of meaning to use: the case-only rule above, the escalation on a type-side or property rename whose semantic name is itself already claimed, and — in an Objective-C binding — a final tie-break when two methods still clash after the name has been expanded to the full selector. It is never how a Swift *overload* gets its name.

---

## Next Steps

- **[Supported Features](Supported-Features)** — Full feature reference
- **[Known Limitations](Known-Limitations)** — What's not supported yet
- **[Getting Started](Getting-Started)** — Set up your first binding
