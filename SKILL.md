---
name: good-defaults
description: Use when changing or reviewing code, READMEs, or project docs in a repository where local conventions, language idioms, or documentation formats need to be identified.
metadata:
  short-description: Practical defaults for code and docs
---

# Good Defaults

Choose the project's good defaults for the user. Spend effort only where a decision affects correctness, consistency, maintenance, or reader understanding.

## Quick path

1. **Look nearby first.** Read applicable `AGENTS.md` files, the relevant README/contributor docs, adjacent code, manifests, and formatter/linter configuration. Treat explicit project instructions and configured tools as the strongest evidence.
2. **Reuse the project's choices.** Follow local patterns unless they conflict with a requirement or a clear defect. Do not introduce a competing guide, dependency, or abstraction just to make the code look more modern.
3. **When guidance is missing, choose one sensible default.** Use [the guide map](references/guide-map.md) to open the matching language profile. Check its idioms, object model, file boundaries, and error/data conventions, then apply only the parts relevant to the change. For mixed-language repositories, decide per component and read only those profiles.
4. **Check scope and freshness.** A style guide is not automatically a design, security, safety, or compliance standard. Check the guide's own scope and currency before relying on a version-sensitive or high-impact rule. If no strong choice exists, make a small conventional choice and state the assumption.
5. **Update docs when the change makes them stale or the user asks.** Use [project documentation guidance](references/project-docs.md). Verify commands and configuration against the repository; do not invent usage, support, or setup claims.
6. **Keep the patch focused.** Avoid repository-wide rewrites, speculative cleanup, and polishing unrelated files. Use configured formatters or checks when they are relevant to the task.

## Output

State the chosen convention only when it helps explain a decision. Report changed files and checks actually run; label unrun checks as unrun. Do not call work “Pythonic,” “idiomatic,” or compliant with a named standard unless the code or docs were considered against that guidance.

## Boundaries

- Existing project policy wins over a generic guide unless it conflicts with an explicit requirement or clear correctness issue.
- Keep safety, security, accessibility, API design, and regulatory review scoped to the actual request; ordinary style work does not replace those reviews.
- Ask only when an unresolved choice materially changes the result and cannot be inferred from the repository or request.
