# Getting Started

> **Looking for a pre-built package?** If you want to use a popular Swift library (Nuke, Lottie, BlinkID, Stripe) without generating bindings, check [swift-dotnet-packages](https://github.com/justinwojo/swift-dotnet-packages) — just `dotnet add package SwiftBindings.Nuke` and go. This guide is for binding your own libraries.

## Prerequisites

- **macOS** with **[Xcode](https://developer.apple.com/xcode/) 26 or 27**. Any minor version works with the .NET workload set built for it. The generator checks only the major version. Outside 26–27, it emits warning `SWIFTBIND055` and fails only under the generator's `--strict-inputs` option.
- **.NET 10 SDK** (with Xcode 26 or 27) or **.NET 11 SDK** (with Xcode 27, currently 27.2), with the workload for your target platform. You don't need .NET 11: everything on this page works on .NET 10. To pick a pairing, and to keep a machine on it with `global.json` and `xcode-select`, see **[Choosing .NET and Xcode](Choosing-a-Toolchain)**.
  ```bash
  dotnet workload install ios           # iOS
  dotnet workload install macos         # macOS
  dotnet workload install maccatalyst   # Mac Catalyst
  dotnet workload install tvos          # tvOS
  ```
- A compiled **dynamic** `.xcframework` (Swift or Objective-C). Swift frameworks must be built with `BUILD_LIBRARY_FOR_DISTRIBUTION=YES`. See [Troubleshooting](Troubleshooting#generator-crash-or-emptyincomplete-output) if you're unsure. ObjC frameworks work as-is. The framework type is auto-detected — no flags needed.

> **What versions do my consumers need?** A generated .NET 10 binding targets `net10.0-ios26.0` and runs on iOS 15+ devices (a .NET 11 binding targets `net11.0-ios27.2`). For exactly how the .NET, Apple SDK, and minimum-OS versions propagate to people who consume your binding — and which of them changes when the tooling is bumped — see [Platform Compatibility](Platform-Compatibility).

> **Common pitfall: generator produces empty/incomplete output or crashes**
>
> The most frequent cause is missing ABI metadata: the xcframework was not built with `BUILD_LIBRARY_FOR_DISTRIBUTION=YES` (required for Swift to emit `.swiftinterface` files that the parser consumes).
>
> - **SPM packages**: Use `spm-to-xcframework` (it forces the flag and produces a distribution-ready dynamic xcframework).
> - **Vendor or custom SDKs**: Rebuild with the flag (or ask the vendor for a "library evolution" / "ABI-stable" build). Static `.a` archives are not supported.
> - After a failed run, inspect `binding-report.json` and the Troubleshooting guide for `SWIFTBIND001` / skip reasons.
>
> The generator and SDK auto-detect Swift vs. ObjC — no extra flags required.

## Install the tooling

```bash
dotnet new install SwiftBindings.Templates
```

To use a prerelease, name the version: `dotnet new install SwiftBindings.Templates@<version>`. The template writes its own version into the project's `Sdk` attribute, so the template and the SDK always match.

---

## Quick Start (MSBuild SDK)

Your `.xcframework` goes in, a NuGet package comes out.

### 1. Create a binding project

```bash
dotnet new swift-binding -n MyLibrary.Swift.iOS
```

Other platforms:

```bash
dotnet new swift-binding -n MyLibrary.Swift.macOS --platform macos
dotnet new swift-binding -n MyLibrary.Swift.MacCatalyst --platform maccatalyst
dotnet new swift-binding -n MyLibrary.Swift.tvOS --platform tvos
```

Repeat `--platform` to target several platforms from one project. The generated project lists each one in `<TargetFrameworks>`:

```bash
dotnet new swift-binding -n MyLibrary.Swift --platform ios --platform maccatalyst
```

The template targets .NET 10 by default. For a .NET 11 binding add `--framework net11.0`:

```bash
dotnet new swift-binding -n MyLibrary.Swift.iOS --framework net11.0
```

That project targets `net11.0-ios`, and only .NET 11 apps can consume it. See [Choosing .NET and Xcode](Choosing-a-Toolchain#moving-to-net-11) for what else differs.

For Apple system frameworks (WeatherKit, CryptoKit, and others), use `--appleFramework Name` (short form `-ap Name`). This creates a multi-TFM project for every Apple platform that ships the framework. Add `--platform` to keep only the platforms you name. See [Apple Frameworks](Apple-Frameworks).

This creates a minimal project:

```xml
<Project Sdk="SwiftBindings.Sdk/{version}">
  <PropertyGroup>
    <!-- Platform options: ios (default), macos, tvos, maccatalyst -->
    <TargetFramework>net10.0-ios</TargetFramework>
  </PropertyGroup>
</Project>
```

> **Switched Xcode or .NET?** Delete the project's `bin/` and `obj/` (and the app's) before the next build. Generated code and the compiled Swift wrapper belong to the toolchain that produced them. See [Choosing .NET and Xcode](Choosing-a-Toolchain#after-switching-xcode-or-net-clean-bin-and-obj).

The `dotnet new swift-binding` template stamps the actual released SDK version into the `Sdk="SwiftBindings.Sdk/..."` attribute when the project is created — the `{version}` placeholder above is shown for illustration only. The versioned SDK reference pins each project to a specific SDK version; see [Upgrading](Upgrading) for how to bump it.

### 2. Add your xcframework

```bash
cp -r ~/Downloads/MyLibrary.xcframework ./MyLibrary.Swift.iOS/
```

The SDK auto-discovers `*.xcframework` files in the project directory (both Swift and ObjC frameworks). For a non-standard path, declare it explicitly:

```xml
<ItemGroup>
  <SwiftFramework Include="path/to/MyLibrary.xcframework" />
</ItemGroup>
```

### 3. Build

```bash
cd MyLibrary.Swift.iOS
dotnet build
```

This extracts ABI metadata, generates C# bindings (into `obj/<config>/<tfm>/swift-binding/`), compiles the Swift wrapper xcframework, and produces the binding DLL. Inspect `binding-report.json` and the generated `*.cs` / `*.swift` files in the intermediate dir for diagnostics or customization.

### 4. Package and consume

Create a NuGet package:

```bash
dotnet pack
```

Then reference it from your app:

```xml
<PackageReference Include="MyLibrary.Swift.iOS" Version="1.0.0" />
```

The app's `<SupportedOSPlatformVersion>` must be at least the binding's floor (`15.0` on iOS). Some `dotnet new ios` templates write `13.0`, which builds with warning `SWIFTBIND011`.

Or, for local development, use a project reference instead:

```xml
<ProjectReference Include="../MyLibrary.Swift.iOS/MyLibrary.Swift.iOS.csproj" />
```

Both approaches bundle the native xcframeworks into your app automatically. The consumer doesn't need the Swift Bindings SDK or any Swift knowledge.

> **Do not** use a bare `<Reference>` to the binding DLL. It copies only the managed assembly, without the native frameworks or `SwiftBindings.Runtime`, causing linker errors (`IL7000`, `MT4116`) or a `TypeLoadException` at runtime. Always use `<PackageReference>` or `<ProjectReference>`. See [Troubleshooting](Troubleshooting#linker-errors-when-consuming-bindings).

```csharp
using MyLibrary;

var obj = new MyClass();
var result = obj.DoSomething();
```

> **Ownership:** Memory management is handled automatically in most cases. See [Ownership](Ownership) for details.

> **Multi-platform:** One binding project can target several platforms through `<TargetFrameworks>` (for example `net10.0-ios;net10.0-maccatalyst`), and one package serves them all. Your xcframework needs a slice for each platform you target.

> **Mixed (Swift + Objective-C) frameworks:** A framework that ships both a Swift module and an Objective-C surface in one xcframework binds as a **single package**. The Objective-C companion assembly is embedded alongside the Swift bindings under `lib/`, so one `<PackageReference>` (or `<ProjectReference>`) delivers both APIs — no second package and no manual csproj edits. Mixed bindings can multi-target (`<TargetFrameworks>`) the same way pure-Swift bindings do — each platform's Objective-C companion is embedded under its own `lib/<tfm>/` slice in the single package. If the framework's Swift surface references an Objective-C type that can't be bound, the generator drops only the affected declarations (iterating to a fixpoint) so the rest of the binding still compiles — see [Known Limitations](Known-Limitations).

---

## Framework Dependencies

If your Swift library imports another Swift framework, provide the dependency so the Swift wrapper can compile.

### Option 1: `<ProjectReference>` (same solution)

```xml
<ItemGroup>
  <ProjectReference Include="../StripeCore.Swift.iOS/StripeCore.Swift.iOS.csproj" />
</ItemGroup>
```

The SDK automatically resolves dependency xcframework search paths — no manual configuration needed.

### Option 2: `<SwiftFrameworkDependency>` (external)

For pre-built xcframeworks that aren't sibling projects:

```xml
<ItemGroup>
  <SwiftFrameworkDependency Include="../SmartCardIO.xcframework"
                            PackageId="SmartCardIO.Swift.iOS"
                            PackageVersion="1.0.0" />
</ItemGroup>
```

This adds a `-F` search path for wrapper compilation. For a **dynamic** framework, `PackageId` and `PackageVersion` are **required at pack time** (`SWIFTBIND040`) to identify the NuGet package that ships it. They do **not** inject a `<PackageReference>`. Add a matching `<PackageReference>` (or a `<ProjectReference>` for a sibling project) yourself so the dependency's C# types are available when compiling, or the build fails with `SWIFTBIND081` (or `CS0246` in generated code). A **static** dependency (`.a` archives or a static framework) needs no metadata because the wrapper links its code and your package carries it. See [Static dependencies](Multi-Framework-Libraries#static-dependencies-are-linked-into-the-wrapper).

For complex multi-vendor setups with internal dependencies and cross-module resolution, see [Multi-Framework Libraries](Multi-Framework-Libraries).

---

## CLI Usage (Advanced)

> Most users should use the MSBuild SDK above. The CLI is for custom build pipelines or one-off generation. It requires cloning the [repository](https://github.com/justinwojo/swift-dotnet-bindings).

### From an xcframework

```bash
dotnet run --project src/Swift.Bindings/src -- \
  --xcframework MyLibrary.xcframework \
  -o output/
```

### From individual files

```bash
dotnet run --project src/Swift.Bindings/src -- \
  -a MyLibrary.abi.json \
  -d MyLibrary.dylib \
  -t MyLibrary.tbd \
  -o output/
```

### What gets generated

**Swift frameworks:**

| File | Purpose |
|------|---------|
| `{Module}.cs` | Module prelude — shared header, free functions, module-level trailers |
| `{Module}.Types.{Type}.cs` | C# bindings, **one file per top-level type** (P/Invoke declarations, type wrappers). A nested type stays in its parent's file. |
| `{Module}.Wrapper.swift` | Swift wrapper (async, protocol dispatch, etc.) |
| `{Module}SwiftBindings.xcframework/` | Compiled Swift wrapper |
| `{Module}.SwiftUIBridge.cs` + `.swift` | SwiftUI bridge (if views detected) |
| `{Module}.Swift.{Platform}.csproj` + `.targets` | Ready-to-build project and NuGet targets |
| `{Module}.api-surface.md` | Generated member list — the emitted methods, free functions, properties, and subscripts, grouped by containing type. Also packed as the binding package's README. |
| `binding-report.json` | Coverage report — what was bound and what was skipped |
| `binding-failure-report.json` | Written **only when generation fails** — structured evidence for the failure. Cleared by the next successful run. |

> **File names use the C# namespace**, which defaults to the Swift module name (see [Customization](Customization) if you override it). The C# output was a single `{Module}.cs` in earlier releases; it is now split so a type's generated code is easy to find and diff. Nothing about the public API changed — the generated project compiles the whole `{Module}.Types.*.cs` set for you. `{Module}.api-surface.md` is regenerated on every build from the members the generator actually emitted, so it's a closer answer to "what does this binding expose?" than the Swift source — it also ships as the binding package's README. Absence there means the member was not emitted. Additive convenience overloads (a `string` parameter standing in for a `URL`, an `int` standing in for `nint`) are a deliberate exception and may be present in the C# without a row.

**ObjC frameworks** (auto-detected):

| File | Purpose |
|------|---------|
| `ApiDefinition.cs` | Binding interface definitions (`[BaseType]`, `[Export]`, `[Protocol]`) |
| `StructsAndEnums.cs` | Enums, structs, constants, C functions |
| `BgenDelegates.cs` | Block-based callback delegate definitions |
| `{Module}.ObjC.{Platform}.csproj` | Ready-to-build binding project |

See [Customization](Customization) for the full set of CLI options.

---

## Building an xcframework from SPM

Many Swift libraries are distributed as SPM packages rather than prebuilt xcframeworks. Use the companion tool [spm-to-xcframework](https://github.com/justinwojo/spm-to-xcframework) to build them:

```bash
git clone https://github.com/justinwojo/spm-to-xcframework.git

# Run the self-contained script directly (Python 3, no Swift build needed):
spm-to-xcframework/spm-to-xcframework https://github.com/kean/Nuke -v 12.8.0

# From a local package path:
spm-to-xcframework/spm-to-xcframework /path/to/package
```

For repeated use, add it to PATH:

```bash
export PATH="$PWD/spm-to-xcframework:$PATH"
spm-to-xcframework https://github.com/kean/Nuke -v 12.8.0
```

The output xcframework is ready to use with Swift Bindings. See the tool's full [README](https://github.com/justinwojo/spm-to-xcframework#usage) for `--product`, `--binary`, `--include-deps`, revision pinning, and more.

<details>
<summary>Manual Xcode approach</summary>

1. Build for your target platform(s):
   ```bash
   xcodebuild archive -scheme MyLibrary -destination "generic/platform=iOS" \
     -archivePath ./build/ios SKIP_INSTALL=NO BUILD_LIBRARY_FOR_DISTRIBUTION=YES
   xcodebuild archive -scheme MyLibrary -destination "generic/platform=iOS Simulator" \
     -archivePath ./build/sim SKIP_INSTALL=NO BUILD_LIBRARY_FOR_DISTRIBUTION=YES
   ```
2. Create the xcframework:
   ```bash
   xcodebuild -create-xcframework \
     -framework ./build/ios.xcarchive/Products/Library/Frameworks/MyLibrary.framework \
     -framework ./build/sim.xcarchive/Products/Library/Frameworks/MyLibrary.framework \
     -output MyLibrary.xcframework
   ```

`BUILD_LIBRARY_FOR_DISTRIBUTION=YES` is required. The framework must be dynamic (not a static `.a` archive).

</details>

Direct SPM integration (`<SwiftPackage>` items) is planned for a future release.

---

## Binding Report

Every generator run produces a `binding-report.json` showing what was bound and what was skipped:

```json
{
  "ModuleName": "MyLibrary",
  "TotalTypes": 60,
  "EmittedTypes": 60,
  "SkippedTypes": 0,
  "TotalMembers": 352,
  "EmittedMembers": 295,
  "SkippedMembers": 57
}
```

Skipped members include a reason (e.g., `UnsupportedSignature`, `UnsupportedClosure`, `AnyTypeFallback`). The report helps you understand coverage gaps and decide if manual Swift wrappers are needed. See [Troubleshooting — Binding Report Analysis](Troubleshooting#binding-report-analysis) for the full list of skip reasons.

> **A skipped member is meant to cost you that member, not your build.** In standalone generation (`--xcframework`), the generator compiles the C# it just emitted; anything that doesn't compile is withdrawn and the module re-emitted without it, until what remains compiles clean. If that can't be reached, the generator fails the run and writes `binding-failure-report.json` rather than handing you a package that breaks downstream. The intent is a partial binding with those members documented as absent. (Under the MSBuild SDK the wrapper and C# are compiled by the project build, so that check happens there instead.) Each drop also leaves an inline `// Unsupported: …` comment at its site in the generated C#.

---

## Upgrading

If you already have Swift Bindings installed, see the **[Upgrading guide](Upgrading)**. Moving from 0.20.x to 11.x or from 11.0 to 11.1 does not require changing .NET or Xcode, but you do need to regenerate your bindings.

## Next Steps

- **[Supported Features](Supported-Features)** — What Swift features are covered
- **[Customization](Customization)** — CLI options, MSBuild properties, namespace control
- **[Multi-Framework Libraries](Multi-Framework-Libraries)** — Binding multi-module libraries with internal dependencies
- **[Publishing](Publishing)** — Packaging and distributing your bindings via NuGet
- **[SwiftUI Interop](SwiftUI-Interop)** — SwiftUI bridge usage and bridge hints
- **[Troubleshooting](Troubleshooting)** — Common errors and fixes
- **[Known Limitations](Known-Limitations)** — Platform constraints and workarounds
