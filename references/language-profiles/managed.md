# Managed and application languages

Use framework-specific conventions for UI, server, and platform projects; the language profile alone does not decide the architecture.

## Java

- **Style and paradigm:** Class-based object orientation is common, with records, sealed types, lambdas, and pattern matching available depending on the target JDK. Model behavior with cohesive types, not one class per verb.
- **Object design:** Use interfaces at meaningful substitution boundaries; favor composition over inheritance for implementation reuse. Keep constructors and invariants explicit.
- **Files:** Packages group related types and conventionally mirror directory paths. A public top-level type commonly lives in its correspondingly named `.java` file. Keep package-private helpers local when practical. [Java package tutorial](https://docs.oracle.com/javase/tutorial/java/package/packages.html)
- **Data and failures:** Use checked exceptions when callers can reasonably recover and unchecked exceptions for programming/API failures according to project convention. Use `Optional` for an optional return, not as a universal field wrapper.
- **Project shape:** Follow Maven/Gradle source sets and test layout. Target JDK version determines which language features are available; don't assume the newest syntax.

## C#

- **Style and paradigm:** Multi-paradigm on .NET. Classes, records, structs, interfaces, pattern matching, and LINQ each serve different needs; use `async`/`await` for asynchronous I/O.
- **Object design:** Prefer clear interfaces and composition; choose classes for reference identity and records/value types for value semantics. Avoid inheritance used only to share a few methods.
- **Files:** Namespaces organize types and often mirror directories by convention. Many projects put a principal public type in a same-named file, but partial types and generated files follow their own rules. Use file-scoped namespaces when consistent with project settings. [C# namespaces](https://learn.microsoft.com/dotnet/csharp/fundamentals/program-structure/namespaces)
- **Data and failures:** Use nullable reference annotations and model validation deliberately. Exceptions signal exceptional failure; use result-like types when that is the established API contract.
- **Project shape:** Read `.editorconfig`, analyzers, target framework, and SDK settings; Microsoft sample conventions and a production repository's rules are not automatically identical.

## Kotlin

- **Style and paradigm:** Object-oriented and functional features coexist. Use `val` by default, data/sealed classes for value variants, null-safe operators, and scope functions sparingly.
- **Object design:** Interfaces, delegation, composition, and extension functions are ordinary tools. Keep extensions narrowly scoped; they cannot access a type's private implementation.
- **Files:** Packages and top-level declarations are supported. Group semantically related classes/functions in one file when it remains a reasonable size; package-to-directory alignment is conventional and recommended even though the language does not require it. [Kotlin conventions](https://kotlinlang.org/docs/coding-conventions.html)
- **Data and failures:** Model absence with nullable types and expected alternatives with sealed results where useful. Exceptions remain appropriate for exceptional or interoperable APIs.
- **Project shape:** Follow the Gradle/source-set structure and platform (JVM, Android, JS, Native). Kotlin/JVM interop may shape naming, visibility, and file boundaries.

## Swift

- **Style and paradigm:** Protocol-oriented and value-oriented design is common. Prefer structs/enums for value semantics; use classes when shared identity or reference lifetime is required.
- **Object design:** Use protocols to express capabilities, composition for implementation, and extensions for focused conformance or related behavior. Follow Swift API naming guidance for public interfaces.
- **Files:** A module/target is the principal visibility boundary; source files do not each create a namespace. Group declarations by feature or type responsibility, and keep extensions near their subject unless they form a clear separate concern. [Swift access control](https://docs.swift.org/latest/documentation/the-swift-programming-language/accesscontrol/)
- **Data and failures:** Use optionals for absence and `throws` for recoverable exceptional operations. Use `Result` when a failure value must be stored or passed as data.
- **Project shape:** Follow Swift Package Manager targets or the Xcode target structure. Keep platform-specific code and resources in the target that owns them.

## Dart

- **Style and paradigm:** Class-oriented with functions, mixins, extensions, and async/await. Prefer sound null safety and simple immutable values where practical.
- **Object design:** Use classes for domain/stateful objects; mixins for narrow reusable behavior and extensions for APIs on types you don't own. Avoid deep mixin stacks.
- **Files:** A Dart library may span parts, but ordinary projects usually use importable library files. Packages expose public APIs from `lib/`; keep implementation under `lib/src` and tests under `test/`. [Dart package layout](https://dart.dev/tools/pub/package-layout)
- **Data and failures:** Use nullable types for absence; exceptions for exceptional failures. Validate external data instead of assuming static types protect decoded JSON.
- **Project shape:** Follow `pubspec.yaml`, the Dart/Flutter distinction, and the package's public/private library boundaries.

## Objective-C

- **Style and paradigm:** Dynamic, message-based object orientation with protocols, categories, and blocks. Use the platform's Cocoa conventions and ARC ownership model.
- **Object design:** Protocols express capabilities; categories add focused behavior; class extensions hold private declarations. Keep retain/copy/weak ownership choices explicit.
- **Files:** Commonly pair a public `.h` interface with a `.m` implementation. Keep private implementation details in the `.m` or class extension; don't expose them in public headers without a consumer need.
- **Data and failures:** Follow Cocoa conventions such as `NSError **` for recoverable API failures and `nil` for absent object references; preserve the framework's established contract.
- **Project shape:** Follow Xcode target membership, module maps, nullability, and ARC settings. Older Apple guidance is archived, so prioritize current project settings and conventions.
