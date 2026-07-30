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

The Apple supplement moved to **26.2.8** over this span (paired with SDK 0.16.0). As before, its version tracks the Apple SDK train and won't match the `0.16.0` core packages. It stays at **26.2.8** for both 0.17.0 and 0.18.0 — the supplement declares a floor-only Runtime range, so the already-published package rides forward across those SDK minors without a republish.

## 0.16.0 → 0.17.0 highlights

0.17.0 concentrates on third-party **Objective-C and mixed ObjC+Swift** frameworks, and changes how a nested type that collides with a sibling property is named — the one breaking change, described below. Headline additions:

- **Objective-C and mixed ObjC+Swift frameworks bind** — pure-Objective-C xcframeworks and mixed ObjC+Swift frameworks now generate, link, and run in the end-to-end gates, where before they aborted generation, failed to compile, or crashed at launch. Duplicate ObjC selectors that aborted the class registrar are flattened, protocol-typed block return types that failed to compile are widened, and Swift members referencing ObjC-defined types resolve across the boundary instead of degrading to `object` or being dropped.
- **Objective-C typedefs reach C#** — `NS_OPTIONS` bitmasks bridge as option-set values, `NS_TYPED_EXTENSIBLE_ENUM` typedefs bind as `ObjCBridgeable` newtypes, and an `@objc` `RawRepresentable` integral enum emits its real declared raw value instead of a declaration-order ordinal, so `(long)MyEnum.Case` matches the bridged constant and round-trips.
- **More generics and existentials bind** — a concrete subclass that closes all of a generic base's type parameters surfaces the base's methods; marker-only existentials such as `any Sendable` and `Result<T, any Error>` project into C# in return, property, and collection position instead of being dropped; and read-only protocol-extension default properties surface as getters on concrete conformers.
- **Distinct names for label-only overloads** — protocol methods that differ only by argument label (delegate callbacks like `captureSession(_:didAdd:)` versus `captureSession(_:didChange:)`) get distinct, selector-style C# names instead of collapsing into one member.
- **Crash fixes on the reverse-dispatch boundary** — several `SIGSEGV`, over-release, and double-free bugs where C# implements an `@objc` Swift protocol are fixed.
- **Per-platform minimum-OS floor** — the emitted minimum-OS version is derived per platform rather than hardcoded to iOS 15, so macOS 12–14 consumers are no longer blocked by an over-high floor.

> ### ⚠️ Breaking change: kind-aware names for colliding nested types
>
> When a nested type's PascalCased name collides with a sibling property, the generator now renames the type with a suffix chosen from its **kind** — `Kind` for an enum, `Info` for a struct or class — replacing the old scheme that stacked a literal `Type` suffix and could stutter into `…TypeType`. A numeric suffix is kept only as a last-resort re-collision guard, and a sibling *method* that would collide with the renamed type takes a `Method` suffix.
>
> This renames some previously-generated members, so **consumers referencing the old names must update.** In StoreKit 2, where `Transaction` has both an `offer` property and a nested `Offer` struct, and both an `offerType` property and a nested `OfferType` enum:
>
> ```csharp
> // Before (0.16.x)
> Transaction.OwnershipTypeType     // the OwnershipType enum
> Transaction.OfferTypeType         // the Offer struct
> Transaction.OfferTypeTypeType     // the OfferType enum
>
> // After (0.17.0)
> Transaction.OwnershipTypeKind
> Transaction.OfferInfo
> Transaction.OfferTypeKind
> ```

## 0.17.0 → 0.18.0 highlights

0.18.0's central change is that the generator no longer takes its own output on trust: in standalone generation it **compiles what it emits as part of generating it**, instead of leaving the first compile to your build. Much of what follows rests on that — but the release also carries the largest set of breaking changes since 0.12.0, nearly all of them generated-name renames. Read the breaking-change blocks below before upgrading.

- **Emitted C# is compile-checked during standalone generation** — a `--xcframework` run now builds both the Swift wrapper *and* the emitted C#, attributes compiler errors back to the Swift declarations that caused them, and re-emits until the result compiles clean. A member that can't be made sound is withdrawn with a recorded reason; a run that still can't converge **fails closed** instead of publishing output it hasn't compiled. That targets the old failure mode — a generation that "succeeded" and then broke in *your* build with a `CS####` you had to diagnose yourself — in favour of either a smaller binding or an attributed error at generation time. The goal is that a library with unsupported corners yields a partial binding rather than one that breaks your project's build. (Under the MSBuild SDK, the wrapper and C# are compiled by the project build, so that pass happens there rather than inside the generator.)
- **Failures are machine-readable** — every failed generation writes `binding-failure-report.json` alongside the usual `binding-report.json`, carrying the terminal reason, the blocking diagnostics, and the declarations they attribute to. A successful run clears any stale copy, so its presence always means the last run failed — useful in CI, where nobody is reading the build log.
- **Cross-module references resolve more widely** — types from sibling bindings now resolve in the positions that previously dropped them (existentials, returns, re-exported members), and generated projects derive their `PackageReference`s from the namespaces they actually use. Multi-framework libraries benefit most.
- **More real-world libraries now bind** — module names that collided with the BCL, Objective-C frameworks needing the `-fmodules` retry, registered Apple integer enums, escaping closures in constrained extensions, protocols with `T!` requirements, and more. Libraries that previously failed outright — Moya, Macaw, SwiftDate, CombineCocoa, DGCharts and rive-ios among them — now generate and compile in the validation sweep. And a degraded member now throws an attributable `SwiftBindingUnavailableException` rather than surfacing as a bare `EntryPointNotFoundException` at runtime.
- **Newly supported shapes** — per-conformer generic container properties, `NSCoding`-style `@objc` delegate reverse dispatch, `Never`-defaulted associated types, `@autoclosure` parameters, and Apple's registered integer enums (`PKPaymentButtonType`, `HKWorkoutActivityType`, …) including inside `Optional` and arrays.
- **New convenience overloads** — a method taking a `Foundation.URL` also gets a `string` overload; an enum case carrying a native-int payload gets `int`/`uint` overloads; and a method or constructor whose *only* unbindable part was a trailing defaulted parameter is now recovered as a truncated overload instead of being dropped whole.
- **A generated API-surface listing** — each module emits `{Module}.api-surface.md`, a human-readable table of the members that actually bound (including recovered overloads). Handy for diffing your surface across upgrades, or tracking it in a README without drift.
- **Quieter, safer builds** — a failed generation no longer stamps the build up-to-date (the next build retries instead of silently reusing stale output), wrapper `swiftc` errors are visible at normal verbosity, unavailable-member stubs are hidden from IntelliSense while staying callable, and the SDK coalesces its out-of-band builds to reduce the races solutions with several bindings hit under `-m` and IDE concurrency.

> ### ⚠️ Breaking change: generated output is split into one file per top-level type
>
> The generator no longer writes a single monolithic `{Module}.cs`. Output is now a module prelude — still named `{Module}.cs` — plus **one `{Module}.Types.{TypeName}.cs` file per top-level type** (nested types stay with their parent). Alamofire, for instance, now emits ~97 files including `Alamofire.Types.RetryResult.cs`.
>
> **The API surface itself is unchanged.** Namespaces, type names, and members are identical; only the file layout differs, so nothing in your C# code needs to change.
>
> What does need to change is anything that *names the output files*. A **regenerated binding project needs no edit** — the emitted `.csproj` globs both:
>
> ```xml
> <Compile Include="MyLibrary.cs" />
> <Compile Include="MyLibrary.Types.*.cs" />
> ```
>
> But a **hand-maintained `.csproj`, build script, or CI glob that referenced only `{Module}.cs`** will now compile the prelude alone and fail with `CS0246`/`CS0234` for every generated type. Add the `{Module}.Types.*.cs` glob alongside it.

> ### ⚠️ Breaking change: generated names get a readability pass
>
> Several generated-name rules changed together. These are **C# identifier renames only** — the underlying ABI and marshalling are unaffected — but regenerating on 0.18.0 renames members, and **consumers must update call sites**.
>
> | | Before (0.17.x) | After (0.18.0) |
> |---|---|---|
> | Closed-specialization factories get readable names | `FrombyteArr_` | `FromByteArray` |
> | A type's sole existential-bypass factory drops its hash suffix (kept only on collision) | `Create_C11D4260` | `Create` |
> | Digit-bearing acronyms keep their casing | `Sha3256`, `Mp3` | `SHA3_256`, `MP3` |
> | Fluent-builder methods lose the spurious `Get` prefix | `GetEqualToSuperview()` | `EqualToSuperview()` |
> | A method colliding with its own type's generic parameter is renamed — `With`-prefixed when it's fluent, `Method`-suffixed otherwise | `T()` on `Box<T>` (didn't compile) | `WithT()` / `TMethod()` |
>
> **Protocol requirement families also fold argument labels uniformly.** Previously only the requirements that genuinely collided took a label-derived name, leaving a bare sibling alongside them. Now, once any member of a base-name family is renamed, the whole family folds consistently — so a RoomPlan-style delegate reads `RoomDidAdd` / `RoomDidRemove` / `RoomDidFinishWithError` instead of mixing renamed members with a bare `Room(...)` overload.

> ### ⚠️ Breaking change: pure-Objective-C `[Native]` enum members are PascalCased
>
> In a **pure-Objective-C** binding, an enum member not covered by prefix-stripping was previously emitted with its declared spelling verbatim (often lowercase). It is now PascalCased:
>
> ```csharp
> // Before (0.17.x)          // After (0.18.0)
> RiveAlignment.center        RiveAlignment.Center
> ```
>
> This is cosmetic and ABI-safe — only the underlying integer marshals — but it *is* a C# identifier rename, so pure-ObjC bindings regenerated on 0.18.0 show renamed enum members and consumers must update. Enums following the classic `NS_ENUM` `EnumNameCaseName` idiom are **unaffected**: those are still prefix-stripped exactly as before. Swift-native enums are unaffected too — they were always PascalCased.

> ### ⚠️ Breaking change: `SwiftUI.Text` moved namespace
>
> The runtime's SwiftUI text projection is now in the **`SwiftUI`** namespace instead of `Swift.SwiftUI`, and is publicly constructible. Every other SwiftUI projection (`Color`, `Font`, `Image`, `Binding`, …) was already in `SwiftUI` — `Text` was the lone outlier, so this aligns it with the rest.
>
> ```csharp
> // Before (0.17.x)
> using Swift.SwiftUI;
>
> // After (0.18.0)
> using SwiftUI;
> ```
>
> This only affects code that named the old namespace explicitly.

> ### ⚠️ Behavior change: a cancelled async call now cancels instead of faulting
>
> Cancelling a Swift `async` call now completes its `Task` in the **`Canceled`** state: `task.IsCanceled` is `true`, `await` throws a `TaskCanceledException` (an `OperationCanceledException`), and the exception carries **your** `CancellationToken` when you supplied one. Previously the affected calls completed as **Faulted**, throwing a `Swift.Runtime.SwiftException` — so `task.IsCanceled` stayed `false`, and logic gated on it (`Task.WhenAny` filtering, `ContinueWith(…, OnlyOnCanceled)`) silently took the wrong branch.
>
> ```csharp
> // After (0.18.0)
> try { await client.FetchAsync(cts.Token); }
> catch (OperationCanceledException) { /* now reached; task.IsCanceled == true */ }
> ```
>
> If you currently catch `SwiftException` specifically to detect cancellation on one of these calls, **that catch will stop matching** — switch to `OperationCanceledException`. Relatedly, **cross-module async members now accept a `CancellationToken`** parameter, and an already-cancelled token short-circuits without crossing into Swift at all.
>
> Scope: ordinary `Task`/`Task<T>`-returning async methods on classes, structs and protocols already behaved this way and are unchanged. `AsyncStream`/`IAsyncEnumerable`-shaped members use a separate mechanism — cancellation ends enumeration cleanly, with no faulted or cancelled `Task` — and are also unchanged.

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
<Project Sdk="SwiftBindings.Sdk/0.17.0">

<!-- After -->
<Project Sdk="SwiftBindings.Sdk/0.18.0">
```

The SDK automatically references the matching version of `SwiftBindings.Runtime`, so updating the SDK version is all you need — the runtime updates automatically. Generated csprojs declare a bounded `PackageReference` range on `SwiftBindings.Runtime` (e.g., `[0.18.0, 0.19.0)` for SDK 0.18.x) so consumers stay ABI-compatible across runtime patch releases without forced republishes. See [Version Coexistence](Version-Coexistence) for why the range is bounded and why two bindings built a Runtime-minor apart can't be installed together.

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
