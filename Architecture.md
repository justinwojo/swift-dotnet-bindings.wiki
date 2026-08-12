# Architecture

How the generator works under the hood. You don't need any of this to *use* the tool — this page is for contributors and the curious. For a first binding, start at [Getting Started](Getting-Started). Design rationale that tracks the current implementation lives in the [repository's `src/docs/Design/`](https://github.com/justinwojo/swift-dotnet-bindings/tree/main/src/docs/Design).

## Pipeline Overview

The generator does **not** have a simple linear "parse → marshal → emit" pipeline with a single Marshaler stage. The actual flow is:

```
Swift Framework (.xcframework)
         │
         ├── .swiftinterface (ABI contract)
         ├── .dylib (native code)
         └── .tbd (symbol table)
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│  1. XCFrameworkResolver                                     │
│     Extract ABI JSON / dylib / TBD / swiftinterface         │
├─────────────────────────────────────────────────────────────┤
│  2. SwiftABIParser                                          │
│     Parse the target's .abi.json against the TypeDatabase   │
│     Produces in-memory Decl model (ModuleDecl + types)      │
├─────────────────────────────────────────────────────────────┤
│  3. TypeDatabase (bootstrap)                                │
│     Created and populated before parsing — pre-loads        │
│     built-in + dependency module databases                  │
├─────────────────────────────────────────────────────────────┤
│  4. ModuleProcessor                                         │
│     Heavy pre-pass work: type categorization, conformance   │
│     graph, name rewriting, specialization, protocol         │
│     extension injection, etc. FinalizeType…CreateModuleDb,  │
│     then AddModuleDatabase back into the shared TypeDb      │
├─────────────────────────────────────────────────────────────┤
│  5. StringEmitter + *Handler classes                        │
│     Walks the Decl model and delegates to ClassHandler,     │
│     MethodHandler, ProtocolHandler, ClosureEmitter,         │
│     WitnessDispatchEmitter, SwiftUIBridgeEmitter, etc.      │
│     Marshalling / projection decisions are interleaved      │
│     inside the handlers and IProjectionVisitor impls.       │
│     Emits all C# + Swift wrapper source                     │
├─────────────────────────────────────────────────────────────┤
│  6. SwiftWrapperCompiler + NativeThunkCompiler              │
│     Compile generated .swift + .arm64.s / .x86_64.s →       │
│     {Module}SwiftBindings.xcframework                       │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│         Generated Output                 │
├──────────────────────────────────────────┤
│  {Module}.cs                 (prelude)   │
│  {Module}.Types.{Type}.cs    (per type)  │
│  {Module}.Wrapper.swift                  │
│  {Module}SwiftBindings.xcframework       │
│  {Module}.api-surface.md                 │
│  binding-report.json                     │
│  binding-failure-report.json (on fail)   │
│  {Module}.Swift.{Platform}.csproj        │
└──────────────────────────────────────────┘
```

Standalone generation then **compiles what it just emitted** (Swift wrapper and C#). A member that does not compile is withdrawn and the module is re-emitted without it, until the remainder compiles clean or the run **fails closed** (`binding-failure-report.json`). Under the MSBuild SDK that compile happens in the project build instead. See [Getting Started — Binding Report](Getting-Started#binding-report).

Marshalling is **not** a single pre-emit stage. There *is* a `Marshaler/` folder (`Conductor`, type projections, handlers); the decisions it makes — SafeHandle vs buffer, witness dispatch vs direct P/Invoke, closure trampolines — are also interleaved through `ModuleProcessor`, the `*Handler` classes, and `ITypeProjection` visitors:

- `Marshaler/` (`Conductor`, projections)
- `ModuleProcessor` and its visitors
- The various `*Handler` classes inside `StringEmitter`
- The `ITypeProjection` / `IProjectionVisitor` implementations
- `PInvokeEmitter`, `ClosureEmitter`, `WitnessDispatchEmitter`, etc.

## Step 1: Input Resolution

The `XCFrameworkResolver` takes an `.xcframework` directory and finds everything the generator needs:

- Parses `Info.plist` to discover platform slices for the target platform (simulator preferred for iOS/tvOS, device for macOS/Catalyst)
- Locates the Swift module from `Modules/*.swiftmodule`
- Finds the `.abi.json` (or generates it from `.swiftinterface` via `swift-frontend`)
- Finds the `.tbd` (or generates it from the dylib via `xcrun tapi stubify`)
- Discovers the `.swiftinterface` for internal member detection
- Derives module name and library name automatically

## Step 2: ABI Parsing

The `SwiftABIParser` reads the ABI JSON file — a structured description of the module's public API surface — and builds an in-memory model of every type and member.

The ABI JSON contains:
- Type declarations (classes, structs, enums, protocols)
- Member declarations (methods, properties, constructors)
- Type relationships (inheritance, conformances, generic constraints)
- Mangled symbol names (for P/Invoke entry points)

The parser also reads the `.swiftinterface` to detect `@inlinable internal` and `@usableFromInline internal` members that shouldn't be exposed in bindings.

## Step 3: Type Database

The `TypeDatabase` maps Swift types to their C# representations. It is created and populated **very early** — before the target module is even parsed — and is the single source of truth for type resolution throughout the entire run. It handles:

- **Primitive types**: `Swift.Int` → `nint`, `Swift.Bool` → `bool`, etc.
- **Foundation types**: `Foundation.URL` → `NSUrl`, `Foundation.Date` → `DateTimeOffset`
- **Apple framework types**: UIKit, AppKit, CoreGraphics types with ObjC bridging
- **Cross-module resolution**: Types from dependent frameworks

The type database is stored as XML files shipped with the `SwiftBindings.Runtime` package. It's extensible — you can add custom type mappings.

## Step 4: Module Processing & Type Categorization

After the target module's ABI is parsed, a `ModuleProcessor` runs a large number of pre-passes. This is where most of the "how does this Swift type become a C# type / handle / projection?" policy is decided:

- Conformance graph construction
- Generic specialization and bound-generic handling
- Protocol extension injection
- Name collision / nested type renaming
- Silent tombstone registration, protocol proxy planning, etc.

Only after all that processing does the module get added back into the shared `TypeDatabase` via `AddModuleDatabase`.

Each type ends up tagged with a category that drives its emission shape:

| Category | Swift Example | C# Strategy |
|----------|--------------|-------------|
| **Struct** (frozen, blittable) | `CGPoint`, `CGRect` | C# `struct` with same memory layout |
| **ClassWithOpaquePayload** (non-frozen) | Non-frozen struct | C# `class` with `SafeHandle` |
| **ClassWithBufferStruct** (frozen + ref fields) | Frozen struct with `String` | C# `class` with raw buffer |
| **Class** | Swift class | C# `class` with ARC (`SafeHandle`) |
| **Unknown** | Unsupported type | Pruned from output |

There is no single `Marshaler` class — the marshalling policy is distributed across `ModuleProcessor`, the various `IHandler` implementations, and the `ITypeProjection` / visitor infrastructure invoked during emission.

## Step 5: Code Emission

`StringEmitter.EmitModule` walks the Decl model and generates both C# and Swift code, delegating to a family of handlers organized by concern. Marshalling decisions (CallConvCdecl vs CallConvSwift, which wrapper symbol to call, buffer vs SafeHandle, existential boxing, closure trampolines, etc.) are made inside these handlers and the projection visitors they call:

### C# Emission

- **Type Handlers** (`ClassHandler`, `FrozenStructHandler`, `NonFrozenStructHandler`, `EnumHandler`, `ProtocolHandler`) — class/struct/enum/protocol declarations
- **MethodHandler** — method bodies with P/Invoke calls
- **PInvokeEmitter** — `[LibraryImport]` declarations with correct entry points and calling conventions
- **ClosureEmitter** — closure callback + return marshalling
- **ProtocolProxyEmitter** — proxy classes for C#→Swift protocol conformance
- **WitnessDispatchEmitter** — protocol property/method dispatch through witness tables
- **SwiftUIBridgeEmitter** — SwiftUI view bridge C# classes

### Swift Emission

- **@_cdecl wrappers** — C-callable entry points for constructors, methods, and properties where the calling convention requires C compatibility (non-blittable types, float-field structs, dispatch thunks, etc.)
- **Native thunks** — assembly-level bridges from `CallConvCdecl` to `swiftcc` for synchronous, non-generic methods with blittable signatures. ARM64 and SysV AMD64 (`x86_64`) both ship.
- **Async wrappers** — `@_cdecl` functions that bridge async Swift calls to C# callbacks
- **Protocol dispatch stubs** — functions for witness table access
- **Closure Cdecl wrappers** — functions that convert `@convention(c)` closures to `@convention(swift)`
- **ArraySlice normalizers** — wrappers that convert `ArraySlice<T>` to `Array<T>`
- **SwiftUI bridge** — `UIHostingController` wrapper with `@_cdecl` exports

## Step 6: Wrapper Compilation

The `SwiftWrapperCompiler` takes the generated `.swift` files and compiles them into an xcframework:

1. Post-processes the Swift source (removes known-broken patterns from code generation)
2. Compiles for simulator and/or device architectures using `swiftc`
3. Assembles the slices into `{Module}SwiftBindings.xcframework`

The wrapper xcframework is bundled alongside the source xcframework in the NuGet package.

## ObjC Pipeline

When the generator detects an xcframework with ObjC headers but no Swift module, it runs the ObjC pipeline instead. This produces standard .NET iOS binding definitions (`ApiDefinition.cs` + `StructsAndEnums.cs`) rather than direct P/Invoke code.

```
ObjC Framework (.xcframework)
         │
         ├── Headers/*.h (public ObjC headers)
         └── module.modulemap
         │
         ▼
┌─────────────────────────────────────┐
│         ObjC Pipeline               │
├─────────────────────────────────────┤
│  1. ClangAstInvoker                 │
│     Runs clang -ast-dump=json on    │
│     the umbrella header             │
│                                     │
│  2. ClangAstParser                  │
│     Parses clang AST JSON →         │
│     ObjCModule (classes, protocols, │
│     enums, categories, functions)   │
│                                     │
│  3. ApiDefinitionEmitter            │
│     Emits ApiDefinition.cs with     │
│     [BaseType], [Export], [Protocol] │
│                                     │
│  4. StructsAndEnumsEmitter          │
│     Emits StructsAndEnums.cs with   │
│     enums, structs, [Field], funcs  │
│                                     │
│  5. ObjCBindingProjectEmitter       │
│     Emits .csproj with              │
│     <IsBindingProject>true          │
└─────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│         Generated Output            │
├─────────────────────────────────────┤
│  ApiDefinition.cs   (binding defs)  │
│  StructsAndEnums.cs (types + consts)│
│  BgenDelegates.cs   (block types)   │
│  {Module}.ObjC.{Platform}.csproj    │
│  binding-metadata.props             │
└─────────────────────────────────────┘
```

The ObjC pipeline uses Xcode's built-in `clang` — no external dependencies. The clang AST JSON provides full type information including doc comments, availability attributes, nullability annotations, and protocol conformances. Mixed frameworks (both Swift module and ObjC headers) run both pipelines with a type-level dedup pass to prevent duplicate definitions.

## Memory Management

Swift uses automatic reference counting (ARC). The generated bindings integrate with this via `SafeHandle`:

- **Class instances**: Wrapped in `SwiftClassHandle<T>`. `retain` on creation, `release` on `Dispose()` or GC finalization. See [Ownership](Ownership).
- **Struct instances**: Copied into managed memory. Value witness table operations handle initialization and destruction.
- **String marshalling**: `SwiftString` manages the native string lifecycle. Conversion to/from `string` involves UTF-8 encoding at the boundary.

The `SwiftBindings.Runtime` package provides the core interop types: `SwiftString`, `SwiftArray<T>`, `SwiftOptional<T>`, `SwiftSafeHandle<T>`, and ARC helpers.

## P/Invoke Calling Conventions

Generated P/Invoke declarations use one of three mechanisms to call Swift code from C#:

### Native Thunks (ARM64 and AMD64)

For synchronous, non-generic methods with blittable signatures, the generator emits assembly thunks — tiny bridging functions that translate from the C calling convention (`CallConvCdecl`) to the Swift calling convention at the register level. ARM64 and SysV AMD64 both ship. These are compiled into the wrapper xcframework alongside @_cdecl functions.

Thunk templates handle:
- **Tail call** — single `b` instruction for returns ≤16 bytes (zero overhead)
- **Self-in-x20** — moves `x0→x20` and shifts parameters for instance methods
- **Metatype-in-x20** — loads type metadata for static methods and constructors
- **Struct return bridge** — saves x8, calls Swift, stores registers to the result buffer
- **SwiftError-in-x21** — captures error output for throwing functions

Thunks are the first mechanism attempted (ARM64 on Apple Silicon; SysV AMD64 on Intel / x64 simulators). x64 coverage is not 1:1 with ARM64 — register-spilling shapes decline and fall back to `@_cdecl`. They're ineligible for async methods, generics, closures, inout parameters, non-frozen struct accessors, and methods with types that can't be lowered to registers. Six stdlib generic-collection mutating operations always route through clang `swiftcall` C wrappers (arm64 included) because the Mac Catalyst-x64 Mono trampoline corrupts `self` on that `sret` + integer-args + `SwiftSelf` shape.

### @_cdecl Swift Wrappers

When a method isn't thunk-eligible, the generator falls back to `@_cdecl` Swift wrapper functions — C-callable entry points that internally call the real Swift function using the full Swift ABI. These handle everything thunks can't:
- Non-blittable types (`String`, `Optional`, `Array`, class instances)
- Async methods (callback-based bridging)
- Generic methods (type metadata threading)
- Closure parameters (Swift closure bridging)
- Vtable dispatch (non-final class methods)
- Hidden metatype parameters (static class methods)

### Direct CallConvSwift

Methods that can't receive either a thunk or @_cdecl wrapper fall back to .NET's `CallConvSwift` calling convention, calling the Swift symbol directly. These are annotated with `SB0001` warnings. See [Known Limitations: Calling Convention Architecture](Known-Limitations#calling-convention-architecture).

### Distribution across real-world libraries

The ratio varies by library API surface. Libraries with simple, value-type-heavy APIs have higher thunk ratios; libraries with generics and closures rely more on @_cdecl wrappers. Across the validated suite, the great majority of P/Invokes route through `CallConvCdecl` (thunks plus @_cdecl wrappers), with direct `CallConvSwift` reserved for the patterns where neither mechanism applies.

## Project Structure

```
src/
├── Swift.Bindings/src/          Generator
│   ├── Configuration/           Input resolution (XCFrameworkResolver, SwiftWrapperCompiler)
│   ├── Parser/                  ABI JSON → type model
│   ├── Demangler/               Swift symbol name demangling
│   ├── TypeDatabase/            Type mapping + resolution
│   ├── Marshaler/               Boundary crossing decisions
│   ├── Emitter/                 C# + Swift code generation
│   ├── Model/                   Internal type model
│   ├── ObjC/                    ObjC pipeline (clang AST → binding defs)
│   └── Reporting/               Binding report generation
├── Swift.Runtime/src/           Runtime library
│   └── Swift/                   SwiftString, SwiftArray, ARC, SafeHandle
├── Swift.Analyzers/             Roslyn analyzers (SB1001 undisposed, SB1002 retain cycle, SB1003 struct write-back)
├── Swift.Bindings.Sdk/          MSBuild SDK package
└── Swift.Bindings.Templates/    dotnet new template

BindingTests/                    Comprehensive test library + runtime tests

build/
├── Build.cs                     Nuke Build targets (compile, test, validate, pack, runtime tests)
├── validation-libraries.json    Library validation manifest
└── scripts/                     CI and infrastructure scripts
```

## History

This project is a fork of Microsoft's [`dotnet/runtimelab` (feature/swift-bindings branch)](https://github.com/dotnet/runtimelab/tree/feature/swift-bindings) — an experimental effort that established the foundational architecture: the ABI parser, type database, marshaler/emitter pipeline, and the core runtime types (`SwiftString`, `SwiftSafeHandle`, `TypeMetadata`).

That experiment went inactive in an early state, handling only basic classes, structs, and simple method signatures. This fork extends the generator substantially — adding protocols, generics, closures, async/await, enums with associated values, SwiftUI bridging, protocol extensions, witness table dispatch, native thunks (ARM64 and AMD64), NativeAOT device support, and much more.

---

## Next Steps

- **[Getting Started](Getting-Started)** — Start using the tool
- **[Customization](Customization)** — Control the generator output
- **[Supported Features](Supported-Features)** — What's covered
