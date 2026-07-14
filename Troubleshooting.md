# Troubleshooting

## Setup Issues

### Xcode not found / wrong Xcode selected

The generator requires a full Xcode installation (not just Command Line Tools). If you see errors about `swift-frontend` or `xcodebuild` not being found:

```bash
# Check what Xcode is selected
xcode-select -p

# Should show something like /Applications/Xcode.app/Contents/Developer
# If it shows /Library/Developer/CommandLineTools, fix it:
sudo xcode-select -s /Applications/Xcode.app
```

### Missing platform workload

If `dotnet build` fails with errors about `net10.0-ios` (or `net10.0-macos`, `net10.0-maccatalyst`, `net10.0-tvos`) being an unknown target framework, install the appropriate workload:

```bash
dotnet workload install ios           # for net10.0-ios
dotnet workload install macos         # for net10.0-macos
dotnet workload install maccatalyst   # for net10.0-maccatalyst
dotnet workload install tvos          # for net10.0-tvos
```

---

## MSBuild SDK Errors

These errors come from the SDK's build targets and have clear remediation steps.

| Code | Message | Fix |
|------|---------|-----|
| `SWIFTBIND001` | No xcframework found | Copy a `.xcframework` into the project directory, or add `<SwiftFramework Include="path/to/Library.xcframework" />` |
| `SWIFTBIND002` | Multiple xcframeworks found (ambiguous) | The SDK supports one xcframework per project. Create separate binding projects for each xcframework, or remove extra xcframeworks from the project directory. |
| `SWIFTBIND003` | xcframework path doesn't exist | Check the path in your `<SwiftFramework>` item |
| `SWIFTBIND010` | Unsupported target framework | Use a supported Apple platform TFM (`net10.0-ios`, `net10.0-macos`, `net10.0-maccatalyst`, `net10.0-tvos`) |
| `SWIFTBIND011` | Platform version mismatch — consumer targets an older platform version than the library requires | Update your project's `SupportedOSPlatformVersion` to at least the version the library requires (shown in the warning message) |
| `SWIFTBIND020` | Version placeholder detected | The framework uses Xcode's default "1.0" version. Set `<PackageVersion>` manually in your `.csproj` |
| `SWIFTBIND021` | Dependency version placeholder | A framework dependency has a placeholder version. Set `<PackageVersion>` manually or verify the dependency xcframework's Info.plist |
| `SWIFTBIND023` | Protocol existential degraded to `object` | The generator couldn't project an `any Protocol` to a faithful C# type, so the member is emitted as `object` and marked `[UnsupportedSwiftType]`. Use a concrete type where possible, or pass `--strict-inputs` to fail the build instead of shipping the degraded member. One warning per distinct degraded existential. |
| `SWIFTBIND030` | Packing without `SwiftWrapperArchitectures=all` | Set `<SwiftWrapperArchitectures>all</SwiftWrapperArchitectures>` before running `dotnet pack` |
| `SWIFTBIND031` | Wrapper xcframework missing device or simulator slice | Verify your source xcframework contains both device and simulator platform slices. If it only has one, rebuild the xcframework with both architectures, or set `<IsPackable>false</IsPackable>` for local-only use. |
| `SWIFTBIND035` | Cannot resolve platform version for NuGet pack | NuGet requires a version-qualified Apple TFM (e.g., `net10.0-ios26.2`) for `buildTransitive/` paths. Either install the platform workload (`dotnet workload install ios`) so the SDK can resolve `TargetPlatformVersion` automatically, or set a versioned TFM explicitly in `<TargetFramework>`. |
| `SWIFTBIND040` | `SwiftFrameworkDependency` missing metadata | Add `PackageId` and `PackageVersion` metadata to each `<SwiftFrameworkDependency>` item for correct NuGet dependency propagation |
| `SWIFTBIND050` | Swift wrapper compilation failed | Check for missing dependency frameworks. Use `<ProjectReference>` (auto-resolved), `<SwiftFrameworkDependency>`, or `--framework-dependency`. C# bindings remain valid — wrapper-dependent methods will throw `DllNotFoundException` at runtime. |
| `SWIFTBIND051` | Wrapper compilation required but failed | The wrapper xcframework failed to compile and `SwiftWrapperRequired` is `true` (default). Constructor, destroy, and async wrappers will be unavailable at runtime. Fix the wrapper compilation error (see SWIFTBIND050), or set `<SwiftWrapperRequired>false</SwiftWrapperRequired>` to downgrade to a warning. |
| `SWIFTBIND052` | SwiftUI bridge compilation failed | Bridge `.swift` files were generated but couldn't be compiled. SwiftUI bridge sessions will throw `DllNotFoundException` at runtime. The main bindings are unaffected. Check for missing dependency frameworks. |
| `SWIFTBIND055` | Xcode toolchain unverified or out of the tested range | The active Xcode version couldn't be determined (no queryable Xcode / unparseable banner), or its major version is below the supported floor or above the tested ceiling. The bindings may still work but aren't verified on this toolchain — install a supported Xcode. `--strict-inputs` fails closed **only** when a recognized version is out of range; a toolchain that simply can't be queried stays a warning ("couldn't verify" isn't "verified out of range"). |
| `SWIFTBIND060` | Dependency detected but xcframework not found | Use `--framework-dependency` (CLI) or `<SwiftFrameworkDependency>` (SDK) to provide the dependency xcframework. |
| `SWIFTBIND062` | SDK generate hook not wired | The SDK's MSBuild generate hook didn't run before compilation — broken target wiring rather than a binding problem. Ensure the consuming project uses a matching `SwiftBindings.Sdk` / Apple workload version; [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) if it persists. |
| `SWIFTBIND063` | SDK resolve hook not wired | The binding-resolve hook didn't run. Same cause and remediation as `SWIFTBIND062`. |
| `SWIFTBIND064` | Runtime embed / metadata-import hook missing | The `SwiftBindings.Runtime` native embed wasn't stamped because the metadata-import hook didn't run. Left unfixed this surfaces only as a missing native runtime (or an App Store rejection); the hook now fails the build instead. Use a matching SDK/workload version. |
| `SWIFTBIND065` | Apple-framework generate hook not wired | The Apple-framework generate hook didn't run. Same cause and remediation as `SWIFTBIND062`. |
| `SWIFTBIND070` | Module database not found | Check path in `--module-database` or `ModuleDatabasePath` metadata. |
| `SWIFTBIND071` | Module database targets current module (info-level) | Informational only — the generator automatically skips a module database that targets the current module. No action needed. |
| `SWIFTBIND072` | Invalid module database XML | Verify XML validity; regenerate by building the dependency project. |
| `SWIFTBIND073` | Module database path doesn't exist (SDK), or dependency ABI parse failure (CLI) | **SDK**: Build dependency project first, or remove `ModuleDatabasePath` metadata. **CLI**: An explicit `--framework-dependency` xcframework could not be parsed — verify the xcframework is valid and was built with `BUILD_LIBRARY_FOR_DISTRIBUTION=YES`. |
| `SWIFTBIND080` | Cross-module dependency detected, no sibling project found | Add a `<ProjectReference>` to the dependency binding project, or use `<SwiftFrameworkDependency>` with `PackageId`/`PackageVersion` for NuGet. The warning message includes both options with concrete paths. |
| `SWIFTBIND090` | Internal validation: incompatible parameter(s) | Internal validation detected an issue with the generated binding for this method (incompatible parameter types). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND091` | Internal validation: incompatible return type | Internal validation detected an issue with the generated binding for this method (incompatible return type). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND092` | Internal validation: cross-module reference mismatch | Internal validation detected an issue with the generated binding for this method (cross-module reference mismatch). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND093` | Internal validation: incorrect library target | Internal validation detected an issue with the generated binding for this method (incorrect library target). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND094` | Internal validation: calling convention mismatch | Internal validation detected an issue with the generated binding for this method (calling convention mismatch). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND100` | `<SwiftPackage>` used (not yet available) | SPM support is planned. Build your SPM package into an xcframework first, then use `<SwiftFramework>`. |

### Error Categories

**Discovery (SWIFTBIND001-003):** The SDK couldn't find a valid xcframework to bind. These occur at the start of the build before any generation happens.

**Platform (SWIFTBIND010-011):** `SWIFTBIND010`: Only Apple platform TFMs are supported — the project must target `net10.0-ios`, `net10.0-macos`, `net10.0-maccatalyst`, or `net10.0-tvos`. `SWIFTBIND011`: The consuming project's `SupportedOSPlatformVersion` is lower than the library's minimum — update it to the version shown in the warning.

**Metadata (SWIFTBIND020-021):** Version information couldn't be extracted from the xcframework. These are warnings for `dotnet pack` — they don't affect binding generation.

**Pack TFM (SWIFTBIND035):** NuGet pack requires a version-qualified Apple TFM (e.g., `net10.0-ios26.2`) so it can place files under `buildTransitive/{tfm}/`. Install the matching platform workload or specify a versioned `<TargetFramework>` explicitly. This is a hard error at pack time, not a warning.

**Dependencies (SWIFTBIND040, SWIFTBIND060, SWIFTBIND070-073, SWIFTBIND080):** The library imports another Swift framework that wasn't provided. These are the most common errors for multi-framework projects. See [Framework Dependencies](#no-such-module-in-swift-wrapper) below.

**Wrapper Compilation (SWIFTBIND050-052):** The Swift wrapper or bridge library failed to compile. The C# bindings are still valid — only wrapper-dependent features (constructors, destructors, async methods) or SwiftUI bridge sessions are affected. Set `<SwiftWrapperRequired>false</SwiftWrapperRequired>` to downgrade wrapper errors to warnings. Bridge failures (`SWIFTBIND052`) are always warnings.

**NuGet Pack (SWIFTBIND030-031):** Pack validation failures. Ensure both device and simulator slices are compiled before packing.

**ABI Contract (SWIFTBIND090-094):** Internal consistency checks on generated P/Invoke signatures. These are rare and indicate the generator produced a binding that may not work correctly at runtime. If you see one, [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the xcframework and generated output.

**Input fidelity (SWIFTBIND023, SWIFTBIND055):** The generator could bind the input only in a degraded form — a protocol existential that fell back to `object` (`SWIFTBIND023`), or a recognized Xcode toolchain outside the tested range (`SWIFTBIND055`). These are warnings by default so a binding still builds; pass **`--strict-inputs`** to turn a recorded degradation into a non-zero generator exit rather than shipping a quietly narrowed binding. (A `SWIFTBIND055` raised only because no Xcode could be queried is *not* a recorded degradation — it stays a warning even under `--strict-inputs`.)

**Build integration (SWIFTBIND062-065):** The SDK's MSBuild hooks (generate, resolve, metadata-import, Apple-framework generate) didn't run — broken target wiring rather than a binding defect. They previously failed silently; the SDK now fails the build loudly. Ensure the consuming project uses a matching `SwiftBindings.Sdk` and Apple-platform workload version.

---

## Generator Errors

These errors come from the generator CLI (not MSBuild) and are thrown as exceptions during xcframework analysis.

| Code | Message | Fix |
|------|---------|-----|
| `SWIFTBIND101` | Static xcframework detected | Rebuild the framework as a dynamic library (`MACH_O_TYPE = mh_dylib`). [Details below.](#swiftbind101-static-xcframework-detected) |
| `SWIFTBIND102` | No Swift module found | This may be an ObjC framework (auto-detected) or a Swift framework without library evolution. [Details below.](#swiftbind102-no-swift-module-found) |
| `SWIFTBIND103` | swift-frontend failed to extract ABI | Ensure Xcode is installed and up to date. Check `xcode-select -p`. [Details below.](#swiftbind103-swift-frontend-failed) |

### SWIFTBIND101: Static xcframework detected

The generator only supports **dynamic** xcframeworks (containing `.dylib` or `.framework` bundles). Static xcframeworks (`.a` archives) are not supported.

**If you control the build:** Rebuild the framework as a dynamic library. In Xcode, set `MACH_O_TYPE` to `mh_dylib`. For SPM packages, use [spm-to-xcframework](https://github.com/justinwojo/spm-to-xcframework) which handles this automatically.

**If this is a vendor xcframework:** Contact the library vendor and request a dynamic framework build. If a dynamic build isn't available, see [Alternative approaches for incompatible xcframeworks](#alternative-approaches-for-incompatible-xcframeworks) below.

### SWIFTBIND102: No Swift module found

The xcframework doesn't contain a `.swiftmodule` directory. This typically means it's a pure Objective-C framework.

**What happens:** The generator auto-detects ObjC frameworks and runs the ObjC pipeline instead, producing standard `ApiDefinition.cs` + `StructsAndEnums.cs` binding definitions with a ready-to-build `.csproj`. No flags needed — just point the generator at the xcframework and it picks the right pipeline.

If you're seeing this as an error rather than an informational message, it may indicate the xcframework is malformed or uses an unsupported structure. File an issue with the xcframework layout.

### Generator crash or empty/incomplete output

If the generator crashes with an empty module name or produces very few bindings, the framework was likely not built with library evolution enabled.

**Fix:** Rebuild the xcframework with `BUILD_LIBRARY_FOR_DISTRIBUTION=YES`:

```bash
xcodebuild archive -scheme MyLibrary \
  -destination "generic/platform=iOS Simulator" \
  SKIP_INSTALL=NO BUILD_LIBRARY_FOR_DISTRIBUTION=YES \
  -archivePath ./build/sim
```

This flag enables the stable ABI metadata (`.swiftinterface` files) that the generator relies on. Without it, the ABI JSON may be missing or malformed. This is a hard requirement — the generator cannot extract type information without `.swiftinterface` files.

**If you control the build:** Add `BUILD_LIBRARY_FOR_DISTRIBUTION=YES` to your `xcodebuild` invocation. For SPM packages, use [spm-to-xcframework](https://github.com/justinwojo/spm-to-xcframework) which sets this flag automatically.

**If this is a vendor xcframework:** Contact the library vendor and request a build with library evolution enabled. If that isn't possible, see [Alternative approaches for incompatible xcframeworks](#alternative-approaches-for-incompatible-xcframeworks) below.

### SWIFTBIND103: swift-frontend failed

ABI JSON extraction failed. This usually means the `.swiftinterface` file is malformed or the Xcode toolchain version is incompatible.

**Fix:** Ensure Xcode is up to date. Check the error output for specific compiler messages. Also verify `xcode-select -p` points to the correct Xcode installation.

---

## Swift Wrapper Compilation Failures

The generator produces a Swift wrapper library (compiled automatically in `--xcframework` mode). Wrapper compilation can fail for two reasons that are **not** generator bugs.

### "No such module" in Swift wrapper

The library imports another Swift framework that isn't available during wrapper compilation.

```
error: no such module 'DependencyFramework'
```

**Fix (MSBuild SDK with `<ProjectReference>`):** If both libraries are binding projects in the same solution, use `<ProjectReference>`. The SDK automatically resolves dependency xcframework search paths during wrapper compilation — no manual configuration needed.

```xml
<ItemGroup>
  <ProjectReference Include="../DependencyA.Swift.iOS/DependencyA.Swift.iOS.csproj" />
</ItemGroup>
```

**Fix (MSBuild SDK with `<SwiftFrameworkDependency>`):** For dependencies that aren't sibling projects (e.g., pre-built xcframeworks):

```xml
<ItemGroup>
  <SwiftFrameworkDependency Include="../DependencyA.xcframework"
                            PackageId="DependencyA.Swift.iOS"
                            PackageVersion="1.0.0" />
</ItemGroup>
```

**Fix (CLI mode):** Add `--framework-dependency` for each dependency:

```bash
dotnet run --project src/Swift.Bindings/src -- \
  --xcframework MyLibrary.xcframework \
  --framework-dependency ../DependencyA.xcframework \
  --framework-dependency ../DependencyB.xcframework \
  -o output/
```

### Internal types referenced in Swift wrapper

Some libraries have public APIs that use `@usableFromInline internal` types. The generator correctly binds the public API, but the Swift wrapper can't compile because it can't access the internal types.

**What you'll see:** The C# bindings (`.cs` files) are correct and complete. The Swift wrapper compilation fails with errors about unknown types.

**Fix:** The affected members will still appear in the C# bindings but won't have wrapper-based features (async, ArraySlice normalization). The core bindings remain usable. File an issue if this blocks a critical API.

### Using `SwiftWrapperRequired=false` to *triage*, not to ship

When wrapper compilation fails, the build stops with `SWIFTBIND051` (wrapper required but failed). Setting `<SwiftWrapperRequired>false</SwiftWrapperRequired>` downgrades that hard error to a warning so the build completes with the C# bindings and **no wrapper library**. Treat this strictly as an **exploration / triage aid** — a way to get a running app so you can see *which* members actually depend on the wrapper — and **never as a shipping configuration**. A binding shipped with `false` silently omits its wrapper-carried surface from every consumer.

What actually happens with the flag on:

- **The native carrier self-heals — nothing vanishes from packaging.** The generated consumer `.targets` reference the original source xcframework under a *wrapper-absent fallback* guard, so when no wrapper is produced the source native library stays the runtime carrier. You do not lose the source library, only the wrapper's added symbols.
- **Only the wrapper's own P/Invokes fail.** The wrapper library carries the generated thunk symbols — the `SBW_…` (C calling convention) and `SBSW_…` (Swift calling convention) entry points that back **constructors, `deinit`/destroy, and async methods** (and a few other wrapper-carried features). With no wrapper library on disk, calling one of those members throws `DllNotFoundException` at runtime. Every **direct** P/Invoke into the source dylib (most plain methods, property accessors, and free functions) still resolves and works.

So the flag turns a whole-build failure into a precise runtime signal: build with it on, run the app, and each `DllNotFoundException` names a member that genuinely needs the wrapper. Use that map to decide what to fix.

**The real fix is to make the wrapper compile** — resolve the "No such module" dependency or the `@usableFromInline internal` type reference above (and read the `SWIFTBIND050` build output). Once the wrapper compiles, set `SwiftWrapperRequired` back to `true` (the default) before packing or committing, so a future wrapper regression fails the build instead of silently dropping API.

---

## Linker Errors When Consuming Bindings

### `IL7000` / `MT4116` / `NETSDK1144` — Linker or registrar failure in consuming app

```
ILLINK : error MT4116: Could not register the assembly 'MyLibrary': System.ArgumentNullException: Value cannot be null.
ILLink : iOS error IL7000: An error occurred while executing the custom linker steps.
NETSDK1144: Optimizing assemblies for size failed.
```

This usually means the consuming app references the binding DLL directly (`<Reference>` with a `<HintPath>`) instead of using `<PackageReference>` or `<ProjectReference>`. A bare DLL reference copies only the managed assembly — the native xcframeworks and MSBuild `.targets` files that bundle them into the app are missing, so the linker fails.

**Fix:** Replace the `<Reference>` with one of:

```xml
<!-- NuGet package (after dotnet pack) -->
<PackageReference Include="MyLibrary.Swift.iOS" Version="1.0.0" />

<!-- Or project reference (local development) -->
<ProjectReference Include="../MyLibrary.Swift.iOS/MyLibrary.Swift.iOS.csproj" />
```

Both approaches automatically include the native frameworks and consumer `.targets` files. See [Package and consume](Getting-Started#4-package-and-consume) in Getting Started.

---

## Build Errors in Generated Code

### Missing type references (dependency frameworks)

```
error CS0246: The type or namespace name 'SomeType' could not be found
```

A type from a dependent Swift framework wasn't resolved. The binding report (`binding-report.json`) will show these as `AnyTypeFallback` skip reasons.

**Fix:** Ensure all dependent frameworks are provided via `--framework-dependency` (CLI) or `<SwiftFrameworkDependency>` (SDK). See [Framework Dependencies](Getting-Started#framework-dependencies) in Getting Started.

### Missing type references (Apple framework types)

```
error CS0246: The type or namespace name 'UIViewController' could not be found
```

Some Apple framework types (UIKit, AVFoundation, AppKit) don't have .NET iOS SDK equivalents. These errors come from the .NET SDK, not the generator.

**What this means:** The generated binding is correct — it accurately reflects the Swift API. But .NET iOS doesn't expose all Apple types yet, so some members that reference those types won't compile.

**Fix:** These members can be safely commented out or removed. They'll work once the .NET iOS SDK adds the missing types. The binding report flags these members so you can identify them.

### Duplicate compile items (CLI mode)

```
error CS2002: Source file 'MyLibrary.cs' specified multiple times
```

When building a `.csproj` generated by CLI mode (`--xcframework` without `--sdk-mode`), the .NET SDK auto-includes `*.cs` files while the generated project also lists them explicitly.

**Fix:** Build with the extra property:

```bash
dotnet build MyLibrary.Swift.iOS.csproj -p:EnableDefaultCompileItems=false
```

This is not needed when using the MSBuild SDK (`SwiftBindings.Sdk`), which handles this automatically.

### Duplicate member names

Swift allows method overloading that C# doesn't (e.g., methods differing only in return type). The generator renames these, but edge cases may produce duplicates.

**Fix:** Check `binding-report.json` for details. File an issue with the ABI JSON if you encounter this.

---

## Runtime Errors

### Mono JIT Crash (`jit-info.c:918`)

```
* Assertion at jit-info.c:918, condition '!ji->async' not met
```

The .NET Mono runtime (used on iOS Simulator) does not support the `CallConvSwift` calling convention in certain patterns. **This kills the process — no managed exception handler can catch it.**

The generator handles this automatically by routing methods through native thunks and C-compatible wrapper functions that avoid the limitation:

- The generator first tries **native ARM64 thunks** (`CallConvCdecl`) for synchronous, non-generic methods with blittable signatures
- When thunks aren't eligible, it falls back to **@_cdecl Swift wrappers** (`CallConvCdecl`) — handling async, generic, closure, and non-blittable patterns
- A small number of methods that can't receive either mechanism use **direct `CallConvSwift`** and are annotated with `[Obsolete(DiagnosticId = "SB0001")]` warnings

Across validated libraries, the great majority of P/Invokes route through `CallConvCdecl`.

Two additional runtime-level workarounds in `libSwiftBindingsRuntime.dylib` handle critical paths:
- **SwiftString operations** — `ToString()`, `Length`, and constructor routed through `@_cdecl` wrappers
- **Existential metadata** — `swift_getExistentialTypeMetadata` routed through `@_cdecl` wrapper

**This issue does not affect NativeAOT** (device builds). NativeAOT fully supports `CallConvSwift`. See [NativeAOT Deployment](NativeAOT-Deployment).

### `DllNotFoundException: Unable to load shared library 'SwiftBindingsRuntime'`

The runtime helpers require the `SwiftBindingsRuntime` native library in the app bundle. As of 0.15.0 this ships as a signed **`SwiftBindingsRuntime.xcframework`** inside the `SwiftBindings.Runtime` NuGet package — the .NET Apple workload embeds and re-signs it as `Frameworks/SwiftBindingsRuntime.framework`, rather than the loose `libSwiftBindingsRuntime.dylib` earlier versions shipped (which App Store review rejects — see [the App Store packaging note](#app-store-the-swiftsupport-folder-is-missing-itms-90426) below). It is included automatically when the package is referenced.

**Fix:** Verify that your app references the `SwiftBindings.Runtime` NuGet package (binding packages include it as a transitive dependency). If the package is referenced but the framework is still missing, try a clean rebuild (`dotnet clean && dotnet build`).

### `InvalidProgramException: Cannot use non-blittable types with Swift calling convention`

.NET's `CallConvSwift` requires all P/Invoke parameters to be blittable. This affects `SwiftOptional<T>`, `SafeHandle`, and managed strings.

**Fix:** The generator handles this automatically via wrapper functions. If you see this at runtime, it's likely an edge case — file an issue.

### `ObjectDisposedException` on Swift object access

A Swift object was accessed after its `Dispose()` was called (or after GC collection).

**Fix:** Ensure you maintain a reference to Swift objects for as long as you need them. Use `using` statements for deterministic cleanup.

### `PlatformNotSupportedException` when using an OS-gated API

A binding for an API that Swift marks available only above the device's running OS version now throws a **catchable** `PlatformNotSupportedException` the first time you touch it on an older OS — instead of aborting the process with an uncatchable native trap during eager metadata or type-registration work.

**Fix:** Guard the call behind a runtime OS check. The generated member also carries `[SupportedOSPlatform]`, so the `CA1416` analyzer flags the unguarded call at build time.

```csharp
if (OperatingSystem.IsIOSVersionAtLeast(17))
{
    // call the iOS 17+ API
}
```

---

## App Store Submission

### App Store: "The SwiftSupport folder is missing" (ITMS-90426)

A binding-based app could be rejected at submission with `ITMS-90426` (also seen as `ITMS-90429` / `ITMS-90171`, "The SwiftSupport folder is missing") when the native runtime shipped as a loose `libSwiftBindingsRuntime.dylib` in the app's `Frameworks/`, which App Store review forbids (Apple TN2435).

**Fix:** Update to `SwiftBindings.Runtime` 0.15.0 or later. The native runtime now ships as a signed `SwiftBindingsRuntime.xcframework`, which the .NET Apple workload embeds and re-signs as `Frameworks/SwiftBindingsRuntime.framework` through a single `NativeReference` — so a submitted `.ipa` carries a properly signed framework and no loose dylib. A stable-ABI, min-iOS-15 app links the OS-resident Swift in `/usr/lib/swift` and needs no top-level `SwiftSupport/` folder. See [Publishing](Publishing#app-store-submission-and-native-packaging) for the full packaging story.

---

## Debugging Generated Bindings

### Where generated files live

**MSBuild SDK mode** (recommended): Generated files are in your project's intermediate output directory:

```
obj/Debug/<tfm>/swift-binding/
├── MyLibrary.cs                         # C# bindings (P/Invoke declarations, type wrappers)
├── MyLibrary.swift                      # Swift wrapper (async support, protocol dispatch)
├── MyLibrarySwiftBindings.xcframework/  # Compiled Swift wrapper
├── MyLibraryBridge.xcframework/         # Compiled SwiftUI bridge (if views detected)
├── binding-report.json                  # What was bound and what was skipped
├── binding-metadata.props               # Extracted framework metadata
├── MyLibrary.Swift.<Platform>.targets   # Consumer NuGet targets
└── MyLibraryDatabase.xml                # Module database for cross-module resolution
```

Where `<tfm>` is your target framework (e.g., `net10.0-ios`, `net10.0-macos`) and `<Platform>` is the platform suffix (e.g., `iOS`, `macOS`, `MacCatalyst`, `tvOS`).

**CLI mode**: Files are in whatever `-o` output directory you specified.

### Reading the generated code

The `.cs` file is the place to look when something goes wrong at runtime. Each bound method has:

- A `[LibraryImport]` P/Invoke declaration with the mangled Swift symbol name
- A public C# method that marshals arguments, calls the P/Invoke, and marshals the return value
- `[Obsolete("SBxxxx")]` attributes flagging known risks (see [Binding Diagnostic IDs](#binding-diagnostic-ids))

When you hit a runtime error, find the method in the generated `.cs` and look at the P/Invoke signature — this tells you exactly what's being passed to Swift and how.

If you have the binding project source, the generated files are in `obj/Debug/net10.0-ios/swift-binding/`. If you only have the NuGet package, you can extract it (`.nupkg` is a zip) and decompile the DLL with [ILSpy](https://github.com/icsharpcode/ILSpy) or JetBrains dotPeek.

---

## Binding Report Analysis

The `binding-report.json` is the most useful diagnostic tool. When a binding doesn't cover an API you need:

1. Open `binding-report.json`
2. Search for the type or member name
3. Check the `skipReason` field

Common skip reasons (from the live `SkipReason` enum) and what they mean:

| Skip Reason | What It Means | Typical Action |
|-------------|---------------|----------------|
| `UnsupportedSignature` | A parameter or return type the generator does not yet know how to marshal | Manual Swift wrapper or file an issue |
| `AnyTypeFallback` | A type resolved to `Swift.AnyType` because its module was not in the TypeDatabase | Add the missing dependency via `<SwiftFrameworkDependency>` or `--framework-dependency` |
| `ModuleInternal` / `Pattern2InternalTypeReach` | `@usableFromInline internal` or `@inlinable internal` member that is not part of the public ABI | By design — these are not exported from the dylib |
| `UnsupportedExistential` | `any Protocol` used as a parameter or return in a context the generator can't yet handle | Often needs a manual wrapper or concrete-type overload |
| `UnsupportedClosure` | Closure shape (param count, escaping, throwing, async, generic args, etc.) not supported | Reduce to ≤4 primitive/String/class/enum args if possible |
| `NonBlittableCallConvSwift` | Method fell back to direct `CallConvSwift` P/Invoke with a non-blittable type (SafeHandle, string, etc.) | Will be `[Obsolete]` with `SB0001` in the generated C# — works on device/NativeAOT, may crash on Mono simulator |
| `EveryProtocolConformanceSkipped` | Protocol that only has `EveryProtocol` conformances (stdlib protocols, etc.) | Usually harmless — the protocol surface isn't usefully callable |
| `SwiftUIView` | Type conforms to `SwiftUI.View` (or `SwiftUICore.View`) — collected for bridge instead of normal binding | Look in the generated `*.SwiftUIBridge.swift` / `*.SwiftUIBridge.cs` |
| `SwiftUIConstraint` | Generic constraint involving `View` (or other SwiftUI protocol) on a non-View type | By design — these are skipped |
| `GenericProtocolConstraint` / `UnsatisfiedGenericConstraint` | Protocol or generic constraint the emitter cannot yet satisfy | Manual wrapper often required |
| `UnsupportedAsyncStream` | `AsyncSequence` / `AsyncStream` in an unsupported position | Currently only top-level `IAsyncEnumerable<T>` properties/returns are lowered |
| `DuplicateSignature` | After C# projection two members would have the same signature | Automatic dedup usually handles it; file issue if you see a real collision |
| `MissingWrapperSymbol` | The `@_cdecl` wrapper the generator expected was never emitted (or was stripped) | Check wrapper compilation logs; often a symptom of an earlier error |
| `ActorIsolatedConstructor` | `init` on an actor (or `@MainActor` isolated) that the generator could not turn into an async factory | Rare; usually falls back or is skipped |
| `StaticProtocolMember` | Static requirement on a protocol (witness tables don't support these the same way) | Usually requires a manual extension or wrapper |
| `SynthesizedCodable` | Compiler-synthesized `Codable` / `encode` / `init(from:)` members | By design — these are implementation details, not public API surface |
| `AncestorSkipped` | Member lives on a base type that was itself skipped | Fix the base type first |
| `ExtensionDefault` | Default implementation from a protocol extension that the generator chose not to re-emit | Usually fine — the concrete type already has the member via the protocol |

When you see a skip reason that isn't in this table, open `binding-report.json` — the `details` field often contains the exact type or signature that caused the problem.

### Quick Diagnostic Checklist (when things go wrong)

1. **Look at the generator exit code and logs first**
   - Non-zero exit from the generator → hard failure (missing dependency, parse crash, etc.).
   - `SWIFTBIND050` / `SWIFTBIND051` in the MSBuild log → wrapper compilation failed (most common real-world problem).

2. **Read the two most important generated files**
   - `binding-report.json` — exact skip reasons per member.
   - `binding-emission-report.json` (if present) or the per-member `// Unsupported: ...` comments in the emitted `.cs`.

3. **Inspect the compiled wrapper dylib** (when a P/Invoke can't find its symbol)
   ```bash
   nm -gU  MyLibSwiftBindings.xcframework/ios-arm64/MyLibSwiftBindings.framework/MyLibSwiftBindings | grep -i theFunctionName
   # or
   strings MyLibSwiftBindings.xcframework/.../MyLibSwiftBindings | grep theFunctionName
   ```

4. **For CallConvSwift / SB0001 issues on simulator**
   - These are expected for a minority of methods. They work on device (NativeAOT) and usually on macOS. The generated C# will have an `[Obsolete]` with `DiagnosticId = "SB0001"`.

5. **For "my type came out as AnyType"**
   - The module that defines the type was never loaded into the `TypeDatabase`. Add it via dependency declaration.

6. **For SwiftUI bridge not appearing**
   - Check `binding-report.json` for `SwiftUIView` vs `SwiftUIConstraint` reasons.
   - Bridge compilation failures appear as `SWIFTBIND052`.

---

## Binding Diagnostic IDs

Generated bindings use custom diagnostic IDs (via `[Obsolete]` attributes) to flag specific conditions at compile time:

| ID | Meaning | Action |
|----|---------|--------|
| `SB0001` | **Mono compatibility warning** — this method uses the Swift calling convention directly (no @_cdecl wrapper or native thunk available), which may crash on the Mono runtime (iOS Simulator). Fully safe on NativeAOT (device builds). | Suppressed automatically in NativeAOT builds. For Mono/Simulator, avoid calling this method or use NativeAOT deployment. See [NativeAOT Deployment](NativeAOT-Deployment). |
| `SB0002` | **Missing symbol** — P/Invoke entry point not found in the library. Will throw `EntryPointNotFoundException`. | The Swift symbol wasn't exported. May need `BUILD_LIBRARY_FOR_DISTRIBUTION=YES`. |
| `SB0003` | **Non-dispatchable protocol member** — this member cannot be called on protocol-typed values (e.g., `any MyProtocol` in Swift). Throws `NotSupportedException` at runtime. | Use a concrete type instead. Calling this member on a concrete type that conforms to the protocol works correctly. This is a Swift ABI limitation. |
| `SB0004` | **Empty protocol interface** — all members were skipped. Interface exists for type identity only. | Check `binding-report.json` for skip reasons. |
| `SB1001` | **Undisposed ISwiftObject** — a local `ISwiftObject` variable is not disposed via `using` or explicit `Dispose()`. Roslyn analyzer **info-level** diagnostic (not a warning) — the GC finalizer handles cleanup safely on both Mono and NativeAOT. | Optional. Add a `using` declaration when you want deterministic cleanup of scarce resources (file handles, caches). See [Ownership](Ownership). |

`SB0001`–`SB0004` are emitted as `[Obsolete]` attributes in generated code. `SB1001` is a Roslyn analyzer shipped with the runtime package. All IDs are scoped to Swift binding packages — suppressing them doesn't affect other warnings.

---

## Alternative Approaches for Incompatible xcframeworks

Swift Bindings requires xcframeworks built as **dynamic** libraries with **`BUILD_LIBRARY_FOR_DISTRIBUTION=YES`** (library evolution enabled). This is a hard requirement — the generator extracts type information from `.swiftinterface` files, which only exist when library evolution is enabled. Without them, binding generation is not possible.

If you have an xcframework that doesn't meet these requirements and you can't rebuild it (e.g., a vendor SDK), the recommended alternative is **[Maui.NativeLibraryInterop](https://github.com/CommunityToolkit/Maui.NativeLibraryInterop)** (also called "Slim Bindings"). This Community Toolkit approach uses a native Swift/ObjC intermediary project to expose the APIs you need to .NET. It requires manual work per API surface, but doesn't depend on library evolution metadata. See the [Microsoft Learn docs](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/maui/native-library-interop/) for a full walkthrough.

---

## Reporting Issues

When filing an issue, include:

1. **Generator logs** — run with `-v 2` for verbose output
2. **Binding report** — the `binding-report.json` from the output directory
3. **The xcframework** (if possible) — or at minimum the ABI JSON (`-a` output) and TBD file

The binding report alone often contains enough information to diagnose the root cause.

---

## Next Steps

- **[Customization](Customization)** — MSBuild properties, item groups, and common scenarios
- **[Known Limitations](Known-Limitations)** — Platform and runtime constraints
- **[Getting Started](Getting-Started)** — Setup instructions
