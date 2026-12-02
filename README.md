# Good Defaults

Good Defaults is a Codex skill for people who want solid, idiomatic code and useful project docs without spending time choosing among every style guide.

It checks the repository's own patterns and tooling first, then applies the smallest relevant set of language conventions, engineering practices, and documentation guidance.

## Install

Copy this folder into your Codex skills directory:

```text
~/.codex/skills/good-defaults/
```

On Windows, the usual location is:

```text
%USERPROFILE%\.codex\skills\good-defaults\
```

Restart or refresh Codex if the skill list does not update.

## Use

Invoke it explicitly with `$good-defaults`, or describe the coding or documentation task. Examples:

```text
$good-defaults Review this Python module and make it idiomatic for this project.
```

```text
$good-defaults Update the README quick start to match the current scripts.
```

## What it covers

- Language idioms and common guides such as PEP 8, Effective Go, Rust API Guidelines, and C++ Core Guidelines
- Existing formatter, linter, type checker, and repository conventions
- README, setup, usage, and contributor documentation
- Keeping changes small and avoiding invented project rules

The skill does not replace specialized security, accessibility, safety, or compliance reviews when those are needed.
