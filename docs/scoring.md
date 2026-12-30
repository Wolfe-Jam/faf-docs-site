# Scoring

`faf score` reads your `project.faf` and gives it a 0–100% AI-readiness score. The score is deterministic: the same file gets the same number, every time, in every tool that runs the engine.

```bash
faf score           # score + every slot
faf score --json    # the same, for scripts
```

## Always-33

Every `.faf` is scored against the same 33 slots:

| Slots | What they hold |
|---|---|
| project (3) | name, goal, main language |
| human context (6) | who, what, why, where, when, how |
| frontend (4) · backend (5) · universal (3) | the stack |
| enterprise (12) | infra, app and ops |

**Score = filled ÷ active.** A slot is active unless it's marked `slotignored`.

## Your app-type decides what counts

`project.type` is your app-type. `faf init`, `faf auto` and `faf git` detect it and write `slotignored` into every slot it doesn't use — a CLI counts 12 slots, an Agent Plugins package (`agent-plugin`) 11, a full-stack app 21. Everything else stays active: filled, or empty.

`slotignored` comes only from the app-type. One written by hand into a slot your type counts is opened again by `faf auto`, and `faf score` names it until then. `faf edit project.type <type>` sets the slots for the new type.

### MCP servers

An MCP server narrows from `mcp` to a variant from your repo's facts. With no database among the manifest's runtime dependencies it is `mcp-stateless` (15 slots: database and connection are left out); with a database driver, client or ORM it is `mcp-database` (17 slots, the database filled from the fact). `# found:` says which:

```yaml
type: mcp-stateless  # found: MCP SDK signal + mcp-stateless: no database in package.json
```

With no manifest faf reads, the type stays `mcp`. faf never moves a variant back to `mcp-stateless`: a database no manifest names is yours to state.

### Jira projects

A Jira project with no code of its own is `jira`: 8 slots, its name, goal and the six W's. The language, stack and monorepo slots are `slotignored`; they belong to the linked repo's own `.faf`. faf never detects `jira` from a repo: set it with `faf edit project.type jira`, or write it from your own tool.

A tool that writes a `.faf` without `faf init` reads the same table from faf-cli instead of keeping a copy: `appTypeSlots('jira')` lists the active and `slotignored` slot paths, and `slotsForType(data, { addSections: true })` writes `slotignored` into the slots the type leaves out.

The slots you don't use stay visible. `faf score` lists all 33:

```text
✪ TROPHY 100% 12/12 slots — project.faf
  ● project.name
  …
  ● stack.cicd
  — stack.monorepo_tool: slotignored
  …
  — monorepo.remote_cache: slotignored
```

## What counts as empty

A missing slot, an empty value, or a placeholder word — `None`, `N/A`, `null`, `unknown`, `TBD`, `TODO`, `not applicable` — counts as empty. Only `slotignored` takes a slot out of the score, and faf writes it from your app-type.

## Is it true? `faf check --facts`

The score counts filled slots, not true ones: a file can say Python in a TypeScript repo and still score 100%. `faf check --facts` detects the repo afresh and compares it with the file, one line per fact:

```text
  ! project.main_language  Python  repo shows TypeScript
  ? human_context.who      People who run MCP servers, and anyone checking…  only a person can confirm
  ! stack.cicd             CircleCI  repo shows GitHub Actions
  ✓ commands.build         npm run build  matches
```

- `✓` matches: the file and the repo agree, in whole words (`Bun (bun build) + tsc` matches `Bun`; `JavaScript` never matches `Java`).
- `!` a question: the repo shows something else, or a key file isn't there. Detection can be wrong, so it asks; change a fact with `faf edit`.
- `○` not checked: detection found nothing to compare with.
- `?` only a person can confirm: the goal and the six W's.

It compares the stack slots, the project type, `tech_stack` (against the dependencies your manifests declare), `commands` and `key_files`. Nothing is written and the score doesn't change. A mismatch warns (exit 0); `--fail-on-mismatch` exits 1 for CI; `--json` prints the same result.

## When 100% is out of reach

Words typed into a slot your type counts cap the score while they stay, and `faf score` says so:

```text
94% is the highest score possible while these stay: stack.hosting 'None'.
Fix it yourself, ask your AI, or report it to team@faf.one
```

## A file without the enterprise markers

If a `.faf` doesn't mark the 12 enterprise slots, they count as empty: 21 filled is 21 ÷ 33 = 64%. Run `faf auto` — it writes the markers, and the score is what your file actually says.

## Tiers

| Score | Tier |
|---|---|
| 100% | ✪ Trophy |
| 99% | ★ Gold |
| 95% | ◆ Silver |
| 85% | ◇ Bronze |
| 70% | ● Green |
| 55% | ● Yellow |
| 1% | ○ Red |
| 0% | ♡ White |

Trophy is the target: at 100%, AI never has to guess.
