# Upgrading

When a new version of Swift Bindings is released, follow these steps to update your tooling.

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
<Project Sdk="SwiftBindings.Sdk/0.1.0">

<!-- After -->
<Project Sdk="SwiftBindings.Sdk/0.2.0">
```

The SDK automatically references the matching version of `SwiftBindings.Runtime`, so updating the SDK version is all you need — the runtime updates automatically.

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
