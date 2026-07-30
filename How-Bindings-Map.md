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
    public static Result<T> Success(T value) { ... }
    public static Result<T> Failure(SwiftError error) { ... }

    public bool IsSuccess { get; }
    public T SuccessValue { get; }
}
```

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
| `Optional<T>` | `T?` |
| `Int` | `nint` |
| `Bool` | `bool` |
| `URL` | `NSUrl` |
| `Data` | `byte[]` |
| `UnsafeMutableRawBufferPointer` | `Span<byte>` |
| `UnsafeRawBufferPointer` | `ReadOnlySpan<byte>` |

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

### Cancellation semantics

Cancelling the token completes the returned `Task` as **`Canceled`** — `await` throws `OperationCanceledException`, it does not fault with some other exception:

```csharp
using var cts = new CancellationTokenSource();
var task = obj.LoadImageAsync(url, cts.Token);
cts.Cancel();

try { var image = await task; }
catch (OperationCanceledException) { /* the canonical .NET shape */ }
```

Two details worth knowing:

- **A token that is already cancelled short-circuits**: the binding returns an already-cancelled `Task` without calling into Swift at all.
- **For a real Swift `async` method the Swift task is also cancelled**, by calling Swift's `Task.cancel()`. That is Swift's *cooperative* cancellation, so the Swift function stops early only where it checks `Task.isCancelled` / `Task.checkCancellation()` — exactly as it would from Swift. The C# `Task` becomes `Canceled` immediately either way, so a Swift function that ignores cancellation keeps running to completion in the background after you have already observed the cancellation.

A `Task` overload synthesized over a Swift **completion-handler** API (as opposed to a real Swift `async` function) is different: there is no Swift task to cancel, so the token cancels the returned `Task` only and the underlying operation runs to completion. The generated XML doc on the `cancellationToken` parameter says which one you have.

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

## Next Steps

- **[Supported Features](Supported-Features)** — Full feature reference
- **[Known Limitations](Known-Limitations)** — What's not supported yet
- **[Getting Started](Getting-Started)** — Set up your first binding
