# SwiftUI Interop

## How It Works

SwiftUI Views can't be bound through conventional interop — they rely on opaque return types, property wrappers (`@State`, `@Binding`), and a declarative rendering pipeline with no C# equivalent.

Swift Bindings takes a different approach: **automatic bridge generation**. When the generator encounters a SwiftUI View, it generates a bridge layer that wraps the View in a `UIHostingController` and exposes it as a `UIViewController` that .NET can embed in any UIKit-based layout (including .NET MAUI).

This is interop bridging, not SwiftUI binding. You don't compose SwiftUI view hierarchies from C# — you configure and present SwiftUI components from Swift libraries.

> **SwiftUICore is treated identically to SwiftUI.** SwiftUICore is the underlying private framework that ships several types re-exported by SwiftUI; libraries occasionally surface its types directly. The generator's view detection, bridge emission, and skip-gating apply equally to both, so a third-party library that imports `SwiftUICore` rather than `SwiftUI` binds the same way.

## What Gets Generated

For each detected SwiftUI View, the generator produces:

**Swift bridge code** — wraps the View in a `UIHostingController` with a C-callable API:
- `SBW_{Module}_{View}_Create(...)` — create session + hosting controller
- `SBW_{Module}_{View}_GetViewController(handle)` — get the `UIViewController` pointer
- `SBW_{Module}_{View}_Free(handle)` — release the session

**C# bridge class** — wraps the P/Invoke calls with `IDisposable` lifecycle:

```csharp
using var session = new MyViewSession(onTap: () => Console.WriteLine("Tapped!"));
var viewController = session.ViewController;
// Present viewController in your UIKit/MAUI layout
```

## Build Integration

The MSBuild SDK (`SwiftBindings.Sdk`) handles bridge compilation automatically. When `dotnet build` detects generated `*.SwiftUIBridge.swift` files, it compiles them into a `{Module}Bridge.xcframework` and includes it as a native reference. `dotnet pack` includes the bridge framework in the NuGet package so consumers get it automatically.

No additional configuration is needed — if your xcframework contains SwiftUI views, the bridge is compiled and packaged alongside the wrapper.

If bridge compilation fails (e.g., due to missing dependencies, or the bridge produced only one platform slice), the build fails with **error** `SWIFTBIND052`. The generated session types would ship with no native behind them and throw `DllNotFoundException` at runtime; failing the build is cheaper than discovering that in the app. The main bindings are unaffected.

To ship a binding *without* its SwiftUI bridge — triage, not a shipping config — set:

```xml
<PropertyGroup>
  <SwiftBridgeRequired>false</SwiftBridgeRequired>
</PropertyGroup>
```

That demotes `SWIFTBIND052` to a warning. Leave the default (`true`) for anything you publish. See [Troubleshooting](Troubleshooting#msbuild-sdk-errors) and [Customization](Customization#wrapper-compilation).

## Supported Parameter Types

View initializer parameters are automatically bridged:

| Parameter Type | Example | Support |
|----------------|---------|---------|
| Primitives | `Int`, `Bool`, `Double`, `Float` | Fully supported |
| String | `String` | Fully supported |
| Closures | `() -> Void`, `(Int, String) -> Bool` | Up to 4 params; primitive, String, class, and struct/enum args; primitive, String, and class returns |
| Result closures | `(Result<T, E>) -> Void` | Decomposed to two callbacks: `onSuccess(T)` + `onError(E)`. T and E must be individually supported types |
| Enums (raw value) | `enum Direction: Int` | Via raw value conversion |
| Enums (associated values) | `enum Action { case bold }` | Via opaque pointer (same ABI as non-frozen structs) |
| Classes | Reference types | Via opaque pointer |
| Structs | Non-frozen and frozen-with-memory structs | Via opaque pointer with `.pointee` reconstruction |
| Binding<T> | `Binding<Bool>`, `Binding<Int>`, `Binding<MyCodableStruct>` | Primitive, String, raw-value enum, and `Optional<T>` inner types. `Binding<CodableStruct>` (a non-frozen, non-generic struct conforming to `Codable`, marshalled as JSON UTF-8) is **initializer-only**. Modifier parameters admit `Binding` only when the inner type is a primitive, `String`, or raw-value enum. Updates flow via `@Published` state |
| Array<T> | `[Int]`, `[MyEnum]` | Primitive and raw-value enum elements; passed as pointer + count |
| Image | `SwiftUI.Image` | Bridged as String (SF Symbol name); wrapper constructs `Image(systemName:)` |
| Optionals | `Optional<T>` for all above types | Fully supported |

## Generic Views

Generic SwiftUI Views with View-constrained type parameters (e.g., `AnimatedImage<Placeholder: View>`) are automatically bridged. The generator analyzes each generic parameter and substitutes `EmptyView` as the default placeholder, including for `@ViewBuilder` closure parameters.

Views with well-known non-View constraints are also resolved automatically:
- **Hashable / Equatable / Comparable / Sendable / Codable** → `String`
- **Numeric / BinaryInteger / SignedInteger / FixedWidthInteger** → `Int`
- **FloatingPoint / BinaryFloatingPoint** → `Double`

The resolved type becomes a normal bridged parameter that the C# consumer provides. Views with unknown constraints (e.g., `<T: Identifiable>`, custom protocols) fall back to template generation.

### Supported SwiftUI Patterns at a Glance

| Pattern | How It Works | C# Usage | Fallback / Notes |
|---------|--------------|----------|------------------|
| **Simple View** | Session + UIHostingController wrapper + Create/GetViewController/Free | `new MyViewSession(...); session.ViewController` | Full bridge if init params supported |
| **Async factory / init chain** | 1–3 level constructor inference + Task + callback (cycle detection) | `await MyViewSession.CreateAsync(...)` | Template if inference fails or unsupported params |
| **Stateful (updatable params)** | `UpdateXxx()` methods + `@Published` / ObservableObject | `session.UpdateCount(42);` re-renders SwiftUI | Closures/arrays not updatable (set-once at Create) |
| **View modifiers** | Self-returning methods detected as chainable | `session.AnimationSpeed(2.0); session.Looping(...);` | Primitives, String, enums, and `Binding` of those same inners; `Binding<CodableStruct>` and multi-param / closure modifiers → template |
| **Closures (0–4 params)** | Void/TypedClosure trampolines + [UnmanagedCallersOnly] where possible; Result<T,E> decomposed | `onTap: () => ..., onResult: r => ...` | >4 params or existential protocol args → template |
| **Generic `<T: View>` + known constraints** | Placeholder synthesis (EmptyView) + constraint solving (Hashable→String, Numeric→Int, etc.) | Normal params; consumer supplies resolved C# type | Unknown constraints (Identifiable, custom PAT) → template |
| **Binding<T>** | Primitives/String/raw-enum/Optional via @Published; `Binding<CodableStruct>` via JSON round-trip onto @Published state | Init: all of the above. Modifiers: Binding of primitive/String/enum only | `Binding<BoundType>` and non-Codable struct inners deferred; Codable-struct Binding is not a modifier |

See BindingTests `SwiftUIBridge/*` tests + `Sources/SwiftBindingsTestLib/SwiftUI/*` for live examples of every row. Use `binding-report.json` (SwiftUIView vs. SwiftUIConstraint reasons) to diagnose why a particular View fell back.

You can control placeholder behavior via [bridge hints](#bridge-hints):

```json
{
  "views": {
    "AnimatedImage": {
      "placeholder": "empty"
    }
  }
}
```

## Two-Way State Binding

Views with updatable parameters (primitives, strings, enums, classes, structs) get `Update{Param}()` methods on their session class. Updates flow through SwiftUI's `ObservableObject`/`@Published` reactivity system, so the view re-renders immediately:

```csharp
var session = CounterViewSession.Create(count: 0, label: "Score");
session.UpdateCount(42);        // SwiftUI re-renders
session.UpdateLabel("Points");  // String update via UTF-8 encoding
```

Closure parameters are set-once at creation (not updatable). Views with only closures or no parameters skip the state pattern entirely.

## View Modifier Chains

Self-returning modifier methods (e.g., `.playing()`, `.animationSpeed(2.0)`, `.looping(.loop)`) are detected and bridged as methods on the session class:

```csharp
var session = LottieViewSession.Create(animation: anim);
session.AnimationSpeed(2.0);    // Double modifier
session.Looping(LottieLoopMode.Loop);  // Enum modifier
session.Playing();              // Parameterless toggle
session.AnimationSpeed(null);   // Reset modifier (nil = not applied)
```

Supported modifier parameter types: primitives, `Bool`, `String`, enums, and `Binding` of those same inner kinds (a real two-way `Binding` over the session's `@Published` state — a toggle-style modifier is not a template fallback). `Binding<CodableStruct>` is initializer-only. Multi-param, closure-param, and generic-param modifiers are not yet supported.

## Async View Factories

Many Swift libraries use async factory patterns for views that require initialization (loading data, SDK setup, etc.):

```swift
// Swift side — async constructor chain
struct ScannerView: View {
    let analyzer: Analyzer  // async init
    init() async throws { ... }
}
```

The generator detects these patterns through ABI analysis and generates the appropriate async bridge with `Task` + callback:

```csharp
// C# side — async creation
var session = await ScannerViewSession.CreateAsync(
    onResult: result => HandleScanResult(result),
    onError: error => HandleError(error)
);
var viewController = session.ViewController;
```

A View that *computes* something can also hand the value back. The typed payload callback sits **next to** the scalar status callback rather than replacing it:

```csharp
var session = await CaptureViewSession.CreateAsync(
    onResult: code => HandleStatus(code),
    onResultPayload: (code, payload) => HandleCapture(payload),
    preferFrontCamera: false   // pass Bools you care about explicitly — see below
);
```

`Bool` parameters no longer invent `= true`. A default is emitted only when the **hand-declared async-pattern registry** supplies one for that parameter (the generator cannot read Swift initializer defaults from the ABI). Regenerating can change a generated default with no compile error. If you were relying on a `true` the pattern does not declare, pass the value explicitly. BlinkIDUX `preferFrontCamera` is the shipped example — it now defaults to `false` (rear camera), matching the library.

The async inference analyzes constructor chains up to 3 levels deep with cycle detection, including cross-module type resolution.

### Nested views

A View nested inside another type is bridged under a path-qualified identifier when the leaf name is not unique in the module (`OuterA.ContentView` → C# `OuterAContentViewSession`; the Swift session class is `SBW_{Module}_OuterAContentView_Session`). If two Views still share that identifier after qualification, the **first** in ABI order keeps it and the rest are dropped with a `DuplicateBridgeIdentifier` row in the report. Bridge-hints stay leaf-keyed, so a hint for `ContentView` applies to every View with that leaf.

### Constructing Color and Font

`SwiftUI.Color` and `SwiftUI.Font` can be built from managed code — their Swift initializers have no C-callable symbol, so 0.18.x could name either type but never make one.

```csharp
var red = SwiftUI.Color.Create(1.0, 0.0, 0.0);
var title = SwiftUI.Font.System(17.0, SwiftUI.Font.Weight.Semibold, SwiftUI.Font.Design.Default);
```

Both `Color.Create` and `Font.System` throw `PlatformNotSupportedException` on Mac Catalyst (the shims are not exported in the macabi slice). `Text` was already constructible (and lives in the `SwiftUI` namespace since 0.18.0).

## Bridge Hints

When auto-detection needs adjustment, you can provide a `bridge-hints.json` file instead of writing manual bridge code:

```json
{
  "$schema": "bridge-hints-v1",
  "views": {
    "CameraPreview": {
      "skip": true,
      "reason": "Requires live camera — not bridgeable"
    },
    "CustomView": {
      "preferredInit": 1,
      "extraSwiftImports": ["SomeFramework"]
    }
  },
  "globalSettings": {
    "extraSwiftImports": ["SharedLib"]
  }
}
```

### Hint Options

| Hint | Effect |
|------|--------|
| `skip` | Don't generate a bridge for this view |
| `forceTemplate` | Use template (placeholder) bridge instead of full bridge |
| `preferredInit` | Select which constructor to use (by index) |
| `asyncPattern` | Force async classification and re-run ABI inference |
| `extraSwiftImports` | Additional Swift `import` statements for the bridge file |

### Discovery

The hints file is discovered automatically in this order:
1. CLI flag: `--bridge-hints path/to/hints.json`
2. Module-specific: `{module}.bridge-hints.json` in the output directory
3. Generic: `bridge-hints.json` in the output directory

First match wins.

## Embedding in .NET MAUI

The bridge produces a standard `UIViewController`, which .NET MAUI can embed via a custom handler or `UIViewControllerRepresentable` pattern:

```csharp
// In a MAUI page
var session = new MySwiftViewSession(onAction: HandleAction);

// session.ViewController is already a typed UIKit.UIViewController? — no GetNSObject wrap needed
var nativeVC = session.ViewController;

// Present it however your app needs
PresentViewController(nativeVC, animated: true, completionHandler: null);
```

> **`ViewController` vs `GetViewController()`.** The session exposes both: the typed `ViewController` property (a non-owning `UIKit.UIViewController?` managed peer, available on iOS / tvOS / Mac Catalyst — the platforms where `UIKit` exists) and the raw `GetViewController()` accessor returning the underlying `IntPtr`. Prefer the typed property; reach for the `IntPtr` only when you need the raw handle. The controller is a non-owning peer over a native object the Swift session keeps alive — embedding it in a UIKit / MAUI hierarchy transfers ownership to the retaining parent, so an embedded controller stays valid after the session is disposed, but an un-embedded one must not be used past `Dispose()`.

## What's Not Supported

- **Composing SwiftUI views from C#** — no `VStack`, `HStack`, etc.
- **Implementing the `View` protocol from C#** — no C# types conforming to `SwiftUI.View`
- **`@Environment`** — environment values stay in Swift
- **`@ViewBuilder` closures** — no SwiftUI view-building closures from C# (generic View-constrained params are substituted with `EmptyView`)
- **Reactive bindings** — no Combine ↔ `INotifyPropertyChanged` bridge (note: `Binding<T>` for primitives/strings/enums is supported via `@Published` state)
- **`WritableKeyPath` params** — views using KeyPath-based property access (e.g., some SwiftUI Picker/Toggle patterns)
- **Existential protocols in closures** — closures taking `any Protocol` params (e.g., `(any RichTextViewComponent) -> Void`)
- **Existential protocol composition** — params like `any ProtocolA & ProtocolB`
- **Frozen blittable struct params** — C# value types needing pinning (e.g., `CGPoint`)
- **Generic views with unknown constraints** — `<T: Identifiable>`, custom protocols (template fallback; well-known constraints like Hashable/Numeric are resolved)

The bridge handles configuration, dynamic state updates, and presentation. The SwiftUI rendering pipeline stays entirely in Swift.

---

## Next Steps

- **[Customization](Customization)** — Other ways to control the generator output
- **[Supported Features](Supported-Features)** — Full feature reference
- **[Known Limitations](Known-Limitations)** — Platform and runtime constraints
