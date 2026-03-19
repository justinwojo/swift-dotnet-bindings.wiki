# Architecture

How the generator works under the hood. You don't need to understand any of this to use the tool — this is for the curious.

## Pipeline Overview

```
Swift Framework (.xcframework)
         │
         ├── .swiftinterface (ABI contract)
         ├── .dylib (native code)
         └── .tbd (symbol table)
         │
         ▼
┌─────────────────────────────────────┐
│         Generator Pipeline          │
├─────────────────────────────────────┤
│  1. XCFrameworkResolver             │
│     Extracts ABI JSON, dylib, TBD  │
│                                     │
│  2. SwiftABIParser                  │
│     Parses ABI JSON → type model    │
│                                     │
│  3. TypeDatabase                    │
│     Resolves cross-module types     │
│                                     │
│  4. Marshaler                       │
│     Decides how each type crosses   │
│     the Swift/C# boundary           │
│                                     │
│  5. Emitter                         │
│     Generates C# and Swift code     │
│                                     │
│  6. SwiftWrapperCompiler            │
│     Compiles generated Swift →      │
│     xcframework                     │
└─────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│         Generated Output                 │
├──────────────────────────────────────────┤
│  {Module}.cs            (C# bindings)    │
│  {Module}.swift         (wrappers)       │
│  {Module}SwiftBindings.xcframework       │
│  binding-report.json    (metrics)        │
│  {Module}.Swift.{Platform}.csproj        │
└──────────────────────────────────────────┘
```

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

The `TypeDatabase` maps Swift types to their C# representations. It handles:

- **Primitive types**: `Swift.Int` → `nint`, `Swift.Bool` → `bool`, etc.
- **Foundation types**: `Foundation.URL` → `NSUrl`, `Foundation.Date` → `DateTimeOffset`
- **Apple framework types**: UIKit, AppKit, CoreGraphics types with ObjC bridging
- **Cross-module resolution**: Types from dependent frameworks

The type database is stored as XML files shipped with the `SwiftBindings.Runtime` package. It's extensible — you can add custom type mappings.

## Step 4: Marshaling

The `Marshaler` decides how each Swift type crosses the interop boundary. Types fall into categories:

| Category | Swift Example | C# Strategy |
|----------|--------------|-------------|
| **Struct** (frozen, blittable) | `CGPoint`, `CGRect` | C# `struct` with same memory layout |
| **ClassWithOpaquePayload** (non-frozen) | Non-frozen struct | C# `class` with `SafeHandle` |
| **ClassWithBufferStruct** (frozen + ref fields) | Frozen struct with `String` | C# `class` with raw buffer |
| **Class** | Swift class | C# `class` with ARC (`SafeHandle`) |
| **Unknown** | Unsupported type | Pruned from output |

The marshaler also handles:
- **Protocol proxy generation** — determines which protocols need C# implementation support

## Step 5: Code Emission

The `Emitter` generates both C# and Swift code. It's organized by concern:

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

Generated P/Invoke declarations use two calling conventions:

- **`CallConvSwift`** — .NET's Swift calling convention, which routes `self` to register x20, errors to x21, and indirect results to x8 on ARM64. It also handles struct lowering — decomposing value types into register-sized primitives per the Swift ABI spec. Used by ~29% of P/Invokes for methods with purely blittable signatures.
- **`CallConvCdecl`** — standard C calling convention, used by ~67% of P/Invokes via generated `@_cdecl` Swift wrapper functions. The primary driver is that `CallConvSwift` only supports blittable types — any method touching `String`, `Optional`, `Array`, or class instances needs a wrapper. Additional wrappers handle Swift ABI patterns that C# P/Invoke can't express (vtable dispatch, hidden metatype parameters, closure bridging). Also used for SwiftUI bridge and runtime helper functions.

These percentages are averages across 51 third-party library bindings. See [Known Limitations: Calling Convention Architecture](Known-Limitations#calling-convention-architecture) for the full breakdown.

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
├── Swift.Analyzers/             Roslyn analyzer (SB1001: undisposed ISwiftObject)
├── Swift.Bindings.Sdk/          MSBuild SDK package
└── Swift.Bindings.Templates/    dotnet new template

TestFramework/                   Comprehensive test library + runtime tests
validation-libraries.json        Library validation manifest (46 libraries, 90 targets)
scripts/                         Fetch + build infrastructure
```

## History

This project is a fork of Microsoft's [`dotnet/runtimelab` (feature/swift-bindings branch)](https://github.com/dotnet/runtimelab/tree/feature/swift-bindings) — an experimental effort that established the foundational architecture: the ABI parser, type database, marshaler/emitter pipeline, and the core runtime types (`SwiftString`, `SwiftSafeHandle`, `TypeMetadata`).

That experiment went inactive in an early state, handling only basic classes, structs, and simple method signatures. This fork extends the generator through 70+ phases of development — adding protocols, generics, closures, async/await, enums with associated values, SwiftUI bridging, protocol extensions, witness table dispatch, and much more.

---

## Next Steps

- **[Getting Started](Getting-Started)** — Start using the tool
- **[Customization](Customization)** — Control the generator output
- **[Supported Features](Supported-Features)** — What's covered
