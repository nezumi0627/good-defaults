---
name: good-defaults
description: Apply the right language idioms, engineering practices, and project documentation conventions with minimal effort. Use when writing, changing, reviewing, or documenting code and the user wants practical defaults without a standards research project.
metadata:
  short-description: Good defaults for code and docs
---

# Good Defaults

Make code and documentation feel native to the project with as little ceremony as possible. Discover the project's actual conventions, apply the smallest relevant set, and keep moving.

## Default workflow

1. **Identify the context.** Inspect changed files, nearby examples, project manifests, formatter/linter configuration, and relevant README or contributor guidance. Determine the language, framework, runtime, and repository rules from evidence.
2. **Prefer local convention.** Follow existing patterns unless they conflict with an explicit requirement, a clear correctness issue, or documented project guidance. Avoid introducing a second style system without a reason.
3. **Apply idiomatic patterns.** Use the language's standard constructs and ecosystem conventions. Choose clarity and correctness over cleverness, compressed code, or fashionable abstractions.
4. **Use existing tools.** Follow configured formatters, linters, type checkers, and project scripts. Do not add dependencies or tooling just to enforce a generic guide.
5. **Handle docs in scope.** When asked to document, or when behavior, setup, configuration, or public APIs materially change, update the relevant README or documentation. Keep claims aligned with implementation and include only useful sections.
6. **Report the result.** Briefly state the conventions followed and relevant files or checks. Distinguish checks actually run from recommendations.

## Choose standards that fit

- Treat *Pythonic*, *idiomatic Go*, and *idiomatic Rust* as descriptions of conventional code, not rigid certification labels.
- Use named guides when the repository adopts them or they resolve a real decision. Examples include PEP 8, Effective Go, Rust API Guidelines, C++ Core Guidelines, Effective Dart, Swift API Design Guidelines, Kotlin Coding Conventions, PSR-12, and Tidyverse Style Guide.
- For JavaScript and TypeScript, prefer configured lint/format rules and existing conventions. Guides such as Airbnb or Google style apply when the project adopts them.
- For safety-critical, security-sensitive, regulated, or public API work, use relevant stricter guidance when warranted. Do not imply ordinary style cleanup is a security or compliance audit.
- In multi-language repositories, choose per component; do not impose one language's conventions on another.

## README and project documentation

Adapt documentation to the repository and audience. A README may need a project summary, verified quick start, prerequisites, configuration, common usage, limitations, real development commands, contribution guidance, license, or relevant links. Include only what helps readers act.

Do not fill templates mechanically, invent commands or support claims, expose secrets, or duplicate detailed documentation that already has a clear home. For changelogs, contribution rules, and behavior policies, follow the project's chosen format; Keep a Changelog and Contributor Covenant are optional choices, not universal requirements.

## Keep it lightweight

- Keep changes proportional to the request; do not refactor broadly just to make code more idiomatic.
- Do not invent repository policies, commands, supported platforms, compatibility claims, or badges.
- Do not rewrite unrelated documentation or apply speculative formatting repository-wide.
- If conflicting guidance or audience needs materially affect the result, make the narrowest reasonable choice and explain it briefly. Ask only when ambiguity blocks a sound result.
