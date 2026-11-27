# Agent skills

A personal collection of AI-agent skills -- a portable developer/work
toolset, not a single-purpose repo. Every skill is a standard
`SKILL.md`-fronted directory (YAML frontmatter + a markdown body of
instructions) following the open **Agent Skills** format, so the same
shape works across Claude Code, claude.ai, Hermes, and any other runtime
that reads `SKILL.md` files.

| 🧰 Toolsets | 📝 Standalone | 🔒 Internal | 📦 Vendored |
|:---:|:---:|:---:|:---:|
| **3** | **15** | **1** | **1** |
| `jira` · `confluence` · `glab`, each with thin per-action wrappers | pure-instruction skills, nothing to install | `telegram` -- opt-in only, excluded from default installs | `strategic-compact`, imported from a third-party repo |

It's meant to grow with unrelated toolsets (e.g. a company back-office
toolset) and further standalone/vendored skills alike, each following its
own pattern's convention -- see [Layout and convention](#layout-and-convention),
[Standalone skills](#standalone-skills), [Internal skills](#internal-skills),
and [Vendored skills](#vendored-skills), and [Skills in this repo](#skills-in-this-repo)
for the full, current list.

> **New here, or building on top of this repo** (e.g. wiring it into a
> workflow tool)? See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the
> purpose, the request-to-response flow (both the native `SKILL.md` path
> and the [MCP server](mcp-server) path), the core entities, and a worked
> example of automating a doc-generation-to-Jira pipeline on top of this
> repo.

## Contents

1. [Installation](#installation)
2. [Skills directly, or via the MCP server?](#skills-directly-or-via-the-mcp-server)
3. [Usage](#usage)
4. [Agent Skills format](#agent-skills-format)
5. [Layout and convention](#layout-and-convention)
6. [Standalone skills](#standalone-skills) · [Internal skills](#internal-skills) · [Excluding a skill from the MCP server](#excluding-a-skill-from-the-mcp-server) · [Vendored skills](#vendored-skills)
7. [Adding a toolset](#adding-a-toolset)
8. [Skills in this repo](#skills-in-this-repo)

## Installation

**Primary method: [`npx skills`](https://github.com/vercel-labs/skills)**,
a third-party CLI that fetches `SKILL.md` directories straight from this
repo into whichever agent's config directory it detects (Claude Code,
Cursor, and others) -- no local clone or manual `pip install` step. It
already recognizes this repo's `skills/` layout, so no special path
argument is needed, and it's what already handles the Claude
Code/Hermes-specific placement described in
[Frontmatter compatibility](#frontmatter-compatibility) -- you don't need
to configure either by hand to use it.

```bash
# See every (non-internal) skill this repo exposes before installing anything:
npx skills add arfar-x/agent-skills --list

# Install one or more specific skills by name:
npx skills add arfar-x/agent-skills --skill code-review --skill task2code

# Install every non-internal skill in the repo:
npx skills add arfar-x/agent-skills --all

# Target a specific agent explicitly (autodetected otherwise):
npx skills add arfar-x/agent-skills -a claude-code --skill code-review
```

This only fetches `SKILL.md` and its bundled files -- it does **not**
set environment variables, so export each installed toolset's required
env vars yourself -- see its own `README.md` (e.g.
`skills/jira/README.md`) for the exact config table. Python dependencies
are covered next.

### Python dependencies

A toolset's skills run its CLI as `uv run scripts/<toolset>_tool.py ...`.
Each CLI entry point declares its own dependencies inline ([PEP
723](https://peps.python.org/pep-0723/) inline script metadata), so with
[`uv`](https://docs.astral.sh/uv/) installed there is no separate install
step: the first run resolves the dependencies into `uv`'s cache, and
later runs reuse them.

Without `uv`, the same CLI runs as `python3 scripts/<toolset>_tool.py
...` (the inline block is only comments to Python), but its
dependencies must then already be installed for that interpreter. From
a clone of this repo, install them for every installed skill at once:

```bash
make install-skill-deps
```

It asks `npx skills ls --json` which skills are installed (globally and
in the current directory's project), keeps those with a
`requirements.txt`, and installs them all in one `pip install` run.

| Option | Effect |
|---|---|
| `PYTHON=/path/to/venv/bin/python` | The interpreter to install into; use the one your agent runs the skills with. Defaults to `python3`. A distro-managed `python3` usually refuses a system-wide install ("externally-managed-environment"), so point this at a virtualenv. |
| `SKILLS_DIR="~/.claude/skills ~/.agents/skills"` | Scan these directories instead of asking `npx skills` (e.g. skills you copied in by hand, or no `npx` available). |
| `PIP_ARGS=--user` | Extra arguments for the install command. |
| `DRY_RUN=1` | List what would be installed, install nothing. |

Re-run it after installing a new toolset or after `npx skills update`
changes a `requirements.txt`. It's `scripts/install_skill_deps.py`
underneath (stdlib only), which you can also run directly.

### Internal skills need an explicit opt-in

Internal skills (see [Internal skills](#internal-skills) -- `telegram` is
the current example) are excluded from `--list` and `--all` by this
repo's convention, but a named `--skill` target still installs one
regardless of that filtering, so name it explicitly and set
`INSTALL_INTERNAL_SKILLS=1` for the install:

```bash
INSTALL_INTERNAL_SKILLS=1 npx skills add arfar-x/agent-skills --skill telegram
```

Read `skills/telegram/README.md`'s disclaimer before doing this -- an
internal skill is internal because of what it grants, not because it's
unfinished.

> **Keeping installed skills in sync:** `npx skills` copies files at
> install time; it does not auto-track upstream changes. Re-run
> `npx skills update` (or `npx skills update jira jira-my-work` for
> specific skills) after this repo changes.

### Alternative: clone directly

Skills run straight out of the checkout, no build/publish step:

```bash
git clone git@github.com:arfar-x/agent-skills.git
```

Then either symlink/copy the skill directories your runtime expects
(`.claude/skills/<name>/` for Claude Code, `skills.external_dirs` in
Hermes' config, a zip upload for claude.ai), or use any skill directly
from the checkout (see [Skills in this repo](#skills-in-this-repo) for
the current names). A symlinked or `external_dirs`-registered skill
reflects the latest commit the moment you `git pull`; a copied directory
(`cp -r`, a claude.ai zip) needs to be manually redone after each pull.
See [Frontmatter compatibility](#frontmatter-compatibility) for why the
exact same `SKILL.md` works across every runtime without a per-platform
variant -- per-skill `README.md`s stay runtime-agnostic on purpose, so
this is the one place runtime setup specifics live.

## Skills directly, or via the MCP server?

Two ways to consume what's in this repo -- pick based on what your
runtime/client actually speaks:

- **Your runtime already reads `SKILL.md` natively** (Hermes, Claude
  Code, claude.ai) -> install the skill directly, per
  [Installation](#installation). Nothing below is relevant to you.
- **Your client speaks MCP but can't read `SKILL.md`/Agent Skills
  format** (Dify, Claude Desktop, or any other MCP client) -> point it
  at [`mcp-server/`](mcp-server) instead. It's a small server, embedded
  in this repo, that serves the exact same skills over MCP: every
  skill's instructions are still read live from its `SKILL.md` (via a
  `get_skill` tool -- nothing about the instructions is duplicated or
  reauthored), and each toolset's actions are exposed as typed tools
  (`jira_worklog`, `jira_now`, ...) generated from the same CLI every
  other runtime already shells out to. One source of instructions,
  fanned out to whichever format the client needs.

Internal skills (e.g. `telegram`) stay opt-in either way -- direct
install still needs `INSTALL_INTERNAL_SKILLS=1`; the MCP server needs
`--include-internal` (or the same env var) on top of that, plus
telegram's own `/dev/tty`-confirm caveat for outbound sends. See
[`mcp-server/README.md`](mcp-server/README.md) for setup and that
caveat in full.

## Usage

Once a skill is installed and its env vars (if any) are set, just ask in
plain language -- e.g. "what should I work on next in Jira?" or "log 2h
against PAY-123." Claude Code and claude.ai match your request against
each installed skill's `description` and invoke it automatically; Hermes
instead maps each skill to its own `/<name>` slash command (`/jira`,
`/jira-my-work`, ...) since it has no natural-language skill matching --
run `/skills` there to confirm what's currently loaded.

Every toolset documents its own read vs. write actions and any
confirmation gating in its own `README.md` -- check that file before
relying on a new toolset's write actions.

## Agent Skills format

Every skill in this repo follows the **Agent Skills** open format:

- Overview: <https://agentskills.io/home>
- Full specification: <https://agentskills.io/specification>

In its own words, the format defines a skill as "a folder containing a
`SKILL.md` file. This file includes metadata (`name` and `description`,
at minimum) and instructions that tell an agent how to perform a
specific task." Agents load skills through **progressive disclosure**:
only `name`/`description` at startup (cheap, so many skills can sit
available at once), the full body only once a task actually matches one,
and bundled files only as the instructions reference them. That's why
every `SKILL.md` here front-loads a specific, matchable `description` in
its frontmatter, and why per-action detail lives in the skill's body
rather than the frontmatter.

The format was originally developed and published by Anthropic as an
open standard; it's since been adopted across a large number of agent
runtimes beyond Claude (see agentskills.io's client showcase), which is
the whole point of writing skills this way instead of tying them to one
runtime's proprietary plugin format.

The spec requires only `name`/`description`. This repo's `SKILL.md`s add
extra frontmatter (`version`, `metadata.category`, `metadata.hermes.*`,
`metadata.internal`, `metadata.mcp`, `required_environment_variables`)
that isn't part of the open spec -- keys a spec-compliant runtime simply
doesn't recognize and ignores, per
[Frontmatter compatibility](#frontmatter-compatibility).

Runtime-specific docs, for context (not the spec itself, but the primary
runtimes this repo is written to run under):

- Claude Code: <https://code.claude.com/docs/en/skills>
- claude.ai: <https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview>

### Frontmatter compatibility

`metadata.category` is a plain string under the spec's own `metadata`
map (`author`/`version` in the spec's example are the same shape) --
every skill in this repo sets it to one of a small fixed set of values
(`software-development`, `productivity`, ...) so that any spec-compliant
client, not just Hermes, can group skills by category without knowing
about a runtime-specific namespace.

Hermes-only frontmatter keys (`metadata.hermes.*`,
`required_environment_variables`) are just unknown YAML to Claude and are
ignored -- no stripping or per-platform variant is needed.
`metadata.hermes.category` duplicates the top-level `metadata.category`
above rather than replacing it -- Hermes' own installer specifically
reads that nested path to sort an installed skill into its category
folder, so it stays even though the top-level key already covers every
other client. `metadata.internal` and `metadata.mcp` are conventions this
repo's own frontmatter follows (see [Internal skills](#internal-skills)
and [Excluding a skill from the MCP server](#excluding-a-skill-from-the-mcp-server)),
not part of the spec either. The same `SKILL.md` file works unmodified
across every runtime above; Hermes specifically runs skill code in a
sandboxed `terminal` tool that strips any env var not listed in that
skill's `required_environment_variables` (see `AGENTS.md`'s "Conventions"
for the exact mechanism), which is the one place a toolset's frontmatter
does real work beyond documentation.

## Layout and convention

Every toolset in this repo follows the same shape: one directory with the
shared implementation (`lib/`, `tools/`, `scripts/<toolset>_tool.py`,
`tests/`, its own `README.md`), plus one thin `SKILL.md`-only directory
per tool/action that wraps it and exists purely so the action gets its
own Hermes slash command:

```
skills/
├── <toolset>/            # Shared implementation -- also works standalone, e.g. /jira
└── <toolset>-<action>/   # Thin wrapper, one per action -- e.g. jira-my-work, jira-worklog
```

`jira`, `confluence`, and `glab` (GitLab) are the toolsets in the repo
today; see each one's own `README.md` ([`jira`](skills/jira/README.md),
[`confluence`](skills/confluence/README.md),
[`glab`](skills/glab/README.md)) for its thin-skill catalog and the
parent skill each one wraps. A future toolset (say, `backoffice`) lands
the same way -- see [Adding a toolset](#adding-a-toolset).

Thin per-action wrapper skills are the norm for a toolset meant to be
installed piecemeal, not a requirement every toolset must satisfy --
`skills/telegram/` (see [Internal skills](#internal-skills)) is a toolset
with none, deliberately: it's `metadata.internal: true`, so it isn't
being exposed as a discoverable per-action command catalog in the first
place, and multiplying a high-risk skill's installable surface across ten
separate entry points would be its own risk to avoid.

A thin skill normally maps 1:1 to a single CLI subcommand. The one
documented exception is an **orchestrator skill** (e.g. `jira-board`,
`jira-log`): it doesn't add a new action of its own, it routes between
two or more *existing* thin skills' subcommands based on a condition --
either a signal returned by one of them (`jira-board` checks whether
`sprint` reports a kanban board before deciding to call `kanban_status`
instead) or the caller's own phrasing (`jira-log` picks `worklog` vs.
`worklog_edit` vs. `worklog_delete` from what's being asked). This keeps
the underlying sub-skills fully usable standalone for a caller who
already knows which one they want, while giving one skill/slash command
to reach for when they don't. Skills still cannot call each other
programmatically -- an orchestrator's `SKILL.md` body just tells the
agent which subcommand to run next, the same as any other instruction in
this repo.

## Standalone skills

Not every skill in this repo backs onto a toolset. A **standalone
skill** is a single `SKILL.md` file with no sibling directory to shell
out to -- no `lib/`, `tools/`, `scripts/`, `tests/`, `requirements.txt`,
or `README.md` of its own. It's pure instructions: markdown the agent
reads and follows, with no Python, no CLI, and no external API call
behind it. See [Skills in this repo](#skills-in-this-repo) for the
current list, each with a one-line description, and each one's own
`SKILL.md` for the full reference.

Standalone skills need none of [Installation](#installation)'s
Python/env-var steps -- installing the skill is the whole setup.

## Internal skills

A skill (standalone or toolset) can be marked **internal** --
`metadata.internal: true` in its `SKILL.md` frontmatter -- to keep it out
of normal installs and listings. The convention this repo's frontmatter
follows is that an internal skill is only visible and installable when
the installer is explicitly run with `INSTALL_INTERNAL_SKILLS=1`; without
it, the skill is skipped as if it didn't exist. This repo doesn't ship an
installer of its own -- the guarantee is only as real as whatever tool a
given user installs skills with actually honoring it; a manual copy of
the skill directory bypasses this entirely, the same way it bypasses
`required_environment_variables`. This repo's file tree is public either
way -- "internal" changes what installs by default, not what's visible
on GitHub.

This exists for a skill whose risk profile shouldn't be part of a
default install: [`skills/telegram`](skills/telegram) is the first
example -- a Telethon-based skill granting an agent access to a personal
Telegram account. It isn't a general-purpose way to de-list a skill
that just isn't ready yet -- it's specifically for "this needs the
installing human to have actively opted in, having read what it grants."
See `skills/telegram/README.md` for its disclaimer and security model
before installing it.

## Excluding a skill from the MCP server

A skill can also set `metadata.mcp: false` in its `SKILL.md` frontmatter
to opt out of [`mcp-server`](mcp-server)'s exposure specifically --
`mcp-server` never lists it, serves its `SKILL.md` via `get_skill`, or
registers its CLI subcommands as MCP tools, but the skill installs and
lists normally everywhere else (`npx skills`, Hermes, Claude Code,
claude.ai). The key defaults to `true` (exposed) when absent, so most
skills never need to set it -- reach for `false` only when a skill
genuinely isn't meant to be reachable over MCP.

This is a different axis from **internal**: an internal skill is also
excluded from `mcp-server` by default, but `--include-internal` (or
`INSTALL_INTERNAL_SKILLS=1`) brings it back, and it's *additionally*
hidden from `npx skills`' own `--list`/`--all`. `metadata.mcp: false` has
no such override -- it's a standing statement in the skill's own
frontmatter that it isn't meant for MCP, not a risk gate an installer can
choose to lift -- and it has no effect on `npx skills` at all.

| | `metadata.internal: true` | `metadata.mcp: false` |
|---|---|---|
| Hidden from `npx skills` `--list`/`--all` | yes | no |
| Exposed by `mcp-server` | no, unless `--include-internal` / `INSTALL_INTERNAL_SKILLS=1` | never |
| Override available | yes | none |
| Installs and lists normally elsewhere (Hermes, Claude Code, claude.ai) | only with the opt-in | yes |

## Vendored skills

A **vendored skill** is a `skills/<name>/` directory imported from a
third-party monorepo we don't control, rather than authored in this
repo -- [`skills/strategic-compact`](skills/strategic-compact) (from
[affaan-m/ECC](https://github.com/affaan-m/ECC)'s
`.agents/skills/strategic-compact`) is the first one. Its files are
never hand-edited or copy-pasted here: they're pulled in via `git
subtree`, byte-identical to upstream, with the exact upstream commit
they came from recorded in the import commit's message -- the same
"pinned to a commit, pull to update" guarantee a git submodule gives,
without requiring a `.gitmodules` entry or a second `git clone` step for
anyone using this repo (every other skill here is a plain checked-out
file, and a vendored one stays that way too).

<details>
<summary><b>Why not a plain <code>git subtree add --prefix=X &lt;repo&gt; &lt;ref&gt;</code>?</b></summary>

That pulls in the *entire* source repo's tree at `X`, and ECC is a large
monorepo with many unrelated skills, scripts, and tooling -- ballooning
`X` with everything else in ECC just to get one skill's two files isn't
acceptable. `git subtree split` (the usual tool for narrowing to one
subdirectory) doesn't help either: unlike `add`, every other subtree
subcommand checks the prefix against the *current working tree*, so it
can only split a path that's already part of *this* repo's own history --
it can't reach into a foreign ref's arbitrary subdirectory that was
never checked out here.

</details>

### Managing vendored skills with `make`

The actual mechanics -- narrowing a foreign monorepo down to one path,
then handing the result to `git subtree` -- are automated by
[`scripts/vendor_skill.sh`](scripts/vendor_skill.sh), driven through
three `make` targets:

```bash
# Add a new vendored skill from a GitHub tree URL:
make skill-vendored-add https://github.com/affaan-m/ECC/tree/main/.agents/skills/strategic-compact

# Update an existing one, either by the same URL or just its name
# (looked up in .vendored-skills.json, the manifest these targets keep):
make skill-vendored-update https://github.com/affaan-m/ECC/tree/main/.agents/skills/strategic-compact
make skill-vendored-update strategic-compact

# Remove one entirely:
make skill-vendored-delete strategic-compact
```

Under the hood, `add`/`update` (`do_import` in the script):

1. Clone the source repo's ref into a disposable, bare, single-branch
   scratch clone -- never fetched into *this* repo directly, so ECC's own
   full history/blobs never touch `agent-skills`' own `.git`.
2. Run [`git filter-repo`](https://github.com/newren/git-filter-repo)
   (git's own recommended replacement for the deprecated
   `git filter-branch`) on that scratch clone with `--path
   <upstream-subdir> --path-rename <upstream-subdir>/:`, re-rooting its
   history so the skill's own files become the tree root. `git-filter-repo`
   isn't assumed to be installed -- if `git filter-repo` isn't on `PATH`,
   the script downloads git's own pinned single-file release into a
   gitignored `.cache/tools/`, so a fresh checkout needs no manual setup.
3. `git subtree add` (first import) or `git subtree merge` (a resync)
   `--prefix=skills/<name>` against that filtered scratch commit with
   `--squash`, then delete the scratch clone.
4. Record `{repo, ref, path, commit}` for `<name>` in
   [`.vendored-skills.json`](.vendored-skills.json) (committed
   separately), so a later `update <name>`-by-name doesn't need the URL
   restated, and so `delete` can report exactly what it's removing.

Every add/update/delete commit is deliberately verbose --
`git log -- skills/<name>` alone tells the whole provenance story
(source repo, ref, upstream path, the exact upstream commit, and the
local destination), with no need to cross-reference the manifest. This
is a manual, on-demand resync -- nothing here re-runs it automatically,
so an upstream change only lands here when someone actually runs
`make skill-vendored-update` again.

Two things these targets deliberately leave to a human: they never touch
this README's [Skills in this repo](#skills-in-this-repo) table or this
section (both print a reminder afterward), and they never push -- like
everything else in this repo, that's a separate, explicit step.

> **Note:** the vendored `SKILL.md` documents a `suggest-compact.js` hook
> script and a Claude Code settings.json wiring for it, but that script
> isn't part of `.agents/skills/strategic-compact/` upstream (it lives
> elsewhere in ECC, unvendored) -- the skill's own instructions are
> complete and usable as-is, but that optional hook automation isn't
> included.

## Adding a toolset

To add an unrelated toolset (e.g. a company back-office skill-set),
follow the same pattern the Jira toolset already uses:

1. **`skills/<toolset>/`** -- the shared implementation: a `lib/` (client,
   auth/config from env vars), `tools/` (one module per action), a
   `scripts/<toolset>_tool.py` CLI dispatcher, a `tests/` suite, its own
   `requirements.txt` (repeated as a PEP 723 `# /// script` block at the
   top of every `scripts/*.py` entry point -- see
   [Python dependencies](#python-dependencies); `scripts/tests/` checks
   the two stay identical), and a `README.md` documenting its config, env
   vars, and (per [Layout and convention](#layout-and-convention)) its own
   thin-skill catalog. This directory's own `SKILL.md` can work standalone
   as a single do-everything skill.
2. **`skills/<toolset>-<action>/`** -- one thin `SKILL.md`-only directory
   per action/tool (optional -- see
   [Layout and convention](#layout-and-convention) for when a toolset
   should skip this), each shelling out to
   `uv run ../<toolset>/scripts/<toolset>_tool.py <action> [flags]`.
3. **Env vars** -- list every env var the toolset's code actually reads in
   each skill's `required_environment_variables` frontmatter (Hermes-only,
   but harmless elsewhere -- see
   [Frontmatter compatibility](#frontmatter-compatibility)).
4. **Repo-wide conventions** -- follow those in `AGENTS.md` regardless of
   toolset: credentials only from env vars, no hardcoded local paths,
   write/mutating actions confirmation-gated in code (not just
   prompted).
5. **Catalog row** -- add one row to [Skills in this repo](#skills-in-this-repo)
   for the toolset itself (not each thin skill -- those belong in the
   toolset's own `README.md`, per [Layout and convention](#layout-and-convention)).

No registration step is needed beyond adding the files -- Hermes
discovers new skills the next time it scans `external_dirs`, and Claude
discovers them the next time you copy/symlink into `.claude/skills/`
(or re-zip for claude.ai).

## Skills in this repo

Primary, installable-by-name skills only -- each toolset's own thin
per-action wrappers are cataloged in that toolset's own `README.md`
instead (linked below), not repeated here.

### Toolsets

| Skill | Type | Description |
|---|---|---|
| [`jira`](skills/jira) | Toolset (Read + Write) | Do-everything Jira assistant -- see [`skills/jira/README.md`](skills/jira/README.md) for its full thin-skill catalog |
| [`confluence`](skills/confluence) | Toolset (Read + Write) | Do-everything Confluence assistant (Cloud + Server/Data Center) -- see [`skills/confluence/README.md`](skills/confluence/README.md) for its thin-skill catalog |
| [`glab`](skills/glab) | Toolset (Read + Write) | Do-everything GitLab assistant (self-hosted or gitlab.com, personal access token) -- repository files, merge requests, diffs, discussions, and gated general/inline MR comments (post, edit, delete); also what [`code-review`](skills/code-review) uses to review a remote MR -- see [`skills/glab/README.md`](skills/glab/README.md) for its thin-skill catalog |
| [`telegram`](skills/telegram) | Toolset, **internal** | Reads/sends personal Telegram messages via Telethon -- see [`skills/telegram/README.md`](skills/telegram/README.md) for its disclaimer and security model before installing |

### Standalone: documents and specs

| Skill | Description |
|---|---|
| [`prd`](skills/prd) | Drafts a PRD from a feature brief and maintains `CURRENT_STATE.md`, a PRD-implementation-status navigation map |
| [`trd`](skills/trd) | Turns a PRD or feature brief into a Technical Requirements/Design Document under `docs/TRDs/` |
| [`adr`](skills/adr) | Records a design/architecture decision, its context, alternatives, and consequences under `docs/ADRs/` |
| [`rfc`](skills/rfc) | Turns a proposed technical/architecture change into an RFC -- problem, design, risks, migration plan -- under `docs/RFCs/`, for team review |
| [`agents-md`](skills/agents-md) | Writes/updates a token-conscious `AGENTS.md` (root + nested per-subproject files for a monorepo) that links to existing docs instead of duplicating them |
| [`product-spec`](skills/product-spec) | Turns a feature idea into a product-level specification in GitHub Spec Kit's `spec.md` shape -- current and intended behavior, prioritized user stories with Given/When/Then, `FR-`/`SC-` ids, scope, dependencies, questions for engineering -- ready for developers to take straight into Spec Kit's plan step |
| [`spec-clarify`](skills/spec-clarify) | Resolves a product spec's open points with at most five targeted questions per round, each with a recommended answer, written back in Spec Kit's `## Clarifications` convention; routes questions only engineering can answer to a named person or role |
| [`spec-readiness`](skills/spec-readiness) | Checks a product spec against Spec Kit's requirements-quality checklist plus product checks and returns a Ready / Not ready verdict with each failing item and its fix -- reports only, changes nothing |
| [`spec-baseline`](skills/spec-baseline) | Reverse-engineers an existing codebase into a GitHub Spec Kit baseline -- constitution plus per-capability `spec.md`/`plan.md`/`data-model.md`/contracts, with known defects and gaps beside each spec -- precise enough to reimplement it identically, then installs a spec-driven workflow for future changes, referenced from `AGENTS.md` |
| [`spec-verify`](skills/spec-verify) | Verifies Spec Kit specs against the code in order of cost -- static checks and existing tests automatically, then (with approval) runtime contract checks, an adversarial audit, and a sampled reimplementation trial -- and reports per-capability verdicts plus only the decisions a human must make |

### Standalone: code and workflow

| Skill | Description |
|---|---|
| [`code-review`](skills/code-review) | Reviews a git diff -- or a remote GitLab merge request, via `glab` -- for correctness bugs and code-quality issues across eight independent angles, verifies each candidate once, and reports a capped, severity-ranked list of findings; posts them back to the MR as inline comments only when asked |
| [`task2code`](skills/task2code) | Turns a Jira ticket into a reviewed pull request -- plan, scaffold, implement, tests, local quality gate, commit, PR -- following the project's own `AGENTS.md` and git conventions, confirming with the user at every irreversible step |
| [`context-sanitizer`](skills/context-sanitizer) | Strips conversation, decision-narrative, roadmap, and other session context from code comments and implementation docs so they describe only the current software -- scoped by the user, classified KEEP/REWRITE/REMOVE/REVIEW, applied only after approval |

### Standalone: learning and tone

| Skill | Description |
|---|---|
| [`learn-fast`](skills/learn-fast) | Explains a topic as a compressed mental model -- highest-leverage concepts first, mechanism and causal structure explicit, anchored to what the user already knows, depth expanded one branch at a time |
| [`mood`](skills/mood) | Switches the agent's tone/style (`neutral`/`alpha`/`angry`/`sarcastic`/`flatterer`/`too-kind`) for the rest of the conversation |

### Vendored

| Skill | Source | Description |
|---|---|---|
| [`strategic-compact`](skills/strategic-compact) | [affaan-m/ECC](https://github.com/affaan-m/ECC) | Suggests manual `/compact` at logical task-phase boundaries instead of relying on arbitrary auto-compaction -- see [Vendored skills](#vendored-skills) for provenance and how it's kept in sync |
