# Functional and data languages

Many of these languages make functions, immutable values, or data transformations central. Use object systems only where they fit the language and repository.

## Scala

- **Style and paradigm:** Blends object-oriented and functional programming. Prefer immutable values and direct transformations; use `case class`, pattern matching, and algebraic data types for data modeling.
- **Object design:** Classes, traits, and objects are all available. Choose the least complex abstraction; avoid both Java-style ceremony and dense operator-heavy code.
- **Files:** Packages commonly mirror directories. Keep a class and companion object together; split by domain/API boundary, not merely by method count. Scala 2 and Scala 3 differ, so check the configured version and formatter.
- **Data and failures:** Use `Option` for absence and `Either`/a project result type for expected failures. Exceptions are still suitable for exceptional or interop boundaries.
- **Project shape:** Follow sbt/Mill and the project's Scala version. Use Scalafmt only with the checked-in configuration.

## Elixir

- **Style and paradigm:** Functional, immutable data, pattern matching, pipelines, and small functions. Use `with` for linear fallible steps when it clarifies control flow.
- **Object design:** There are no classes; modules group functions. Use OTP processes and supervisors for concurrent state and fault isolation, not as a default wrapper for ordinary pure functions.
- **Files:** A `.ex` file commonly defines one main module. Split modules by cohesive responsibility; `lib/` is application code and `test/` mirrors it in Mix projects.
- **Data and failures:** Use tagged tuples such as `{:ok, value}` / `{:error, reason}` for expected outcomes and pattern-match them. Let exceptions represent exceptional failures.
- **Project shape:** Follow Mix applications, umbrella boundaries, and supervision trees. `mix format` is the built-in formatter; Credo is optional and project-configured.

## Haskell

- **Style and paradigm:** Pure functional, lazy, and type-driven. Compose small functions; use pattern matching and types to make cases explicit without forcing point-free style.
- **Object design:** Haskell has no class-based OOP. Typeclasses describe behavior across types; algebraic data types model variants. Avoid designing typeclass hierarchies just to mimic interfaces.
- **Files:** A `.hs` source file defines a module. Organize by domain/API and use explicit export lists for a clear public boundary; package layout depends on Cabal or Stack.
- **Data and failures:** Use `Maybe` for absence and `Either` for expected failure. Keep effects visible in `IO` and other effect types instead of hiding them in pure-looking helpers.
- **Project shape:** Follow the existing Cabal/Stack package and module conventions. Use the project's formatter/linter rather than assuming one community style is universal.

## R

- **Style and paradigm:** Functional and vectorized data analysis, with multiple object systems (S3, S4, R6). Prefer vectorized operations and tidy data transformations when the project uses tidyverse; base R is equally valid.
- **Object design:** Choose the project's existing object system; do not mix S3/S4/R6 designs without a clear interoperability reason.
- **Files:** For a package, use the standard package skeleton: `R/` for functions, `tests/` for tests, and DESCRIPTION/NAMESPACE metadata. For analysis, use the repository's script/notebook layout and keep reusable transformations in functions. [Writing R Extensions](https://cran.r-project.org/doc/manuals/R-exts.html#Package-structure)
- **Data and failures:** Use `NA`/`NULL` according to their distinct meanings. Signal invalid inputs with informative conditions; reserve warnings for usable results that need attention.
- **Project shape:** Follow `renv` or other dependency lock conventions, package checks, and existing documentation generation (often roxygen2).

## Julia

- **Style and paradigm:** Multiple dispatch is central. Write generic functions over behavior and use concrete types for stored representation and dispatch where they add value.
- **Object design:** Types define data; methods specialize functions for those types. Avoid building class hierarchies or over-constraining argument types by habit.
- **Files:** A Julia module may span several files via `include`, and a file may contain multiple modules. In packages, use the conventional `src/` entry and `test/` suite, with `Project.toml` describing the environment. [Julia modules](https://docs.julialang.org/en/v1/manual/modules/)
- **Data and failures:** Use multiple dispatch and exceptions for invalid operations; document mutating functions with a `!` suffix. Keep global state and unnecessary type instability out of hot paths.
- **Project shape:** Use package environments and declared dependencies. The Julia manual calls many style rules suggestions, so keep local consistency ahead of dogma.
