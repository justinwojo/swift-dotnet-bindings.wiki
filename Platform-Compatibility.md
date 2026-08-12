# Platform & Toolchain Compatibility

This page explains how the **Xcode**, **.NET**, **Apple SDK**, and **minimum-OS** versions used to
*build* a binding propagate to the people who **generate** bindings and the people who **consume**
them — and exactly which of those move a requirement downstream when the tooling is bumped.

> This is the **platform/toolchain** version axis. For the *separate* question of how a binding pins
> the `SwiftBindings.Runtime` **package** version (and why two bindings a minor apart can't be
> installed side by side), see [Version Coexistence](Version-Coexistence).

## The four distinct version axes

| Axis | Where it lives | Who it constrains | Device (runtime) impact? |
|---|---|---|---|
| **.NET band** — `net10.0` | The TFM of the generated binding (`net10.0-ios26.0`) | Authors **and** consumers | No — build-time only |
| **Apple SDK / target platform version (TPV)** — the `-ios26.0` part | Pinned in the binding's TFM | Authors **and** consumers | No — build-time only |
| **Minimum deployment OS** — `SupportedOSPlatformVersion` | Binding csproj; clamped to a per-platform floor (iOS/tvOS/Catalyst `15.0`, macOS `12.0`) | End-user **devices** | **Yes** — the only axis devices see |
| **Xcode** — the toolchain | The author's machine (and any consumer's app build) | Authors directly; consumers indirectly | No — build-time only |

The key idea is that **the build-time SDK version and the runtime device floor are separate
properties.** Building against the iOS 26 SDK does **not** force end users onto iOS 26: the binding's
`SupportedOSPlatformVersion` (its deployment floor) is independent of the iOS 26 SDK it compiles
against, so it can target a floor as low as `15.0` on iOS (or `12.0` on macOS). This works because Swift is ABI-stable on Apple
platforms — a stable-ABI app links the OS-resident `/usr/lib/swift` at run time rather than carrying
its own copy — which is the same design these bindings already rely on for App Store packaging. (The
floor is a per-binding property; the OS your end users actually need is whatever the *source library's*
own APIs require.)

## What a generated binding declares

For an iOS binding, the generator emits a project with:

```xml
<TargetFramework>net10.0-ios26.0</TargetFramework>           <!-- .NET 10 band + iOS 26 SDK (TPV) -->
<SupportedOSPlatformVersion>15.0</SupportedOSPlatformVersion> <!-- runtime floor; raised only if the source library demands more -->
```

- The **TPV** is pinned to `26.0` — the base iOS-26 SDK band — so the widest set of `26.x` toolchains
  can reference it. It is **not** auto-tracked to your installed Xcode; it is a fixed value, and the
  generator's `--platform-version` flag overrides it. Note: the `26.0` fallback applies to local/dev
  generation. A run that produces a *publishable* package (the generator CLI with a published
  `--swift-runtime-version`) **requires** an explicit `--platform-version` and fails fast without one,
  so the nupkg is labeled for a specific Apple workload cut rather than silently inheriting `26.0`.
- The **deployment floor** is the source framework's own `MinimumOSVersion`, clamped up to a
  **per-platform** floor:

  | Platform | Floor |
  |---|---|
  | iOS, tvOS, Mac Catalyst | `15.0` |
  | macOS | `12.0` |

  A macOS framework whose own minimum is 11 still emits `12.0`; one whose own minimum is 13 emits
  `13.0`. The floor rises above the platform default only when the source library's own minimum is
  higher. Caveat: if the framework's `MinimumOSVersion` is missing, malformed, or a vendor sentinel
  (`≥ 100.0`), the generator falls back to **that platform's** floor, which can *understate* the
  library's true OS requirement — verify the floor against the vendor's stated minimum if in doubt.

## A. If you generate your own bindings (author)

You need:

- **.NET 10 SDK** plus the platform workload (`dotnet workload install ios`)
- **Xcode 26** (any `26.x`) — used to compile the Swift wrapper

The generator's tested envelope is **Xcode major 26**, and it checks only the *major* number: any
Xcode `26.x` passes without a warning, while a major outside the range (25 or 27) records a
degradation that warns and, under `--strict-inputs`, fails the run — in *either* direction (too old
*or* newer-than-tested). That is a generator *policy* check, not a proof that every Xcode-patch ×
.NET-workload combination is interchangeable: your installed `.NET` iOS workload must still be
compatible with your Xcode to build and link. In practice, a current `.NET 10` iOS workload on a
compatible Xcode `26.x` generates a binding that emits `-ios26.0`.

## B. If you consume a binding (app developer)

Your app's `<TargetFramework>` must satisfy NuGet's framework-compatibility rules against the
binding's — which here means **≥ on both axes**, the .NET band *and* the Apple platform version,
enforced at restore time. Verified against a `net10.0-ios26.0` binding across these cases:

| Your app's TFM | Result |
|---|---|
| `net10.0-ios26.0` (exact match) | ✅ builds |
| `net10.0-ios26.2` (newer Apple SDK) | ✅ builds — the rule is **≥**, not **==** |
| `net10.0-ios18.0` (older Apple SDK) | ❌ `NU1201` — binding supports only `net10.0-ios26.0` |
| `net9.0-ios18.0` (older .NET band) | ❌ `NU1201` — net9 cannot consume a net10 assembly |

So a consumer needs **.NET 10 (or a later compatible band)** and a platform workload that ships an
**iOS 26 (or later) SDK** — which, in practice, *is* the .NET 10 iOS workload. (Building any .NET iOS app already requires
a compatible Xcode for the final link and code-sign step; that is inherent to .NET-for-iOS, not
specific to these bindings.)

But the **device requirement is unchanged**: your app's deployment target can stay at iOS 15, and
**your end users' devices do not need iOS 26.**

### The .NET band and the Apple SDK are coupled

You cannot freely dial the Apple SDK below what the .NET band's workload ships. The current .NET 10
iOS workload ships iOS 26 SDK packs (the tested install has `net10.0_26.0` and `net10.0_26.2`, but no
`net10.0_18.0`). So in practice these two axes move together: choosing **.NET 10** brings the
**iOS 26 SDK** along with it. (This is why the older-Apple-SDK row above fails: even the .NET band
being correct isn't enough — the platform version must clear the bar too.)

## What changes when the tooling is bumped

| Bump | Authors must… | Consumers must… | End-user devices… |
|---|---|---|---|
| **Xcode within major 26** (e.g. 26.3 → 26.5) | nothing — still major 26 | nothing — the pinned TPV stays `26.0` | unaffected |
| **Apple SDK / TPV** (raise the pinned `-ios26.0` → `-ios27.0`) | install the newer Xcode / SDK | move to a .NET workload shipping that SDK, then rebuild | still only ≥ the (unchanged) deployment floor |
| **.NET major** (10 → 11) | move to the .NET 11 SDK + workload | move to .NET 11 (emitted TFM becomes `net11.0-*`), then rebuild | possibly a new floor *if* .NET 11 raises its own iOS minimum — worth checking |
| **Source library's own min-OS** (rises above 15) | regenerate, rebuild & republish the binding (no TFM change, but the emitted floor changes) | update to the new package & rebuild | **must run that higher OS** — the one device-facing change |

**Bottom line:** bumping Xcode inside major 26 leaves the emitted TFM and floor unchanged, so it
propagates nothing to consumers (as long as their .NET workload stays compatible with their Xcode).
The two changes that force a *new build requirement* on consumers are a **.NET major bump** (forces
the .NET band) and **raising the pinned TPV** (forces a newer Apple SDK / workload) — both
*build-time* requirements, not device-OS requirements. Of the inputs *this page covers*, the only one
that raises the **binding's emitted floor** — and so the OS your end users' devices need — is the
**source Swift library's own minimum deployment target**. (A consumer's own app can always set a
*higher* deployment target, and a future .NET workload could raise its baseline floor — but neither is
something the binding forces.)

## Related

- [Version Coexistence](Version-Coexistence) — the other version axis: `SwiftBindings.Runtime`
  package-version ranges and why two bindings a minor apart can't coexist.
- [Getting Started](Getting-Started) — prerequisites for generating a binding.
- [Upgrading](Upgrading) — bumping the SDK version in an existing binding.
- [NativeAOT Deployment](NativeAOT-Deployment) — runtime embedding on device.
