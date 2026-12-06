# Stacks

`faf auto`, `faf init` and `faf git` read each stack from the manifest it declares, never the folder name or a guess. Each detected fact carries a `# found:` note naming the file it came from.

## Name and description

| Stack | Name from | Description from |
|---|---|---|
| JavaScript / TypeScript | `package.json` `name` | `package.json` `description` |
| Python | `pyproject.toml` (`[project]`, `[tool.poetry]`), `setup.cfg`, `setup.py` | the same |
| Rust | `Cargo.toml` `[package] name` | `description`, or the workspace's |
| Dart / Flutter | `pubspec.yaml` `name` | `description` |
| Go | `go.mod` module path, last part (`…/redis/v9` → redis) | none declared |
| C# / .NET | `.csproj` `PackageId`, else `AssemblyName`, else the file name | `Description` |
| Java / Kotlin | `pom.xml` `artifactId`; Gradle `rootProject.name` | pom `description`; `description` in `build.gradle(.kts)` |
| Ruby | `.gemspec` `name` | `summary`, else `description` |
| Swift | `Package.swift` `Package(name:)` | none declared |
| Zig | `build.zig.zon` `.name` | none declared |

With no manifest name, the folder names the project (`faf git`: the repo's name).

**Descriptions are suggestions.** A description is offered for the goal and `what`, labelled with its file, and written only when you confirm it in `faf go`.

## Workspaces and parent roots

A root that only groups its members (a Maven parent with modules, a Gradle build that includes sub-projects, a pub or melos workspace) is named by:

1. the member named like the folder or the repo;
2. else the member the root's name points to: `guava-parent` → guava, `dio_workspace` → dio;
3. else the folder, or under `faf git` the repo's name.

A root named exactly like the repo names it itself, with its description. A Cargo workspace takes the member named like the folder, its only member, or the one the members' names share as a prefix.

## Python

Python is read from `pyproject.toml`, `setup.cfg`, `setup.py` (as text, never run), `requirements*.txt` and `Pipfile`, only when Python is the repo's own stack. Beside a `Cargo.toml`, a `go.mod` or a JavaScript `package.json`, that stack leads.

| Fact | From |
|---|---|
| type | an MCP SDK or a web framework with an app entry (`manage.py`, `wsgi.py`, a Procfile, a server command in the Dockerfile) → MCP server or backend; `[project.scripts]` → CLI; data-science packages → data-science; a declared package → library |
| runtime | `requires-python` as written (`Python >=3.10`) |
| package manager | uv, poetry, pdm, pipenv or pip, from their lock and config files |
| build | the PEP 517 build backend (hatchling, setuptools, maturin, …) |
| hosting | PyPI, when a release workflow job publishes there |
| who / when / what | suggested from trove classifiers: Intended Audience, Development Status, Topic |

## Not read as declared

Values a project generator writes are not the project's: Spring Initializr's `demo`, Android Studio's `My Application`, `module app`, and descriptions such as "A new Flutter project." A value built from a variable (`${project.name}`, `$(Name)`) is skipped too.
