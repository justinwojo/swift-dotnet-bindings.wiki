# Troubleshooting

## After upgrading to 0.19.0

Rebuild first, then match the compiler message:

| What you see | What it is | Where to go |
|---|---|---|
| `CS0117` / `CS1061` / `CS1501` on a method that used to exist (`Play2`, `Index2`, …) | Overloads are named from their Swift labels and types, not a numeric suffix | [Upgrading — 0.19.0 overloads](Upgrading#breaking-overloads-are-named-from-their-labels-and-types) |
| `CS0115` on a delegate override, or `CS0117` on an Objective-C type / enum case | Objective-C names now match how Swift imports them. No shims. | [Upgrading — 0.19.0 ObjC names](Upgrading#breaking-objective-c-names-match-how-swift-imports-them) |
| A SwiftUI View's `Bool` argument silently flipped (no compile error) | Async View-bridge `Bool` defaults follow the library, not a blanket `true` | [Upgrading — silent Bool defaults](Upgrading#silent-async-view-bridge-bool-defaults-follow-the-library) |
| You implement `: ISomeDelegate` and Swift never calls you back | Reverse-dispatch vtable is empty — look for `SB0010` | [Binding Diagnostic IDs](#binding-diagnostic-ids) |
| `owner.Viewport.Width = 100` compiles and changes nothing | Write landed on a temporary struct copy — `SB1003` | [Writing to a Swift struct through a property](Known-Limitations#writing-to-a-swift-struct-through-a-property) |
| A `NoWarn` of `SWIFTBIND061` no longer silences skip noise | The skip warning moved to `SWIFTBIND066`. `061` is now a reverse-dispatch stub warning. | Table below |

The full 0.19.0 upgrade notes, including what did *not* break, are on [Upgrading](Upgrading).

---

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

To select an Xcode for one shell or CI job without changing the machine-wide setting, set `DEVELOPER_DIR`. The generator and the .NET Apple workload both follow it:

```bash
export DEVELOPER_DIR=/Applications/Xcode-27.2.app/Contents/Developer
xcodebuild -version
```

### Missing platform workload

If `dotnet build` fails with errors about `net10.0-ios` (or `net11.0-ios`, or another Apple platform) being an unknown target framework, install the appropriate workload:

```bash
dotnet workload install ios           # for net10.0-ios / net11.0-ios
dotnet workload install macos         # for net10.0-macos / net11.0-macos
dotnet workload install maccatalyst   # for net10.0-maccatalyst / net11.0-maccatalyst
dotnet workload install tvos          # for net10.0-tvos / net11.0-tvos
```

Install from the directory that holds your `global.json`, so a pinned `workloadVersion` applies. See [Choosing .NET and Xcode](Choosing-a-Toolchain).

### Wrong Xcode or .NET pairing

Each .NET Apple workload is built for one Xcode release. Most of these errors come from a workload, an SDK and an Xcode that don't belong together. Check all three first:

```bash
dotnet --version           # the SDK this directory resolves to
dotnet workload --info     # the workload set and Apple workload versions
xcodebuild -version        # the active Xcode
```

| What you see | Likely cause | Fix |
|---|---|---|
| `E0191`: `This version of .NET for iOS (…) requires Xcode …` on an app | The selected Xcode's major.minor version differs from the one the workload was built for | Install the workload set built for your Xcode, or select the Xcode the workload expects. See [Using another Xcode version](Choosing-a-Toolchain#using-another-xcode-version-for-example-265). |
| A .NET 10 project suddenly needs a different Xcode after you installed .NET 11 | With no `global.json`, the newest SDK (.NET 11) builds every project, using the .NET 10 platform packs it carries | Add a `global.json` that pins the .NET 10 SDK and `workloadVersion`. See [Keep .NET 11 out of a .NET 10 build](Choosing-a-Toolchain#keep-net-11-out-of-a-net-10-build). |
| `This version of .NET for iOS (26.0.11017) requires Xcode 26.0` on a .NET 10 app | The directory resolves to the .NET 11 SDK (no `global.json`), whose workload carries only a `net10.0_26.0` pack for .NET 10; or the app is pinned to `net10.0-ios26.0` | Add the `global.json` from [Choosing .NET and Xcode](Choosing-a-Toolchain), and keep the app on a versionless TFM |
| `NETSDK1140` naming a platform version such as `net10.0-ios26.2` or `net11.0-ios27.0` | That platform version isn't installed by this workload. The .NET 10 workload for Xcode 27.2 builds `26.0` and `27.2`; the .NET 11 workloads build only `27.2` | Use a versionless TFM, or a platform version the workload has |
| `NU1202` (package) or `NU1201` (project reference) when an app restores a binding | The binding's TFM is higher than the app's on the .NET band or the platform version, for example a `net11.0` binding in a `net10.0` app | Build the binding for the app's .NET band, or move the app. See [Platform Compatibility](Platform-Compatibility#b-if-you-consume-a-binding-app-developer). |
| `MT7199` on an iOS or Mac Catalyst app after moving to Xcode 27.2 | The Xcode 27.2 workloads require a `UIApplicationSceneManifest` in `Info.plist` | Add a scene manifest to the app. This comes from the workload, not from Swift Bindings. |
| `NU1903` for GHSA-p3jp-9v83-76w9 on a NativeAOT publish with Xcode 26 | No patched .NET 10 runtime pairs with Xcode 26 | Move to Xcode 27.2, or suppress only that advisory. See [Staying on .NET 10 with Xcode 26](Choosing-a-Toolchain#staying-on-net-10-with-xcode-26). |
| Strange build or launch failures right after switching Xcode or .NET | Generated files, the Swift wrapper or restore output from the previous toolchain are still in `obj/` | Delete `bin/` and `obj/` in the binding and the app, uninstall the app from the simulator or device, and rebuild. |

---

## Start Here: A Failed Generation Leaves a Report

When generation fails, the generator writes **`binding-failure-report.json`** into the output directory (alongside `binding-report.json`) and echoes up to five blocking diagnostics to the console. **Read that file first** — it records the single terminal reason the run failed and which declarations were implicated, which is often enough to skip the rest of this page.

| Field | What it tells you |
|-------|-------------------|
| `Outcome.Kind` | The one terminal classification for the run — e.g. `WrapperCompileFailure`, `CSharpVerificationFailure`, `RecoveryNonConvergence`, `NoUsableSurface`, `InputClosureUnsatisfied`, `RequiredInputMissing`, `InvalidConfiguration`, `ObjCPipelineFailure`. |
| `Outcome.ReasonCode` | The `SWIFTBIND…` code that fired, so you can look it up in the tables on this page. |
| `Outcome.Stage` | Which stage of the pipeline it happened in — `Parse`, `Plan`, `Emit`, `SwiftCompile`, `CSharpCompile`, `AbiValidation`, … |
| `Diagnostics[]` | The blocking compiler/tool diagnostics. Each is tagged with the plane it came from — `SwiftCompiler`, `CSharpCompiler`, or `Generator` — plus its `Code`, `Message`, and a source `Span` when one is known. |
| `AttributedUnits[]` | The declarations the failure was attributed to, each with a `Confidence`. Start here when a diagnostic doesn't obviously point at a member. |
| `Input` | The exact `.swiftinterface` / ABI JSON / dylib / TBD paths the run consumed, plus a `Fingerprint` — this is what to attach to a bug report. |
| `ArtifactPaths[]` | The output directory, plus the artifact manifest and emission report when the run got far enough to write them — where to look for everything else. |

The report carries a `SchemaVersion` and is intended to change additively — fields get added, not removed — so tooling can keep reading it across releases. A later **successful** generation into the same output directory deletes a stale report — if the file is there, it describes the current state.

---

## MSBuild SDK Errors

These errors come from the SDK's build targets and have clear remediation steps.

| Code | Message | Fix |
|------|---------|-----|
| `SWIFTBIND001` | No xcframework found | Copy a `.xcframework` into the project directory, or add `<SwiftFramework Include="path/to/Library.xcframework" />` |
| `SWIFTBIND002` | Multiple xcframeworks found (ambiguous) | The SDK supports one xcframework per project. Create separate binding projects for each xcframework, or remove extra xcframeworks from the project directory. |
| `SWIFTBIND003` | xcframework path doesn't exist | Check the path in your `<SwiftFramework>` item |
| `SWIFTBIND006` | `IsBindingProject` set on a Swift binding | `<IsBindingProject>true</IsBindingProject>` turns on the .NET Objective-C binding pipeline, which needs an API definition a Swift binding doesn't have. Remove it. `SwiftBindings.Sdk` generates and packs the binding itself. Only a pure Objective-C binding sets `<IsBindingProject>true</IsBindingProject>`, alongside `<SwiftFrameworkType>ObjC</SwiftFrameworkType>`. |
| `SWIFTBIND010` | Unsupported target framework | Use a supported Apple platform TFM: `net10.0-ios`, `net10.0-macos`, `net10.0-maccatalyst`, `net10.0-tvos`, or the matching `net11.0-*` target |
| `SWIFTBIND011` | Platform version mismatch — consumer targets an older platform version than the library requires | Update your project's `SupportedOSPlatformVersion` to at least the version the library requires (shown in the warning message) |
| `SWIFTBIND020` | Version placeholder detected | The framework uses Xcode's default "1.0" version. Set `<PackageVersion>` manually in your `.csproj` |
| `SWIFTBIND021` | Dependency version placeholder | A framework dependency has a placeholder version. Set `<PackageVersion>` manually or verify the dependency xcframework's Info.plist |
| `SWIFTBIND023` | Protocol existential degraded to `object` | The generator couldn't project an `any Protocol` to a faithful C# type, so the member is emitted as `object` and marked `[UnsupportedSwiftType]`. Use a concrete type where possible. This is an emission-time warning — `--strict-inputs` does **not** escalate it (that flag is for input-resolution degradations, which surface as `SWIFTBIND027`). One warning per distinct degraded existential. |
| `SWIFTBIND027` | Input resolution degraded under `--strict-inputs` | Generation failed closed because at least one input-resolution degradation was recorded (slice fallback, missing interface/ABI, `.tbd` ambiguity, ABI format mismatch, unrecognized node, degraded auto-dep, out-of-range Xcode, among others). Fix the input or drop `--strict-inputs`. |
| `SWIFTBIND030` | Packing without `SwiftWrapperArchitectures=all` | Set `<SwiftWrapperArchitectures>all</SwiftWrapperArchitectures>` before running `dotnet pack` |
| `SWIFTBIND031` | Wrapper xcframework missing device or simulator slice | Verify your source xcframework contains both device and simulator platform slices. If it only has one, rebuild the xcframework with both architectures, or set `<IsPackable>false</IsPackable>` for local-only use. |
| `SWIFTBIND035` | Cannot resolve platform version for NuGet pack | NuGet requires a version-qualified Apple TFM (e.g., `net10.0-ios26.2`) for `buildTransitive/` paths. Either install the platform workload (`dotnet workload install ios`) so the SDK can resolve `TargetPlatformVersion` automatically, or set a versioned TFM explicitly in `<TargetFramework>`. |
| `SWIFTBIND040` | Dynamic `SwiftFrameworkDependency` missing metadata | **Pack-time error.** A dynamic `<SwiftFrameworkDependency>` needs `PackageId` and `PackageVersion` naming the package that ships it (since your package does not), or you must exclude the item before `dotnet pack`. That metadata does **not** inject a `<PackageReference>`, so add the matching `<PackageReference>` (or `<ProjectReference>`) yourself. A **static** dependency (`.a` archives or a static framework) needs no metadata because the wrapper links its code. See [Static dependencies](Multi-Framework-Libraries#static-dependencies-are-linked-into-the-wrapper). |
| `SWIFTBIND050` | xcframework slicing failed | The generator could not extract a platform slice from the source xcframework: no slice matches the requested platform, a slice named in `Info.plist` is missing on disk, the target RID is unrecognized, or the file copy itself failed. Verify the xcframework is well-formed (`plutil -p Library.xcframework/Info.plist`) and contains a slice for the platform you target. This is **not** a wrapper-compilation failure — that's `SWIFTBIND051`. |
| `SWIFTBIND051` | No usable Swift wrapper was produced | Either wrapper compilation failed, or it compiled and the generated C# could not be reconciled against the symbols that survived (look for `SWIFTBIND057` earlier in the log). Constructors, destroy, and async wrappers are unavailable — members that depend on them throw `DllNotFoundException` at runtime. Fix the underlying wrapper error (see [Swift Wrapper Compilation Failures](#swift-wrapper-compilation-failures)). `<SwiftWrapperRequired>false</SwiftWrapperRequired>` downgrades this to a warning — for triage only, [see below](#using-swiftwrapperrequiredfalse-to-triage-not-to-ship). |
| `SWIFTBIND052` | SwiftUI bridge compilation failed | Bridge `.swift` files were generated but couldn't be compiled (or the bridge produced only one platform slice). **Error by default** — the generated session types would ship with no native behind them and throw `DllNotFoundException` at runtime. The main bindings are unaffected. Check for missing dependency frameworks. To ship without the bridge, set `<SwiftBridgeRequired>false</SwiftBridgeRequired>` (triage, not a shipping config). |
| `SWIFTBIND056` | Explicitly requested wrapper architecture not produced | You set `<SwiftTargetArchitectures>` and at least one requested architecture failed to build and was not folded into the fat wrapper. **Always an error** — `SwiftWrapperRequired=false` does not downgrade it, because shipping a narrower wrapper than you asked for silently drops that architecture at the consumer's RID. Resolve the per-architecture compile failure (a `swiftc` timeout on a contended machine is relieved by raising `<SwiftWrapperCompileTimeoutSeconds>`), or set `<SwiftTargetArchitectures>auto</SwiftTargetArchitectures>` to allow a best-effort degrade. |
| `SWIFTBIND057` | Stripped wrapper symbol could not be rewritten into a throwing stub | A generated member calls a wrapper symbol that wrapper compilation stripped, and its shape couldn't be rewritten safely. Shipping it would throw `EntryPointNotFoundException` on first use, so generation fails instead. This is a generator defect — [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the xcframework. Surfaces to the build as `SWIFTBIND051`. |
| `SWIFTBIND074` | Pure-ObjC pack is missing its native resource bundle | A pure Objective-C binding packs its xcframework as `lib/<tfm>/{Assembly}.resources[.zip]`, not under `native/<tfm>/`. Pack fails if that file is missing. Verify the project is configured as a binding project and that `{Assembly}.resources[.zip]` was produced next to the DLL. |
| `SWIFTBIND055` | Xcode toolchain unverified or out of the tested range | The active Xcode version couldn't be determined (no queryable Xcode / unparseable banner), or its major version is below the supported floor (26) or above the tested ceiling (27). The bindings may still work but aren't verified on this toolchain — install a supported Xcode. `--strict-inputs` fails closed **only** when a recognized version is out of range; a toolchain that simply can't be queried stays a warning ("couldn't verify" isn't "verified out of range"). |
| `SWIFTBIND060` | Dependency detected but xcframework not found | Use `--framework-dependency` (CLI) or `<SwiftFrameworkDependency>` (SDK) to provide the dependency xcframework. |
| `SWIFTBIND061` | Reverse-dispatch receiver degraded to a fail-fast stub | A generated reverse-dispatch receiver could not be filled and was rewritten to throw. **Not** the skipped-members warning — that moved to `SWIFTBIND066` in 0.19.0. Update any `NoWarn` that used to target `061` for skip noise. |
| `SWIFTBIND062` | SDK generate hook not wired | The SDK's MSBuild generate hook didn't run before compilation — broken target wiring rather than a binding problem. Ensure the consuming project uses a matching `SwiftBindings.Sdk` / Apple workload version; [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) if it persists. |
| `SWIFTBIND063` | SDK resolve hook not wired | The binding-resolve hook didn't run. Same cause and remediation as `SWIFTBIND062`. |
| `SWIFTBIND064` | Runtime embed / metadata-import hook missing | The `SwiftBindings.Runtime` native embed wasn't stamped because the metadata-import hook didn't run. Left unfixed this surfaces only as a missing native runtime (or an App Store rejection); the hook now fails the build instead. Use a matching SDK/workload version. |
| `SWIFTBIND065` | Apple-framework generate hook not wired | The Apple-framework generate hook didn't run. Same cause and remediation as `SWIFTBIND062`. |
| `SWIFTBIND066` | Members were skipped during binding generation | Pack-time warning: N of M members were not emitted. Read `binding-report.json` for reasons. Used to be `SWIFTBIND061` — update `NoWarn` filters. |
| `SWIFTBIND070` | Module database not found | Check path in `--module-database` or `ModuleDatabasePath` metadata. |
| `SWIFTBIND071` | Module database targets current module (info-level) | Informational only — the generator automatically skips a module database that targets the current module. No action needed. |
| `SWIFTBIND072` | Invalid module database XML | Verify XML validity; regenerate by building the dependency project. |
| `SWIFTBIND073` | Module database path doesn't exist (SDK), or dependency ABI parse failure (CLI) | **SDK**: Build dependency project first, or remove `ModuleDatabasePath` metadata. **CLI**: An explicit `--framework-dependency` xcframework could not be parsed — verify the xcframework is valid and was built with `BUILD_LIBRARY_FOR_DISTRIBUTION=YES`. |
| `SWIFTBIND080` | Cross-module dependency detected, no sibling project found | Add a `<ProjectReference>` to the dependency binding project, or use `<SwiftFrameworkDependency>` with `PackageId`/`PackageVersion` for NuGet. The warning message includes both options with concrete paths. |
| `SWIFTBIND081` | `SwiftFrameworkDependency` declared with no managed reference | `<SwiftFrameworkDependency>` resolves the dependency's xcframework for **native** generation only. It does not add the dependency's C# assembly to this project's build, so any generated member that uses one of its types fails with `CS0246`. Add the matching `<PackageReference>` (NuGet) or `<ProjectReference>` (local source) alongside it. If the dependency is genuinely native-only and none of its types appear in the generated C#, mark the item `NativeOnly="true"` to opt out. For a **static** dependency, removing `PackageId` and `PackageVersion` (or setting `NativeOnly="true"`) is the usual fix because the wrapper already carries its code, and referencing a package that ships the same library gives the app a second copy (`SWIFTBIND147`). |
| `SWIFTBIND146` | Static library in a non-SwiftBindings `ProjectReference` | A `<ProjectReference>` to a non-SwiftBindings project (such as a classic Objective-C binding) has an xcframework in its directory that is static or mixes static and dynamic slices. Its code is linked into the wrapper only when declared as a `<SwiftFrameworkDependency>`. For a static xcframework, add `<SwiftFrameworkDependency Include="..." />` (with `ForceLoad="true"` if it is a library-type xcframework whose components register from static initializers) and remove the `ProjectReference` unless your API uses its managed types. For a mixed static and dynamic xcframework, declare it with the shipping package's `PackageId` and `PackageVersion` and keep the reference (which duplicates its static slices in the app), or use an all-dynamic build. |
| `SWIFTBIND147` | Static dependency shipped twice (warning) | A static `<SwiftFrameworkDependency>` is linked into the wrapper, and a `NativeReference` or referenced assembly (such as a classic Objective-C binding) ships a library with the same name into the app. If it is the same library, two copies cause duplicate Objective-C class definitions and separate static state. Remove that reference unless your API uses its types. If it does, use a dynamic build of the library. |
| `SWIFTBIND148` | `SwiftFrameworkDependency` path does not exist | Check the path in `Include`. If another project downloads or builds the xcframework, add a `<ProjectReference>` to that project with `ReferenceOutputAssembly="false"` so it is built first. If the reference is already there, check the build output for errors from that project. See [Customization — Downloading an xcframework during the build](Customization#downloading-an-xcframework-during-the-build). |
| `SWIFTBIND090` | Internal validation: incompatible parameter(s) | Internal validation detected an issue with the generated binding for this method (incompatible parameter types). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND091` | Internal validation: incompatible return type | Internal validation detected an issue with the generated binding for this method (incompatible return type). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND092` | Internal validation: cross-module reference mismatch | Internal validation detected an issue with the generated binding for this method (cross-module reference mismatch). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND093` | Internal validation: incorrect library target | Internal validation detected an issue with the generated binding for this method (incorrect library target). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND094` | Internal validation: calling convention mismatch | Internal validation detected an issue with the generated binding for this method (calling convention mismatch). This method may not work correctly at runtime. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your xcframework. |
| `SWIFTBIND095` | ABI contract validation failed | One or more generated P/Invokes bind a native symbol in a way that compiles but is wrong at the call boundary. Generation **fails** rather than writing a binding that breaks on first use. Always a generator defect — [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the xcframework; the message lists each violation. |
| `SWIFTBIND100` | `<SwiftPackage>` used (not yet available) | SPM support is planned. Build your SPM package into an xcframework first, then use `<SwiftFramework>`. |
| `SWIFTBIND133` | A packed binding would be refused by consuming apps | The SDK checks the package produced by `dotnet pack` or `SwiftBindingsMergePackages` the same way a consuming app's build checks a binding (`SWIFTBIND132`) and fails if an app would refuse it. The message names the assembly or native framework that failed. If it says the task assembly is missing, restore `SwiftBindings.Sdk` again. Otherwise, rebuild the binding with the current SDK from a clean `bin/` and `obj/`, and pack again. |
| `SWIFTBIND137` | Apple-framework copy labeled for another SDK | The package folder's platform version must match the major version of the SDK used to generate the binding, and cannot be newer. On .NET 10 + Xcode 27.2, use `net10.0-<platform>27.2` instead of the versionless TFM. See [Publishing — One package for every toolchain](Publishing#one-package-for-every-toolchain). |
| `SWIFTBIND138` | Package layout or merge refused | During pack, the consumer targets reference native frameworks outside their own copy's `native/<tfm>/` folder. During merge (`SwiftBindingsMergePackages`), the contributions don't match as a single package, or a newer copy drops or changes something an older copy provides. The error message specifies what failed. See [Publishing — Merge the contributions](Publishing#2-merge-the-contributions). |
| `SWIFTBIND140` | Merged package path too long for Windows | Warning. An entry in the merged package exceeds the path length supported by Visual Studio restore on Windows. The message lists the longest entry and the longest Windows user-profile name that still fits. Using a shorter package ID shortens every path. Otherwise, this warning affects only consumers restoring with Visual Studio on Windows. Set `SwiftBindingsMergeRequireWindowsPathBudget=true` to make it an error. |

### Error Categories

**Discovery (SWIFTBIND001-003, SWIFTBIND006):** The SDK couldn't find a valid xcframework to bind, or the project sets an incompatible binding property (`SWIFTBIND006`). These occur at the start of the build before any generation happens.

**Platform (SWIFTBIND010-011):** `SWIFTBIND010`: Only Apple platform TFMs on .NET 10 or .NET 11 are supported — the project must target `net10.0-ios`, `net10.0-macos`, `net10.0-maccatalyst`, `net10.0-tvos`, or the matching `net11.0-*` target. `SWIFTBIND011`: The consuming project's `SupportedOSPlatformVersion` is lower than the library's minimum — update it to the version shown in the warning.

**Metadata (SWIFTBIND020-021):** Version information couldn't be extracted from the xcframework. These are warnings for `dotnet pack` — they don't affect binding generation.

**Pack TFM (SWIFTBIND035):** NuGet pack requires a version-qualified Apple TFM (e.g., `net10.0-ios26.2`) so it can place files under `buildTransitive/{tfm}/`. Install the matching platform workload or specify a versioned `<TargetFramework>` explicitly. This is a hard error at pack time, not a warning.

**Dependencies (SWIFTBIND040, SWIFTBIND060, SWIFTBIND070-073, SWIFTBIND080-081, SWIFTBIND146-148):** A dependency framework or static library is missing, lacks required pack-time metadata (`SWIFTBIND040`), was declared without a matching managed reference (`SWIFTBIND081`), or has a static linking conflict (`SWIFTBIND146-147`). These are the most common errors for multi-framework projects. See [Framework Dependencies](#no-such-module-in-swift-wrapper) below.

**Wrapper Compilation (SWIFTBIND051, SWIFTBIND052, SWIFTBIND056, SWIFTBIND057):** The Swift wrapper or SwiftUI bridge library couldn't be produced. `SWIFTBIND051` is the general "no usable wrapper" gate and is the one `<SwiftWrapperRequired>false</SwiftWrapperRequired>` downgrades to a warning — without a wrapper, constructors, destroy, and async members throw `DllNotFoundException`, but direct P/Invokes still work. Two are **not** downgradable: `SWIFTBIND056` (an architecture you explicitly requested via `<SwiftTargetArchitectures>` didn't build) and `SWIFTBIND057` (a generator-side reconciliation defect, which then surfaces as `SWIFTBIND051`). Bridge failures (`SWIFTBIND052`) are an **error by default** (`SwiftBridgeRequired=true`) because the generated session types would ship with no native behind them; set `<SwiftBridgeRequired>false</SwiftBridgeRequired>` to demote to a warning. `SWIFTBIND050` is *not* in this family — it's xcframework slicing.

**NuGet Pack (SWIFTBIND030-031):** Pack validation failures. Ensure both device and simulator slices are compiled before packing.

**ABI Contract (SWIFTBIND090-096):** Internal consistency checks on generated P/Invoke signatures. `SWIFTBIND090-094` are per-method warnings; `SWIFTBIND095` fails generation outright when a P/Invoke would compile but be wrong at the call boundary, and `SWIFTBIND096` fails closed when the generator's own two validation paths disagree. All are rare and all indicate the generator produced (or nearly produced) a binding that would not work correctly at runtime. If you see one, [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the xcframework and generated output.

**Input fidelity (SWIFTBIND023, SWIFTBIND055, SWIFTBIND027):** `SWIFTBIND023` (existential degraded to `object`) is an emission-time warning and is **not** escalated by `--strict-inputs`. That flag fails closed only on **input-resolution** degradations — among others a device→simulator slice fallback, a missing swiftinterface, an ABI-JSON fallback, `.tbd` ambiguity, ABI format-version mismatch, unrecognized ABI node kinds, a degraded auto-detected dependency, or a *recognized* Xcode major outside the tested range — which surface as `SWIFTBIND027`. A `SWIFTBIND055` raised only because no Xcode could be queried stays a warning even under `--strict-inputs` ("couldn't verify" isn't "verified out of range").

**Build integration (SWIFTBIND062-065):** The SDK's MSBuild hooks (generate, resolve, metadata-import, Apple-framework generate) didn't run — broken target wiring rather than a binding defect. They previously failed silently; the SDK now fails the build loudly. Ensure the consuming project uses a matching `SwiftBindings.Sdk` and Apple-platform workload version.

---

## App Build Errors

These come from `SwiftBindings.Runtime`'s build targets in the **app** that consumes a binding, not from the binding project.

| Code | Message | Fix |
|------|---------|-----|
| `SWIFTBIND124` | Runtime engine unresolved | The app's Apple workload didn't resolve `UseMonoRuntime` before runtime configuration was generated. Build through the normal workload entry points (`dotnet build` / `dotnet publish` on the app project). |
| `SWIFTBIND125` | `UseMonoRuntime=true` on a .NET 11 Apple app | .NET 11 Apple apps run on CoreCLR (or NativeAOT); Mono is not available (`NETSDK1242`). Remove `UseMonoRuntime`, or keep the app on .NET 10 if it needs Mono. |
| `SWIFTBIND126` | Runtime engine conflict | The app's settings select contradicting engines, for example NativeAOT and Mono at once, or `PublishAot` that the workload did not turn into a NativeAOT publish. Use `dotnet publish` with `PublishAot` for NativeAOT and a plain build otherwise. |
| `SWIFTBIND127` | Manually supplied engine switches | Remove any `Swift.Runtime.Engine.*` `RuntimeHostConfigurationOption` items from the app. The runtime sets them from the resolved build. |
| `SWIFTBIND132` | A referenced binding was refused | See [below](#swiftbind132-a-referenced-binding-was-refused). |
| `SWIFTBIND136` | A binding package's copies don't match | The build resolved the binding assembly from one copy of the package and its consumer targets from another, or the selected copy is missing its consumer targets. Restore again. If it persists, the package is malformed: repack it with the current SDK, or merge it with `SwiftBindingsMergePackages`. See [Publishing — How an app picks its copy](Publishing#3-how-an-app-picks-its-copy). Before 11.1.3, the check could also name a non-SwiftBindings package, such as `Microsoft.Maui.Core`. Update to a binding packed with 11.1.3 or later, or add a `PackageReference` to `SwiftBindings.Runtime` 11.1.3 or later in the app. |
| `SWIFTBIND139` | The app uses an older copy of a binding package | Build message (not an error). The package has no copy for this app's .NET version or platform SDK, so the app uses the nearest older copy along with its API and native frameworks. Use a package version that includes a copy for this toolchain. Set `SwiftBindingsRequireExactCopy=true` to make this an error. |
| `SWIFTBIND144` | A referenced binding won't load on this runtime | The binding was generated by a `SwiftBindings.Sdk` minor version that doesn't match the resolved `SwiftBindings.Runtime`, so loading it would throw `SwiftRuntimeContractMismatchException` at launch. `SWIFTBIND144` also refuses binding packages from unversioned builds, including every `SwiftBindings.Apple` package published before 11.0.0. Class libraries that reference the runtime get this error too. The message names the assembly, its package, and the versions involved. Use a binding package built with the same `SwiftBindings.Sdk` minor version as the runtime, or rebuild the binding. If the message names `SwiftBindings.Apple`, remove your explicit reference (the SDK and the packages that need it bring in the matching version), or update `SwiftBindings.Apple` to the version released with your SDK (27.2.2 for 11.1.3 and 11.1.4). See [Version Coexistence](Version-Coexistence#build-time-supported-window-check). |

### SWIFTBIND132: a referenced binding was refused

Mono and the .NET 11 CoreCLR interpreter mishandle some Swift-convention calls that NativeAOT and the JIT handle. A binding generated by 11.0.0 records how each of its Swift calls is made and routes the risky ones through native bridges. Before the app compiles, `SwiftBindings.Runtime` reads that record from every binding the app references (package, project and plain references, direct or transitive) and refuses a binding it can't show is safe on this app's engine:

- it has no record and makes Swift calls other than simple primitive ones (typically a binding built before 11.0.0);
- its record doesn't match its code, or its native library doesn't carry the bridges the record describes;
- its record shows a call that breaks the rules for this engine.

The check runs in iOS, tvOS and Mac Catalyst apps on Mono (.NET 10 simulator, Catalyst and device Mono AOT builds) and on .NET 11 CoreCLR (Debug and Release). A NativeAOT publish, a macOS app, a library and a design-time build are not checked. Results are cached under `obj/`.

The message names the assembly and its package, what was wrong, the engine of this build and a remedy. **Fix:** update the package to a version built with 11.0.0, or regenerate the binding with the current SDK. To accept the risk for one package, downgrade its error to a warning in the app:

```xml
<ItemGroup>
  <SwiftBindingsTransitionSuppress Include="Acme.Legacy" />
</ItemGroup>
```

For a project or plain reference, name its assembly. There is no switch that turns the check off.

### `SwiftTransitionUnsupportedException` at run time

A member whose Swift call couldn't be routed through a bridge refuses on Mono and the CoreCLR interpreter by throwing `SwiftTransitionUnsupportedException`, a `PlatformNotSupportedException`, before any native code runs. The same member works on NativeAOT and on macOS. The binding's build lists such members as `SWIFTBIND130` warnings, with a `SWIFTBIND131` summary. If you need one of them in a Debug build on .NET 11, or on Mono with .NET 10, [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the member and the binding report.

### Harmless build warnings

| Warning | Cause | What to do |
|---------|-------|------------|
| `MT7155` naming `Swift/<Framework>Database.xml`, or `CA1416` in a self-built Apple binding's generated code naming `watchos` | Both the binding and `SwiftBindings.Runtime` ship the same type-database resource; the generated code carries a watchOS availability a .NET project cannot target | Harmless: the app bundle gets one copy and no API is affected. No action needed |

---

## Generator Errors

These come from the generator itself rather than the MSBuild targets — some as exceptions during xcframework analysis, some as fail-closed gates that stop generation instead of publishing a binding that would be wrong. Each one also lands in `binding-failure-report.json` as the run's `Outcome.ReasonCode`.

| Code | Message | Fix |
|------|---------|-----|
| `SWIFTBIND101` | Static xcframework detected | Rebuild the framework as a dynamic library (`MACH_O_TYPE = mh_dylib`). [Details below.](#swiftbind101-static-xcframework-detected) |
| `SWIFTBIND102` | No Swift module found | This may be an ObjC framework (auto-detected) or a Swift framework without library evolution. [Details below.](#swiftbind102-no-swift-module-found) |
| `SWIFTBIND103` | swift-frontend failed to extract ABI | Ensure Xcode is installed and up to date. Check `xcode-select -p`. [Details below.](#swiftbind103-swift-frontend-failed) |
| `SWIFTBIND109` | ObjC header parse failed | The ObjC surface of the framework couldn't be parsed by clang. The message names the specific cause: a header the umbrella imports isn't present, a module it imports can't be resolved, the header doesn't compile for the target platform (an identifier that only exists on another platform), or a generic clang error. Verify the xcframework ships every header its umbrella header imports, and that you're generating for a platform the framework actually supports. |
| `SWIFTBIND119` | Compile-import graph not provably closed | A module the input imports could not be located, so the generator can't prove it has everything needed to parse the framework. It fails **before** parsing rather than producing a silently narrowed binding. The diagnostics above it name the missing module, its importer, and the search roots — supply that framework via `<SwiftFrameworkDependency>` (SDK) or `--framework-dependency` (CLI). |
| `SWIFTBIND120` | Ingestion withdrawal closure unprovable | A type was quarantined during ingestion and the generator could not prove it had withdrawn everything that reaches it. Failing closed here is deliberate: an incomplete withdrawal would leave dangling references in the emitted C#. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the xcframework. |
| `SWIFTBIND121` | Parse ledger unbalanced | A declaration was lost during parsing with no recorded disposition — it is neither bound nor accounted for as skipped. Always a generator defect; [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues). |
| `SWIFTBIND145` | Member skipped due to a generator error | Usually a warning. The generator checks that each C# P/Invoke and the Swift `@_cdecl` wrapper it calls agree on how every argument and return value are passed. If the two sides disagree, the member would pass wrong values to Swift, so the generator skips it, lists it in `binding-report.json`, and builds the rest of the binding. The same code is used when the generator cannot process a declaration and drops it. If skipping a member cannot resolve the mismatch, generation fails with this error. Either way, it is a generator bug, so [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the xcframework and the full message. |

Three more codes in this range are fail-closed integrity gates that can only fire on a generator defect — each fails the module rather than shipping a binding that would break at the call boundary. If you hit one, [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the xcframework: `SWIFTBIND108` (a generated P/Invoke references a wrapper symbol the wrapper doesn't define), `SWIFTBIND110` (the emitter threw while lowering a declaration and still faulted after re-emitting without it), and `SWIFTBIND122` (an emitted source file references a protocol proxy that was never generated).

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

**Where to read the error.** You do not need to raise verbosity: when the wrapper compile fails, the generator echoes a filtered preview of the `swiftc` output (compiler `error:` lines plus undefined-symbol and linker lines) at normal verbosity, so the real failure surfaces even when hundreds of warnings precede it. The preview is capped, so for the complete `swiftc` stderr read the side-file the compile writes next to the wrapper binary it was building — same path with `.swiftc-stderr.txt` appended, one per architecture slice.

**One failing member no longer has to sink the whole wrapper.** In standalone `--xcframework` generation the generator drives the wrapper compile *and* the emitted-C# compile to a joint fixed point: it attributes each compile failure to the individual members responsible, withdraws just those, and re-emits until both sides compile clean. So a library with a handful of un-wrappable members can still yield a binding minus those members, reported as skips, rather than no wrapper at all. Withdrawals are logged (`SWIFTBIND112`) and land in `binding-report.json`. The MSBuild SDK compiles the wrapper in a separate pass, so this loop does not run there — an SDK build reports the wrapper outcome through `SWIFTBIND051` / `SWIFTBIND056` instead.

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

### Verify-recover diagnostics

These come from the joint wrapper + C# fixed-point loop described above, so they appear only in standalone `--xcframework` generation — not in an MSBuild SDK build.

| Code | Level | Meaning | What to do |
|------|-------|---------|------------|
| `SWIFTBIND111` | Error | The loop could not reach a clean compile | Generation fails rather than shipping an unproven binding. `Diagnostics[]` and `AttributedUnits[]` in `binding-failure-report.json` name the blocker — most often an unresolved dependency framework. |
| `SWIFTBIND112` | Warning | *N* leaf/accessor members were withdrawn over *N* rounds to reach a clean compile | Expected on libraries containing unsupported shapes. Look the members up in `binding-report.json` to see exactly what you lost. |
| `SWIFTBIND113` | Error | The generated C# does not compile | Generation fails rather than shipping a binding whose consumer build breaks; the message lists the first 20 compiler errors. Usually a missing managed reference for a dependency (see `SWIFTBIND081`) or a .NET type that doesn't exist (see [Build Errors in Generated Code](#build-errors-in-generated-code)). `--no-verify-csharp` skips the gate when you compile the binding downstream anyway. |
| `SWIFTBIND116` | Error | The module settled with no wrapper surface and nothing usable to call | An empty shell isn't published. The failure report's reason says which — typically every member reached an unsupported type. |
| `SWIFTBIND117` | Warning | Some of those withdrawals were isolated by bisection rather than attributed to a symbol | Lower-confidence attribution; the report caps these at Medium confidence. Worth reviewing if a member you expected is missing. |
| `SWIFTBIND118` | Info | The C# verification cache was hit and the prior verdict reused instead of re-running the build | Informational only. |

Two further codes are generator-internal: `SWIFTBIND114` (C# verification was inconclusive — it passes through to the final publication gate if nothing had been withdrawn, and otherwise fails the module closed rather than ship a reduced binding on an unproven compile) and `SWIFTBIND115` (the loop settled the wrapper yet a stripped symbol remained). If you hit either, [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with the xcframework.

### Using `SwiftWrapperRequired=false` to *triage*, not to ship

When no usable wrapper is produced, the build stops with `SWIFTBIND051`. Setting `<SwiftWrapperRequired>false</SwiftWrapperRequired>` downgrades that hard error to a warning so the build completes with the C# bindings and **no wrapper library**. Treat this strictly as an **exploration / triage aid** — a way to get a running app so you can see *which* members actually depend on the wrapper — and **never as a shipping configuration**. A binding shipped with `false` silently omits its wrapper-carried surface from every consumer.

It does not downgrade everything. `SWIFTBIND056` — an architecture you explicitly requested through `<SwiftTargetArchitectures>` failed to build — stays an error regardless, because a wrapper narrower than the one you asked for would fail at the consumer's RID.

What actually happens with the flag on:

- **The native carrier self-heals — nothing vanishes from packaging.** The generated consumer `.targets` reference the original source xcframework under a *wrapper-absent fallback* guard, so when no wrapper is produced the source native library stays the runtime carrier. You do not lose the source library, only the wrapper's added symbols.
- **Only the wrapper's own P/Invokes fail.** The wrapper library carries the generated thunk symbols — the `SBW_…` (C calling convention) and `SBSW_…` (Swift calling convention) entry points that back **constructors, `deinit`/destroy, and async methods** (and a few other wrapper-carried features). With no wrapper library on disk, calling one of those members throws `DllNotFoundException` at runtime. Every **direct** P/Invoke into the source dylib (most plain methods, property accessors, and free functions) still resolves and works.

So the flag turns a whole-build failure into a precise runtime signal: build with it on, run the app, and each `DllNotFoundException` names a member that genuinely needs the wrapper. Use that map to decide what to fix.

**The real fix is to make the wrapper compile** — resolve the "No such module" dependency or the `@usableFromInline internal` type reference above, reading the `swiftc` error preview in the build output (and the `.swiftc-stderr.txt` side-file for the untruncated version). If the log instead shows `SWIFTBIND057`, the wrapper compiled and the generated C# couldn't be reconciled against the symbols that survived it; that's a generator defect, so file an issue rather than chasing your Swift sources. Once the wrapper compiles, set `SwiftWrapperRequired` back to `true` (the default) before packing or committing, so a future wrapper regression fails the build instead of silently dropping API.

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

If the type *is* bound — by a sibling binding you already declared as a `<SwiftFrameworkDependency>` — the problem is the **managed** side, not the native one: that item resolves the dependency's xcframework for generation but doesn't put its C# assembly on this compile. Add the matching `<PackageReference>` or `<ProjectReference>`. The SDK now catches this up front as `SWIFTBIND081`.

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

**Fix:** Do **not** pass `-p:EnableDefaultCompileItems=false` on the command line — that property is global and breaks `Swift.Runtime`, which relies on default Compile items. The generated `.csproj` already sets `<EnableDefaultCompileItems>false</EnableDefaultCompileItems>` locally. If you still see CS2002, you are building an older generated project that predates that pin — regenerate, or add the property **inside** that project's `<PropertyGroup>`, not on the `dotnet build` command line.

This does not apply when using the MSBuild SDK (`SwiftBindings.Sdk`), which handles compile items automatically.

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

- The generator first tries **native thunks** (`CallConvCdecl`, ARM64 and SysV AMD64) for synchronous, non-generic methods with blittable signatures
- When thunks aren't eligible, it falls back to **@_cdecl Swift wrappers** (`CallConvCdecl`) — handling async, generic, closure, and non-blittable patterns
- A small number of methods that can't receive either mechanism use **direct `CallConvSwift`** and are annotated with `[Obsolete(DiagnosticId = "SB0001")]` warnings

Across validated libraries, the great majority of P/Invokes route through `CallConvCdecl`.

The shared native runtime gets the same treatment for the hot paths bindings depend on. `SwiftBindings.Runtime` ships its native code as `SwiftBindingsRuntime.xcframework` (embedded as `Frameworks/SwiftBindingsRuntime.framework` — [see below](#dllnotfoundexception-unable-to-load-shared-library-swiftbindingsruntime)), and the entry points the managed runtime calls into it go through `@_cdecl` rather than `CallConvSwift`:

- **Swift `String`** — create, count, UTF-8 conversion, destroy, and metadata
- **ARC and value witnesses** — retain/release (including bulk) and value-witness destroy
- **Existential metadata** — `swift_getExistentialTypeMetadata` reached through a `@_cdecl` wrapper
- **Common Apple value types** — metadata for `CGPoint`, `CGRect`, `CGSize`, `UUID`, `Date`, `Decimal`, `Measurement`, and the SIMD types
- **Closure contexts and concurrency startup**

**This issue does not affect NativeAOT** (device builds). NativeAOT fully supports `CallConvSwift`. See [NativeAOT Deployment](NativeAOT-Deployment).

### `DllNotFoundException: Unable to load shared library 'SwiftBindingsRuntime'`

The runtime helpers require the `SwiftBindingsRuntime` native library in the app bundle. As of 0.15.0 this ships as a signed **`SwiftBindingsRuntime.xcframework`** inside the `SwiftBindings.Runtime` NuGet package — the .NET Apple workload embeds and re-signs it as `Frameworks/SwiftBindingsRuntime.framework`, rather than the loose `libSwiftBindingsRuntime.dylib` earlier versions shipped (which App Store review rejects — see [the App Store packaging note](#app-store-the-swiftsupport-folder-is-missing-itms-90426) below). It is included automatically when the package is referenced.

**Fix:** Verify that your app references the `SwiftBindings.Runtime` NuGet package (binding packages include it as a transitive dependency). If the package is referenced but the framework is still missing, try a clean rebuild (`dotnet clean && dotnet build`).

### `InvalidProgramException: Cannot use non-blittable types with Swift calling convention`

.NET's `CallConvSwift` requires all P/Invoke parameters to be blittable. This affects `SwiftOptional<T>`, `SafeHandle`, and managed strings.

**Fix:** The generator handles this automatically via wrapper functions. If you see this at runtime, it's likely an edge case — file an issue.

### `SwiftBindingUnavailableException` on a member that exists

```
Swift.Runtime.SwiftBindingUnavailableException: The Swift binding for 'MyType.DoWork' is unavailable
and cannot be called: its Swift wrapper symbol '…' was stripped during wrapper compilation.
```

The member was emitted so its containing type still compiles and satisfies the interface it declares, but it has no native implementation behind it. Removing it would have broken the conformance (`CS0535`), so it is kept as an honest throwing stub instead of a member that silently returns a wrong value. The exception carries the `Member` and `Reason`.

**Fix:** `binding-report.json` lists every degraded member. Reach the functionality another way — a different overload, or a Swift wrapper that exposes it through a supported shape — and file an issue if it blocks a critical API.

### `ObjectDisposedException` on Swift object access

A Swift object was accessed after its `Dispose()` was called (or after GC collection).

**Fix:** Ensure you maintain a reference to Swift objects for as long as you need them. Use `using` statements for deterministic cleanup.

### The app terminates with "Swift called …, which … overrides, after that C# object was garbage-collected"

Your C# subclass of a Swift class overrides a member that Swift calls, and the object was garbage-collected without being disposed while Swift still held it. Swift then called the override. The binding stops the app with this message rather than quietly running Swift's own implementation in place of your override. The message names the member and your class.

**Fix:** Keep a reference to the object for as long as Swift may call it, for example in a field. If your code hands the object to Swift and keeps no reference of its own, call `SwiftOverrides.KeepAliveUntilDisposed(obj)` and call `obj.Dispose()` when Swift no longer needs it. After `Dispose()`, Swift's calls run Swift's own implementation. See [How Bindings Map — Subclassing a Swift class](How-Bindings-Map#subclassing-a-swift-class).

### A delegate stopped receiving callbacks

Callbacks arrived for a while and then stopped, or never arrived at all, and nothing threw. Check whether the Swift property you assigned to is `weak` — nearly every Apple delegate property is. Swift takes no reference on what you assign there, so if your app holds no reference of its own, the implementation is collected and the Swift slot reads back as `nil`.

**Fix:** Hold the implementation in a field on the owning view controller, view model, or service, not a local. If the object was already collected and Swift called anyway, the runtime writes a `System.Diagnostics.Trace` line and raises `Swift.Runtime.ProxyDegradation.ImplCollected` the first time it happens — subscribe to that event to confirm the diagnosis. Full details in [Ownership](Ownership#delegates-in-weak-swift-properties).

### `PlatformNotSupportedException` when using an OS-gated API

A binding for an API that Swift marks available only above the device's running OS version now throws a **catchable** `PlatformNotSupportedException` the first time you touch it on an older OS — instead of aborting the process with an uncatchable native trap during eager metadata or type-registration work.

**Fix:** Guard the call behind a runtime OS check. The generated member also carries `[SupportedOSPlatform]`, so the `CA1416` analyzer flags the unguarded call at build time.

```csharp
if (OperatingSystem.IsIOSVersionAtLeast(17))
{
    // call the iOS 17+ API
}
```

Since **0.19.4** this also covers protocol-proxy members whose own availability floor is above their protocol's — a requirement Swift added to a protocol in a later OS version. Such a call used to go through if you suppressed `CA1416`; it now refuses at the boundary, matching Swift's own rule that a requirement introduced after its protocol is callable only above its own floor. The same fix applies: guard the call, or raise the app's minimum OS version.

---

## App Store Submission

### App Store: "The SwiftSupport folder is missing" (ITMS-90426)

A binding-based app could be rejected at submission with `ITMS-90426` (also seen as `ITMS-90429` / `ITMS-90171`, "The SwiftSupport folder is missing") when the native runtime shipped as a loose `libSwiftBindingsRuntime.dylib` in the app's `Frameworks/`, which App Store review forbids (Apple TN2435).

**Fix:** Update to `SwiftBindings.Runtime` 0.15.0 or later. The native runtime now ships as a signed `SwiftBindingsRuntime.xcframework`, which the .NET Apple workload embeds and re-signs as `Frameworks/SwiftBindingsRuntime.framework` through a single `NativeReference` — so a submitted `.ipa` carries a properly signed framework and no loose dylib. A stable-ABI, min-iOS-15 app links the OS-resident Swift in `/usr/lib/swift` and needs no top-level `SwiftSupport/` folder. See [Publishing](Publishing#app-store-submission-and-native-packaging) for the full packaging story.

### App Store: malformed framework bundle on macOS / Mac Catalyst (ITMS-90291 / ITMS-90292)

A **macOS or Mac Catalyst** app was rejected at upload with `ITMS-90291` / `ITMS-90292` ("Malformed Framework") naming a framework under `Contents/Frameworks/` — `SwiftBindingsRuntime.framework`, an Apple supplement, or a binding's wrapper. The framework was in the shallow layout that is required on iOS but that Mac App Store validation rejects; on the Mac side Apple wants the versioned `Versions/A/…` layout with symlinks at the root. The app itself ran fine, because dyld accepts either shape.

**Fix:** Update `SwiftBindings.Runtime` to **0.19.1 or later** in the *app* and rebuild. The runtime now rewrites every embedded framework to the versioned layout before the bundle is signed. Binding packages do not need to be re-published — the step arrives through the runtime dependency they already carry. If your app pins the runtime version explicitly, raise the pin; if not, `dotnet restore --force-evaluate` after updating the binding package is enough. Do **not** hand-repair the frameworks in the built `.app` — editing a sealed bundle invalidates its signature. See [Publishing](Publishing#macos-and-mac-catalyst-embedded-frameworks-are-rewritten-to-the-versioned-layout).

### `SWIFTBIND082`: Mac framework-anatomy step did not run

The build embedded frameworks into a macOS / Mac Catalyst app bundle, but the step that rewrites them to the versioned layout never ran, so the bundle may still carry the shallow shape the store rejects. The step anchors to the .NET Apple workload's `_PostProcessAppBundle` and `Codesign` targets; the error means those anchors did not resolve in this build — most likely a newer workload renamed them.

**Fix:** Check that `SwiftBindings.Runtime` (or the SDK, for apps that disable the implicit runtime reference) is current, then [file an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) with your .NET SDK and workload versions. Setting `SwiftBindingsDeepenMacFrameworks=false` silences the error but ships the wrong anatomy; use it only to unblock a local build that will not be submitted. See [Customization — `SwiftBindingsDeepenMacFrameworks`](Customization#swiftbindingsdeepenmacframeworks).

---

## Debugging Generated Bindings

### Where generated files live

**MSBuild SDK mode** (recommended): Generated files are in your project's intermediate output directory:

```
obj/Debug/<tfm>/swift-binding/
├── MyLibrary.cs                         # Module prelude (module initializer, shared helpers)
├── MyLibrary.Types.Foo.cs               # One file per top-level bound type
├── MyLibrary.Types.Bar.cs
├── MyLibrary.api-surface.md             # Human-readable index of the emitted API
├── MyLibrary.Wrapper.swift              # Swift wrapper source (async support, protocol dispatch)
├── MyLibrarySwiftBindings.xcframework/  # Compiled Swift wrapper
├── MyLibrary.SwiftUIBridge.swift        # SwiftUI bridge source (if views detected)
├── MyLibraryBridge.xcframework/         # Compiled SwiftUI bridge (if views detected)
├── binding-report.json                  # What was bound and what was skipped
├── binding-failure-report.json          # Present only after a FAILED generation
├── binding-metadata.props               # Extracted framework metadata
├── MyLibrary.Swift.<Platform>.targets   # Consumer NuGet targets
└── MyLibraryDatabase.xml                # Module database for cross-module resolution
```

Where `<tfm>` is your target framework (e.g., `net10.0-ios`, `net10.0-macos`) and `<Platform>` is the platform suffix (e.g., `iOS`, `macOS`, `MacCatalyst`, `tvOS`).

**CLI mode**: Files are in whatever `-o` output directory you specified.

### Reading the generated code

The emitted C# is split one file per top-level type (`MyLibrary.Types.<TypeName>.cs`), so the file you want is named after the type you're debugging; `MyLibrary.cs` holds only the module-level prelude. For a quick overview of what actually got bound, read **`MyLibrary.api-surface.md`** — it lists the emitted methods, free functions, properties, and subscripts per type. Absence there means the member was not emitted (additive convenience overloads such as `string` for a `URL` parameter are a deliberate exception). The file also ships as the binding package's README.

Each bound method has:

- A `[LibraryImport]` P/Invoke declaration with the mangled Swift symbol name
- A public C# method that marshals arguments, calls the P/Invoke, and marshals the return value
- `[Obsolete("SBxxxx")]` attributes flagging known risks (see [Binding Diagnostic IDs](#binding-diagnostic-ids))

When you hit a runtime error, find the method in its type's generated `.cs` and look at the P/Invoke signature — this tells you exactly what's being passed to Swift and how.

If you have the binding project source, the generated files are in `obj/Debug/net10.0-ios/swift-binding/`. If you only have the NuGet package, you can extract it (`.nupkg` is a zip) and decompile the DLL with [ILSpy](https://github.com/icsharpcode/ILSpy) or JetBrains dotPeek.

---

## Binding Report Analysis

The `binding-report.json` is the most useful diagnostic tool. When a binding doesn't cover an API you need:

1. Open `binding-report.json`
2. Search for the type or member name under `SkippedItems`
3. Read its `Reason`, `Details`, and `RecommendedWorkaround` fields

Keys are PascalCase. Three other parts of the file are worth knowing:

- **`SkipTriage`** rolls every skip up by disposition and by reason. `PublicSurfaceLost` counts the skips that actually cost you callable API (it excludes members that were never public and members recovered another way). `ReviewCount` counts the skips that shouldn't have happened at all — a non-zero `ReviewCount` is worth [reporting](https://github.com/justinwojo/swift-dotnet-bindings/issues). `DegradedConsumeCount` counts positions where a C#-authored conformer silently won't be called back from Swift, which has no compile-time signal — check it even when `ReviewCount` is zero.
- **`RecoveredBy`** on a skipped item names closed generic projections that expose the member anyway. A skip row carrying `RecoveredBy` is **not** a loss — the surface is callable through the projections listed.
- **`ObjectDegradations`** and `UnsupportedCommentDropDetails` record members that were emitted in a narrowed form rather than dropped.

Common skip reasons and what they mean:

The **Disposition** column is the tier the reason rolls up under in `SkipTriage` — `ExpectedNonPublic` (never was public API, nothing lost), `ExpectedStructural` (a structural consequence, not a defect), `KnownLimitation` (a real gap in the generator), `Recovered` (callable through another projection), or `Review` (shouldn't happen — worth reporting).

| Skip Reason | Disposition | What It Means | Typical Action |
|-------------|-------------|---------------|----------------|
| `UnsupportedSignature` | KnownLimitation | A parameter or return type the generator does not yet know how to marshal | Swift wrapper with a simplified signature |
| `UnsupportedType` | KnownLimitation | The type itself isn't bindable | Ensure the type is exported in the module's public ABI |
| `AnyTypeFallback` | KnownLimitation | A type resolved to `Swift.AnyType` because its module wasn't loaded | Add the missing dependency via `<SwiftFrameworkDependency>` or `--framework-dependency` |
| `NetUnavailableType` | KnownLimitation | An auto-bridged Swift type that the .NET Foundation assembly doesn't declare yet (e.g. `Predicate`) | Swift wrapper that exposes the data through a supported type |
| `AbsentFrameworkType` | KnownLimitation | A framework type no .NET binding visible to the generator declares — emitting it would produce a dangling `CS0234` reference | Bind the framework that declares the type. If a binding package you already reference *does* declare it, that's a false absence worth reporting |
| `UnsupportedExistential` | KnownLimitation | `any Protocol` in a parameter or return position the generator can't yet handle | Swift wrapper taking concrete types, or a concrete-type overload |
| `UnsupportedClosure` | KnownLimitation | Closure shape (param count, escaping, throwing, async, generic args) not supported | Reduce to ≤4 primitive/String/class/enum args if possible |
| `GenericTypeCallback` | KnownLimitation | A closure or async member on a generic type | Swift wrapper that avoids closures/async in generic members |
| `NonBlittableCallConvSwift` | KnownLimitation | Method fell back to direct `CallConvSwift` with a non-blittable type | Emitted with `[Obsolete]` `SB0001` — works on device/NativeAOT, may crash on the Mono simulator |
| `SwiftUIConstraint` | KnownLimitation | Generic constraint involving `View` (or another SwiftUI protocol) on a non-View type | SwiftUI types are excluded; bridge through a Swift wrapper |
| `CombineFramework` | KnownLimitation | Combine type in the signature | Swift wrapper converting to async/callback |
| `GenericProtocolConstraint` / `UnsatisfiedGenericConstraint` | KnownLimitation | Protocol (with associated types) or generic constraint the emitter can't satisfy | Swift wrapper with type erasure, or one that constructs the generic internally |
| `UnsupportedAsyncStream` | KnownLimitation | `AsyncSequence` / `AsyncStream` in an unsupported position | Only top-level `IAsyncEnumerable<T>` properties/returns are lowered |
| `AsyncProperty` | KnownLimitation | `async` property | Expose it as an async *method* via a Swift wrapper |
| `ActorIsolatedAsyncStream` | KnownLimitation | `AsyncStream` property on a custom actor | Access it through an actor method instead |
| `ActorIsolatedConstructor` | KnownLimitation | `init` on a custom global-actor-isolated type; the synchronous wrapper can't hop to the executor | Expose a `nonisolated` factory, or construct from a Swift wrapper that hops |
| `DuplicateSignature` | KnownLimitation | After C# projection, two members would share one signature | Rename one member via a Swift extension |
| `ConstrainedExtensionWrapper` | KnownLimitation | A method on a generic type whose constrained extension can't be exposed as an unconditional wrapper (narrower constraints than the parent, or a name collision with a parent overload) | Move the method onto the parent without the extra constraint, or call it on a concrete instantiation from a Swift wrapper |
| `GenericEnumCaseConstructor` | KnownLimitation | A generic enum's payload-carrying case constructor | Expose a factory returning the concrete enum |
| `IndeterminateStructLayout` | KnownLimitation | A frozen struct with a generic value-type stored field whose inline size can't be derived cross-compile | Swift wrapper exposing the data through a concretely-sized type |
| `IndeterminatePwtShape` | KnownLimitation | A generic conformance the emitter can't lower (unknown protocol, or an associated-type/`Self` protocol with no descriptor symbol) leaves an indeterminate witness-table slot; emitting anyway would call the wrong ABI, so the **type** fails closed | Swift wrapper exposing a concrete instantiation |
| `CovariantReturnNotRepresentable` | KnownLimitation | A refined protocol narrows a return type to a sibling class the base type can't be safely cast to, so the base-interface member is an explicit-interface stub that throws `NotSupportedException` | Call through the refined interface, where the real implementation lives |
| `SuppressedProxyMemberDegraded` | KnownLimitation | The member reverse-dispatches through a protocol whose proxy conformance couldn't be synthesized, so a **C#-authored** conformer can't be marshalled in (Swift-vended ones still work) | Consume a Swift-vended conformer, or avoid requiring C#-side conformance to that protocol. Counted separately as `DegradedConsumeCount` |
| `ObjC*` (nine reasons) | KnownLimitation / ExpectedStructural | Drops on the ObjC surface of a mixed or pure-ObjC binding — unresolvable type, unsupported construct, duplicate signature/selector, variadic function, unavailable API, accessibility conflict, empty category, missing native symbol | Each row's `RecommendedWorkaround` names the specific action |
| `ModuleInternal` | ExpectedNonPublic | `@usableFromInline internal` / `@inlinable internal` member, not part of the public ABI | By design — not exported from the dylib |
| `UnderscorePrefixInternal` | ExpectedNonPublic | Underscore-prefixed type treated as internal | Expose the functionality through a public non-underscored type |
| `ParentModuleInternalNoFallback` | ExpectedNonPublic | Public async/closure-bearing member or frozen-struct operator on an internal parent type, with no safe direct fallback | Move the member onto a public type |
| `Pattern2InternalTypeReach` | ExpectedStructural | The member's signature reaches an `@usableFromInline internal` type | Refactor the Swift API to use public types |
| `SwiftUIView` | ExpectedStructural | Type conforms to `View` — collected for the SwiftUI bridge instead of a normal binding | Look in the generated `*.SwiftUIBridge.swift` / `*.SwiftUIBridge.cs` |
| `StaticProtocolMember` | ExpectedStructural | Static protocol requirement — witness tables can't dispatch these | Swift wrapper or extension |
| `SynthesizedCodable` | ExpectedStructural | Compiler-synthesized `Codable` / `encode` / `init(from:)` members | By design — implementation details, not public surface |
| `ExtensionDefault` | ExpectedStructural | Default implementation from a protocol extension the generator chose not to re-emit | Fine — the concrete type already has the member via the protocol |
| `AncestorSkipped` | ExpectedStructural | The member's nesting parent was skipped | Fix the parent type first |
| `ParentTypeSuppressed` | ExpectedStructural / ExpectedNonPublic | The declaring type was suppressed as a whole, so the member was never reached by a member gate | Act on the declaring **type's** own skip row; this row exists so the member is accounted for |
| `OwnedByAppleSupplement` | ExpectedStructural | The type belongs to the Apple framework supplement, not this binding | Reference `SwiftBindings.Apple`; nothing was lost |
| `MissingWrapperSymbol` | **Review** | A P/Invoke was planned against a `@_cdecl` wrapper symbol that isn't in the compiled wrapper, so it was suppressed to avoid an `EntryPointNotFoundException`. Narrower than it used to be — two shapes that formerly landed here now report `ConstrainedExtensionWrapper` and `GenericEnumCaseConstructor` at planning time instead | Read `Details` for which cause fired: a symbol stripped during wrapper compilation, or a late contract-gate rollback. The latter is worth reporting |
| `MissingHandler` | **Review** | No handler exists for this declaration kind | [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) |
| `EveryProtocolConformanceSkipped` | **Review** / ExpectedStructural | A protocol whose reverse-dispatch conformance wasn't emitted. `Details` carries the cause, which decides the tier — an unattributed drop lands in Review | Usually harmless for stdlib protocols; a Review row is worth reporting |
| `EmitterFault` | **Review** | The emitter threw while lowering this declaration. It was contained, denied, and the module re-emitted without it — so the rest of the surface still shipped | Always a generator defect. [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues); `Details` carries the exception fingerprint |
| `Unknown` | **Review** | Unclassified | [File an issue](https://github.com/justinwojo/swift-dotnet-bindings/issues) |

Two reasons are **retired** — they exist so older reports still deserialize, but the generator no longer emits them: `UnsupportedThrowingAsyncStream` (`AsyncThrowingStream` is bound now — it rethrows through `await foreach`) and `SuppressedProxyMethodBody` (proxy suppression is decided during emission instead).

When you see a skip reason that isn't in this table, read the item's `Details` and `RecommendedWorkaround` fields — the generator writes a recommendation alongside each reason it emits.

### Quick Diagnostic Checklist (when things go wrong)

1. **If generation *failed*, read `binding-failure-report.json` first** ([details above](#start-here-a-failed-generation-leaves-a-report))
   - `Outcome.Kind` and `Outcome.ReasonCode` give you the one terminal reason; `Diagnostics[]` and `AttributedUnits[]` say where.
   - A non-zero generator exit means a hard failure. The report is written when the run fails, and a later successful run deletes it.

2. **Scan the MSBuild log for the code**
   - `SWIFTBIND051` → no usable Swift wrapper was produced (the most common real-world problem).
   - `SWIFTBIND056` → an architecture you explicitly requested didn't build; this one is never downgraded.
   - `SWIFTBIND081` → a `<SwiftFrameworkDependency>` with no matching managed reference.
   - The `swiftc` error preview is echoed at normal verbosity — you do not need `-v:detailed`. The complete stderr is in a `.swiftc-stderr.txt` side-file next to the wrapper binary.

3. **If generation *succeeded* but an API is missing, read the report**
   - `binding-report.json` — exact skip reason per member, plus the `SkipTriage` rollup.
   - `MyLibrary.api-surface.md` — a quick index of what *did* get emitted.
   - `binding-emission-report.json` (if present) or the per-member `// Unsupported: ...` comments in the emitted `.cs`.

4. **Inspect the compiled wrapper dylib** (when a P/Invoke can't find its symbol)
   ```bash
   nm -gU  MyLibSwiftBindings.xcframework/ios-arm64/MyLibSwiftBindings.framework/MyLibSwiftBindings | grep -i theFunctionName
   # or
   strings MyLibSwiftBindings.xcframework/.../MyLibSwiftBindings | grep theFunctionName
   ```

5. **For CallConvSwift / SB0001 issues on simulator**
   - These are expected for a minority of methods. They work on device (NativeAOT) and usually on macOS. The generated C# will have an `[Obsolete]` with `DiagnosticId = "SB0001"`, and those members are hidden from IntelliSense.

6. **For "my type came out as AnyType"**
   - The module that defines the type was never loaded into the type database. Add it via dependency declaration.

7. **For SwiftUI bridge not appearing**
   - Check `binding-report.json` for `SwiftUIView` vs `SwiftUIConstraint` reasons.
   - Bridge compilation failures appear as `SWIFTBIND052`.

---

## Binding Diagnostic IDs

Generated bindings use custom diagnostic IDs (via `[Obsolete]` attributes) to flag specific conditions at compile time:

| ID | Level | Meaning | Action |
|----|-------|---------|--------|
| `SB0001` | Warning | **Mono compatibility warning** — this method uses the Swift calling convention directly (no `@_cdecl` wrapper or native thunk available), which may crash on the Mono runtime (iOS Simulator). Fully safe on NativeAOT (device builds). These members are also `[EditorBrowsable(Never)]`, so they don't appear in IntelliSense — they stay callable and compilable. | Suppressed automatically in NativeAOT builds. For Mono/Simulator, avoid calling this method or use NativeAOT deployment. See [NativeAOT Deployment](NativeAOT-Deployment). |
| `SB0002` | Warning | **No usable result** — either the P/Invoke entry point isn't exported by the library (throws `EntryPointNotFoundException`), or the method's return type was emitted with no usable members at all, so the returned value can't be meaningfully consumed. The `[Obsolete]` message says which. | For a missing symbol: the Swift symbol wasn't exported — may need `BUILD_LIBRARY_FOR_DISTRIBUTION=YES`. For an unusable return type: check `binding-report.json` for that type's skipped members. |
| `SB0003` | Warning | **Non-dispatchable protocol member** — this member cannot be called on protocol-typed values (e.g., `any MyProtocol` in Swift). Throws `NotSupportedException` at runtime. | Use a concrete type instead. Calling this member on a concrete type that conforms to the protocol works correctly. This is a Swift ABI limitation. |
| `SB0004` | Warning | **Empty protocol interface** — all members were skipped. Interface exists for type identity only. | Check `binding-report.json` for skip reasons. |
| `SB0005` | Warning | **Closure parameter not bridgeable** — the method's closure parameter has a shape that can't be called from C# yet, so the parameter is typed `object?` and the body throws `NotSupportedException`. The member is exposed for visibility only. | Don't call it — it can't work. If the closure is the API you need, wrap it in Swift behind a supported closure shape (≤4 primitive/String/class/enum arguments). |
| `SB0006` | **Error** | **Protocol proxy unavailable** — the member's reverse-dispatch conformance couldn't be generated, so any read or return could only throw. Emitted as an `[Obsolete(error: true)]`, so calling it does not compile. Where the member has a setter, the setter still works. | Use a Swift-vended conformer rather than a C#-authored one, or expose the functionality through a Swift wrapper that doesn't require C#-side conformance to that protocol. |
| `SB0008` | Warning | **Consume-degraded proxy member** — this position accepts a protocol existential whose proxy conformance was suppressed, so a C#-authored conformer passed here silently never gets called back from Swift. | Pass a Swift-vended conformer. These are also counted as `DegradedConsumeCount` in `binding-report.json`. |
| `SB0009` | Warning | **Uncallable ABI tombstone** — the member is visible so you can see the API exists, but calling it throws. Used when a shape cannot be marshalled soundly (for example a closure the bridge cannot carry). | Don't call it. Reach the functionality through a supported overload, or a small Swift shim. |
| `SB0010` | Warning | **Reverse-dispatch-inert protocol** — every requirement fell out of reverse dispatch, so the generated interface's vtable has zero slots. Implementing `: ISomeDelegate` compiles and Swift never calls you back. Partially-dispatchable protocols are not marked. A known hole: an all-`@objc optional` protocol can register an empty table with **no** `SB0010` (the check keys off "all requirements were skipped," and an `@objc optional` requirement counts as present). | Don't implement the interface expecting callbacks. Poll the Swift type, or file an issue if the protocol should have been dispatchable. |
| `SB1001` | Info | **Undisposed ISwiftObject** — a local `ISwiftObject` variable is not disposed via `using` or explicit `Dispose()`. Roslyn analyzer **info-level** diagnostic (not a warning) — the GC finalizer handles cleanup safely on both Mono and NativeAOT. | Optional. Add a `using` declaration when you want deterministic cleanup of scarce resources (file handles, caches). See [Ownership](Ownership). |
| `SB1002` | Warning | **Possible retain cycle** — a Roslyn analyzer flags a callback passed to a Swift-backed object that captures *that same object*. If the callback is stored, the managed delegate roots the object and the object's Swift handle roots the delegate: a cross-heap cycle the runtime can't break. The analyzer can't tell a stored callback from a synchronously-invoked one, so it may flag a call that doesn't actually leak. | Capture a `Swift.Runtime.WeakSwiftReference<T>` and reach the object through its `Target` inside the callback. See [Ownership](Ownership). |
| `SB1003` | Warning | **Struct write-back through a property** — `owner.Viewport.Width = 100` (or a mutating call on that property) updates a **copy** and discards it. Non-frozen structs project as classes, so the C# compiler has no reason to object. | Take a local, mutate it, assign it back. See [Known Limitations](Known-Limitations#writing-to-a-swift-struct-through-a-property) and [Ownership](Ownership#writing-through-a-struct-property). |
| `SB1004` | Warning | **Swift won't call this override.** Your class overrides a member of a bound Swift class, but Swift's own calls still run Swift's implementation. Only C# callers reach your override. Swift calls an override only for the supported members and base constructors listed in [How Bindings Map — Subclassing a Swift class](How-Bindings-Map#subclassing-a-swift-class). | Change the behavior through the library's own API instead. If the override is meant only for C# callers, suppress the warning. |

`SB0001`–`SB0006` and `SB0008`–`SB0010` are emitted as `[Obsolete]` attributes in generated code (`SB0007` is reserved). `SB1001`–`SB1004` come from the Roslyn analyzers shipped with the runtime package. All IDs are scoped to Swift binding packages, so suppressing them doesn't affect other warnings.

The binding SDK adds `SB0001`–`SB0004` to `NoWarn` for the generated binding project itself (it can't avoid its own warnings), so a **consuming** project still sees all of them. `SB0005`, `SB0006`, `SB0008`, `SB0009` and `SB0010` are never suppressed — and `SB0006` is a compile error by design, because the alternative is a member that can only throw.

---

## Alternative Approaches for Incompatible xcframeworks

Swift Bindings requires xcframeworks built as **dynamic** libraries with **`BUILD_LIBRARY_FOR_DISTRIBUTION=YES`** (library evolution enabled). This is a hard requirement — the generator extracts type information from `.swiftinterface` files, which only exist when library evolution is enabled. Without them, binding generation is not possible.

If you have an xcframework that doesn't meet these requirements and you can't rebuild it (e.g., a vendor SDK), the recommended alternative is **[Maui.NativeLibraryInterop](https://github.com/CommunityToolkit/Maui.NativeLibraryInterop)** (also called "Slim Bindings"). This Community Toolkit approach uses a native Swift/ObjC intermediary project to expose the APIs you need to .NET. It requires manual work per API surface, but doesn't depend on library evolution metadata. See the [Microsoft Learn docs](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/maui/native-library-interop/) for a full walkthrough.

---

## Reporting Issues

When filing an issue, include:

1. **Failure report** — `binding-failure-report.json`, if generation failed. Its `Input.Fingerprint` and `Outcome` are the single most useful thing you can attach.
2. **Generator logs** — run with `-v 2` for verbose output
3. **Binding report** — the `binding-report.json` from the output directory
4. **The xcframework** (if possible) — or at minimum the ABI JSON (`-a` output) and TBD file

Either report alone often contains enough information to diagnose the root cause.

---

## Next Steps

- **[Customization](Customization)** — MSBuild properties, item groups, and common scenarios
- **[Known Limitations](Known-Limitations)** — Platform and runtime constraints
- **[Getting Started](Getting-Started)** — Setup instructions
