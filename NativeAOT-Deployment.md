# NativeAOT Deployment Guide

This guide covers deploying .NET applications that use Swift bindings with NativeAOT compilation.

## Why NativeAOT?

NativeAOT produces ahead-of-time compiled native code, providing the best runtime experience for Swift interop:

1. **No JIT limitations** — the small percentage of P/Invokes that fall back to direct `CallConvSwift` (where no @_cdecl wrapper or native thunk is available) work correctly on NativeAOT but may encounter Mono JIT limitations in certain frame types
2. **Full AOT compilation** — no JIT compilation overhead, deterministic startup, no finalizer-thread JIT issues
3. **Compact binaries** — NativeAOT produces small native binaries (~2 MB for a test app)

The same generated bindings work on both runtimes. The vast majority of P/Invokes use `CallConvCdecl` — either through native ARM64 thunks or @_cdecl Swift wrappers — and work identically on Mono and NativeAOT. See [Known Limitations: Calling Convention Architecture](Known-Limitations#calling-convention-architecture) for the full breakdown.

> **Note:** NativeAOT has one known calling convention issue: custom C# structs with `float`/`double` fields have values placed in GPR instead of FPR on ARM64. System types like `CGRect` are unaffected. The generator automatically detects float-field structs and routes them through `@_cdecl` wrappers, so this is transparent to consumers.

## Quick Start

### Device deployment (NativeAOT)

Add these properties to your `.csproj`:

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <PublishAotUsingRuntimePack>true</PublishAotUsingRuntimePack>
  <TrimMode>partial</TrimMode>
  <NoWarn>$(NoWarn);IL2026;IL2087;IL2091;IL3050</NoWarn>
</PropertyGroup>
```

Publish for device:

```bash
dotnet publish -c Release
```

### Simulator deployment (Mono)

No special configuration needed. Simulator builds use Mono JIT automatically — NativeAOT does not support `iossimulator-arm64`.

```bash
dotnet build    # Uses Mono, works on simulator
```

## Required `.csproj` Properties

| Property | Value | Purpose |
|----------|-------|---------|
| `PublishAot` | `true` | Enables NativeAOT compilation |
| `PublishAotUsingRuntimePack` | `true` | Uses the NativeAOT runtime pack for iOS |
| `TrimMode` | `partial` | Preserves reflection paths used by `SwiftMarshal` |

### Trimming Warning Suppressions

The Swift runtime uses reflection for tuple marshalling and generic type metadata. These produce trimming analysis warnings that are safe to suppress:

| Warning | Source | Why It's Safe |
|---------|--------|---------------|
| `IL2026` | `SwiftMarshal.MarshalFromSwift<T>` → tuple path | Only affects tuple marshalling; non-tuple paths verified safe |
| `IL2087` | `SwiftMarshal.MarshalToSwift<T>` generic annotations | Same — tuple-specific reflection |
| `IL2091` | `SwiftMarshal.MarshalFromSwift<T>` generic annotations | Same |
| `IL3050` | `TypeMetadata.TryGetTupleTypeMetadata` | `MakeGenericMethod` for tuple metadata construction |

Add to your `.csproj`:

```xml
<NoWarn>$(NoWarn);IL2026;IL2087;IL2091;IL3050</NoWarn>
```

Non-tuple types (primitives, `SwiftString`, `SwiftArray`, `SwiftOptional`, classes, structs) do not use these reflection paths and are fully trimming-safe.

### Trimmer roots are shipped automatically

`SwiftBindings.Runtime` ships an `ILLink.Descriptors.xml` via `buildTransitive`, so the runtime types that NativeAOT needs to keep alive (protocol proxy infrastructure, marshalling helpers, `System.ValueTuple` constructors used by `Optional<(T1,T2)>`, etc.) are rooted automatically. Generated binding packages also contribute their own descriptors when needed. You don't need to author `<TrimmerRootDescriptor>` items in your app — the suppressions above are the only trimming knobs you should normally touch.

## SwiftBindingsInteropMode

Generated binding packages include a `.targets` file that automatically detects your deployment target and adjusts diagnostic behavior.

### How It Works

The `SwiftBindingsInteropMode` property controls whether Mono JIT safety warnings are shown:

| Mode | Behavior | When Used |
|------|----------|-----------|
| `Auto` (default) | Detects `PublishAot` — resolves to `Direct` or `Safe` | Always, unless overridden |
| `Direct` | Suppresses `SB0001` warnings — full API access | NativeAOT builds (`PublishAot=true`) |
| `Safe` | Shows `SB0001` warnings on methods using CallConvSwift fallback | Mono builds (simulator, no `PublishAot`) |

In `Auto` mode (the default), the build system checks `$(PublishAot)`:
- `PublishAot=true` → `Direct` → SB0001 suppressed → clean API, no warnings
- Otherwise → `Safe` → SB0001 visible as warnings on methods using CallConvSwift fallback

`Direct` mode suppresses the *warning*; it does not change IntelliSense. `SB0001` members carry `[EditorBrowsable(Never)]` unconditionally so they don't clutter completion for the majority of consumers, who are on a JIT runtime where these members throw. They remain fully callable and compilable — the `[Obsolete]` message and its wiki link are the discovery path.

### Overriding

To force a specific mode, set it explicitly in your `.csproj`:

```xml
<PropertyGroup>
  <!-- Force full API access regardless of runtime (at your own risk on Mono) -->
  <SwiftBindingsInteropMode>Direct</SwiftBindingsInteropMode>
</PropertyGroup>
```

## Diagnostic IDs

The generator uses custom diagnostic IDs instead of generic `CS0618`/`CS0619`:

| ID | Meaning | Suppressible? |
|----|---------|---------------|
| `SB0001` | **CallConvSwift fallback** — method uses direct `CallConvSwift` P/Invoke (no @_cdecl wrapper or native thunk available). May crash on Mono. Safe on NativeAOT. Also marked `[EditorBrowsable(Never)]`, so it stays out of IntelliSense while remaining callable and compilable. | Yes — auto-suppressed in `Direct` mode |
| `SB0002` | **No usable result** — either the P/Invoke entry point isn't exported by the library (throws `EntryPointNotFoundException` on any runtime), or the return type was emitted with no usable members, so the returned value can't be consumed. | No — always relevant |
| `SB0003` | **Non-dispatchable protocol member** — this member cannot be called on protocol-typed values (e.g., `any MyProtocol`). Throws `NotSupportedException` at runtime. Use a concrete type instead. | No — always relevant |
| `SB0004` | **Empty protocol interface** — all members were skipped during binding generation. The interface exists for type identity but has no callable API surface. | No — always relevant |
| `SB0005` | **Closure parameter not bridgeable** — the method's closure parameter has a shape that can't be called from C# yet, so the parameter is typed `object?` and the body throws `NotSupportedException`. Exposed for visibility only, on every runtime. | No — always relevant |
| `SB0006` | **Protocol proxy unavailable** — the member's reverse-dispatch conformance couldn't be generated, so any read or return could only throw. Emitted as an `[Obsolete]` **error**, so calling it doesn't compile. A setter, where the member has one, still works. | No — a build error by design |
| `SB0008` | **Consume-degraded proxy member** — this position accepts a protocol existential whose proxy conformance was suppressed, so a C#-authored conformer passed here silently never gets called back from Swift. A Swift-vended value round-trips normally. | No — always relevant |
| `SB1001` | **Undisposed ISwiftObject** — Roslyn analyzer **info-level** diagnostic when a local `ISwiftObject` variable isn't disposed via `using` or `Dispose()`. The GC finalizer handles cleanup safely on both runtimes; this is a gentle reminder for deterministic cleanup of scarce resources. | No — always relevant |
| `SB1002` | **Possible retain cycle** — Roslyn analyzer warning when a callback passed to a Swift-backed object captures that same object. If the callback is stored, the cycle spans both heaps and neither runtime can break it. Capture a `WeakSwiftReference<T>` instead. | No — always relevant |

Note that `SwiftBindingsInteropMode` governs **`SB0001` only** — it is the one diagnostic whose relevance depends on the runtime. Every other ID above describes a condition that holds on Mono and NativeAOT alike, which is why none of them is mode-suppressed.

### Why Custom Diagnostic IDs?

Custom IDs (`SB0001`–`SB0006` and `SB0008`; `SB0007` is reserved) are emitted as `[Obsolete]` attributes in generated code. `SB1001` and `SB1002` come from the Roslyn analyzers shipped with the runtime package. All IDs are scoped to Swift binding packages — suppressing `SB0001` does not affect `[Obsolete]` warnings from other packages, unlike suppressing `CS0618` globally which would hide unrelated deprecation warnings.

## Dual-Runtime Compatibility

The same generated bindings work on both Mono and NativeAOT without code changes. The vast majority of P/Invokes use `CallConvCdecl` (via native thunks or @_cdecl wrappers), which works identically on both runtimes. The remaining methods use direct `CallConvSwift`:

```
┌───────────────────────────────┐     ┌───────────────────────────────┐
│   Simulator (Mono JIT)        │     │   Device (NativeAOT)          │
├───────────────────────────────┤     ├───────────────────────────────┤
│ Native thunks: WORK            │     │ Native thunks: WORK            │
│ @_cdecl wrappers: WORK        │     │ @_cdecl wrappers: WORK        │
│ Direct CallConvSwift: MOSTLY  │     │ Direct CallConvSwift: WORK    │
└───────────────────────────────┘     └───────────────────────────────┘
```

Methods and constructors that can't receive thunks or wrappers (method-level generics, optional existentials, cross-module extensions, certain generic-host constructors, Swift variadic-pack / result-builder wrappers, and return-type-only overloads) are annotated with `[Obsolete(DiagnosticId = "SB0001")]` — auto-suppressed in NativeAOT builds via `SwiftBindingsInteropMode`. The `SB0001` surface is kept tight on purpose: the generator routes as many generic-host constructors as it can through normalized `@_cdecl` shims (which drop `SB0001` and work on Mono too), and reserves the marker for the shapes that genuinely require the direct `CallConvSwift` fallback — so on a Mono build you get a build-time warning rather than a runtime crash.

## Device Publish Workflow

### Prerequisites

- Xcode with a valid Apple Development certificate
- A provisioning profile covering your app's bundle identifier
- A physical iOS device connected or on the same network

### Code Signing Properties

```xml
<PropertyGroup>
  <CodesignKey>Apple Development: Your Name (XXXXXXXXXX)</CodesignKey>
  <CodesignProvision>Your Provisioning Profile Name</CodesignProvision>
  <TeamIdentifierPrefix>XXXXXXXXXX</TeamIdentifierPrefix>
</PropertyGroup>
```

### Build and Deploy

```bash
# Publish NativeAOT for device
dotnet publish -c Release

# Install on device
xcrun devicectl device install app \
  --device "Your Device Name" \
  bin/Release/net10.0-ios/ios-arm64/publish/YourApp.app

# Launch with console output
xcrun devicectl device process launch --console \
  --device "Your Device Name" \
  com.your.bundleid
```

### App Bundle Size

NativeAOT produces compact binaries. A test app with Swift bindings + runtime:
- **IPA**: ~2 MB (code-signed, includes Swift frameworks)

The Swift standard library is **not** bundled — a stable-ABI, min-iOS-15 app links the OS-resident `/usr/lib/swift`, so the `.ipa` carries no `libswift*.dylib` and no `SwiftSupport/` folder. The `SwiftBindings.Runtime` native helper embeds as a signed `Frameworks/SwiftBindingsRuntime.framework`, not a loose dylib, so the finished `.ipa` is App Store–compliant with no extra steps. See [Publishing — App Store submission and native packaging](Publishing#app-store-submission-and-native-packaging).

## Limitations

### NativeAOT is Device-Only (iOS)

NativeAOT for iOS targets `ios-arm64` only. The `iossimulator-arm64` runtime identifier is not supported for `dotnet publish` with `PublishAot=true`. Simulator builds always use Mono JIT.

This means:
- **Development/debugging** → Simulator (Mono) — fast iteration, no code signing
- **Release/production** → Device (NativeAOT) — full API access, no JIT limitations

> **macOS note:** macOS native builds use CoreCLR, which handles `CallConvSwift` correctly. The @_cdecl wrappers and native thunks still provide value for patterns that require C-compatible calling conventions (non-blittable types, custom float-field structs). NativeAOT is available for macOS but not required for correct operation.

### CPU architectures (Apple Silicon and Intel x86_64)

Pre-built `SwiftBindings.Apple.*` packages ship native wrapper slices for both `arm64` and `x86_64`, so the `osx-x64`, `maccatalyst-x64`, `iossimulator-x64`, and `tvossimulator-x64` runtime identifiers resolve a matching slice with no extra configuration. (For your own bindings, the SDK emits an `x86_64` slice automatically when the source xcframework includes one; an `arm64`-only source yields an `arm64`-only wrapper.) `osx-x64` runs on CoreCLR (natively on Intel Macs, under Rosetta on Apple Silicon). The one architecture-specific runtime caveat: **`net10.0-maccatalyst` apps on Intel default to the Mono interpreter** (the Mono x64 JIT has open calling-convention defects on this target), which the SDK applies automatically. Opt back into the JIT — at your own risk — with `<SwiftBindingsMacCatalystX64UseJit>true</SwiftBindingsMacCatalystX64UseJit>`. See [Known Limitations — CPU Architectures](Known-Limitations#cpu-architectures-apple-silicon-and-intel-x86_64) for the full breakdown.

### DllImportResolver Conflict

Generated bindings use `[ModuleInitializer]` to register a `DllImportResolver` for the assembly. If your application also calls `NativeLibrary.SetDllImportResolver` for the same assembly, it will throw `InvalidOperationException`. Wrap your call in a try-catch if you need custom resolution alongside generated bindings.

## Further Reading

- **[Known Limitations](Known-Limitations)** — platform and runtime constraints
- **[Troubleshooting](Troubleshooting)** — common errors and how to fix them
- [Microsoft NativeAOT iOS docs](https://learn.microsoft.com/en-us/dotnet/maui/deployment/nativeaot) — general .NET MAUI NativeAOT deployment
