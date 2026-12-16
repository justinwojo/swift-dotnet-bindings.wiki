# Customization

## CLI Options Reference

The generator (run via `dotnet run --project src/Swift.Bindings/src -- --help` when using the CLI directly) accepts many options. The table below covers the most commonly used ones for custom pipelines; the MSBuild SDK handles the majority of scenarios automatically.

**Note:** The full set includes additional Apple framework manifest, slicing, and cross-module options added in recent releases. Always consult `--help` for the authoritative current list.

| Option | Description |
|--------|-------------|
| `--xcframework <path>` | Path to an xcframework. Auto-resolves all inputs. Mutually exclusive with `-a/-d/-t`. |
| `-a, --swiftabi <path>` | Path to Swift ABI JSON file |
| `-d, --dylib <path>` | Path to the dynamic library |
| `-t, --tbd <path>` | Path to the TBD file |
| `-o, --output <path>` | **(Required)** Output directory |
| `--platform <platform>` | Target Apple platform: `ios` (default), `macos`, `tvos`, `maccatalyst`. |
| `--platform-target <target>` | `simulator` (default for iOS/tvOS) or `device`. Selects xcframework slice. Not applicable for macOS/Catalyst. |
| `-l, --library-name <name>` | Runtime library name for `LibraryImport`. Defaults to dylib path. |
| `--async-library <name>` | Library name for async wrapper functions. Usually `SwiftBindings`. |
| `-s, --swiftinterface <path>` | Path to `.swiftinterface` file. Detects `@inlinable internal` members. |
| `--symbolgraph <path>` | Path to symbol graph JSON. Generates C# XML doc comments from Swift docs. In xcframework mode, extracted automatically if not provided. |
| `--no-docs` | Disable automatic symbol graph extraction. Does not affect explicit `--symbolgraph` paths. |
| `--bridge-hints <path>` | Path to [bridge hints JSON](SwiftUI-Interop#bridge-hints) for SwiftUI views. |
| `--namespace-pattern <pattern>` | C# namespace pattern. Supports `{Module}` and `{Framework}`. Default: `{Module}` |
| `--sdk-mode` | Skip `.csproj` emission (used when the MSBuild SDK is the project system). |
| `--package-id <id>` | NuGet package ID override. Default: `{Module}.Swift.{Platform}` where `{Platform}` is `iOS`, `macOS`, `tvOS`, or `MacCatalyst` based on `--platform`. |
| `--wrapper-architectures <scope>` | `simulator` (default), `device`, or `all` (both slices). |
| `--framework-dependency <path>` | Dependency xcframework path. Repeatable. Adds `-F` search paths for wrapper compilation and `PackageReference` in emitted `.csproj`. Requires `--xcframework`. |
| `--module-database <path>` | Load a dependency module database XML for cross-module type resolution. Repeatable. Generated alongside bindings as `{Module}Database.xml`. |
| `--no-auto-detect` | Disable automatic dependency detection from binary linkage analysis. |
| `--skip-wrapper-compilation` | Generate C# bindings and Swift wrapper source but skip wrapper compilation. Used by the SDK to defer compilation until after dependencies are built. |
| `--skip-thunk-compilation` | Skip native thunk assembly compilation (ARM64 and SysV AMD64). Generated `.arm64.s` / `.x86_64.s` files are not assembled or linked, so thunk symbols will be missing from the wrapper binary. |
| `--compile-wrapper-only` | Compile existing `.swift` wrapper files without parsing or C# generation. Requires `--xcframework` and `-o`. Used by the SDK for deferred wrapper compilation. |
| `--compile-bridge-only` | Compile existing `.SwiftUIBridge.swift` files into a `{Module}Bridge.xcframework` and update `binding-metadata.props`. Skips parsing and C# generation. Requires `--xcframework` and `-o`. |
| `--objc` | Force the ObjC binding pipeline (auto-detected if not specified). |
| `--config <path>` | Path to a `.swiftbindings.json` config file. Default: `.swiftbindings.json` in the current directory. |
| `--strict-inputs` | Fail closed on **input-resolution** degradations — among others: device→simulator slice fallback, missing swiftinterface, ABI-JSON fallback, `.tbd` ambiguity, ABI `json_format_version` mismatch, unrecognized ABI node kinds, a degraded auto-detected dependency, or a *recognized* Xcode major outside the tested range. Those surface as `SWIFTBIND027`. A `SWIFTBIND055` raised only because no Xcode could be queried stays a warning ("couldn't verify" isn't "verified out of range"). Emission-time warnings such as `SWIFTBIND023` (existential degraded to `object`) are **not** escalated. Off by default. |
| `--no-verify-csharp` | Opt out of the in-generator C# verification gate. By default a standalone, wrapper-compiling generation builds the emitted `.csproj` and fails publication (`SWIFTBIND113`) when the generated C# does not compile, rather than shipping a binding whose consumer build breaks. Pass this when the binding is already compiled downstream (the MSBuild SDK's own two-pass build does) to skip the redundant build. Inert in `--sdk-mode` and when no wrapper is compiled. |
| `--verification-package-feed <dir>` | A run-scoped NuGet feed directory the in-generator C# verification build restores from *in addition* to your configured sources. Lets a multi-module run resolve an in-run sibling binding's package locally during verification — an orchestrator packs each sibling into this feed in dependency order before verifying the dependent — without changing the emitted `.csproj`'s consumer-facing `PackageReference`. Additive only: an empty feed or an un-packed sibling still fails restore rather than passing silently. Setting it disables the verification cache, since the feed isn't part of the cache key. |
| `--emit-input-graph <path>` | Write the binding input graph's dependency-first module order and the real (import-derived) inter-module dependencies to this JSON path, for an orchestrator that needs to pack multi-module siblings in topological order. Advisory only — never fails generation. |
| `-v, --verbose <level>` | `0` = silent, `1` = normal (default), `2` = debug |

---

## MSBuild SDK Properties

When using the `SwiftBindings.Sdk`, these MSBuild properties can be set in your `.csproj` to control binding generation, wrapper compilation, and NuGet packaging.

### Generation

| Property | Default | Description |
|----------|---------|-------------|
| `SwiftPlatformTarget` | `simulator` (iOS/tvOS), *(empty)* (macOS/Catalyst) | Platform slice used for binding generation. Auto-detected from the target framework — only override this if you need to generate against the device slice during development. macOS and Mac Catalyst have no simulator, so this property has no effect on those platforms. |
| `SwiftGeneratorVerbosity` | `1` | Generator log level. `0` = silent, `1` = normal, `2` = debug. Set to `2` to diagnose binding issues. |
| `SwiftGenerateDocComments` | `true` | Automatically extract symbol graph data from the framework's `.swiftmodule` and convert Swift documentation into C# XML doc comments (IntelliSense). Set to `false` to skip extraction and speed up generation slightly. |
| `SwiftAutoDetectDependencies` | `true` | Automatically detect framework dependencies by analyzing binary linkage. When enabled, the SDK emits `SWIFTBIND060`/`SWIFTBIND080` diagnostics for missing dependencies and auto-injects `<ProjectReference>` items for sibling binding projects. Set to `false` to disable. |
| `SwiftFrameworkType` | *(unset)* | Set to `ObjC` for pure Objective-C frameworks. This switches the generator to the ObjC binding pipeline and configures the SDK accordingly (`IsBindingProject=true`, `AllowUnsafeBlocks=false`, no implicit `SwiftBindings.Runtime` reference). **Must be set explicitly** — the generator auto-detects ObjC frameworks at generation time, but SDK-level property changes (binding project mode, runtime reference) only apply when this is explicitly set to `ObjC`. Leave unset for Swift frameworks. |

### Wrapper Compilation

| Property | Default | Description |
|----------|---------|-------------|
| `SwiftWrapperArchitectures` | `all` | Which **platform slices** to compile the Swift wrapper for. `simulator` = simulator only (fastest builds), `device` = device only, `all` = both simulator and device. The SDK defaults to `all` so that `dotnet pack` always succeeds (the CLI defaults to `simulator`). Override to `simulator` during development for faster iteration — but remember to set back to `all` before packing. |
| `SwiftTargetArchitectures` | `auto` | Which **CPU architectures** to fold into the wrapper (`auto`, `arm64`, `arm64,x86_64`, …). `auto` emits a fat `arm64+x86_64` wrapper when the source xcframework includes an `x86_64` slice, and `arm64`-only otherwise. An architecture you list explicitly that then fails to build is `SWIFTBIND056` — always an error, not downgraded by `SwiftWrapperRequired`. |
| `SwiftWrapperRequired` | `true` | Whether "no usable Swift wrapper was produced" (`SWIFTBIND051` — either compilation failed, or the generated C# couldn't be reconciled against the symbols that survived it) should be a build error (`true`) or a warning (`false`). Set to `false` for libraries with known internal type issues where wrapper compilation cannot succeed. When there's no wrapper, constructor, destroy, and async wrapper features are unavailable — affected methods throw `DllNotFoundException` at runtime, but direct P/Invoke bindings still work. Does **not** downgrade `SWIFTBIND056` (an explicitly-requested architecture that failed to build). |
| `SwiftBridgeRequired` | `true` | Whether a missing or failed SwiftUI bridge (`SWIFTBIND052`) is a build error (`true`) or a warning (`false`). Default is error because the generated session types would ship with no native behind them. Set to `false` only to triage; do not publish a package that way. See [SwiftUI Interop](SwiftUI-Interop#build-integration). |

### NuGet Packaging

| Property | Default | Description |
|----------|---------|-------------|
| `PackageId` | *(project name)* | NuGet package ID. The generator uses this for the consumer `.targets` file name. Follows standard MSBuild behavior. |
| `PackageVersion` | *(auto-extracted from xcframework)* | NuGet package version. Auto-extracted from the xcframework's `Info.plist` `CFBundleShortVersionString`. Override if the xcframework uses a placeholder version (see `SWIFTBIND020`). |
| `IsPackable` | `true` | Whether the project can produce a NuGet package. Set to `false` for local-only binding projects that don't need `dotnet pack`. |

### Runtime

| Property | Default | Description |
|----------|---------|-------------|
| `SwiftRuntimeVersion` | *(matches SDK version)* | Minimum version of the `SwiftBindings.Runtime` NuGet package to reference. Override to use a newer runtime version than the SDK was built against. |
| `DisableImplicitSwiftRuntimeReference` | `false` | Skip the automatic `<PackageReference Include="SwiftBindings.Runtime">` that the SDK adds. Set to `true` only if you need to reference the runtime package manually (e.g., from a local build) or for ObjC-only bindings that don't need it. |

### Platform (Auto-Detected)

These properties are auto-detected from the `TargetFramework` and generally should not be overridden:

| Property | Default | Description |
|----------|---------|-------------|
| `SupportedOSPlatformVersion` | *(auto-extracted from xcframework)* | Minimum OS version. Auto-set from the xcframework's `MinimumOSVersion` in `Info.plist`. Override if you need a different minimum version than the framework declares. |

---

## Item Groups

### `SwiftFramework`

Declares the xcframework to bind. **Auto-discovered** — the SDK finds `*.xcframework` directories in the project root automatically. Only declare explicitly if your xcframework is in a non-standard location or you need to set metadata.

```xml
<ItemGroup>
  <SwiftFramework Include="path/to/MyLib.xcframework" />
</ItemGroup>
```

> **Limit:** The SDK supports one xcframework per binding project. Use separate projects for multiple frameworks.

#### SwiftFramework Metadata

| Metadata | Default | Description |
|----------|---------|-------------|
| `NamespacePattern` | `{Module}` | C# namespace pattern. Supports `{Module}` (Swift module name) and `{Framework}` (framework name) placeholders. Example: `MyCompany.{Module}` produces `MyCompany.Nuke`. |
| `SymbolGraph` | *(auto-extracted)* | Path to a pre-extracted symbol graph directory. Overrides automatic symbol graph extraction for doc comments. |
| `BridgeHints` | *(none)* | Path to a [bridge hints JSON](SwiftUI-Interop#bridge-hints) file for SwiftUI view customization. |
| `SwiftInterface` | *(auto-resolved)* | Path to a `.swiftinterface` file. Used to detect `@inlinable internal` members that should be excluded from bindings. |

```xml
<SwiftFramework Include="MyLib.xcframework">
  <NamespacePattern>MyCompany.MyLib</NamespacePattern>
  <SymbolGraph>MyLib.symbols.json</SymbolGraph>
  <BridgeHints>bridge-hints.json</BridgeHints>
  <SwiftInterface>MyLib.swiftinterface</SwiftInterface>
</SwiftFramework>
```

### `SwiftAppleFrameworkTarget`

Declares an Apple framework to bind directly from the Xcode SDK — no `.xcframework` file needed. Used instead of `SwiftFramework` when binding system frameworks like CryptoKit, StoreKit, or HealthKit. See [Apple Frameworks](Apple-Frameworks) for the full guide and pre-built packages.

```xml
<ItemGroup>
  <SwiftAppleFrameworkTarget Include="HealthKit" />
</ItemGroup>
```

The `Include` value is the framework's Swift module name (e.g., `HealthKit`, `CoreML`, `ARKit`). The SDK resolves the framework path from the Xcode SDK at build time and runs `swift-api-digester` on its `.swiftinterface` to extract the ABI.

#### SwiftAppleFrameworkTarget Metadata

| Metadata | Default | Description |
|----------|---------|-------------|
| `NamespacePattern` | *(framework module name)* | C# namespace override. Example: `StoreKit2` to avoid colliding with the Microsoft.iOS `StoreKit` namespace. |
| `MinDeploymentVersion` | iOS 15.0 / macOS 12.0 / Catalyst 15.0 / tvOS 15.0 | Minimum OS version the bindings target. APIs introduced after this floor still appear with `[SupportedOSPlatform]` guards. |

```xml
<SwiftAppleFrameworkTarget Include="StoreKit">
  <NamespacePattern>StoreKit2</NamespacePattern>
  <MinDeploymentVersion>16.0</MinDeploymentVersion>
</SwiftAppleFrameworkTarget>
```

> **Cross-platform target mode.** Apple framework binding projects typically use `<TargetFrameworks>` (multi-TFM) so a single package serves iOS, macOS, Mac Catalyst, and tvOS. The SDK slices xcframeworks per NuGet RID at pack time, so consumers download only the platform they target.

### `SwiftFrameworkDependency`

Declares a dependency xcframework that your library imports. Each item adds a `-F` search path for Swift wrapper compilation. It does **not** inject a `<PackageReference>` — see below.

```xml
<ItemGroup>
  <SwiftFrameworkDependency Include="../SmartCardIO.xcframework"
                            PackageId="SmartCardIO.Swift.iOS"
                            PackageVersion="1.0.0" />
</ItemGroup>
```

#### SwiftFrameworkDependency Metadata

| Metadata | Required | Description |
|----------|----------|-------------|
| `PackageId` | For NuGet pack | NuGet package ID of the package that *owns* this xcframework. Identifies the dependency at pack time — it does not inject a `<PackageReference>`. Missing metadata fails **`dotnet pack`** (`SWIFTBIND040`); a plain build still runs. (The same diagnostic code is reused for a different invariant that can fail a regular build.) |
| `PackageVersion` | For NuGet pack | NuGet package version for the dependency. Paired with `PackageId`. `dotnet pack` **fails** with `SWIFTBIND040` if missing. |
| `ModuleDatabasePath` | No | Path to a dependency module database XML (e.g., `DependencyDatabase.xml`). Enables cross-module type resolution — the generator can resolve types from the dependency instead of falling back to `AnyType`. Build warns (`SWIFTBIND073`) if the path doesn't exist. |
| `NativeOnly` | No | Set to `true` to declare that none of the dependency's types can reach the generated C#, opting the item out of the managed-reference check described below. |

> **`SwiftFrameworkDependency` is the native half only.** It adds the `-F` search path for Swift wrapper compilation, but it does **not** add the dependency's C# assembly to this project's build. If any generated member uses one of the dependency's types, the build fails with `CS0246`. Declare the matching managed reference alongside it, using `<PackageReference Include="Dep.Swift.iOS" Version="1.0.0" />` for package consumption or a `<ProjectReference>` to the dependency's binding project for local source builds. The SDK checks this before compiling and fails with **`SWIFTBIND081`** when a dependency with `PackageId` has no matching managed reference. Add `NativeOnly="true"` to the item if the dependency is genuinely native-only. A static dependency's native code is linked into the wrapper, so it needs a managed reference only when its types appear in the generated C#. See [Static dependencies](Multi-Framework-Libraries#static-dependencies-are-linked-into-the-wrapper).

```xml
<SwiftFrameworkDependency Include="../Dep.xcframework"
                          PackageId="Dep.Swift.iOS"
                          PackageVersion="1.0.0"
                          ModuleDatabasePath="../dep-output/DepDatabase.xml" />
```

> **Tip:** For sibling binding projects in the same solution, prefer `<ProjectReference>` instead — the SDK auto-resolves dependency xcframework search paths and module databases. See [Framework Dependencies](Getting-Started#framework-dependencies).

#### Downloading an xcframework during the build

To download or unzip an xcframework as part of the build, run your target before `BeforeBuild`:

```xml
<Target Name="DownloadFramework" BeforeTargets="BeforeBuild" Condition="!Exists('MyLib.xcframework')">
  <DownloadFile SourceUrl="https://example.com/MyLib.xcframework.zip" DestinationFolder="$(IntermediateOutputPath)">
    <Output TaskParameter="DownloadedFile" PropertyName="_MyLibZip" />
  </DownloadFile>
  <Exec Command="unzip -q &quot;$(_MyLibZip)&quot; -d &quot;$(MSBuildProjectDirectory)&quot;" />
</Target>
```

In SDK 11.1.3 and earlier, use `BeforeTargets="MaciOSPrepareForBuild"` instead. In those versions, a target with `BeforeTargets="BeforeBuild"` runs after the SDK reads the xcframework, so a clean build fails with `SWIFTBIND003` or `SWIFTBIND001`.

If another project downloads an xcframework that this project declares as a `<SwiftFrameworkDependency>`, reference that project so it is built first:

```xml
<ProjectReference Include="../MyDependency/MyDependency.csproj" ReferenceOutputAssembly="false" />
```

With `ReferenceOutputAssembly="false"`, the reference only sets the build order. It does not add the other project's assembly, its native libraries, or a package dependency to this binding.

### `SwiftModuleDatabase`

Provides module database XML files for cross-module type resolution. Typically consumed automatically from NuGet packages (which include `{Module}Database.xml` in their `buildTransitive/` folder). You only need to declare these manually when consuming pre-built module databases outside of NuGet.

```xml
<ItemGroup>
  <SwiftModuleDatabase Include="path/to/DepDatabase.xml" />
</ItemGroup>
```

---

## Namespace Control

By default, all generated types go into `{Module}` (e.g., `Nuke`). The namespace matches the Swift module name directly.

Override with `--namespace-pattern`:

```bash
# Company prefix
--namespace-pattern "MyCompany.{Module}"

# Explicit namespace
--namespace-pattern "MyCompany.Nuke"
```

Or in the MSBuild SDK:

```xml
<SwiftFramework Include="Nuke.xcframework">
  <NamespacePattern>MyCompany.Nuke</NamespacePattern>
</SwiftFramework>
```

## XML Doc Comments

In xcframework mode, the generator **automatically** extracts symbol graph data from the framework's `.swiftmodule` and converts Swift documentation into C# XML doc comments (for IntelliSense). No extra steps needed — `dotnet build` produces bindings with full documentation.

To disable automatic extraction:

```bash
# CLI
--no-docs

# MSBuild SDK
<SwiftGenerateDocComments>false</SwiftGenerateDocComments>
```

To provide a pre-extracted symbol graph instead (overrides auto-extraction even with `--no-docs`):

```bash
# CLI
--symbolgraph path/to/symbolgraph/

# MSBuild SDK
<SwiftFramework Include="MyLib.xcframework">
  <SymbolGraph>path/to/symbolgraph/</SymbolGraph>
</SwiftFramework>
```

## Incremental Builds

The MSBuild SDK uses fingerprint-based incremental builds. Generation is skipped if none of these change:
- Framework binaries (dylib content)
- `Info.plist`
- `.swiftinterface` files
- Supplementary inputs (SymbolGraph, BridgeHints, SwiftInterface)
- Dependency xcframework contents
- Module database files
- Generation-affecting properties (namespace, platform target, architectures, package ID, doc comments, auto-detect dependencies)

The fingerprint check takes ~50ms. To force regeneration, delete the stamp file:

```bash
rm obj/Debug/net10.0-ios/swift-binding/swift-binding.stamp
dotnet build
```

> **After a *failed* build you don't need this.** The stamp is written only once generation has succeeded, so a failed generation leaves no up-to-date stamp and the next `dotnet build` re-runs generation on its own. Deleting the stamp is for forcing a rebuild after a *successful* one — e.g. when you changed something the fingerprint doesn't cover.

---

## Implicit SDK Behavior

The SDK sets several properties automatically that you generally don't need to configure:

- **Warning suppressions** — `CS0169` (unused field), `CS0414` (assigned-but-unused field), `CA1420` (P/Invoke safety), and `SB0001`–`SB0004` (Swift binding diagnostics) are suppressed **inside the binding project**, which can't avoid warnings about its own generated code. Consuming projects still see all of them. If you need to re-enable any, remove them from `<NoWarn>` in your project file. Note that `SB0005`, `SB0006` and `SB0008` are deliberately *not* suppressed — and `SB0006` is a compile error by design.
- **`AllowUnsafeBlocks`** — Enabled for Swift bindings (required for P/Invoke marshalling). Disabled for ObjC bindings.
- **`DisableRuntimeMarshallingAttribute`** — Applied automatically for Swift bindings (required by `LibraryImport`).
- **`Nullable`** and **`ImplicitUsings`** — Both enabled.

---

## Common Scenarios

### Fast iteration during development

Compile only the simulator wrapper for faster builds (~2x speedup), then restore `all` before packing:

```xml
<PropertyGroup>
  <SwiftWrapperArchitectures>simulator</SwiftWrapperArchitectures>
</PropertyGroup>
```

Or pass it on the command line without editing the project file:

```bash
dotnet build -p:SwiftWrapperArchitectures=simulator
```

### Debugging generator output

Increase verbosity to see what the generator is doing:

```bash
dotnet build -p:SwiftGeneratorVerbosity=2
```

### Binding a library with known wrapper issues

Some libraries have public APIs that reference internal types, causing wrapper compilation to fail. The C# bindings are still correct — only wrapper-dependent features (constructors, destructors, async methods) are affected:

```xml
<PropertyGroup>
  <SwiftWrapperRequired>false</SwiftWrapperRequired>
</PropertyGroup>
```

**Use this to triage, not to ship.** `false` downgrades `SWIFTBIND051` — "no usable Swift wrapper was produced" — to a warning so you can build, run, and see which members throw `DllNotFoundException` (only the wrapper-carried `SBW_…`/`SBSW_…` symbols — constructors, destroy, async — fail; the source native still carries everything else). The real remedy is to make the wrapper compile, then set it back to `true`. See [Using `SwiftWrapperRequired=false` to triage, not to ship](Troubleshooting#using-swiftwrapperrequiredfalse-to-triage-not-to-ship).

It does not downgrade everything. `SWIFTBIND056` — an architecture you explicitly requested via `<SwiftTargetArchitectures>` failed to build and wasn't folded into the fat wrapper — stays a build error regardless, because a wrapper narrower than the one you asked for fails at the consumer's RID. Use `<SwiftTargetArchitectures>auto</SwiftTargetArchitectures>` if you want a best-effort degrade instead.

### Overriding a placeholder version

If the xcframework uses Xcode's default "1.0" version (`SWIFTBIND020`):

```xml
<PropertyGroup>
  <PackageVersion>2.5.0</PackageVersion>
</PropertyGroup>
```

### Multi-framework vendor SDK (e.g., Stripe)

Each framework gets its own binding project. Use `<ProjectReference>` for intra-vendor dependencies:

```
stripe-bindings/
├── StripeCore.Swift.iOS/
│   ├── StripeCore.Swift.iOS.csproj
│   └── StripeCore.xcframework/
├── StripePayments.Swift.iOS/
│   ├── StripePayments.Swift.iOS.csproj    ← ProjectReference to StripeCore
│   └── StripePayments.xcframework/
```

```xml
<!-- StripePayments.Swift.iOS.csproj -->
<Project Sdk="SwiftBindings.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0-ios</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../StripeCore.Swift.iOS/StripeCore.Swift.iOS.csproj" />
  </ItemGroup>
</Project>
```

For sibling binding projects, `<ProjectReference>` alone is sufficient — the SDK auto-discovers the sibling's xcframework from the referenced project directory and feeds it to the generator, the wrapper compiler, and `dotnet pack` automatically. You do **not** need to duplicate the declaration with a `<SwiftFrameworkDependency>`. Internal or ObjC-only dependencies that don't have their own binding project still require `<SwiftFrameworkDependency>`.

See [Multi-Framework Libraries](Multi-Framework-Libraries) for the full guide on structuring multi-framework vendor SDKs.

---

## Advanced Runtime Configuration

Most users never need these. They exist for special cases (test harnesses, custom native packaging, or working around Xcode toolchain races in CI).

### `IncludeSwiftBindingsRuntimeNative`

Controls whether the `SwiftBindings.Runtime` package includes its native helper — packaged as the signed `SwiftBindingsRuntime.xcframework` (device + simulator framework slices, so it embeds into an `.ipa` as a signed `Frameworks/SwiftBindingsRuntime.framework` rather than a loose dylib; see [Publishing](Publishing#app-store-submission-and-native-packaging)).

- **Default (`true`)**: The runtime ships the native bits; the SDK automatically adds them so that certain low-level closure / ownership lifetime hooks (e.g. `_SBClosureCtx`) use the real deinit logic.
- **Set to `false`**: Skips the native framework entirely. The runtime falls back to a managed implementation that intentionally preserves older leak behavior for certain edge cases (documented in test skips).

**When to use `false`** (rare):

- You are building a test app or consumer that directly references the Swift.Runtime project (not the NuGet) and hit the `install_name_tool` "`.dylib.tmp` rename" race inside `obj/` during parallel builds.
- You are doing a fully custom native bundle where you want to control the framework placement yourself.

```xml
<PropertyGroup>
  <IncludeSwiftBindingsRuntimeNative>false</IncludeSwiftBindingsRuntimeNative>
</PropertyGroup>
```

When set on a project reference or via `AdditionalProperties` in test orchestration, it is pushed through to the runtime's own build so both sides agree. On device (NativeAOT) builds the real native helper is still loaded via the framework reference when available; only simulator test scenarios typically disable it.

See [Ownership](Ownership) and the closure lifetime tests for the exact hooks that depend on the native deinit.

### `SwiftBindingsDeepenMacFrameworks`

*Runtime 0.19.1+.* Controls the step that rewrites every framework embedded in a **macOS or Mac Catalyst** app bundle from the shallow (iOS) layout to the versioned layout Mac App Store validation expects, before the bundle is signed. Background: [Publishing — macOS and Mac Catalyst](Publishing#macos-and-mac-catalyst-embedded-frameworks-are-rewritten-to-the-versioned-layout).

- **Default (`true`)**: Every framework under `Contents/Frameworks/` — the runtime, Apple supplements, binding wrappers, and any vendor framework the build embedded — is converted. Idempotent; already-versioned frameworks are left as they are.
- **Set to `false`**: The step is skipped entirely and the `SWIFTBIND082` sentinel is silenced. Your frameworks keep whatever shape they arrived in.

The step is independent of `IncludeSwiftBindingsRuntimeNative`: that property decides whether the runtime contributes its *own* framework, while this one acts on whatever the bundle ended up containing. It has no effect on iOS / tvOS targets, and it requires a Mac build host — a Windows-driven remote-Mac build does not run it.

```xml
<PropertyGroup>
  <SwiftBindingsDeepenMacFrameworks>false</SwiftBindingsDeepenMacFrameworks>
</PropertyGroup>
```

**When to use `false`** (rare): you post-process the app bundle yourself and want to own the framework layout, or you are diagnosing a signing problem and need to rule the rewrite in or out.

To leave a single framework alone while converting the rest, use the item instead of the switch:

```xml
<ItemGroup>
  <!-- Bundle name; the .framework suffix is optional -->
  <SwiftBindingsMacFrameworkAnatomyExclude Include="Foo" />
</ItemGroup>
```

---

## Next Steps

- **[Publishing](Publishing)** — Pack and publish NuGet packages for your bindings
- **[SwiftUI Interop](SwiftUI-Interop)** — Bridge hints and SwiftUI view customization
- **[Troubleshooting](Troubleshooting)** — Common errors and how to fix them
