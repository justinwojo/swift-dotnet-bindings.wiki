# Upgrading

When a new version of Swift Bindings is released, follow these steps to update your tooling.

## 0.12.0 highlights and breaking changes

0.12.0 is a large release on top of 0.11.x. The headline additions:

- **Intel `x86_64` support** — the packaging pipeline now produces native wrapper slices for `osx-x64`, `maccatalyst-x64`, `iossimulator-x64`, and `tvossimulator-x64` alongside `arm64`. Pre-built `SwiftBindings.Apple.*` packages ship both architectures; your own bindings get an `x86_64` slice automatically when the source xcframework includes one. Most consumers need no changes. `net10.0-maccatalyst` apps running on Intel/Rosetta default to the Mono interpreter; see [CPU Architectures](Known-Limitations#cpu-architectures-apple-silicon-and-intel-x86_64).
- **KeyPath support** — Swift's five KeyPath types are bound (see [Supported Features](Supported-Features#keypaths)).
- **MusicKit** — the `MusicLibraryRequest` KeyPath-keyed filter/sort surface is now bound (unblocked by the new KeyPath support) in the `SwiftBindings.Apple.MusicKit` package, and the shared `SwiftBindings.Apple` supplement now also carries `Foundation.AttributedString` / `LanguageIdentifier`.
- **Existential/error ownership fixes** — owned `any P` / `any A & B` / `any Error` returns and copy-out collection returns now release their payload exactly once, closing several leaks.

> ### ⚠️ Breaking change: `any Error` is now a reference type
>
> `Swift.Foundation.AnyError` changed from a value `struct` to a sealed `class`, so that an `any Error` value crossing the boundary releases its boxed retain automatically. As a result:
>
> - **`(any Error)?` now maps to `AnyError?` as a *nullable reference*, not `Nullable<AnyError>`.** Test it with `is null` / `is not null`, not `.HasValue` / `.Value`.
> - **`AnyError` is now `IDisposable`** and owns the boxed error's retain — dispose it (or `using`) when you take ownership of a returned error. The `SB1001` analyzer flags an undisposed owned local.
>
> ```csharp
> // Before (0.11.x — value struct)
> AnyError? err = obj.LastError();
> if (err.HasValue) Console.WriteLine(err.Value.LocalizedDescription);
>
> // After (0.12.0 — nullable reference, disposable)
> using AnyError? err = obj.LastError();
> if (err is not null) Console.WriteLine(err.LocalizedDescription);
> ```
>
> See [How Bindings Map — Errors as values](How-Bindings-Map#errors-as-values-any-error) and [Ownership](Ownership) for details.

## 0.13.0 → 0.14.0 highlights

0.13.0 and 0.14.0 are additive — **no breaking changes** on top of 0.12.0, so upgrading is just a version bump (steps below). Headline additions:

- **ActivityKit (Live Activities)** — a new `SwiftBindings.Apple.ActivityKit` package drives Lock Screen and Dynamic Island Live Activities from C#, paired with a small SwiftUI widget extension. See [Apple Frameworks](Apple-Frameworks) and the [Live Activities walkthrough](https://github.com/justinwojo/swift-dotnet-packages/wiki/ActivityKit).
- **Noncopyable `consuming`/`borrowing` methods bind** — instance methods on `~Copyable` types now generate working bindings (`consuming` moves and marks the C# handle consumed; `borrowing` reads through a true borrow) instead of silently degrading.
- **Wider Swift + Apple reach** — cross-module protocols, keyword-named members, `RealityKit` `Entity` collections, and `CryptoKit` HPKE constructors now bind cleanly.
- **Fewer runtime crashes** — fixed a `SIGSEGV` on async callbacks rooted in an `@objc` object and a Mono finalizer crash in existential-composition returns.

The Apple supplement moved to **26.2.6** over this span. It tracks the Apple SDK train independently of the SDK/Runtime/Templates semver trio, so its version won't match the `0.14.0` of the core packages — that's expected.

## 0.14.0 → 0.16.0 highlights

0.15.0 and 0.16.0 are additive — **no breaking changes** to your binding code, so upgrading is just a version bump (steps below). Headline additions:

**0.15.0**

- **App Store submission fix (#42)** — `SwiftBindings.Runtime` now ships its native helper as the signed `SwiftBindingsRuntime.xcframework`, which embeds into an `.ipa` as a signed `Frameworks/SwiftBindingsRuntime.framework`. This clears the **ITMS-90426 "The SwiftSupport folder is missing"** rejection that affected earlier submissions — no loose dylib, no `SwiftSupport/` folder needed. If you previously hand-patched your `.ipa` to get past App Store review, remove that workaround. See [Publishing — App Store submission and native packaging](Publishing#app-store-submission-and-native-packaging).
- **Wider Swift reach** — closure-payload enums (e.g. Alamofire-style `Result` cases), `RealityKit` `simd` vectors, `inout` parameters bound as `ref`, and tuples that carry class instances or protocol existentials all bind cleanly. Mixed Objective-C + Swift frameworks drop only the genuinely unbindable types (to a fixpoint) instead of failing the whole module.

**0.16.0**

- **Implement async protocol requirements from C#** — primitive-shaped `async` protocol methods can now be implemented in C# and called back by Swift (reverse dispatch), and `AsyncThrowingStream` surfaces to C# as an `IAsyncEnumerable` with error propagation and early-dispose cancellation. See [Supported Features](Supported-Features#implementing-async-protocol-requirements-from-c) and [How Bindings Map](How-Bindings-Map#throwing-streams).
- **Richer error and identity semantics** — a thrown Swift error round-trips both its typed identity (`ex.Error`, when extraction succeeds) and its description (`ex.Message`). A non-`Equatable` class wrapper keys `Equals`/`GetHashCode` on the live Swift handle so instances stay findable in a `Dictionary`/`HashSet` even after `Dispose` (an `Equatable`-conforming class gets Swift-dispatched value equality instead).
- **Memory-safety tooling** — `[SwiftMainActor]`, the `SB1002` analyzer, `WeakSwiftReference<T>`, and `SwiftLeakCensus` help find and break retain cycles. See [Ownership](Ownership#retain-cycles).
- **Safer OS-gated APIs** — calling a Swift-generated API above the running OS version throws a catchable `PlatformNotSupportedException` instead of crashing; Objective-C availability annotations flow to `CA1416` analyzer attributes (a build-time check, no runtime guard); and the new `--strict-inputs` flag fails the build on a recorded input degradation instead of silently emitting a narrowed binding.

The Apple supplement moved to **26.2.8** over this span (paired with SDK 0.16.0). As before, its version tracks the Apple SDK train and won't match the `0.16.0` core packages.

## 1. Update the project template

```bash
dotnet new install SwiftBindings.Templates
```

Re-running the install command upgrades to the latest version. This updates the `dotnet new swift-binding` template so new projects get the latest SDK version and defaults.

> **Note:** Updating the template does not modify existing projects — it only affects projects created after the update.

## 2. Update existing binding projects

Open each binding project's `.csproj` and update the SDK version:

```xml
<!-- Before -->
<Project Sdk="SwiftBindings.Sdk/0.15.0">

<!-- After -->
<Project Sdk="SwiftBindings.Sdk/0.16.0">
```

The SDK automatically references the matching version of `SwiftBindings.Runtime`, so updating the SDK version is all you need — the runtime updates automatically. Generated csprojs declare a bounded `PackageReference` range on `SwiftBindings.Runtime` (e.g., `[0.16.0, 0.17.0)` for SDK 0.16.x) so consumers stay ABI-compatible across runtime patch releases without forced republishes. See [Version Coexistence](Version-Coexistence) for why the range is bounded and why two bindings built a Runtime-minor apart can't be installed together.

> **`SwiftBindings.Apple` supplement.** When binding Apple frameworks (CryptoKit, StoreKit 2, WeatherKit, …), the per-framework packages — `SwiftBindings.Apple.CryptoKit`, `SwiftBindings.Apple.StoreKit2`, etc. — reference a single shared [`SwiftBindings.Apple`](https://www.nuget.org/packages/SwiftBindings.Apple) supplement transitively. The supplement carries Swift-only value types that have no ObjC bridge (e.g., `Foundation.Locale.Language`, `CryptoKit.P256.Signing.ECDSASignature`) and tracks the Apple SDK train (`{iOS-major}.{iOS-minor}.{revision}`, e.g., `26.2.8`) on its own cadence — the SDK/Runtime/Templates trio still follows semver. See [Apple Frameworks](Apple-Frameworks) for details.

Then rebuild:

```bash
dotnet build
```

## 3. Re-pack if distributing via NuGet

If you distribute your bindings as NuGet packages, re-pack after upgrading:

```bash
dotnet pack
```

Consumers of your package will get the updated runtime automatically when they update to the new package version.

## Verifying installed versions

Check what you have installed:

```bash
# Template version
dotnet new list swift-binding

# Runtime version referenced by a project
dotnet list package
```

## Upgrading consumers of binding packages

If you consume a binding NuGet package (not author one), you don't need the SDK or templates at all. Just update the package reference in your app:

```bash
dotnet add package MyLibrary.Swift.iOS
```

Or update the version in your `.csproj`:

```xml
<PackageReference Include="MyLibrary.Swift.iOS" Version="X.Y.Z" />
```
