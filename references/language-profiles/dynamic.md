# Dynamic and object-oriented languages

Use the profile as a set of questions, not a fixed architecture. Follow the framework and repository first.

## Python

- **Style and paradigm:** Multi-paradigm. Prefer direct iteration (`enumerate`, `zip`), context managers (`with`), and short comprehensions; use a loop when the comprehension becomes hard to scan.
- **Object design:** Classes are useful for stateful concepts and stable interfaces. Use functions, dataclasses, and protocols where they fit; inheritance is for real substitutability, while composition is the lighter default.
- **Files:** A `.py` file is a module; directories form packages. Split by cohesive responsibility and import boundary, not by every helper. Match package paths to imports and keep entry points thin. [Python modules](https://docs.python.org/3/tutorial/modules.html)
- **Data and failures:** Use exceptions for exceptional failures, `None` only for meaningful absence, and annotations to clarify public boundaries. Remember annotations do not validate untrusted runtime data.
- **Project shape:** Use the existing `pyproject.toml`, package layout, and toolchain. In packages, keep tests in the repository's chosen test layout and make public exports deliberate.

## JavaScript

- **Style and paradigm:** Multi-paradigm, prototype-based, dynamically typed. Use functions and array methods to express transformations; classes are useful but still build on prototypes. [MDN on classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_classes)
- **Object design:** Favor plain objects and functions for small data/behavior; use classes when identity, lifecycle, or a stable object API matters. Avoid deep inheritance and implicit global state.
- **Files:** Prefer the module system already selected by the runtime (`ESM` or CommonJS); don't mix them casually. Group by feature or responsibility, keep side effects at clear entry points, and avoid one-file-per-trivial-function splits. [MDN modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- **Data and failures:** Use `Error` objects for rejected operations and preserve causal information when wrapping. Handle Promise rejection at an intentional boundary; validate data arriving from the network or disk.
- **Project shape:** Follow `package.json`, runtime, bundler, and lint/format configuration. Node, browsers, and bundlers differ in module resolution and available APIs.

## TypeScript

- **Style and paradigm:** JavaScript plus static structural types. Use the type system to make valid states clear: unions and discriminated unions are often simpler than inheritance trees.
- **Object design:** Use interfaces or type aliases to describe boundaries. Prefer composition; use classes for runtime identity, encapsulated lifecycle, or framework integration.
- **Files:** Use ES modules for new module boundaries unless the runtime requires another format. Keep related declarations together; there is no universal one-type-per-file rule. Avoid legacy namespaces in ordinary new application code. [TypeScript modules](https://www.typescriptlang.org/docs/handbook/2/modules.html)
- **Data and failures:** Prefer `unknown` plus narrowing at untrusted boundaries over `any`. Types disappear at runtime, so parse or validate external data. Use exceptions or an explicit result union according to the surrounding API.
- **Project shape:** Respect `tsconfig`, package `type`, export maps, and build targets together; module syntax alone does not determine runtime loading.

## Ruby

- **Style and paradigm:** Object-oriented with blocks, iterators, and expressive conventions such as predicates ending in `?` and mutators in `!` when the distinction is meaningful.
- **Object design:** Classes and modules are central. Use modules for namespaces and mixins; prefer small objects and composition over metaprogramming or broad monkey-patching. [Ruby classes and modules](https://docs.ruby-lang.org/en/master/syntax/modules_and_classes_rdoc.html)
- **Files:** A `.rb` file is loaded explicitly or by a framework. Use one principal class/module per file as a common convention, but let related small declarations stay together. In Rails, file paths and constant names must follow the configured autoloader.
- **Data and failures:** Use exceptions for exceptional conditions; use `nil` only when absence is part of the API. Make side effects and mutation visible in names or interfaces.
- **Project shape:** Follow the gem, Bundler, Rails, or other framework layout in use. Run RuboCop only with the repository's configured cops and version.

## PHP

- **Style and paradigm:** Multi-paradigm, with classes, functions, and namespaces. Declare strict types where the project does; use modern language features only when the supported PHP version allows them.
- **Object design:** Prefer small classes/interfaces for domain behavior and plain functions for simple transformations. Use traits for narrow shared implementation, not as a substitute for a coherent type design.
- **Files:** Follow Composer autoloading. With PSR-4, namespace segments map to directories and class names to files; keep the mapping and case consistent. [Composer PSR-4](https://getcomposer.org/doc/04-schema.md#autoload)
- **Data and failures:** Distinguish `null`, `false`, and empty values. Use exceptions for failures that should interrupt normal flow; preserve established return contracts.
- **Project shape:** Follow `composer.json`, the declared PHP version, and the project's adopted PHP-FIG style (PER/PSR). Don't format the entire repository to a different standard.

## Lua

- **Style and paradigm:** Small multi-paradigm language centered on tables, functions, and lexical scope. Use metatables for a concrete need; object-like tables are a pattern, not a requirement.
- **Object design:** Keep APIs table-based and explicit. Avoid elaborate inheritance frameworks when a table of functions or a closure is sufficient.
- **Files:** A module commonly lives in one `.lua` file and returns a table or value loaded by `require`. Split by reusable module boundary; account for the application's package path and module loader.
- **Data and failures:** `nil` often marks absence; use `error`/`pcall` only where the caller has a meaningful recovery path. Check multiple-return conventions at API boundaries.
- **Project shape:** Embedded Lua, game engines, and standalone Lua may provide different globals and loaders. Follow the host, and use configured tools such as StyLua or Luacheck if present.
