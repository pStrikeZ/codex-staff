<p align="center">
  <img src="assets/logo/codex-staff.svg" alt="CODEX-STAFF" height="56">
</p>

<p align="center">
  <img src="assets/badges/powered-by-codex-cli.svg" alt="powered by: Codex CLI">
  <img src="assets/badges/claude-code-plugin.svg" alt="Claude Code plugin">
  <img src="assets/badges/pi-package.svg" alt="Pi package">
  <img src="assets/badges/license-mit.svg" alt="license: MIT">
  <img src="assets/badges/deps-none.svg" alt="deps: none (Node.js standard library only)">
</p>

# Codex Staff

[简体中文](README.zh-CN.md) · [Repository](https://github.com/pStrikeZ/codex-staff)

> **Archived.** The maintainer no longer uses Codex CLI, so this project is archived and will not receive further updates.

Delegate work to **Codex CLI** from Claude Code, Pi or OpenCode. Adapted from [agy-staff](https://github.com/keli-wen/agy-staff), with a Codex JSONL execution adapter, persistent jobs, progress snapshots, cancellation and thread continuation. Node.js standard library only; no npm dependencies.

<p align="center">
  <img src="assets/design.png" alt="Claude Code and Pi delegate to Codex CLI through /codex-staff:*; the codex-staff worker offers staffer, researcher, reviewer and implementer personas." width="100%">
</p>

| Skill | Companion command | Purpose |
| --- | --- | --- |
| staffer | `staffer` | General task with a minimal brief |
| researcher | `research` | Research with evidence and explicit uncertainty |
| reviewer | `review` | Code, plan or decision review; optional JSON findings |
| implementer | `implement` | Scoped implementation and verification |
| ask | `ask` | Synchronous concise answer |
| lead | — | Host workflow for delegation, integration and delivery |
| jobs | Job commands | Collection, observation, cancellation and recovery |

## Requirements

- Node.js 20 or newer.
- Codex CLI installed and authenticated (`codex --version`, `codex login`). The adapter uses `codex exec --json`, `exec resume` and `--output-schema`; integration is tested with Codex CLI 0.157.0.
- Git is optional. In a repository, state is shared by commands within the same worktree; outside Git, it lives in the current directory.

The companion inherits your existing Codex provider, model and reasoning settings. `--model` and `--effort` independently override them. It never silently substitutes a model.

## Install host skills

### Let an agent install it

Paste this into your coding agent:

```text
Read the raw text of https://raw.githubusercontent.com/pStrikeZ/codex-staff/master/docs/INSTALL_FOR_AGENTS.md (curl it — do not
work from a summary) and follow it to install and verify the codex-staff plugin for the harness you are running in.
Respond in the user's language.
```

### Manual installation

The host downloads the package directly from GitHub:

**Claude Code:**

```bash
claude plugin marketplace add https://github.com/pStrikeZ/codex-staff.git
claude plugin install codex-staff@codex-staff
```

Restart the host and use `/codex-staff:staffer` or another persona.

**Pi:**

```bash
pi install https://github.com/pStrikeZ/codex-staff.git
```

Run `/reload`, then `/skill:codex-staffer` (or `codex-researcher`, `codex-reviewer`, `codex-implementer`, `codex-ask`, `codex-lead`, `codex-jobs`). Pi entrypoints are generated from `skills/`.

**OpenCode (V1, `>=1.18.34 <2`):**

```bash
opencode plugin 'codex-staff@git+https://github.com/pStrikeZ/codex-staff.git' --global
```

Restart OpenCode, then run `/codex-ask reply with OK`. The plugin registers all seven `codex-*` skills and their native slash commands (`/codex-staffer`, `/codex-researcher`, `/codex-reviewer`, `/codex-implementer`, `/codex-ask`, `/codex-lead`, `/codex-jobs`); no separate skills path or command wrappers are needed. The supported OpenCode V1 range is `>=1.18.34 <2`; OpenCode V2 is not covered by this adapter.

OpenCode caches the complete package spec, so restarting does not refresh an unchanged Git spec. To upgrade, choose a newer Git tag or commit and run `opencode plugin 'codex-staff@git+https://github.com/pStrikeZ/codex-staff.git#<tag-or-commit>' --global --force`, then restart. See [the reference](docs/REFERENCE.md#opencode).

Details: [installation for agents](docs/INSTALL_FOR_AGENTS.md).

## Try the companion

After installation, run from the workspace you want Codex to work in. Replace `/path/to/installed/codex-staff` with the package root registered by your host; see [locating the installed copy](docs/INSTALL_FOR_AGENTS.md#3-verify-the-installed-copy).

```bash
node /path/to/installed/codex-staff/companion/codex-companion.mjs setup
node /path/to/installed/codex-staff/companion/codex-companion.mjs ask --prompt "Reply with OK"
node /path/to/installed/codex-staff/companion/codex-companion.mjs research --prompt "Explain the entrypoints in this project"
node /path/to/installed/codex-staff/companion/codex-companion.mjs wait <job-id> --timeout 10m
```

Use exactly one task source: `--prompt <text>`, `--prompt-file <path>` or `--stdin`. Prompts reach Codex over stdin without a shell. Long briefs work best as files.

`ask` waits and prints its answer. The four other modes return a background job ID; `wait` prints the saved result. An expiring wait returns exit code **2** and leaves the same job running. Wait again for that ID. Use `observe <id>` for a bounded progress snapshot, `cancel <id>` to stop execution, and `continue --job <id> --prompt <text>` for a follow-up in the same Codex thread. `restart <id>` starts the saved task in a fresh thread.

<p align="center">
  <a href="assets/integration.svg"><img src="assets/integration.png" alt="Integration timeline: the agent loop delegates and waits, codex-staff exposes companion commands, and a background job runs Codex CLI and saves events, progress and the final report." width="100%"></a>
</p>

## Permissions and state

Matching agy-staff, tool-using modes default to **unrestricted** execution. `ask` always uses a read-only sandbox. To configure restricted defaults:

```bash
node /path/to/installed/codex-staff/companion/codex-companion.mjs setup --restrict staffer,research,review,implement
```

Restricted research/review use `read-only`; restricted staffer/implement use `workspace-write`. Every run disables interactive approvals (`approval_policy="never"`). Explicit `--restricted` / `--unrestricted` overrides repository defaults. MCP services retain their own permissions, and the launching host must permit Codex to run. `ask` requests no tools in its prompt; this is not a tool-free API.

State, prompts, reports and diagnostics live under `.codex-staff/`. The first run adds this directory to Git's local exclude file when possible. Success with no warnings removes raw event/progress files; warnings and failures retain them. Specs and reports remain for continuation and recovery. These files may contain task data; do not publish them.

The execution deadline defaults to **60 minutes** (ask: **2 minutes**), with a maximum of **120 minutes**. It is separate from `wait --timeout`. A hard deadline terminates execution and preserves diagnostics; it never automatically launches a retry. Cancellation stops work without reverting edits. See [command reference](docs/REFERENCE.md) for exit codes, JSON review and recovery.

## Development

```bash
npm run generate:skills
npm run check:skills
npm test
npm pack
```

No `npm install` is needed. Tests use an isolated fake Codex executable; the packaging test extracts the actual npm archive and runs its companion. Opt-in real CLI tests use your configured Codex account: see [tests](docs/TESTING.md).

Edit canonical skills in `skills/`, then regenerate `pi-skills/` and `opencode-skills/` with `npm run generate:skills` (`generate:pi` / `generate:opencode` select one host). Do not edit generated files. Use `npm run pack:checked` to verify freshness before packing; the package deliberately has no `prepack` hook, which would break OpenCode Git installs. Main code is in `companion/`; task prompts and the review schema are in `templates/`. Keep `package.json` and both plugin manifest versions aligned when releasing. Windows process handling has offline coverage; real Windows Codex integration is not verified.

MIT licensed; original agy-staff attribution is preserved in [LICENSE](LICENSE) and [NOTICE](NOTICE).
