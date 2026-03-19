# TDD Workflow Conventions

Language convention skills for the [tdd-workflow](https://github.com/hugo-bluecorn/tdd-workflow) plugin.

## Available Conventions

| Directory | Language | Description |
|-----------|----------|-------------|
| `dart-flutter-conventions` | Dart/Flutter | Testing patterns, project conventions, Riverpod guide, mocking, widget testing |
| `cpp-testing-conventions` | C++ | GoogleTest patterns, CMake integration, GoogleMock, clang tooling |
| `bash-testing-conventions` | Bash | bashunit patterns, shellcheck guide |
| `c-conventions` | C | Unity/CMock testing, BARR-C:2018 and SEI CERT C coding standards, static analysis |

Each directory contains:
- `SKILL.md` — Skill definition with frontmatter and usage summary
- `reference/` — Detailed reference documentation files

## Usage

These conventions are loaded by the tdd-workflow plugin's project-conventions skill
at agent startup. Configure which conventions to load in your project's
`.claude/tdd-conventions.json`.
