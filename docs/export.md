# Export

`faf export` writes the files your AI actually reads — `AGENTS.md`, `.cursorrules`, `GEMINI.md`, and more — straight from `project.faf`. One source, every surface, always in sync.

## Write one

```bash
faf export --agents     # AGENTS.md
```

## Every target

| Flag | Writes |
|---|---|
| `--agents` | `AGENTS.md` |
| `--cursor` | `.cursorrules` |
| `--gemini` | `GEMINI.md` |
| `--copilot` | `.github/copilot-instructions.md` |
| `--grok` | wires `grok-faf-mcp` into `.grok/config.toml` |
| `--llms` | `llms.txt` (llmstxt.org shape) — the authored six W's only |
| `--conductor` | Conductor config |
| `--html` | `project.html` — a visual render of `project.faf` |
| `--card` | MCP Server Card (`./server-card`) |
| `--all` | every format above |

`CLAUDE.md` isn't here: `faf sync` writes it from `project.faf`, with the same managed block. When an `AGENTS.md` sits beside it, faf's block in `CLAUDE.md` ends with an `@AGENTS.md` import: by default Claude Code reads AGENTS.md only when there is no CLAUDE.md, so the import makes it read both.

The import works when Claude Code starts in the folder that holds `CLAUDE.md`, usually the repo root. Started in a subfolder, Claude Code still loads that `CLAUDE.md`, but `@AGENTS.md` now points outside its working directory, so Claude Code treats it as an external import: it asks once per project at the start of an interactive session, and a headless `claude -p` run skips it. To have Claude Code read `AGENTS.md` from any folder, set **Project instructions** in `/config` to `claude-md-and-agents-md` (a user setting); with that on, the import does not load `AGENTS.md` twice.

## What AGENTS.md carries

Instructions, read from the repo: setup and build, the tests, **before a release** (what `npm publish` runs first, from `package.json`'s `prepublishOnly` / `prepack`, or that nothing does), **CI** (the repo's own commands each GitHub Actions check runs on a pull request or push, main check first, other workflows named), where things live, conventions, guardrails, done, when stuck, commits, and a pointer to the facts. Nothing is guessed: a package with no release gate, or a repo with no workflows, gets a line saying so.

When `faf export --agents` writes AGENTS.md and faf's block in `CLAUDE.md` doesn't import it yet, it says so in one line: `run 'faf sync' so CLAUDE.md imports AGENTS.md`. `faf export` writes only the files you asked for.

## The six W's in each file

The goal and six W's (who, what, why, where, when, how) are the facts only you can confirm. Each file carries them in the way that suits it:

- **`AGENTS.md`** points to them instead of copying them, under its own heading:

  ```
  ## Project facts

  The six W's (who, what, why, where, when, how) and the project's other facts are in `project.faf`.
  ```

  The path is the real one, relative to `AGENTS.md`: `.faf` for a legacy file, `../project.faf` when it sits one folder up or `--output` writes inside the project. When `--output` is outside the project, it names the file alone, so no path from your machine ends up in a shared file.
- **`CLAUDE.md`** (`faf sync`), **`GEMINI.md`**, **`.cursorrules`**, the **Copilot instructions**, **`llms.txt`** and Claude Code's **`MEMORY.md`** block (`faf sync`, Pro) carry them, word for word the same in every file.

One rule decides what shows, the score's: a slot the score counts as empty (empty, `slotignored`, a placeholder such as TBD or N/A) is left out. Numbers show as written in project.faf (`2026.10`, not `2026.1`); dates and lists show as text. Each fact is one line.

## Non-destructive, by design

Every writer wraps its output in a managed block:

```
<!-- faf:start -->
… facts from project.faf …
<!-- faf:end -->
```

- **File doesn't exist** → created, containing just the block.
- **Block already there** → only what's *between* the markers is replaced.
- **File exists, no markers** → the block is **prefixed**; your content is preserved below it, byte for byte. That includes a file that starts with faf's old fingerprint: without markers, it is yours.
- **Re-running with no changes** → the file is untouched — idempotent.
- **A link** → faf writes through a link only between its own context files (`CLAUDE.md` → `AGENTS.md` is fine). A link out of the project, into `.git`, or to any other file is refused, and its target is left as it was.
- **Not UTF-8** → refused and left as it was, never re-encoded.
- **A write fails** (full disk, killed process) → the original stays. faf writes a temp file and renames it into place; a file you edit while faf is writing is left alone.
- **A whole file faf renders** (`--html`, `--card`) → replaced only when it's still exactly what faf wrote. If you edited it, faf leaves it and says so; `--force` replaces it.

faf owns the block. You own everything outside it. Enhance, never replace.

## Under the hood

Every faf-authored file opens with its own fingerprint, so a re-run can tell its own prior output apart from something you wrote by hand:

```
<!-- faf: my-project | TypeScript | backend |  -->
```

The fingerprint says who wrote the file. It never gives faf permission to take a file over — only the markers do. A markerless file is always prefixed.

## As a library

Everything `faf export` does is importable — the same renderers, the same injector, the same repo enrichment. An MCP server or an editor extension writes the same bytes the CLI writes, instead of carrying a copy that drifts.

```ts
import { findFafFile, readFaf, enrichFromRepo, factsRefFor, writeAgentsMd } from 'faf-cli';

const fafPath = findFafFile(dir);                  // project.faf, a legacy .faf, or one folder up
if (!fafPath) throw new Error('no project.faf');
const data = readFaf(fafPath);
writeAgentsMd(dir, enrichFromRepo(dir, data), factsRefFor(dir, fafPath));   // exactly `faf export --agents`
```

| Export | Does |
|---|---|
| `renderAgentsMd` · `renderGeminiMd` · `renderCursorrules` · `renderClaudeMd` · `renderCopilotInstructions` | render one target from `.faf` data — returns the string |
| `writeAgentsMd` · `writeGeminiMd` · `writeCursorrules` · `writeClaudeMd` · `writeCopilotInstructions` | render + inject into the file in `dir` |
| `factsRefFor(dir, fafPath)` | how the files written into `dir` name the facts file (`project.faf`, `.faf`, `../project.faf`): the third argument `faf export` passes to every writer. Both paths must exist |
| `enrichFromRepo(dir, data)` | the repo-facts step `--agents` and `--gemini` run first: commands, key files, secrets location. Hand-authored values win. |
| `injectFafBlock(path, block, start?, end?, { root }?)` · `findFafBlock(text)` | the managed-block injector — whole-line markers at column 0, fenced examples ignored, a file without markers prefixed, never taken over |
| `updateExistingFaf(dir, existing)` · `assembleFreshFaf(dir)` · `writeFaf(path, data, { replace }?)` | what `faf auto` does — update an existing `project.faf` or build a fresh one. `writeFaf` on an existing file merges and keeps comments and exact values; `{ replace: true }` is the explicit overwrite. The goal and six W's are left empty: they are human slots, only suggested |
| `suggestIntent(dir, faf?)` · `suggestionNote(dir, faf?)` | suggestions for the goal and six W's, each with its source (`README.md § Why`, `package.json description`), and the one line `faf init` and `faf auto` print. Worked out from the repo each time and never written; a slot the `.faf` already fills gets none |
| `updateFafFile(path, doc => …)` | edit `project.faf` in place through the YAML document — only what you change moves; a no-op writes nothing |
| `resolveInside(dir, name)` · `safeWriteFile(path, content)` | the write primitive every faf writer uses: refuses links that leave the project, refuses to create `project.faf`, `.faf` or `project.fafm` outside a repo's root folder (`SafePathError` `not-project-root`), writes a temp file and renames it into place |
| `isProjectRoot(dir)` · `projectRootProblem(dir, name?)` · `isRootOnlyFafName(name)` | ask first: is `dir` a root folder `project.faf` may be created in, and if not, why (the sentence faf prints) |
| `factsHash(content)` · `factsOf(content)` · `FACTS_HASH_VERSION` | the facts hash `faf hash` prints (`v1:<sha256>`, async) from a `.faf`'s text, and the facts it counts |
| `writeClaudeMemory(dir, data)` · `claudeMemoryStatus(dir)` · `resolveClaudeMemoryPath(dir)` | faf's section in Claude Code's own `MEMORY.md` (`~/.claude/projects/<id>/memory/`) — Claude's notes are kept |
| `authorFafFromRepo(dir)` · `FafDNAManager` · `registryTitle(data)` · `isNonProjectRoot(dir)` · `scoreText(result)` | author a `.faf` from a checkout, read and grow `.faf-dna`, the registry display title, the home/root guard, a score as text ("unknown" when there is none) |

---

**Next:** [Custom rules](/custom-rules) — pin your own instructions so exports carry them forward
