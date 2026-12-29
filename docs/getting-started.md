# Getting started

faf-cli reads your repo and writes the context file your AI coding agent needs — detected from your real stack, never guessed.

## Try it on any repo first

```
faf git facebook/react
```

Clones shallow, reads the tree — languages, frameworks, `docker-compose` services, `Makefile` targets — and prints a scored `.faf`: nothing is written to your folder (`--output <path>` saves it). No install of the repo, no config. Point it at anything on GitHub.

---

For your own project, three steps.

## A — Install it

```
bunx faf
```

No install needed: `npx faf` and `pnpm dlx faf` work the same way. Or keep it: `npm i -g faf-cli`

## B — Run it

```
faf
```

Detects your stack, writes `project.faf`, scores it 0–100%. Run it in your repo's root folder: that is the only place `project.faf` goes.

Under 100%, at a terminal, it then asks: "Would you like to take this project's context score to 100%? [Y/n]". Enter starts the interview: the goal and the six W's (who, what, why, where, when, how) first, each with a suggestion from the repo in gray, then the stack slots. Each answer is written as you give it; quit any time and the next `faf go` asks the slots still empty. Scripts, CI and AI agents are never asked.

When two values had an equal claim on a slot, faf writes the more likely one and notes the other on that line:

```yaml
hosting: Fly.io # picked by faf; also found: Docker Compose (faf go asks)
```

`faf go` asks which one, once. Enter keeps the pick; either way the note goes.

## C — Use it

```
faf export --agents
```

Writes `AGENTS.md` from your `project.faf` — or prefaces an existing one with the facts, non-destructive to your content. Also: `--gemini`, `--cursor`, `--copilot`, `--all`. See [Export](/export) for every target.

## Plain output

Colour shows only in a terminal. Piped output, CI logs and agent tools get plain text. `NO_COLOR` (any value) turns colour off; `FORCE_COLOR` turns it on, even when piped, and `FORCE_COLOR=0` or `false` turns it off, even in a terminal. Error messages are coloured only when they go to a terminal.

---

That's it. Your AI now has context that versions with your code — no re-explaining, no drift.

**Next:** [Custom rules](/custom-rules)
