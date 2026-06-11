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
<Project Sdk="SwiftBindings.Sdk/0.13.0">

<!-- After -->
<Project Sdk="SwiftBindings.Sdk/0.14.0">
```

The SDK automatically references the matching version of `SwiftBindings.Runtime`, so updating the SDK version is all you need — the runtime updates automatically. Generated csprojs declare a bounded `PackageReference` range on `SwiftBindings.Runtime` (e.g., `[0.14.0, 0.15.0)` for SDK 0.14.x) so consumers stay ABI-compatible across runtime patch releases without forced republishes.

> **`SwiftBindings.Apple` supplement.** When binding Apple frameworks (CryptoKit, StoreKit 2, WeatherKit, …), the per-framework packages — `SwiftBindings.Apple.CryptoKit`, `SwiftBindings.Apple.StoreKit2`, etc. — reference a single shared [`SwiftBindings.Apple`](https://www.nuget.org/packages/SwiftBindings.Apple) supplement transitively. The supplement carries Swift-only value types that have no ObjC bridge (e.g., `Foundation.Locale.Language`, `CryptoKit.P256.Signing.ECDSASignature`) and tracks the Apple SDK train (`{iOS-major}.{iOS-minor}.{revision}`, e.g., `26.2.6`) on its own cadence — the SDK/Runtime/Templates trio still follows semver. See [Apple Frameworks](Apple-Frameworks) for details.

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
