# Upgrading

This page is how you move an existing binding — or an app that consumes one — onto a newer Swift Bindings release. The mechanical steps are the same every time. What you have to change in your C# lives under the release you are jumping to.

**Current release is 11.1.4.** If you are on 11.0.x, read **What 11.1 changes** below after updating. If you are on 0.20.x, read **What 11.0.0 changes** as well. If you are jumping across multiple minor versions, start with **What 11.1 changes** and work backward through each older section until you reach the version you left.

If you only consume a pre-built package (Nuke, Lottie, `SwiftBindings.Apple.*`), skip to [If you consume a package](#if-you-consume-a-package) — you don't need the SDK or the template.

---

## How to upgrade

### 1. Refresh the project template

```bash
dotnet new install SwiftBindings.Templates
```

Re-running the install upgrades to the latest template so **new** projects get the current SDK pin and defaults. Existing projects are not modified.

### 2. Bump existing binding projects

Open each binding project's `.csproj` and update the SDK version:

```xml
<!-- Before -->
<Project Sdk="SwiftBindings.Sdk/11.0.0">

<!-- After -->
<Project Sdk="SwiftBindings.Sdk/11.1.4">
```

The SDK automatically references the matching `SwiftBindings.Runtime`, so the SDK pin is the only version you set. Generated projects declare a bounded Runtime range (for 0.20.x: `[0.20.0, 0.21.0)`) so a Runtime **patch** floats forward and a Runtime **minor** cannot load under an older binding. See [Version Coexistence](Version-Coexistence) for why the range is bounded, and why two bindings built a Runtime-minor apart cannot be installed together.

> **`SwiftBindings.Apple` supplement.** Per-framework packages (`SwiftBindings.Apple.CryptoKit`, `SwiftBindings.Apple.StoreKit2`, …) reference a single shared [`SwiftBindings.Apple`](https://www.nuget.org/packages/SwiftBindings.Apple) supplement transitively. It carries Swift-only value types that have no ObjC bridge. Its version tracks the Apple SDK (`27.2.0` with 11.0.0, `27.2.1` with 11.1.0 through 11.1.2, `27.2.2` with 11.1.3 and 11.1.4), while the SDK, Runtime and Templates packages follow semver. Through 0.19.0 the supplement declared a floor-only Runtime range, so **26.2.8** served 0.16 through 0.19.0 without a republish. From 11.0.0 the runtime checks it like any other binding, so if you reference `SwiftBindings.Apple` directly, update it along with the SDK. See [Apple Frameworks](Apple-Frameworks).

Then rebuild:

```bash
dotnet build
```

Regenerating is what applies the naming and diagnostic changes below. A version bump without a rebuild leaves you on the old generated surface.

### 3. Re-pack if you publish

```bash
dotnet pack
```

Consumers of your package pick up the updated runtime when they take the new package version.

### Check what you have

```bash
dotnet new list swift-binding    # template
dotnet list package              # Runtime referenced by a project
```

---

## If you consume a package

You don't need the SDK or the templates. Update the package reference:

```bash
dotnet add package MyLibrary.Swift.iOS
# or a pre-built one:
dotnet add package SwiftBindings.Nuke
dotnet add package SwiftBindings.Apple.StoreKit2
```

Then rebuild the app. If the binding author regenerated on 0.19.0, **your call sites can break** the same way theirs did — Objective-C names and overload names moved. Follow the `CS0117` / `CS0115` / `CS1061` / `CS1501` to the new name; there are no compatibility shims.

From 11.0.0 on, an iOS, tvOS or Mac Catalyst app that runs on Mono (.NET 10) or on .NET 11 CoreCLR checks each binding it references and stops the build with `SWIFTBIND132` if one makes Swift calls those engines can mishandle and was built without the records the check reads. Update that package to a version built with 11.0.0 or later. See [New: apps check the bindings they reference](#new-apps-check-the-bindings-they-reference-swiftbind132).

From 11.1.0 on, an app on the 11.1 runtime needs every binding package built with 11.1.0 or later, including the `SwiftBindings.Apple.*` framework packages at 27.2.2. See [What 11.1 changes](#what-111-changes).

---

## What 11.1 changes

11.1.0 lets Swift call your C# overrides, makes a canceled async call report what Swift actually did, and binds more of a typical library. Some generated names and types changed, so plan to fix a few call sites after you regenerate. The 11.1 patch releases make these changes:

- **11.1.1** restores default parameter values that 11.1.0 removed from existing overloads.
- **11.1.2** links a static `<SwiftFrameworkDependency>` into your binding's wrapper, so `dotnet pack` no longer requires a separate package for that dependency. See [Multi-Framework Libraries — Static dependencies](Multi-Framework-Libraries#static-dependencies-are-linked-into-the-wrapper).
- **11.1.3** fixes `SWIFTBIND136` errors that named non-SwiftBindings packages, such as `Microsoft.Maui.Core`, and stopped MAUI apps from building. If you publish a binding, update to 11.1.3 and repack it. If you consume a binding packed with an earlier 11.1 SDK, add `<PackageReference Include="SwiftBindings.Runtime" Version="11.1.3" />` to your app. If your app references `SwiftBindings.Apple` directly, update it to 27.2.2, which requires the fixed runtime.
- **11.1.4** runs `BeforeTargets="BeforeBuild"` targets before the SDK looks for xcframeworks, so a binding project can download its xcframework during the build. A `<ProjectReference>` with `ReferenceOutputAssembly="false"` now only sets the build order. Remove that attribute if your binding uses the other project's types or native libraries. See [Customization — Downloading an xcframework during the build](Customization#downloading-an-xcframework-during-the-build).

### Upgrading from 11.0.x

1. Bump each binding project's SDK pin to `11.1.4`, as in [How to upgrade](#how-to-upgrade), and rebuild. **Regenerate every binding.** The 11.1 runtime refuses a binding built with 11.0 when the app loads it (`SwiftRuntimeContractMismatchException`), and the build stops earlier with `SWIFTBIND144` when it can see the mismatch.
2. Update the `SwiftBindings.Apple.*` framework packages (such as `SwiftBindings.Apple.StoreKit2`) to `27.2.2`. If you reference `SwiftBindings.Apple` or `SwiftBindings.Runtime` directly, update those too: `SwiftBindings.Apple` 27.2.2 needs `SwiftBindings.Runtime` 11.1.3 or later.
3. Rebuild anything compiled against an 11.0 binding, and follow the compiler errors and warnings through the changes below.

A binding built with an earlier 11.1 release still loads on the 11.1.4 runtime. Rebuild it with 11.1.4, and repack if you publish, to pick up the patch changes above.

### Changed: overrides

- **Only `open` members are `virtual`.** Overriding a Swift member that isn't `open` now fails with `CS0506`. Swift never called those overrides, so move that code into a method of your own.
- **Swift calls your override** for synchronous, non-throwing `open` members with simple signatures. See [How Bindings Map — Subclassing a Swift class](How-Bindings-Map#subclassing-a-swift-class). The new `SB1004` warning marks overrides Swift won't call.
- **Keep the object alive while Swift may call it.** If it is garbage-collected without being disposed and Swift then calls one of its overrides, the app terminates with a message naming the member. Keep a reference, or call `SwiftOverrides.KeepAliveUntilDisposed(obj)` and dispose the object later.
- **Pass every argument when calling `base`.** A shorter overload calls back into your own override. See [Known Limitations — Calling a shorter `base` overload](Known-Limitations#calling-a-shorter-base-overload-from-an-override-calls-the-override-again).

### Changed: names and signatures

- **Some names changed** to avoid collisions. A `static` protocol requirement that shares its name with an instance requirement is now `Static{Name}`. A subclass method that differs from an inherited method only by its argument labels now includes them (`scale(times:)` binds as `ScaleTimes`). Some renamed members keep the old name as an `[Obsolete]` forwarder.
- **Some optional parameters are now required.** When two overloads would both accept a call once their optional arguments are left out, one of them makes those parameters required. Pass the value where the compiler asks for it. In 11.1.0 the older overload sometimes lost its defaults, which broke calls that relied on them. From 11.1.1 the overload a newer SDK added is the one that loses them. See [How Bindings Map — Overloads with default arguments](How-Bindings-Map#overloads-with-default-arguments).
- **Properties isolated to an actor other than the main actor are async.** Read one with `Get{Name}Async()`. It has no setter, so use the type's methods to change its state. Subscripts isolated to such an actor are no longer bound.
- **Some types changed.** `Result<T, any Error>` callbacks and `[any Error]` use `AnyError` instead of `ExistentialContainer1`. `any Encodable` and `any Decodable` results use `ISwiftEncodable` and `ISwiftDecodable` instead of `object`.
- **A completion handler whose value is valid only during the callback no longer gets an `…Async` overload.** Use the callback form.

### Changed: behavior

- **Cancellation waits for Swift.** Canceling a `CancellationToken` asks Swift to cancel, and the `Task` reports what Swift actually did. A purchase that went through is no longer reported as canceled. To stop waiting right away, use `task.WaitAsync(token)`. See [How Bindings Map — Cancellation semantics](How-Bindings-Map#cancellation-semantics).
- **Invalid enum values throw `ArgumentOutOfRangeException`.** Passing a C# enum value that matches no Swift case used to crash the app. SwiftUI view sessions also throw `ArgumentOutOfRangeException` where they threw `InvalidOperationException`.
- **`@MainActor` properties check the thread in Debug builds.** Using one off the main thread throws `InvalidOperationException`, as `@MainActor` methods already did.

### Also in 11.1.0

More of a typical library binds: enum initializers, protocol-extension members, async members of generic classes, members that use a typealias, and `…Async` overloads for completion handlers that report an error. Calling members on a Swift protocol value through its C# interface now works for child protocols, protocol compositions, and protocols with `static` or `init` requirements. A C# implementation of a Swift `async` requirement no longer blocks a Swift thread in most cases. Members typed as an Objective-C protocol take the platform interface (such as `IMTLTexture`) instead of `object`.

If the generator reports `SWIFTBIND145`, it skipped a member (or stopped generation) due to a generator bug. See [Troubleshooting](Troubleshooting#generator-errors).

The `SwiftBindings.Apple` supplement version is `27.2.2`.

---

## What 11.0.0 changes

This release adds two toolchain pairings and keeps the one you have. You can upgrade without changing .NET or Xcode.

| Pairing | Status in 11.0.0 |
|---|---|
| .NET 10 + Xcode 26 | Supported, as in 0.20.x |
| .NET 10 + Xcode 27 | New |
| .NET 11 + Xcode 27 | New. iOS, tvOS and Mac Catalyst run on CoreCLR: the interpreter in Debug, ReadyToRun in Release. |

How to choose, and how to keep a machine on .NET 10, is on [Choosing .NET and Xcode](Choosing-a-Toolchain).

### Upgrading from 0.20.x and staying on .NET 10

1. Refresh the template and bump each binding project's SDK pin to `11.0.0`, as in [How to upgrade](#how-to-upgrade). Leave the TFM on `net10.0-<platform>`.
2. Keep your `global.json` and selected Xcode as they are. If you don't have a `global.json` and have also installed the .NET 11 SDK, add one now: without it the newest SDK builds every project. See [Keep .NET 11 out of a .NET 10 build](Choosing-a-Toolchain#keep-net-11-out-of-a-net-10-build).
3. Delete `bin/` and `obj/`, then rebuild and re-pack. Regenerating is required: the bindings this release generates carry the evidence the app-side check below reads.
4. Update the binding in each app, along with any other Swift binding packages the app uses, then rebuild the app.

### Moving to Xcode 27 on .NET 10

Follow the steps above, then install Xcode 27 and the .NET 10 workload set built for it, select that Xcode, clean `bin/` and `obj/`, and rebuild. A versionless `net10.0` binding keeps its `net10.0-<platform>26.0` label. iOS and Mac Catalyst apps need a `UIApplicationSceneManifest` in `Info.plist` on the Xcode 27.2 workload (`MT7199`). Details: [Staying on .NET 10 with Xcode 27](Choosing-a-Toolchain#staying-on-net-10-with-xcode-27).

### Moving to .NET 11

Change each binding project's TFM to `net11.0-<platform>` (or create it with `dotnet new swift-binding --framework net11.0`), and do the same for the app. A `net11.0` binding can only be consumed by .NET 11 apps. Mono is not available on .NET 11, and macOS and Mac Catalyst floors rise to 14.0 and 17.0. Details: [Moving to .NET 11](Choosing-a-Toolchain#moving-to-net-11).

### New: apps check the bindings they reference (`SWIFTBIND132`)

`SwiftBindings.Runtime` now checks every binding an app references before it compiles, on the engines that mishandle some Swift calls: Mono on iOS, tvOS and Mac Catalyst (.NET 10 simulator, Catalyst and device Mono AOT builds) and every .NET 11 iOS, tvOS or Mac Catalyst app except a NativeAOT publish. A binding that makes Swift calls other than simple primitive ones, and does not carry the record a current SDK writes, fails the app build with `SWIFTBIND132`. So does a binding whose record doesn't match its code. NativeAOT publishes and macOS apps are not checked.

The fix is to rebuild the binding with 11.0.0, or take a package version built with it. To accept the risk for one package while you wait, add `<SwiftBindingsTransitionSuppress Include="PackageId" />` to the app; that package's error becomes a warning. There is no switch that turns the check off. See [Troubleshooting](Troubleshooting#swiftbind132-a-referenced-binding-was-refused).

### New: members that refuse on Mono and the interpreter

Swift-convention calls that Mono or the CoreCLR interpreter can mishandle now go through native bridges the binding's own build compiles. A member whose call can't be bridged throws `SwiftTransitionUnsupportedException` (a `PlatformNotSupportedException`) on those engines before any native code runs, rather than risking a crash, and works as before on NativeAOT and on macOS. The binding's build lists these members as `SWIFTBIND130` warnings, with a `SWIFTBIND131` summary.

### Also in 11.0.0

Members typed as `AnyObject` (`object` in C#) now work. In 0.20.x they read the wrong memory or rejected Swift class instances. They accept a generated Swift class instance, a C# subclass of one, or an `NSObject`, and throw `ArgumentException` for anything else, such as a plain C# object, a `string`, or a Core Foundation wrapper. See [How Bindings Map — `AnyObject`](How-Bindings-Map#anyobject).

The generator accepts Xcode majors 26 and 27 without `SWIFTBIND055`. `SWIFTBIND010` now accepts `net11.0-*` targets as well as `net10.0-*`.

A binding generated by any 0.x release is refused when an 11.0 app loads it (`SwiftRuntimeContractMismatchException`), because the generated code and the runtime changed together in this release. Regenerate it with 11.0.0. The `SwiftBindings.Apple` supplement version is `27.2.0`.

---

## What 0.20.0 through 0.20.2 change

Regenerate your binding when moving to any of these releases. Most of 0.20.x is crash and memory fixes, but a few members behave differently, and 0.20.1 renames some Objective-C members.

### Changed in 0.20.0

- **A Swift `Int` or `UInt` property exposed as `int` or `uint` throws `OverflowException`** when the value doesn't fit. Previously, it silently truncated the value to 32 bits. Each property has a `…Native` sibling that returns the full value as `nint` or `nuint`.
- **Swift collections that don't start at index 0 now index from 0 in C#.** An `ArraySlice` exposed as `IReadOnlyList` used to need the Swift index.
- **Swift errors thrown by synchronous methods are now typed.** They surface as `SwiftException<TError>`, matching async methods. `SwiftException<TError>` derives from `SwiftException`, so existing `catch` blocks still work.
- **Some generic members throw instead of returning wrong results.** Where Swift needs information the call can't pass, the member stays so your code compiles, carries an `SB0009` marker, and throws when called.
- **`Any` values are exposed directly**, not wrapped in Swift's raw container, and you can pass a plain C# value to an `Any` parameter. A callback that returns `Any` is no longer bound.
- **A binding project that targets .NET 9 or earlier fails the build** with `SWIFTBIND010`.

### Changed in 0.20.1

- **Objective-C class methods whose names start with `init` are now static methods.** Methods such as `+initWithRequest:completion:` were previously emitted as constructors that failed at runtime. Call `T.InitWithRequest(...)` instead of `new T(...)`.
- **Some Objective-C methods use their short names again.** Methods previously renamed with their full selector to avoid a collision that C# allows are now ordinary overloads. For example, `ReadContext(out double, nint)` becomes `Read(out double, nint)`. Update those call sites after regenerating.

### Changed in 0.20.2

The generated C# API is unchanged. Rebuild your binding so APIs newer than the app's minimum OS version are linked optionally. Apps no longer crash at launch on older OS versions, and calling a newer API throws `PlatformNotSupportedException`.

The RuntimeContract floor stayed at 16 through 0.20.x.

---

## What 0.19.4 changes

Mostly fixes, with one behaviour change worth reading before you upgrade.

### Changed: a callback on a collected implementation degrades instead of stopping the process

Assigning a C# implementation to a `weak` or `unowned` Swift property — which is nearly every Apple delegate property — makes your app its only owner. Two things changed. The binding's wrapper around your implementation is no longer collected out from under a live assignment, so a delegate that used to go `nil` shortly after you set it now keeps working. And when the implementation genuinely *is* gone and Swift calls anyway through a reference it holds elsewhere, the callback now degrades the way Swift treats a `nil` weak delegate — `Void` dropped, optionals `nil`, numbers `0`, collections empty, `async throws` throwing — instead of stopping the process.

This only relaxes behaviour, so nothing that worked before breaks. It does mean a lifetime bug that used to crash loudly can now be quiet, so the first degradation on a conformance writes a `System.Diagnostics.Trace` line and raises `Swift.Runtime.ProxyDegradation.ImplCollected`. A few return types still cannot be synthesized and still stop. Full rules: [Ownership](Ownership#delegates-in-weak-swift-properties).

### Changed: an out-of-range protocol-proxy member now throws

A protocol-proxy member whose availability floor is above its protocol's — a requirement Swift added to a protocol in a later OS version — now throws `PlatformNotSupportedException` below that floor rather than calling through. `[SupportedOSPlatform]` is a compile-time hint, so a call that suppressed `CA1416` previously went ahead.

**If you suppress `CA1416` anywhere**, guard those calls with an OS version check (`OperatingSystem.IsIOSVersionAtLeast`, say) or raise the app's minimum OS version. Code that already respects the attribute sees no change, and the guard is emitted only where the member's floor is above the proxy type's own — across the Apple framework bindings, one member picks it up. See [Troubleshooting](Troubleshooting#platformnotsupportedexception-when-using-an-os-gated-api).

### Also in 0.19.4

Protocols declared `: AnyObject` in an Apple framework now use the right existential layout. Values handed to a C# implementation through a protocol conformance are read with the right ownership — enums with associated values, wrapper-backed structs, key paths, and optionals, including an optional `Data` or `Date` that Swift sent as `nil` and that used to arrive present-but-empty. A protocol requirement introduced after its protocol now reaches your implementation instead of binding to the protocol's extension default. `Foundation.UUID` crosses the wrapper boundary correctly. On device under NativeAOT, a delegate receiving a tuple parameter with a non-primitive element no longer terminates the process.

The RuntimeContract floor is **unchanged at 16**.

---

## What 0.19.2 and 0.19.3 change

**0.19.3.** Frameworks whose `.tbd` stub spans multiple documents now bind — the parser read only the last one, so `get async` accessors came out synchronous and non-`@objc` protocols lost their delegate proxies. `NS_STRING_ENUM` types no longer break the C# compile. Inserting struct values into a Swift `Set` no longer corrupts memory. Binding an Apple framework directly now recovers from a member that cannot compile instead of failing the build.

**0.19.2.** A runtime-only patch: macOS and Mac Catalyst builds no longer fail with `ditto: …/<Name>.framework/Modules: Not a directory` when a framework is copied again over an already-rewritten bundle (after a package update, a cleaned `obj/`, or a republish). Nothing changes for iOS or tvOS. Update `SwiftBindings.Runtime` in the app and rebuild.

---

## What 0.19.1 changes

A runtime-only patch. **macOS and Mac Catalyst apps** now get every embedded framework rewritten to the versioned bundle layout before signing, which is what Mac App Store validation expects (it rejected the previous shallow layout with ITMS-90291 / ITMS-90292). Nothing changes for iOS or tvOS, nothing changes in generated code, and binding packages do not need to be re-published — update `SwiftBindings.Runtime` in the app and rebuild. Details: [Publishing](Publishing#macos-and-mac-catalyst-embedded-frameworks-are-rewritten-to-the-versioned-layout); opt-out: [Customization](Customization#swiftbindingsdeepenmacframeworks).

---

## What 0.19.0 changes

0.19.0 gets more of a library into C# — conformances, callback-taking initializers, OptionSet operators, Objective-C constants that used to return `null`. Whatever still cannot bind is declined and reported instead of taking the whole wrapper down. The cost is two source-breaking rename waves and one silent behavior change.

The RuntimeContract floor is **unchanged at 16** (the 0.16 dispatch contract). These breaks are C# identifier and default-value changes, not a module-init ↔ runtime dispatch break, so a 0.16–0.18 binding still loads against Runtime 0.19.0. You still cannot mix two bindings built against different Runtime **minors** in one app — that is the NuGet range, not the floor. See [Version Coexistence](Version-Coexistence).

### Breaking: Objective-C names match how Swift imports them

Types, enum cases, delegate methods, and constants are renamed to the spelling an Apple-platform developer already reads. **No compatibility shims.** Every rename surfaces as a compile error (`CS0115` on a delegate override, `CS0117` on an enum case or type).

The new name is derivable from the old:

| What moved | Rule | Example |
|---|---|---|
| Types | Take the name Swift imports them under | `FBSDKAccessToken` → `AccessToken` |
| Enum cases | Drop the registered module tag, all-or-nothing across the case set | `MLNMapDebugTileBoundariesMask` → `MapDebugTileBoundariesMask` |
| Delegate methods | Drop the receiver segment of the selector | `mapViewDidFailLoadingMap:withError:` → `DidFailLoadingMapWithError` |
| Constants | If every constant in the module shares a prefix, drop it | — |

A type the Swift half never mentions keeps its raw Objective-C name. A rename that would collide is declined rather than numbered. The `[Export("selector")]` on the generated `ApiDefinition.cs` still carries the original selector if you need to find a member.

The full naming rules — including what is *not* a rename — are in [How Bindings Map — How names are chosen](How-Bindings-Map#how-names-are-chosen).

Also in this wave, and additive rather than breaking:

- Extern constants return their real value (they used to be get-only properties returning `null` or zero). Free C functions move to a `{Module}Functions` type.
- Category class methods no longer demand a receiver.
- A Swift default that named a prefix-stripped enum case now resolves.

### Breaking: overloads are named from their labels and types

`Configure2` told you nothing, and the number tracked declaration order, so adding an upstream sibling quietly renamed everything after it. Overloads that nothing can tell apart are now **refused and reported** (`DuplicateSignature` in `binding-report.json`) instead of shipped under a number.

A member that previously bound as `Foo` / `Foo2` may now bind under a different name entirely, and **neither** overload necessarily keeps the bare name. Across the published third-party corpus this produced **91 renames** over 21 distinct member names in 8 packages (MusicKit 28, Stripe 17, RealityFoundation 12, TipKit 12, Lottie 8, RoomPlan 7, LiveCommunicationKit 5, Nuke 2).

| Was (0.18) | Is now (0.19) |
|---|---|
| `MusicItemCollection.Index` / `.Index2` | `.IndexAfter` / `.IndexBefore` |
| `MusicItemCollection.FormIndex` / `.FormIndex2` | `.FormIndexAfter` / `.FormIndexBefore` |
| `MeshResource.GeneratePlane` / `.GeneratePlane2` | `.GeneratePlaneWidthHeightCornerRadius` / `.GeneratePlaneWidthDepthCornerRadius` |
| `LottieAnimationView.Play` / `.Play2` | `.PlayFromProgressToProgressLoopModeCompletion` / `.PlayFromFrameToFrameLoopModeCompletion` |

Rebuild and follow the `CS0117` / `CS1061` / `CS1501` to the new name. The binding report's `OverloadRenames` ledger lists every assignment the resolver made.

A trailing digit you still see is almost never an overload. Case-only collisions (`url` beside `URL` → `Url` / `Url2`) and a few last-resort de-collisions still use a number on purpose. See [How Bindings Map — Overloads](How-Bindings-Map#overloads-when-two-members-would-take-the-same-c-name).

### Silent: async View-bridge `Bool` defaults follow the library

Every `Bool` parameter on a generated async SwiftUI View bridge used to default to `true`. A default is now emitted only when the hand-declared async-pattern registry supplies one (the generator cannot read Swift initializer defaults from the ABI). **Regenerating changes that parameter's behavior with no compile error.**

If you were relying on a generated `= true`, pass the `Bool` explicitly. The one shipped bridge this flips is BlinkIDUX `preferFrontCamera` (now `false`, matching Swift's `.Back`). See [SwiftUI Interop](SwiftUI-Interop#async-view-factories).

### New and moved diagnostics

| Code | What changed |
|---|---|
| **`SWIFTBIND052`** | A missing or failed SwiftUI bridge native is now a **build error** (it used to be a warning). The generated session types would ship with no native behind them. Opt out with `<SwiftBridgeRequired>false</SwiftBridgeRequired>` — triage, not a shipping config. See [SwiftUI Interop](SwiftUI-Interop#build-integration). |
| **`SWIFTBIND066`** | The pack-time "N members were skipped" warning **moved** here from `SWIFTBIND061`. Update any `NoWarn` filter. `SWIFTBIND061` still exists and now means only "a reverse-dispatch receiver was degraded to a fail-fast stub." |
| **`SB1003`** | New analyzer **warning**: a write or mutating call through a struct-typed property (`owner.Viewport.Width = 100`) hits a temporary copy and is discarded. Take a local, mutate it, assign it back. See [Known Limitations](Known-Limitations#writing-to-a-swift-struct-through-a-property) and [Ownership](Ownership#writing-through-a-struct-property). |
| **`SB0010`** | New `[Obsolete]` warning on a protocol whose reverse-dispatch vtable fills zero slots. Implementing `: ISomeDelegate` compiles and Swift never calls you back. See [Troubleshooting](Troubleshooting#binding-diagnostic-ids). |

### What else 0.19.0 adds (not breaking)

These land when you regenerate. You do not have to change call sites to pick them up, except where a type you could only name is now constructible.

- **`Color.Create` / `Font.System`** — SwiftUI values you could name but not make. See [SwiftUI Interop](SwiftUI-Interop#constructing-color-and-font).
- **An initializer taking a callback** binds as a real C# constructor for a narrow class shape (root, non-failable, non-generic, sync nested closures). See [Known Limitations](Known-Limitations#unsupported-swift-patterns).
- **`OptionSet` types get their operators** (`|`, `&`, `^`, `~`, membership). You no longer write `new Style(a.RawValue | b.RawValue)` by hand.
- **A requirement met only by a protocol-extension default** is recognized again (an unlabeled first argument used to miss the lookup and drop the whole `: IFoo` interface).
- **`{Module}.api-surface.md` lists properties and subscripts** as well as methods and free functions, and ships as the binding package's README. Absence there now means the member was not emitted.
- **Async View callbacks can return the value they produced**, next to the existing scalar status callback.
- **A View nested inside another type** gets a path-qualified bridge name, so two `ContentView`s no longer collide.
- **A modifier taking `Binding<T>`** gets a real two-way binding.

---

## Earlier releases

Read these only if you are jumping from older than 0.18.0. Newest first. Each section is what that release changed *relative to the one before it*.

### 0.18.0

0.18.0's central change is that the generator no longer takes its own output on trust: in standalone generation it **compiles what it emits as part of generating it**. A member that can't be made sound is withdrawn with a recorded reason; a run that still can't converge **fails closed** and writes `binding-failure-report.json`. Under the MSBuild SDK the wrapper and C# are compiled by the project build, so that pass happens there rather than inside the generator.

Also in 0.18.0: wider cross-module resolution, recovered trailing-default overloads, `string` convenience overloads for `Foundation.URL`, `{Module}.api-surface.md` (methods and free functions at the time), and several libraries that previously failed outright (Moya, Macaw, SwiftDate, CombineCocoa, DGCharts, rive-ios) generating in the validation sweep.

> #### Breaking: generated output is one file per top-level type
>
> Output is a module prelude (`{Module}.cs`) plus **one `{Module}.Types.{TypeName}.cs` per top-level type**. The API surface is unchanged. A regenerated binding project needs no edit. A **hand-maintained `.csproj`, build script, or CI glob that referenced only `{Module}.cs`** will compile the prelude alone — add the `{Module}.Types.*.cs` glob.

> #### Breaking: generated names get a readability pass
>
> | | Before (0.17.x) | After (0.18.0) |
> |---|---|---|
> | Closed-specialization factories | `FrombyteArr_` | `FromByteArray` |
> | Sole existential-bypass factory drops its hash suffix | `Create_C11D4260` | `Create` |
> | Digit-bearing acronyms keep their casing | `Sha3256`, `Mp3` | `SHA3_256`, `MP3` |
> | Fluent-builder methods lose the spurious `Get` prefix | `GetEqualToSuperview()` | `EqualToSuperview()` |
> | A method colliding with its type's generic parameter | `T()` on `Box<T>` | `WithT()` / `TMethod()` |
>
> Protocol requirement families fold argument labels uniformly — `RoomDidAdd` / `RoomDidRemove` / `RoomDidFinishWithError` instead of mixing renamed members with a bare `Room(...)`.

> #### Breaking: pure-Objective-C `[Native]` enum members are PascalCased
>
> `RiveAlignment.center` → `RiveAlignment.Center`. Classic `NS_ENUM` `EnumNameCaseName` members are still prefix-stripped. Swift-native enums were always PascalCased.

> #### Breaking: `SwiftUI.Text` moved namespace
>
> `using Swift.SwiftUI` → `using SwiftUI`. Every other SwiftUI projection was already there.

> #### Behavior: a cancelled async call now cancels instead of faulting
>
> Cancelling a Swift `async` call completes the `Task` as **Canceled** (`task.IsCanceled == true`, `await` throws `OperationCanceledException` carrying **your** token). It used to complete as Faulted with a `SwiftException`. If you catch `SwiftException` to detect cancellation, switch to `OperationCanceledException`. Cross-module async members now accept a `CancellationToken`. `AsyncStream` / `IAsyncEnumerable` are unchanged.

### 0.17.0

Concentrates on third-party Objective-C and mixed ObjC+Swift frameworks. Duplicate ObjC selectors flatten, protocol-typed block returns widen, Swift members referencing ObjC types resolve across the boundary. `NS_OPTIONS` / `NS_TYPED_EXTENSIBLE_ENUM` / `@objc` integral enums bind as their real values. Concrete subclasses that close a generic base surface the base's methods. Marker existentials (`any Sendable`, `Result<T, any Error>`) project. Per-platform minimum-OS floor (macOS 12, not a hardcoded iOS 15).

> #### Breaking: kind-aware names for colliding nested types
>
> A nested type that collides with a sibling property takes a suffix from its **kind** — `Kind` for an enum, `Info` for a struct or class — instead of stacking `Type` (`…TypeType`).
>
> ```csharp
> // Before (0.16.x)                 // After (0.17.0)
> Transaction.OwnershipTypeType      Transaction.OwnershipTypeKind
> Transaction.OfferTypeType          Transaction.OfferInfo
> Transaction.OfferTypeTypeType      Transaction.OfferTypeKind
> ```

### 0.16.0 and 0.15.0

Additive — no breaking changes to binding code. Apple supplement moved to **26.2.8** with 0.16.0 and has stayed there since.

**0.16.0.** Primitive-shaped `async` protocol requirements can be implemented from C#. `AsyncThrowingStream` → `IAsyncEnumerable`. Thrown Swift errors round-trip typed identity and description. `[SwiftMainActor]`, `SB1002`, `WeakSwiftReference<T>`, `SwiftLeakCensus`. OS-gated Swift APIs throw `PlatformNotSupportedException` instead of crashing. `--strict-inputs` fails the build on a recorded input degradation.

**0.15.0.** `SwiftBindings.Runtime` ships as the signed `SwiftBindingsRuntime.xcframework` (App Store / TN2435 — no loose dylib, no `SwiftSupport/` folder). Closure-payload enums, RealityKit `simd`, `inout` as `ref`, mixed ObjC+Swift dropping only unbindable types to a fixpoint. If you previously hand-patched an `.ipa` to get past review, remove that workaround. See [Publishing](Publishing#app-store-submission-and-native-packaging).

### 0.14.0 and 0.13.0

Additive on top of 0.12.0. ActivityKit (Live Activities) package. Noncopyable `consuming` / `borrowing` methods bind. Cross-module protocols, keyword-named members, RealityKit `Entity` collections, CryptoKit HPKE constructors. Apple supplement moved to **26.2.6** over this span.

### 0.12.0

Intel `x86_64` slices. KeyPath support (and with it MusicKit's `MusicLibraryRequest` filter/sort). Existential / error ownership fixes. `net10.0-maccatalyst` on Intel defaults to the Mono interpreter — see [CPU Architectures](Known-Limitations#cpu-architectures-apple-silicon-and-intel-x86_64).

> #### Breaking: `any Error` is now a reference type
>
> `Swift.Foundation.AnyError` changed from a value `struct` to a sealed `class`. `(any Error)?` is a **nullable reference**, not `Nullable<AnyError>` — test with `is null`, not `.HasValue`. `AnyError` is `IDisposable`; dispose it when you take ownership of a returned error.
>
> ```csharp
> // Before (0.11.x)                          // After (0.12.0)
> AnyError? err = obj.LastError();            using AnyError? err = obj.LastError();
> if (err.HasValue) … err.Value.…             if (err is not null) … err.LocalizedDescription
> ```
>
> See [How Bindings Map — Errors as values](How-Bindings-Map#errors-as-values-any-error) and [Ownership](Ownership).
