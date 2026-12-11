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

## Commands

`commands.build`, `commands.test` and `commands.lint` in `project.faf` are each stack's own tool, from what the repo declares. AGENTS.md takes them from there.

| Stack | Commands |
|---|---|
| JavaScript / TypeScript | `package.json` scripts, run with the declared package manager (`packageManager`, else the lockfile): `pnpm run`, `yarn`, `bun run`, else `npm run` |
| Python | tox or nox when configured, else pytest; through `uv run`, `poetry run`, `pdm run` or `pipenv run`. Build: `uv build`, `poetry build` or `python -m build` when a PEP 517 backend is declared. Lint: `ruff check .` when Ruff is configured |
| Java / Kotlin | Maven: `package` and `test`; Gradle: `build` and `test`. Through `./mvnw` or `./gradlew` when committed, else `mvn` or `gradle` |
| C# / .NET | `dotnet build` on the one solution or project; `dotnet test` when a test project exists (SDK-style projects only) |
| Ruby | rspec, `bin/rails test` or the Rakefile's test task; `gem build`; rubocop; `bundle exec` beside a Gemfile |
| Swift | `swift build`; `swift test` with a test target |
| Dart / Flutter | `test` with a `test/` folder; `analyze` with `analysis_options.yaml` |
| Rust | `cargo build --release`, `cargo test`; `cargo clippy` when Clippy is configured |
| Go · Zig | `go build ./...` and `go test ./...`; `zig build`, and `zig build test` when build.zig has a test step |

A Makefile, justfile or Taskfile target counts only by its whole name (`build`, `test`, `lint`, `check`): `make build-constraints` is not the build.

`package.json` scripts fill `test` and `lint` only in a JavaScript project: one whose main language is JavaScript or TypeScript, or with no other stack's manifest. In another stack's repo its own commands come first, and `package.json` fills only an empty `build`, `dev` or `start` (the asset pipeline).

## Build tool

`stack.build` is the tool the build script runs. faf follows the `build` script (then `build:*`, `compile`, `bundle`, `prepare`) through `npm/pnpm/yarn/bun run`, `run-p`/`run-s`, `concurrently`, `npx`, `cross-env` and env settings, skipping the test and lint scripts a build runs. A framework (Next.js, Nuxt, Gatsby, Astro, Remix, Angular, Vue CLI) or a bundler beats an orchestrator (Turborepo, Nx, Lerna), which beats a `tsc` type-check: `tsc -b && vite build` is Vite. A package that is only installed is not the build tool; a config file fills the slot only when no script names one. In a Python-led repo the PEP 517 backend is the build.

## Language and type

`project.main_language` comes from the repo's bytes of code. The manifest's language stands when its family has at least 20% of the code; otherwise the language with the most code wins, and `# found:` says why (`C has the most code (98%)`). Under 10 KB of code the manifest's answer stands. Markup, docs, data, vendored folders, minified files and links are not counted.

A manifest or build file sets `project.type` only when the code backs its language (its family has at least 5% of the code). Otherwise it stays in `# found:` as a hint and detection carries on.

## Not read as declared

Values a project generator writes are not the project's: Spring Initializr's `demo`, Android Studio's `My Application`, `module app`, and descriptions such as "A new Flutter project." A value built from a variable (`${project.name}`, `$(Name)`) is skipped too.
