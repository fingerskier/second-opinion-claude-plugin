---
description: Consult other AI coding CLIs (Gemini, Codex, Grok, Aider, Warp, vibe-tools) for an independent second opinion, then synthesize their answers.
argument-hint: [question / topic / file to review]
allowed-tools: Bash, Read, Glob, Grep
---

# /second-opinion

You are getting a **second opinion** from one or more *external* AI CLI tools and
then synthesizing their input with your own. The point is independent cross-checking:
catch blind spots, surface alternative designs, and build (or break) consensus.

The user's request / topic:

> $ARGUMENTS

If `$ARGUMENTS` is empty, ask the user what they want a second opinion on (a
question, a design decision, a diff/file to review, or a bug to diagnose), then
continue.

---

## How to run this

### Step 1 — Discover which tools are installed

Never assume a tool exists. Probe first, in a single batch:

```bash
for t in gemini codex grok aider oz warp vibe-tools cursor-tools llm ollama; do
  if command -v "$t" >/dev/null 2>&1; then
    printf '%-12s INSTALLED  -> %s\n' "$t" "$(command -v "$t")"
  else
    printf '%-12s missing\n' "$t"
  fi
done
```

Only use tools reported as `INSTALLED`. If none are installed, tell the user which
tools this command supports and how to install them (see the `second-opinion`
skill for install hints), then stop.

### Step 2 — Confirm the exact invocation for each installed tool

CLI flags drift between versions. For each installed tool you plan to use, **verify
the non-interactive flags first** with its help output before composing the real
call:

```bash
gemini --help 2>&1 | head -40
codex --help 2>&1 | head -40   # also: codex exec --help
grok --help 2>&1 | head -40
aider --help 2>&1 | grep -iE 'message|yes|model|chat|ask' | head -40
vibe-tools --help 2>&1 | head -40
oz agent run --help 2>&1 | head -40   # Warp's headless "Oz" CLI
```

The `second-opinion` skill documents the *expected* non-interactive invocation for
each tool — use it as your starting point, but let the live `--help` win if it
disagrees.

### Step 3 — Build a tight, self-contained prompt

External tools do **not** share this conversation's context. Give each one
everything it needs in the prompt itself:

- A one-line statement of the question / task.
- The relevant code or diff (paste it, or have the tool read specific files).
- Exactly what you want back: a critique, an alternative approach, a yes/no with
  reasoning, a bug hypothesis, etc.
- Ask for *disagreement*: "If you think this is wrong, say so and explain why."

If the topic is about the current repo and the tool supports repo/codebase context
(e.g. `vibe-tools repo`, `gemini` with file args, `aider`), prefer that so the
tool sees real code rather than your paraphrase.

### Step 4 — Call each tool non-interactively (headless)

Run each in its own non-interactive call so it returns and exits — never drop into
an interactive REPL. Default, version-tolerant invocations (verify against
`--help` from Step 2):

| Tool | Non-interactive call (headless) |
|------|---------------------------------|
| **Gemini CLI** | `gemini -p "PROMPT"` &nbsp;(add `-m gemini-2.5-pro`; or `cat file | gemini -p "..."`) |
| **OpenAI Codex CLI** | `codex exec "PROMPT"` &nbsp;(headless mode; add `-m MODEL`. Older builds: `codex -q "PROMPT"`) |
| **Grok Build (official xAI CLI)** | `grok -p "PROMPT"` &nbsp;(headless; add `--output-format text\|json\|streaming-json`, and `--no-auto-update --always-approve` in CI. Verify `--help`) |
| **Aider** | Opinion only (no edits): `aider --message "PROMPT" --chat-mode ask --no-auto-commits` &nbsp;· to get an actual diff: drop `--chat-mode ask` (see safety note) |
| **vibe-tools** | `vibe-tools ask "PROMPT" --provider openai` &nbsp;· repo-aware: `vibe-tools repo "PROMPT"` |
| **Warp (Oz CLI)** | `oz agent run --prompt "PROMPT"` &nbsp;(`--output-format text\|json`; auth via `WARP_API_KEY`. Older/interactive Warp may not ship `oz` — skip if absent) |

Practical notes:
- Quote prompts safely. For long or multi-line prompts, write the prompt to a temp
  file and pipe it in (`cat /tmp/prompt.txt | gemini -p "$(cat /tmp/prompt.txt)"`),
  or use a heredoc, to avoid shell-quoting bugs.
- Set a timeout so a hung tool can't block you (e.g. `timeout 180 gemini -p "..."`).
- Most of these tools need an API key in the environment (e.g. `GEMINI_API_KEY`,
  `OPENAI_API_KEY`, `GROK_CODE_XAI_API_KEY`, `WARP_API_KEY`). If a tool errors about auth,
  report that clearly and move on to the others rather than failing the whole
  command.
- **Aider safety:** Aider is a code *editor*. `--chat-mode ask` makes it answer
  without editing — use that for a pure opinion. Without `--chat-mode ask`, Aider
  may modify files in the working tree (and commit unless `--no-auto-commits`); only
  do that when the user wants edits, or run against a throwaway copy / dirty-checked
  tree you can `git diff` and revert.

### Step 5 — Synthesize

Pull the responses together for the user:

1. **Per-tool summary** — one short block per tool: the model used and its key
   take. Quote anything striking.
2. **Agreement** — where the external tools (and you) converge. Convergence from
   independent models is a strong signal.
3. **Disagreement** — where they differ, and from *your own* analysis. This is the
   most valuable part; don't paper over it.
4. **Recommendation** — your synthesized answer, stating how the second opinions
   changed (or reinforced) your view, and your confidence level.

Be honest about provenance: attribute claims to the tool that made them, and flag
anything you couldn't verify. A second opinion informs your judgment — it does not
replace it.

---

## Scope control

- By default, query **every** installed supported tool (more independent views =
  better). If the user named a specific tool ("get a second opinion from Gemini"),
  use only that one.
- If the user just wants a quick sanity check, one fast tool (e.g. Gemini) is fine.
- Keep external calls cheap: send the minimum context needed, not the whole repo,
  unless a repo-aware tool genuinely needs it.
