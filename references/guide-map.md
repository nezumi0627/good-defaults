# Language and style guide map

Use this as a starting point, not a checklist. Prefer a repository's adopted guide and tools. Several entries are community or company guides, not language-wide official rules.

| Language or area | Useful starting point | Scope note |
|---|---|---|
| Python | [PEP 8](https://peps.python.org/pep-0008/); [PEP 257](https://peps.python.org/pep-0257/) for docstrings | PEP 8 is a style guide; “Pythonic” means idiomatic, not a certification. |
| JavaScript | [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html) | Google project convention; follow ESLint/formatter config already in the repo. |
| TypeScript | [Google TS/JS Style Guide](https://google.github.io/styleguide/tsguide.html); [typescript-eslint](https://typescript-eslint.io/) | Google’s guide has its own context; typescript-eslint is tooling, not a universal style standard. |
| Java | [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html); *Effective Java* | Google Style applies to projects that choose it; *Effective Java* is a design book, not a formatter spec. |
| Go | [Effective Go](https://go.dev/doc/effective_go); [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments); `gofmt` | Effective Go says it was written for the 2009 release and is not actively updated; check modern language and library guidance too. |
| Rust | [Rust Style Guide](https://doc.rust-lang.org/stable/style-guide/); [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) | `rustfmt` formats code; API guidelines address public Rust APIs. |
| C | [SEI CERT C Coding Standard](https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/); MISRA C | CERT and MISRA target safety/security concerns; neither is a universal formatting guide. |
| C++ | [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines); [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) | Core Guidelines are broad design guidance; Google Style is for projects that adopt it. |
| C# | [.NET coding conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions); `.editorconfig` | Microsoft docs conventions describe their samples; repo analyzers and `.editorconfig` determine enforcement. |
| Swift | [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/) | Primarily public API naming and design guidance. |
| Kotlin | [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html) | Official language documentation; the project may configure a different compatible formatter. |
| Dart | [Effective Dart](https://dart.dev/effective-dart) | Official guidance covering style, usage, design, and documentation. |
| Scala | [Scala Style Guide](https://docs.scala-lang.org/style/); [Scalafmt](https://scalameta.org/scalafmt/) | Distinguish written guidance from a formatter's configured output. |
| Elixir | `mix format`; [Credo](https://hexdocs.pm/credo/) | The formatter is part of the Elixir toolchain; Credo is optional community analysis. |
| Ruby | [Ruby Style Guide](https://rubystyle.guide/); RuboCop | Community guide; inspect the project's RuboCop configuration and version. |
| PHP | [PHP-FIG PER Coding Style](https://www.php-fig.org/per/coding-style/); [PSR-12](https://www.php-fig.org/psr/psr-12/) | Check the current PHP-FIG recommendation and project declaration; do not assume PSR-12 is the only or newest choice. |
| R | [Tidyverse Style Guide](https://style.tidyverse.org/) | Tidyverse conventions; other R projects may use different formatting. |
| Julia | [Julia Style Guide](https://docs.julialang.org/en/v1/manual/style-guide/) | The guide itself describes its rules as suggestions, not absolutes. |
| Haskell | [Google Haskell Style Guide](https://google.github.io/styleguide/haskellguide.html) | Google Style is optional; follow the project's formatter and local conventions. |
| Lua | Project conventions; tools such as StyLua and Luacheck | No single universal style guide; check tool configuration and Lua version. |
| Objective-C | [Apple's Programming with Objective-C](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/) | The linked guide is archived; use it as historical context and prefer current project conventions and formatter configuration. |
| Shell / Bash | [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html); POSIX shell specification | Google Shell Style is a project guide; POSIX concerns portability and shell behavior. |
| HTML / CSS | Existing project conventions; [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html) | The Google guide is optional; use the repo's formatter and lint rules. |
| SQL | Existing schema and query conventions; configured SQL formatter | There is no single cross-database style standard. Check the target database and migration patterns. |
| Markdown | Repository docs conventions; [CommonMark](https://commonmark.org/) for syntax | CommonMark defines syntax, not editorial style. |

## Per-language profiles

Each profile covers paradigm and object-oriented design, idiomatic constructs, file/module boundaries, data and failures, and common project structure. Read only the relevant language section.

- [Dynamic and object-oriented languages](language-profiles/dynamic.md): Python, JavaScript, TypeScript, Ruby, PHP, Lua
- [Managed and application languages](language-profiles/managed.md): Java, C#, Kotlin, Swift, Dart, Objective-C
- [Systems and resource-oriented languages](language-profiles/systems.md): C, C++, Go, Rust
- [Functional and data languages](language-profiles/functional-data.md): Scala, Elixir, Haskell, R, Julia
- [Shell, query, and document languages](language-profiles/data-and-docs.md): Shell/Bash, SQL, HTML/CSS, Markdown

## How to apply a guide

- Confirm the guide is relevant to the language version, framework, and task.
- Distinguish normative rules from suggestions, examples, design advice, and formatter behavior.
- Do not combine competing guides mechanically. Select one where the project has made no choice, then use its formatter/linter only if already configured or explicitly requested.
- For version-sensitive decisions, open the primary source instead of relying on this index. If a source has moved or is stale, prefer the language project's current documentation and update this reference when maintaining the skill.
