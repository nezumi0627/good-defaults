# Systems and resource-oriented languages

These languages make ownership, memory, package boundaries, and build settings especially important. File layout should follow actual compiler and linker boundaries.

## C

- **Style and paradigm:** Procedural and data-oriented. C has no built-in classes; represent an object with a `struct` plus functions, and hide representation behind an opaque pointer only when the API needs that boundary.
- **Object design:** Use structs and explicit functions instead of imitating a large class hierarchy. Make ownership, lifetime, and mutability contracts clear in names and documentation.
- **Files:** Put public declarations in headers and definitions in `.c` files. Use include guards, keep private helpers `static`, and avoid including implementation files. Split headers by stable API, not every struct field.
- **Data and failures:** Check return codes and output parameters consistently; distinguish valid sentinel values from errors. Handle allocation, buffer size, and cleanup at each ownership boundary.
- **Project shape:** Follow the compiler/build system and target C standard. MISRA and CERT C are safety/security guidance, not ordinary style defaults; adopt them only when the domain requires them.

## C++

- **Style and paradigm:** Multi-paradigm. Prefer value semantics, RAII, standard library types/algorithms, and templates where they simplify ownership and reuse.
- **Object design:** Use classes to protect invariants and control lifetime; use inheritance for substitutability, not just code reuse. Prefer composition and avoid raw owning pointers.
- **Files:** Traditional projects pair headers and source files; templates and many generic definitions must be visible to callers. Use C++ modules only when the compiler/build system and repository have adopted them. Keep include dependencies acyclic.
- **Data and failures:** Make ownership obvious with values, references, and smart pointers. Use exceptions or `expected`-style results according to the API and project; don't mix error channels casually.
- **Project shape:** Follow the C++ standard, build system, and compiler config. The C++ Core Guidelines are broad design guidance; a formatter/style guide is a separate choice.

## Go

- **Style and paradigm:** Procedural with structural interfaces and goroutines/channels. There are no classes or inheritance; compose structs and keep interfaces small and usually defined by the consumer.
- **Object design:** Methods attach behavior to named types; use embedding carefully, not as class inheritance. Prefer simple data flow and explicit dependencies.
- **Files:** A directory is a package, and related files in that directory share its package name. Split by package responsibility, not one type per file; use `internal` to keep implementation packages private. [Go module layout](https://go.dev/doc/modules/layout)
- **Data and failures:** Return errors as values and handle them close to the operation. Add context with `%w`/wrapping when it helps callers; avoid panic for normal failures.
- **Project shape:** `go.mod` defines the module; `cmd/` is useful for multiple commands but not mandatory. Use `gofmt` and follow `go test`/build conventions already present.

## Rust

- **Style and paradigm:** Ownership-centered, multi-paradigm. Use enums, pattern matching, traits, iterators, and explicit borrowing to express valid states and resource lifetimes.
- **Object design:** Traits define shared behavior; composition and generics are common. Use trait objects for runtime polymorphism when needed, not as a default class replacement.
- **Files:** A crate has a module tree controlling visibility. Begin with a small module structure and split files as responsibilities or privacy boundaries emerge; `mod` declarations define the tree, not directory names alone. [Rust modules](https://doc.rust-lang.org/stable/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)
- **Data and failures:** Use `Option` for absence and `Result` for recoverable errors; propagate with `?`. Avoid `unwrap`/`expect` on user-controlled or operational paths.
- **Project shape:** Follow Cargo package, binary/library, and workspace boundaries. Use `rustfmt` and Clippy as configured, and keep public API surface deliberate.
