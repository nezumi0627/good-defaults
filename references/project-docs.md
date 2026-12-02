# Project documentation defaults

There is no universal README template. Use the repository's structure and audience, then add only sections that answer a real reader question.

## README

Common order for a small software project:

1. Project name and one-sentence purpose
2. Status or important limitations, if they affect whether to use it
3. Prerequisites and the shortest accurate quick start
4. A basic usage example
5. Configuration and environment variables
6. Development commands that exist in the repository
7. Links to detailed docs, contribution guidance, license, or support policy

Skip empty sections. Keep secrets out of examples. Check links, filenames, commands, and environment variable names against the repo before documenting them.

## Common documentation files

| File or format | Purpose | Default handling |
|---|---|---|
| `README.md` | Project entry point | Follow existing structure; no universal standard. |
| `CONTRIBUTING.md` | Local setup, workflow, and contribution expectations | Document real commands and project-specific requirements. |
| `CHANGELOG.md` | User-visible release history | Use the existing format; [Keep a Changelog](https://keepachangelog.com/) is one optional convention. |
| `CODE_OF_CONDUCT.md` | Community behavior expectations | Use only when the project wants one; [Contributor Covenant](https://www.contributor-covenant.org/) is one common template. |
| `SECURITY.md` | How to report vulnerabilities and supported versions | State only a real reporting route and policy. Do not invent a response-time promise. |
| `LICENSE` | Permissions and obligations for reuse | Never choose or imply a license on the owner's behalf. |
| `AGENTS.md` | Instructions for coding agents in a repository or directory | Follow applicable files; edit only when the task calls for changing agent guidance. |

Names may vary (`README.rst`, `CONTRIBUTING`, localized README files, or docs under `docs/`). Preserve the project's existing convention.
