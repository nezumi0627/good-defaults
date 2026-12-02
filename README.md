# Good Defaults

Good Defaults is a Codex skill for people who want solid code and useful project docs without spending time choosing among every style guide.

It checks the repository's own rules and tools first. When those are missing, it points to a practical language guide and explains where the guide's scope ends.

## Install

Download and extract the repository ZIP. From the extracted `good-defaults` directory, run this in PowerShell:

```powershell
$destination = Join-Path $HOME '.codex\skills\good-defaults'
New-Item -ItemType Directory -Path $destination -Force | Out-Null
Copy-Item .\SKILL.md $destination -Force
$references = Join-Path $destination 'references'
New-Item -ItemType Directory -Path $references -Force | Out-Null
Copy-Item .\references\* $references -Recurse -Force
```

This installs to the usual Windows location:

```text
%USERPROFILE%\.codex\skills\good-defaults\
```

For macOS/Linux, copy `SKILL.md` and `references/` into `~/.codex/skills/good-defaults/`. Keep `references` beside `SKILL.md`; the skill links to those files for language and documentation lookups. Restart or refresh Codex if the skill list does not update.

## Use

Invoke it explicitly with `$good-defaults`, or describe a coding or documentation task where you want the repository's conventions applied. Examples:

```text
$good-defaults Review this Python module and make it idiomatic for this project.
```

```text
$good-defaults Update the README quick start to match the current scripts.
```

## Included references

- [`references/guide-map.md`](references/guide-map.md): named guides, formatter tools, and scope notes
- `references/language-profiles/`: 25 language and document profiles covering idioms, object-oriented design, file/module boundaries, data/errors, and project structure
- [`references/project-docs.md`](references/project-docs.md): README sections and common project documentation files

The skill does not replace specialized security, accessibility, safety, or compliance reviews. This repository does not currently include a license; public visibility alone does not grant reuse permissions.
