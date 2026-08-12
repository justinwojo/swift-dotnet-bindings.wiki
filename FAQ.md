# Frequently Asked Questions

## General

### What is this project?

Swift Bindings generates C# bindings from compiled Swift (or Objective-C) frameworks, so you can call native Apple libraries from .NET apps — without writing any interop code by hand. See [Home](Home) for the full overview.

### I'm already on an older SDK. What breaks when I move to 0.19.0?

Two source-breaking rename waves (Objective-C Swift-import names, and overloads named from labels/types instead of `Foo2`) plus one silent SwiftUI `Bool`-default change. See [Upgrading](Upgrading).

### Are there any published library samples?

Yes! The [swift-dotnet-packages](https://github.com/justinwojo/swift-dotnet-packages) repo provides ready-to-use NuGet packages for popular third-party libraries:

- **[SwiftBindings.Nuke](https://www.nuget.org/packages/SwiftBindings.Nuke/)** — async image loading ([Nuke](https://github.com/kean/Nuke))
- **[SwiftBindings.Lottie](https://www.nuget.org/packages/SwiftBindings.Lottie/)** — animation playback ([Lottie](https://github.com/airbnb/lottie-ios))

…plus pre-built bindings for a growing set of **Apple frameworks** (StoreKit 2, CryptoKit, MusicKit, WeatherKit, RoomPlan, WorkoutKit, TipKit, LiveCommunicationKit, FamilyControls, Translation, ProximityReader, RealityKit, RealityFoundation, Matter, MatterSupport, ActivityKit), each shipped as `SwiftBindings.Apple.{Framework}`. See [Apple Frameworks](Apple-Frameworks) for the full list.

Just install with `dotnet add package SwiftBindings.Nuke` (or any other package) and start using it immediately — no generator, no xcframework, no Swift knowledge needed. There's also a [sample .NET for iOS app](https://github.com/justinwojo/swift-dotnet-packages/tree/main/samples/SwiftBindingsSamples) showing the third-party packages in action.

Follow the [Getting Started](Getting-Started) guide to generate your own binding.

### Do I need to know Swift?

No. You need a compiled `.xcframework` as input, but you don't need to write or understand Swift code. The generator handles everything. The output is a standard NuGet package that any .NET developer can consume.

### Does this work with .NET MAUI?

Yes. The generated NuGet packages are standard .NET libraries targeting Apple platforms (`net10.0-ios`, `net10.0-macos`, etc.). They work in any .NET app, including MAUI, and the consumer NuGet targets automatically bundle native frameworks into the app.

### What platforms are supported?

- **iOS** (device + simulator)
- **macOS** (native)
- **Mac Catalyst**
- **tvOS** (device + simulator)

Both CPU architectures are covered: `arm64` (Apple Silicon) and `x86_64` (Intel). Pre-built `SwiftBindings.Apple.*` packages ship both native slices, so the same package works on Intel Macs, Rosetta, and x64 simulators with no extra configuration; for your own bindings the SDK emits an `x86_64` slice automatically when the source xcframework includes one. The one runtime caveat is that `net10.0-maccatalyst` apps on Intel default to the Mono interpreter — see [Known Limitations: CPU Architectures](Known-Limitations#cpu-architectures-apple-silicon-and-intel-x86_64).

The generator itself runs on macOS only (it requires Xcode tooling). The generated bindings target whichever Apple platform you choose.

### Does this require .NET 10?

Yes. Swift Bindings targets `net10.0-*` TFMs and requires the .NET 10 SDK with the appropriate platform workload installed.

### What about .NET 11 and CoreCLR?

.NET 11 introduces the CoreCLR runtime on mobile platforms (iOS and Android). It is our intention to support CoreCLR-based Swift bindings before .NET 11 reaches general availability (GA). No implementation work has landed on this yet — it's a stated direction, not a shipped capability — but CoreCLR binding support will be developed and supported ahead of the .NET 11 GA release. (Today, generated bindings run on Mono on the iOS Simulator and NativeAOT on device, and CoreCLR already backs native macOS builds.)

---

## Frameworks

### My library is an SPM package, not an xcframework. What do I do?

Build it into an xcframework first. The easiest way is [spm-to-xcframework](https://github.com/justinwojo/spm-to-xcframework), which handles the entire process automatically. See [Building an xcframework from SPM](Getting-Started#building-an-xcframework-from-spm) for details.

### My library is a static library (`.a` archive). Is that supported?

No. Only **dynamic** xcframeworks are supported. If you control the build, rebuild as a dynamic library (`MACH_O_TYPE=mh_dylib`). If it's a vendor SDK, ask the vendor for a dynamic build. See [Troubleshooting](Troubleshooting#swiftbind101-static-xcframework-detected) for alternatives.

### The generator produces empty output / crashes. What's wrong?

The most common cause is the xcframework wasn't built with `BUILD_LIBRARY_FOR_DISTRIBUTION=YES`. This flag enables library evolution mode, which produces the `.swiftinterface` metadata the generator needs. See [Troubleshooting](Troubleshooting#generator-crash-or-emptyincomplete-output).

### Can I bind Objective-C frameworks too?

Yes — the generator auto-detects ObjC frameworks and produces standard `ApiDefinition.cs` + `StructsAndEnums.cs` binding definitions. No flags needed. See [Supported Features: Objective-C Frameworks](Supported-Features#objective-c-frameworks).

---

## Runtime

### Will my app crash on iOS Simulator?

Most APIs work fine on Simulator. The vast majority of P/Invokes use `CallConvCdecl` — either through native thunks (ARM64 and SysV AMD64) or @_cdecl Swift wrappers — and work identically on both Mono (Simulator) and NativeAOT (device). The remaining methods use direct `CallConvSwift`, which works on both runtimes for most patterns. Methods that can't receive thunks or wrappers are annotated with `SB0001` warnings. See [Known Limitations: Calling Convention Architecture](Known-Limitations#calling-convention-architecture).

### Should I use NativeAOT?

For production device builds, yes. NativeAOT is the recommended deployment target — it's the default for `dotnet publish` on iOS since .NET 9, produces compact binaries (~2 MB for a test app), and avoids Mono AOT's residual JIT limitations. Most generated P/Invokes use `CallConvCdecl` (via native thunks or @_cdecl wrappers), so Simulator builds on Mono work reliably too — but NativeAOT remains the right choice for shipping apps. Note that NativeAOT has one known issue with custom float-field structs, which the generator handles automatically. See [NativeAOT Deployment](NativeAOT-Deployment).

### Do I need to manage memory manually?

No — the GC finalizer calls `swift_release` automatically (just like Xamarin's ObjC bindings call `release`), so Swift class instances clean up on their own. Use `using` or `Dispose()` only when you want **deterministic** cleanup of scarce resources (file handles, caches, network connections) — the same reason you'd use `using` on a `FileStream`. The `SB1001` analyzer reports an **info-level** diagnostic on undisposed locals as a gentle reminder, not a warning. See [Ownership](Ownership).

---

## Binding Quality

### How much of a library's API gets bound?

The great majority of members. The `binding-report.json` in the output directory documents exactly what was bound and what was skipped (with reasons). See [Binding Report](Getting-Started#binding-report). For the list of members the generator actually emitted, read `{Module}.api-surface.md` — methods, free functions, properties, and subscripts, regenerated on every build, and packed as the binding package's README. Absence there means the member was not emitted.

### What happens to the parts of my library that aren't supported?

They're left out, on purpose, and written down. The aim is a **partial binding that compiles** rather than a binding that breaks your app's build.

In standalone generation (`--xcframework`), the generator **compiles the C# it just emitted** before publishing it. If a member doesn't compile, that member is withdrawn and the module is re-emitted without it, repeating until what's left compiles clean. If the emitted code can't be brought to a clean compile, generation fails outright (with a `binding-failure-report.json`) rather than handing you a package that breaks later. Under the MSBuild SDK the wrapper and C# are compiled by the project build instead, so the check happens there rather than inside the generator.

Every withdrawn member is recorded in two places: an inline `// Unsupported: …` comment at the drop site in the generated C#, and a classified entry in `binding-report.json` with a reason, details, and a recommended workaround. Some members are deliberately kept *visible but uninvokable* instead — marked `[Obsolete]` with a diagnostic ID and throwing `NotSupportedException` — when it's more useful to see at compile time that the right API exists and isn't bridgeable yet than to find it silently absent.

### What about SwiftUI views?

SwiftUI Views are automatically bridged — the generator wraps them in `UIHostingController` and exposes them as `UIViewController` instances you can embed in UIKit or MAUI layouts. You can configure and update view state from C#, but you don't compose SwiftUI view hierarchies from C#. See [SwiftUI Interop](SwiftUI-Interop).

---

## Next Steps

- **[Getting Started](Getting-Started)** — Install and create your first binding
- **[Troubleshooting](Troubleshooting)** — Solutions for specific errors
- **[Upgrading](Upgrading)** — How to move to a newer SDK / Runtime release
