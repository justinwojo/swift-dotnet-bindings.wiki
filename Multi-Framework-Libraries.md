# Multi-Framework Libraries

Some Swift vendors distribute their SDK as multiple interconnected frameworks. Stripe, for example, ships 14 frameworks — `StripeCore`, `StripePayments`, `StripePaymentSheet`, and so on — where higher-level modules import lower-level ones. This guide covers everything you need to bind these multi-framework libraries to .NET.

> **Single-framework library?** If your library is a single xcframework with no Swift-level dependencies on other custom frameworks, the [Getting Started](Getting-Started) guide is all you need. Come back here when you have two or more frameworks that depend on each other.

## When You Need Multiple Binding Projects

The SDK supports **one xcframework per binding project**. If a vendor ships multiple frameworks, you create one binding project per framework.

**Single-product libraries** (Nuke, Lottie, Alamofire) need one project:

```
nuke-bindings/
└── SwiftBindings.Nuke.csproj
```

**Multi-product vendors** (Stripe, Firebase) need one project per public framework, grouped under a vendor directory:

```
payments-bindings/
├── PaymentsCore/
│   ├── SwiftBindings.Payments.Core.csproj
│   └── PaymentsCore.xcframework/
├── PaymentsAuth/
│   ├── SwiftBindings.Payments.Auth.csproj
│   └── PaymentsAuth.xcframework/
├── PaymentsUI/
│   ├── SwiftBindings.Payments.UI.csproj
│   └── PaymentsUI.xcframework/
└── PaymentsCrypto/          ← internal (ObjC-only), no csproj
    └── PaymentsCrypto.xcframework/
```

**Rule of thumb:** Create a vendor directory when there are 2+ frameworks from the same source repository, or when frameworks share a build step.

---

## Dependency Mechanisms

Multi-framework bindings have two declaration mechanisms: `ProjectReference` for sibling binding projects, and `SwiftFrameworkDependency` for everything else (internal frameworks, external pre-built xcframeworks). The generator's module database is a third concept that almost never needs manual configuration — the SDK handles it automatically.

### ProjectReference

Standard MSBuild project references between sibling binding projects. **This is the only mechanism you need for sibling dependencies** — the SDK wires each of the downstream build stages to the referenced project through the appropriate MSBuild hook, so the generator sees the sibling's source xcframework, the wrapper compiler sees the sibling's wrapper xcframework, and NuGet pack sees the sibling as a package dependency.

```xml
<!-- SwiftBindings.Payments.Auth.csproj -->
<ItemGroup>
  <ProjectReference Include="../PaymentsCore/SwiftBindings.Payments.Core.csproj" />
</ItemGroup>
```

**What it does:**
- **Generator cross-module type resolution** — before the generator runs, the SDK scans each `ProjectReference` directory for `*.xcframework` and passes it as `--framework-dependency`. The generator parses the dependency's ABI JSON directly from the xcframework and loads its types in-memory, so cross-module parameters and return values resolve to their proper C# types instead of falling back to `AnyType`. No pre-built module database file is required — sibling xcframeworks are pre-built inputs that exist alongside the dependency csproj, so they are available on clean builds.
- **C# compilation** — resolves types from the dependency binding project at compile time
- **Wrapper compilation** — provides `-F` search paths so `swiftc` can find the dependency's wrapper xcframework (after the dependency project has built)
- **Native reference propagation** — the dependency's source, wrapper, and bridge xcframeworks flow through `GetNativeManifest` to the consuming app bundle
- **NuGet packaging** — `dotnet pack` converts `ProjectReference` to `PackageReference`, giving consumers transitive dependencies

For a sibling binding project, `ProjectReference` alone is sufficient. You do **not** need to duplicate the declaration with a `<SwiftFrameworkDependency>` item.

A reference with `ReferenceOutputAssembly="false"` only sets the build order, so none of the above applies to it. Use this when you only need the other project to download or build an xcframework that you declare as a `<SwiftFrameworkDependency>`.

### SwiftFrameworkDependency

Use `SwiftFrameworkDependency` for dependencies that have no sibling binding csproj to reference — internal frameworks (ObjC-only or binary-only helpers without public Swift API), and external pre-built xcframeworks that live outside the vendor directory. For sibling binding projects, prefer `ProjectReference`.

```xml
<!-- External / sibling package: native search path. Pair with a PackageReference. -->
<SwiftFrameworkDependency Include="path/to/External.xcframework"
                          PackageId="SwiftBindings.External"
                          PackageVersion="1.0.0" />
<PackageReference Include="SwiftBindings.External" Version="1.0.0" />
```

**What it does:**
- **Generator analysis** — provides the xcframework path so the generator can parse its ABI JSON and resolve cross-module types
- **Wrapper compilation** — adds `-F` search paths so `swiftc` can find the dependency module
- **Wrapper link** — links a **static** dependency's code into the wrapper (see [Static dependencies](#static-dependencies-are-linked-into-the-wrapper))
- **Pack-time identity** — for a **dynamic** dependency, `PackageId` and `PackageVersion` name the NuGet package that ships it so `dotnet pack` can validate the dependency graph. They do **not** inject a `<PackageReference>`.

**What it does NOT do:**
- Put the dependency's C# assembly on this project's compile
- Auto-inject a `<PackageReference>` into this project or into the nupkg
- Bundle a dynamic dependency's xcframework into *this* package

The SFD is the native half; the `PackageReference` (or a `<ProjectReference>` for a sibling) is the managed half. Missing the managed ref is `SWIFTBIND081` (`CS0246` on a generated type name). A dependency that is genuinely native-only and whose types never reach the generated C# can opt out with `NativeOnly="true"`.

For a dynamic dependency, `PackageId` and `PackageVersion` are **required at pack time**, and missing either is error `SWIFTBIND040`. A static dependency needs neither. A plain `dotnet build` does not check this metadata. If `dotnet build` reports `SWIFTBIND040`, the Swift wrapper is stale. Delete the project's `obj` folder and rebuild.

### Static dependencies are linked into the wrapper

The SDK inspects each slice of a `<SwiftFrameworkDependency>`. When every slice is a static archive (a library-type xcframework of `.a` files) or a static framework, the binding's Swift wrapper links the code it uses, so the wrapper framework your package ships already carries it.

- **No metadata, no reference.** The item needs no `PackageId` or `PackageVersion`, and neither the binding nor the app needs a `PackageReference`, `ProjectReference`, or `NativeReference` for the library's native code. Add a managed reference only when the generated C# uses one of the library's types (otherwise the build fails with `CS0246`).
- **Unreferenced code is dropped.** As with any static link, the linker keeps only the archive members the wrapper uses. If the library has components that register themselves from static initializers (C constructors, C++ global objects, Objective-C `+load`) and nothing references them, add `ForceLoad="true"` (library-type xcframeworks only) to link the whole archive:

  ```xml
  <SwiftFrameworkDependency Include="../Common.xcframework" ForceLoad="true" />
  ```

- **One copy per app.** The wrapper is the only image that carries the library. Shipping the same archive another way gives the app a second copy, causing duplicate Objective-C class definitions and separate static state so registrations in one copy are invisible to the other. The SDK warns with `SWIFTBIND147` when a `NativeReference` or a referenced assembly (such as a classic Objective-C binding) ships a library with the same name. Because the check matches by name only, two unrelated libraries that share a name also trigger it.

#### Depending on a classic Objective-C binding of the same library

In a common scenario, a vendor ships a static library, and an existing .NET Objective-C binding package (`IsBindingProject`, with its own `NativeReference` to the archive) already binds part of it. Your Swift library links against the same archive.

- **If your binding's API does not use the classic binding's types** (the usual case), declare the archive as a `<SwiftFrameworkDependency>` with no metadata (plus `ForceLoad="true"` if it registers from static initializers), and do **not** reference the classic package. The app gets a single copy through your wrapper. If an app also needs the classic binding's API, use a dynamic build of the library or depend on only one of the packages.
- **If your binding's API does use its types**, you need the reference, and the app gets two copies (`SWIFTBIND147`). A static library cannot be shared between two images. Publish a **dynamic** xcframework of it and have both packages depend on that instead.

A `<ProjectReference>` to a classic binding project does not link its archive into your wrapper. If a static xcframework is in that project's directory, the build fails with `SWIFTBIND146` because you must declare it as a `<SwiftFrameworkDependency>` to link it (and to set `ForceLoad`). An xcframework with both static and dynamic slices also fails with `SWIFTBIND146`. Either declare it with the shipping package's `PackageId` and `PackageVersion` and keep the reference (which duplicates its static slices in the app), or use a build that is dynamic in every slice. An xcframework in a non-SwiftBindings project's directory is linked automatically only when every slice is a dynamic framework. If a SwiftBindings project in the same directory already binds that xcframework (by declaring it or discovering it as its only xcframework), the SDK treats it as belonging to that project.

### ModuleDatabase

The generator already produces a `{Module}Database.xml` alongside its generated output and, for local multi-framework builds, you almost never need to think about it. The generator resolves cross-module types by parsing each dependency's ABI JSON directly from the xcframework at generation time — no pre-built database file is required.

The database file matters only for **NuGet package consumption**: when a binding project depends on an upstream binding via `PackageReference` (not `ProjectReference`), the upstream's `{Module}Database.xml` ships inside the package under `buildTransitive/` and is picked up automatically by the downstream generator. This is handled by the SDK — you don't need to configure anything.

Advanced escape hatches (rarely needed):

1. **`ModuleDatabasePath` on `SwiftFrameworkDependency`** — point the generator at an explicit database file when the xcframework layout is non-standard
2. **`<SwiftModuleDatabase>` item** — same as above, as a standalone item

### When to Use Each

| Scenario | Mechanism |
|----------|-----------|
| Sibling binding project (same solution) | `ProjectReference` only |
| Internal static library or static framework | `SwiftFrameworkDependency` with no metadata (add `ForceLoad="true"` if it registers from static initializers). The wrapper carries it |
| Internal dynamic framework (ObjC-only, no bindings) | `SwiftFrameworkDependency` for **build**. Publish it as its own NuGet package and reference that (`PackageId`/`PackageVersion`), or exclude it before `dotnet pack` |
| Classic Objective-C binding of a static library you also link | `SwiftFrameworkDependency` for the archive, with no reference to the classic package unless your API uses its types (see [above](#depending-on-a-classic-objective-c-binding-of-the-same-library)) |
| External pre-built xcframework | `SwiftFrameworkDependency` **and** matching `PackageReference` (both required) |
| NuGet package dependency | `PackageReference` for restore + `SwiftFrameworkDependency` if this project also needs the xcframework at generation time |

For sibling binding projects, `ProjectReference` alone is sufficient — the SDK auto-discovers the sibling xcframework and the generator handles cross-module type resolution on the first build.

---

## Internal vs Public Dependencies

Vendor SDKs often include frameworks that are implementation details — ObjC-only helper libraries, internal utilities, or non-public modules that other public frameworks link against at runtime.

In the example above, `PaymentsCrypto` is an internal ObjC-only framework. It has no Swift module, so there's nothing to bind — but `PaymentsAuth` links against it at runtime.

### Identifying internal frameworks

Internal frameworks typically:
- Have no `.swiftmodule` directory (ObjC-only)
- Are not documented as public API by the vendor
- Are required at runtime by other public frameworks

### Handling internal frameworks

Internal frameworks:
- **Do get an xcframework** — they're needed for wrapper compilation search paths and at runtime
- **Do NOT get a binding project** — there's no Swift API to bind
- **Are declared as `SwiftFrameworkDependency`** — so the wrapper compiler can find them

What happens at pack time depends on how the framework is linked:

- **Static** (`.a` archives or a static framework): the wrapper links its code and your package carries it. Declare it with no metadata. Nothing else is needed at pack time or in the app.
- **Dynamic**: the wrapper loads it at runtime, and your package does not ship it. Either publish it as its own NuGet package (setting `PackageId` and `PackageVersion` on the item and adding a matching `<PackageReference>`), or remove the item before `dotnet pack` and have consumers add a `NativeReference`. Otherwise, `dotnet pack` fails with `SWIFTBIND040`.

```xml
<!-- SwiftBindings.Payments.Auth.csproj -->
<ItemGroup>
  <!-- Public dependency — use ProjectReference -->
  <ProjectReference Include="../PaymentsCore/SwiftBindings.Payments.Core.csproj" />

  <!-- Internal static library: linked into this binding's wrapper. -->
  <SwiftFrameworkDependency Include="../PaymentsCrypto/PaymentsCrypto.xcframework"
                            NativeOnly="true" />
</ItemGroup>
```

`NativeOnly="true"` tells the SDK the item is not expected to contribute C# types, so `SWIFTBIND081` will not fire. It does **not** disable `SWIFTBIND040` for a dynamic framework. You must still set `PackageId` and `PackageVersion`, or remove the item before `dotnet pack`.

> **Only declare frameworks that your Swift module actually `import`s.** Declaring unused dependencies won't break the build, but it clutters the build graph and slows generation. ObjC-only xcframeworks are a supported dependency kind — the generator detects them via the framework's `module.modulemap`, adds them to the wrapper compiler's `-F` search path, and simply skips them during Swift ABI parsing (since there's no Swift type surface to load). What the generator does reject is a xcframework that has **neither** a Swift `.swiftmodule` **nor** an ObjC `module.modulemap` — typically a Swift framework built without library evolution support, which should not be used as a binding dependency at all.

### Runtime bundling of internal frameworks

A **static** internal framework needs nothing extra at runtime because its code is already in the binding's wrapper. A **dynamic** one must be in the app bundle. Since `SwiftFrameworkDependency` does not bundle a dynamic xcframework into the NuGet package, if you removed the item before `dotnet pack`, consumers must add it as a `NativeReference` in their app project:

```xml
<!-- Consumer app project -->
<ItemGroup>
  <PackageReference Include="SwiftBindings.Payments.Auth" Version="2.0.0" />
  <NativeReference Include="path/to/PaymentsCrypto.xcframework">
    <Kind>Framework</Kind>
    <SmartLink>true</SmartLink>
  </NativeReference>
</ItemGroup>
```

> For `ProjectReference` consumers (local development), dynamic internal frameworks propagate automatically. The manual `NativeReference` is only needed by NuGet package consumers. Never add a `NativeReference` for a static dependency, or the app will get a second copy of its code.

---

## Two-Pass Build Pattern (wrapper compilation only)

> **Scope:** This section is about **Swift wrapper compilation** ordering, not C# type resolution. Cross-module C# types are resolved on the first build via the generator's direct ABI parsing — no two-pass is needed for that. You may still encounter a two-pass requirement for **wrapper compilation** in specific scenarios described below.

Each binding project emits a Swift wrapper xcframework (`{Module}SwiftBindings.xcframework`) that the C# runtime calls into. Compiling a downstream module's wrapper (e.g., `PaymentsAuth`'s) needs the **upstream module's wrapper xcframework** (e.g., `PaymentsCore`'s) on the `-F` search path. If the upstream's wrapper doesn't exist yet, downstream wrapper compilation fails with `SWIFTBIND051` ("no such module '…SwiftBindings'"). (`SWIFTBIND050` is xcframework *slicing* — a missing platform slice in the source xcframework — and is a different failure.)

### When a single pass is enough

When you build a downstream project with `dotnet build PaymentsUI.csproj` and `PaymentsUI` has `ProjectReference` items pointing at its upstream siblings, MSBuild recursively builds the upstream projects first (including their wrapper compile) before downstream wrapper compilation runs. This is the common case and **completes in one invocation**.

### When a second pass is needed

You may still need a second pass when:

- **Projects are built individually in the wrong order.** For example, `dotnet build PaymentsUI.csproj` before `PaymentsCore` has ever been built, with `PaymentsCore` declared only as a `SwiftFrameworkDependency` (no `ProjectReference`) — MSBuild has no reason to build `PaymentsCore` first, so its wrapper xcframework is missing.
- **A CI step builds each csproj one-at-a-time and tolerates failures.** The SDK emits a hint message in this case suggesting a rebuild after upstream projects complete.
- **Wrapper output was cleaned** while the downstream project's fingerprint is still valid. The fingerprint skip logic detects this and forces a wrapper-only recompile on the next build, which may need the upstream to be rebuilt too.

### How to run a two-pass build

Build all projects twice, tolerating failures on the first pass:

```bash
# Pass 1: generate bindings and build whatever wrappers can be built
for project in PaymentsCore PaymentsAuth PaymentsUI; do
  dotnet build payments-bindings/$project/SwiftBindings.Payments.$project.csproj || true
done

# Pass 2: wrapper compilation succeeds (generation is skipped via fingerprint)
for project in PaymentsCore PaymentsAuth PaymentsUI; do
  dotnet build payments-bindings/$project/SwiftBindings.Payments.$project.csproj
done
```

> **Tip:** If you declare sibling dependencies as `ProjectReference`, a single top-level `dotnet build` on the leaf-most consumer typically builds the whole graph in correct order in one shot — no two-pass needed.

---

## Naming Conventions

Two naming patterns are common:

- **`{Library}.Swift.iOS`** — used when binding your own library or a single third-party library. This is the default from `dotnet new swift-binding` (e.g., `Nuke.Swift.iOS`).
- **`SwiftBindings.{Vendor}.{Module}`** — used for multi-product vendor SDKs where packages share a vendor prefix (e.g., `SwiftBindings.Stripe.Core`, `SwiftBindings.Stripe.Payments`). This is the convention used by the [swift-dotnet-packages](https://github.com/justinwojo/swift-dotnet-packages) repo.

Both are valid. Choose based on whether you're publishing a single package or a family of related packages.

---

## Complete Worked Example

This walkthrough binds a fictional "Payments" vendor SDK with four frameworks:

| Framework | Type | Dependencies |
|-----------|------|-------------|
| `PaymentsCore` | Public (Swift) | None |
| `PaymentsCrypto` | Internal (ObjC-only) | None |
| `PaymentsAuth` | Public (Swift) | `PaymentsCore`, `PaymentsCrypto` |
| `PaymentsUI` | Public (Swift) | `PaymentsCore`, `PaymentsAuth` |

### Directory layout

```
payments-bindings/
├── PaymentsCore/
│   ├── SwiftBindings.Payments.Core.csproj
│   ├── PaymentsCore.xcframework/
│   └── README.md
├── PaymentsCrypto/
│   └── PaymentsCrypto.xcframework/     ← internal, no csproj
├── PaymentsAuth/
│   ├── SwiftBindings.Payments.Auth.csproj
│   ├── PaymentsAuth.xcframework/
│   └── README.md
└── PaymentsUI/
    ├── SwiftBindings.Payments.UI.csproj
    ├── PaymentsUI.xcframework/
    └── README.md
```

### PaymentsCore (leaf module, no dependencies)

```xml
<!-- PaymentsCore/SwiftBindings.Payments.Core.csproj -->
<Project Sdk="SwiftBindings.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0-ios</TargetFramework>
    <PackageId>SwiftBindings.Payments.Core</PackageId>
    <Version>2.0.0</Version>
  </PropertyGroup>
</Project>
```

### PaymentsAuth (depends on PaymentsCore + internal PaymentsCrypto)

Sibling public dependencies use `ProjectReference`. The internal ObjC-only `PaymentsCrypto` has no sibling csproj, so it stays as `SwiftFrameworkDependency`.

```xml
<!-- PaymentsAuth/SwiftBindings.Payments.Auth.csproj -->
<Project Sdk="SwiftBindings.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0-ios</TargetFramework>
    <PackageId>SwiftBindings.Payments.Auth</PackageId>
    <Version>2.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <!-- Sibling public dep — xcframework auto-discovered from ../PaymentsCore/ -->
    <ProjectReference Include="../PaymentsCore/SwiftBindings.Payments.Core.csproj" />

    <!-- Internal ObjC-only: no sibling csproj, declare the xcframework directly -->
    <SwiftFrameworkDependency Include="../PaymentsCrypto/PaymentsCrypto.xcframework" />
  </ItemGroup>
</Project>
```

### PaymentsUI (depends on PaymentsCore + PaymentsAuth)

```xml
<!-- PaymentsUI/SwiftBindings.Payments.UI.csproj -->
<Project Sdk="SwiftBindings.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0-ios</TargetFramework>
    <PackageId>SwiftBindings.Payments.UI</PackageId>
    <Version>2.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="../PaymentsCore/SwiftBindings.Payments.Core.csproj" />
    <ProjectReference Include="../PaymentsAuth/SwiftBindings.Payments.Auth.csproj" />

    <!-- PaymentsCrypto propagates transitively from PaymentsAuth's NativeReference,
         so PaymentsUI does not need to redeclare it. -->
  </ItemGroup>
</Project>
```

### Build

A single `dotnet build` on the leaf-most consumer (`PaymentsUI`) builds the entire graph in the correct order via `ProjectReference`:

```bash
dotnet build PaymentsUI/SwiftBindings.Payments.UI.csproj
```

If you prefer to build projects individually, build upstream first so the wrapper xcframeworks are available when downstream wrapper compilation runs:

```bash
dotnet build PaymentsCore/SwiftBindings.Payments.Core.csproj
dotnet build PaymentsAuth/SwiftBindings.Payments.Auth.csproj
dotnet build PaymentsUI/SwiftBindings.Payments.UI.csproj
```

---

## Packaging Considerations

### Version coordination

All frameworks from the same vendor should use the same version number. Set `<Version>` explicitly in each `.csproj` rather than relying on auto-extraction, since xcframeworks often use Xcode's default placeholder version (`SWIFTBIND020`).

```xml
<PropertyGroup>
  <Version>2.0.0</Version>
</PropertyGroup>
```

### How dotnet pack handles multi-framework deps

When you run `dotnet pack` on a project with `<ProjectReference>` items, MSBuild converts them to `<PackageReference>` entries in the `.nuspec`. Consumers who install `SwiftBindings.Payments.UI` automatically get `SwiftBindings.Payments.Auth` and `SwiftBindings.Payments.Core` as transitive dependencies.

`<SwiftFrameworkDependency>` does **not** inject `<PackageReference>` entries. Pack requires `PackageId`/`PackageVersion` on every SFD (`SWIFTBIND040`) and a matching `<PackageReference>` or `<ProjectReference>` on this project so NuGet restore actually pulls the dependency (`SWIFTBIND081`). Sibling `ProjectReference`s are converted to package dependencies by `dotnet pack` as usual.

### Wrapper architectures

Before packing, ensure `SwiftWrapperArchitectures` is set to `all` (the default). If you overrode it to `simulator` during development, the pack will fail with `SWIFTBIND030`:

```bash
# Explicitly set for pack
dotnet pack -p:SwiftWrapperArchitectures=all
```

### Pack order

Pack leaf dependencies first. While `dotnet pack` resolves project references locally, the resulting `.nupkg` files reference each other by `PackageId` and `Version` — so all versions must be consistent across the vendor.

---

## Automatic Dependency Detection

The SDK can auto-detect framework dependencies by analyzing binary linkage. When `SwiftAutoDetectDependencies` is `true` (the default), the build:

1. Parses the main xcframework's binary to find imported modules
2. Searches for sibling binding projects matching those modules
3. Auto-injects `<ProjectReference>` items for found siblings
4. Emits `SWIFTBIND080` warnings for unresolved dependencies with guidance on how to add them

This means a minimal `.csproj` with just `<TargetFramework>` can often build correctly — the SDK figures out the dependency graph. However, for complex vendors with internal frameworks, you'll typically need explicit `<SwiftFrameworkDependency>` items for the internal modules since they don't have sibling binding projects to auto-discover.

To disable auto-detection:

```xml
<PropertyGroup>
  <SwiftAutoDetectDependencies>false</SwiftAutoDetectDependencies>
</PropertyGroup>
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `SWIFTBIND051`: "no such module 'PaymentsCoreSwiftBindings'" | Missing **wrapper** xcframework on the search path (or the wrapper failed to compile) | Add `<ProjectReference>` so MSBuild builds the upstream wrapper first, or declare the dependency xcframework as `<SwiftFrameworkDependency>`. `SWIFTBIND050` is a different error — source xcframework *slicing*. |
| `SWIFTBIND040` at pack | An SFD is missing `PackageId` or `PackageVersion` | Add both, plus a matching `<PackageReference>`, or remove the SFD before pack. Not a warning. |
| `SWIFTBIND081` | An SFD has a `PackageId` but no matching managed reference | Add the `<PackageReference>` / `<ProjectReference>`, or mark the item `NativeOnly="true"` if no C# types from it can reach this binding. |
| `SWIFTBIND060`: types were skipped | Generator couldn't resolve dependency types | Ensure the dependency is declared (as `ProjectReference` for siblings, or `SwiftFrameworkDependency` for internal/external xcframeworks) — the generator resolves cross-module types automatically once the xcframework is on its dependency list |
| `SWIFTBIND080`: cross-module dependency detected | Auto-detection found an import with no matching project | Add `<ProjectReference>` (sibling project) or `<SwiftFrameworkDependency>` (external xcframework) as suggested in the warning |
| `CS0246`: type not found during C# compilation | Missing `<ProjectReference>` to the project that defines the type | Add `<ProjectReference>` to the dependency binding project |
| Generator error: "no Swift module and no ObjC module.modulemap" | Declared `SwiftFrameworkDependency` is neither a Swift framework (with library evolution) nor an ObjC framework (with a modulemap) | Remove the declaration — this xcframework can't be used as a generator input. Swift frameworks built without library evolution have no stable ABI and can't be bound; binary-only link-time helpers should be consumed as `NativeReference` in the app project instead. |
| Wrapper compiles on pass 2 but not pass 1 | Upstream wrapper xcframework wasn't available when downstream wrapper compiled | Use `ProjectReference` on upstream siblings so MSBuild builds them first in a single invocation; or build upstream projects first when building individually. See [Two-Pass Build Pattern](#two-pass-build-pattern-wrapper-compilation-only). |

See [Troubleshooting](Troubleshooting) for the full error code reference.

---

## Next Steps

- **[Publishing](Publishing)** — Pack and publish NuGet packages for your bindings
- **[Customization](Customization)** — MSBuild properties, item groups, and CLI options
- **[Troubleshooting](Troubleshooting)** — Full error code reference and common fixes
- **[Getting Started](Getting-Started)** — Single-framework quick start
