# Shell, query, and document languages

These languages often operate at system or document boundaries. Favor explicit contracts, safe inputs, and the host tool's syntax/version.

## Shell / Bash

- **Style and paradigm:** Procedural orchestration around commands, pipelines, and functions. Keep scripts small; move substantial logic into a language with better data types when shell becomes hard to reason about.
- **Object design:** No object system is needed. Use functions for reusable operations and keep sourcing libraries free of unexpected execution side effects.
- **Files:** Separate executable entry points from shared sourced helpers only when reuse justifies it. Use a clear shebang, keep shell-specific syntax consistent, and avoid splitting a short script into many files.
- **Data and failures:** Quote expansions, use arrays for argument lists, and check command exit status intentionally. `set -e` has context-dependent behavior; don't treat it as complete error handling. Use traps for cleanup where needed.
- **Project shape:** Identify the target shell and portability requirements first. POSIX `sh`, Bash, and PowerShell are different languages; run the repository's shell linter only if configured.

## SQL

- **Style and paradigm:** Declarative set operations. Describe the result with joins, filters, aggregates, and CTEs; let the target database's planner choose execution unless measurement shows a need to intervene.
- **Object design:** Think in tables, constraints, views, functions, and transactions rather than classes. Put invariants in schema constraints when they must hold for every writer.
- **Files:** Split schema and migrations by domain or change, following the migration tool's ordering and rollback model. Keep views/procedures with the owning feature; use explicit dialect labels when SQL is vendor-specific.
- **Data and failures:** Understand `NULL` three-valued logic, transaction boundaries, constraints, and isolation level. Parameterize values; do not construct SQL by concatenating untrusted input.
- **Project shape:** There is no single cross-database style guide. Follow the database version, migration tool, query formatter, and existing schema naming.

## HTML / CSS

- **Style and paradigm:** Markup is a document tree; CSS is a cascade. Use semantic HTML and accessible native elements, and make styles predictable through the project's chosen component or naming system.
- **Object design:** Not an object-oriented language pair. Treat components as the framework's reuse unit and CSS custom properties/design tokens as shared values; avoid adding abstractions solely to shorten selectors.
- **Files:** Follow the bundler/framework. Co-locate component styles when the repo does so; otherwise separate global reset/tokens from feature styles. Keep generated CSS separate from source.
- **Data and failures:** HTML validity, accessibility semantics, and responsive behavior matter more than a style guide label. CSS has no runtime type system; use lint/build tooling already configured.
- **Project shape:** Respect the browser support target, framework, and asset pipeline. Do not impose a global CSS architecture on a component-scoped project.

## Markdown

- **Style and paradigm:** Markdown is a lightweight document format, not a programming language. Use headings that describe reader tasks, concise paragraphs, lists for steps, and fenced code blocks with a language tag.
- **Object design:** Not applicable. Structure pages around audience and question; link related pages instead of repeating long sections.
- **Files:** Keep a README as the entry point; move substantial guides into `docs/` or the repository's established docs tree. Split by audience or task, not arbitrary word count.
- **Data and failures:** Check relative links, anchors, and command names. CommonMark defines syntax, not editorial voice or project policy.
- **Project shape:** Follow the renderer (GitHub, MkDocs, Docusaurus, etc.) and any configured Markdown linter because extensions and link behavior vary.
