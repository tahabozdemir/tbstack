# tbstack

A personal collection of agentic engineering skills for Claude Code, Cursor and Codex. Each skill is a plain Markdown procedure that an agent reads and follows with the tools it already has.

The collection is inspired by [pstack](https://github.com/cursor/plugins/tree/main/pstack), Lauren Tan's skill stack for Cursor.

## Sharpen a draft

Use `/sharpen`, `/tbstack:sharpen` with the Claude Code plugin or `$sharpen` in Codex when you want a better prompt before starting work.

```text
/sharpen Find out why the SwiftUI feed stutters when scrolling. Keep it read-only.
```

Sharpen identifies a missing expert check, primary evidence, a method and a way to verify the result. It returns a copyable prompt and stops. Ask for the prompt alone to skip the notes. You decide whether to run the result in a separate request.

## Start with TB Mode

Give [TB Mode](skills/tb-mode/SKILL.md) a task and a way to tell when it works. Use `/tb-mode` in a project, `/tbstack:tb-mode` with the Claude Code plugin or `$tb-mode` in Codex.

```text
/tb-mode Fix the duplicate charge after a timeout. Retrying must reuse the attempt ID.
/tb-mode --audit Review the checkout diff for lost retries.
/tbstack:tb-mode Design offline sync for notes. Keep existing callers working.
$tb-mode Reduce cold-start time without delaying the first interaction.
```

The mode applies to the requested task. Simple edits go straight to implementation and verification. For larger tasks it selects one of seven playbooks covering investigation, design, features, bug fixes, refactoring, performance and review.

A bug fix starts with a reproduction. If an old constraint matters, the agent checks its history with `why`. If the fix moves ownership, it compares designs with `architect`. Independent work can go to `expert-swarm`. Before final review, `no-comments` checks the relevant code diff and the agent repeats the original failing case.

Reviews, investigations, design-only requests and `--audit` runs stay read-only. No background hook runs after a task. Request `recall`, `correct`, `no-prose` or `memory-cleanup` explicitly. For a standalone installation, copy the whole `tb-mode` directory including `playbooks/`. Missing siblings fall back to direct checks.

## Philosophy

- **Evidence before opinion.** Cite the commit, test or measurement. Label inferences and say what remains unknown.
- **Decisions with a cost.** Compare real alternatives, name the tradeoff and state what would reverse the choice.
- **Scope is a contract.** Audits and investigations stay read-only. Edits stay within the authorized scope.
- **Agent-native.** Skills rely on the agent's reasoning and its host's search, history and editing tools.
- **Independent by design.** Every skill works alone. Skills may use each other's output when it exists but never require it.

## Available skills

| Skill | Purpose | Writes |
| --- | --- | --- |
| [architect](skills/architect/SKILL.md) | Compare two designs through call sites, types, state ownership and module boundaries. | Nothing for design-only requests |
| [correct](skills/correct/SKILL.md) | Prevent repeated mistakes and prove the fix against past failures. | In-scope implementation and checks |
| [design-principles](skills/design-principles/SKILL.md) | Extract, update or audit the principles behind project decisions. | `DESIGN_PRINCIPLES.md` |
| [empirical-research](skills/empirical-research/SKILL.md) | Test a technical proposal against the current implementation and return a verdict. | `research/<topic>.md` |
| [expert-swarm](skills/expert-swarm/SKILL.md) | Choose specialist agents, brief and dispatch them, then verify the combined result. | Changes within the requested task |
| [memory-cleanup](skills/memory-cleanup/SKILL.md) | Clean stale, duplicate and contradictory notes in the active agent’s native memory. | Existing native entries where supported |
| [no-comments](skills/no-comments/SKILL.md) | Remove redundant comments and refactor verified workarounds. | Source files in scope |
| [no-prose](skills/no-prose/SKILL.md) | Replace redundant agent guidance with verified checks and evaluate judgment calls. | Scoped instructions and checks |
| [project-goals](skills/project-goals/SKILL.md) | Define success metrics, measure baselines and check progress against approved targets. | `PROJECT_GOALS.md` |
| [recall](skills/recall/SKILL.md) | Check recent work against the live project and return one next step. | Nothing |
| [sharpen](skills/sharpen/SKILL.md) | Rewrite a prompt with specific methods and evidence while preserving scope. | Nothing |
| [tb-mode](skills/tb-mode/SKILL.md) | Choose a playbook, call relevant skills and verify the requested outcome. | Only authorized task changes |
| [why](skills/why/SKILL.md) | Trace the recorded reason for a design choice, workaround or threshold. | Nothing |

Ask for an audit or preview to get a chat-only report from the skills that write files.

## Installation

Choose one method per host. Installing the plugin and linking the same skills shows each skill twice.

### Install as a plugin

Claude Code:

```sh
claude plugin marketplace add tahabozdemir/tbstack
claude plugin install tbstack@tbstack
```

Codex:

```sh
codex plugin marketplace add tahabozdemir/tbstack
codex plugin add tbstack@tbstack
```

Cursor loads local plugins from `~/.cursor/plugins/local/`:

```sh
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/tahabozdemir/tbstack.git ~/.cursor/plugins/local/tbstack
```

### Link single skills

Clone this repository first. Edits in the clone take effect through the link, which suits development. Run these from the root of the clone and replace `why` with any skill name.

```sh
mkdir -p ~/.claude/skills ~/.cursor/skills ~/.agents/skills
ln -s "$PWD/skills/why" ~/.claude/skills/why   # Claude Code
ln -s "$PWD/skills/why" ~/.cursor/skills/why   # Cursor
ln -s "$PWD/skills/why" ~/.agents/skills/why   # Codex
```

If the destination already exists, move it aside first. Otherwise `ln` creates the link inside the existing directory.

### Copy into one project

The copy is self-contained and can be committed with that project. Run these from the root of a clone.

```sh
mkdir -p /path/to/project/.claude/skills
cp -R skills/why /path/to/project/.claude/skills/
```

Use `.cursor/skills` for Cursor or `.agents/skills` for Codex. Copy the whole skill directory so its references, scripts and license stay with it.

## Usage

Use a slash in Claude Code and Cursor, or a dollar sign in Codex. Claude Code prefixes plugin skills, so `/why` becomes `/tbstack:why` when installed as a plugin.

```text
/why Why does the retry limit stop at five attempts?
/architect Design offline sync for the notes list.
/design-principles Audit the principles behind the networking layer.
/project-goals Measure our cold-start baseline.
/empirical-research Would cursor pagination fix the duplicate rows?
/expert-swarm Find out why the feed jumps while images load.
```

### Agent memory and learning

Choose the command that fits the question. Each works independently.

```text
/recall Upload retries             Where did we leave off? Check the last seven days.
/memory-cleanup testing            Clean Claude Code auto memory about testing.
/memory-cleanup --audit            Preview changes for the current task.
/memory-cleanup --project          Clean this project's Claude Code memories.
$memory-cleanup --project --audit  Inspect this project's Codex memories.
$memory-cleanup uploads            Review native Codex memories about uploads.
/correct --audit                   Which mistakes have happened at least twice?
/correct                           Prevent recurring mistakes and verify the fix.
/no-prose --audit AGENTS.md        Which instructions can we enforce or remove?
/no-prose AGENTS.md                Trim only what the evidence supports.
```

The memory-cleanup skill works on the active host's existing notes. It never creates a project-root `MEMORY.md`. `--project` expands the review to the current repository's entries and allows parallel read-only reviewers. `--audit` prevents all edits in either scope.

- **Claude Code** — Use `/memory-cleanup`, or `/tbstack:memory-cleanup` with the plugin. The separate [built-in /memory command](https://code.claude.com/docs/en/memory) opens Claude's memory controls. The skill edits existing auto memory notes and their index in the configured directory, usually `~/.claude/projects/<project>/memory/`.
- **Codex** — Use `$memory-cleanup`. The [local memory stores](https://developers.openai.com/codex/memories/) under `$CODEX_HOME/memories/` or `$CODEX_HOME/memories_v2/` contain generated state. If the host lacks a supported way to edit a specific entry, the skill reports proposed corrections without rewriting generated files.

### Code cleanup and cross-review

```text
/no-comments                      Clean the current Git diff
/no-comments --audit              Report on the diff without editing
/no-comments --project            Clean the whole project with parallel workers
/no-comments --project --audit    Report on the whole project without editing
/expert-swarm --cross-review ...  Add an independent Codex review of the result
```

`--cross-review` needs Python 3 and an authenticated [Codex CLI](https://github.com/openai/codex) with access to the model named in the [review procedure](skills/expert-swarm/references/cross-review.md). It sends the selected files to that model. Everything else in the collection works without it.

## Compatibility

| Host | Inside this repository | Personal directory | Invocation |
| --- | --- | --- | --- |
| Claude Code | `.claude/skills/` links | `~/.claude/skills/` | `/skill-name` |
| Cursor | `.cursor/skills/` links | `~/.cursor/skills/` | `/skill-name` |
| Codex | Routed by [AGENTS.md](AGENTS.md) | `~/.agents/skills/` | `$skill-name` |

- In Claude Code, a personal skill overrides a project skill with the same name. Link personal skills to this repository to avoid running an outdated copy.
- Three manifests describe the same plugin: `plugin.json` is the portable [Agent Plugins](https://agent-plugins.org) manifest, and `.claude-plugin/` and `.cursor-plugin/` serve their hosts. Codex also reads the marketplace file in `.claude-plugin/`.
- Each skill's `agents/openai.yaml` supplies display metadata for Codex. Other hosts can ignore it.
- Subagents are optional. Skills that delegate fall back to sequential work when the host has no subagent support.
- The links need a filesystem with symbolic link support. On Windows, enable `core.symlinks` in Git before checkout.

## Structure

```text
tbstack/
├── skills/            Canonical skill sources. Edit here.
├── .claude/skills/    Relative links to skills/
├── .cursor/skills/    Relative links to skills/
├── .claude-plugin/    Claude Code manifest and marketplace
├── .cursor-plugin/    Cursor manifest
├── plugin.json        Portable plugin manifest
├── AGENTS.md          Command routing and repository rules
├── LICENSE
└── README.md
```

## Development

Repository rules live in [AGENTS.md](AGENTS.md). Check the manifests and skills before committing:

```sh
claude plugin validate . --strict
```

For a release, set the same `version` in all three `plugin.json` files. Claude Code pins plugins installed from a Git marketplace to that version until the number changes.

## License and attribution

tbstack is released under the [MIT License](LICENSE).

Eight skills are adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan, under the MIT License. Each keeps its license and a link to the original.

| Skill | Original | License |
| --- | --- | --- |
| architect | [pstack/architect](https://github.com/cursor/plugins/blob/main/pstack/skills/architect/SKILL.md) | [MIT](skills/architect/LICENSE) |
| correct | [pstack/correct](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md) | [MIT](skills/correct/LICENSE) |
| no-comments | [pstack/no-comments](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md) | [MIT](skills/no-comments/LICENSE) |
| no-prose | [pstack/no-prose](https://github.com/cursor/plugins/blob/main/pstack/skills/no-prose/SKILL.md) | [MIT](skills/no-prose/LICENSE) |
| recall | [pstack/recall](https://github.com/cursor/plugins/blob/main/pstack/skills/recall/SKILL.md) | [MIT](skills/recall/LICENSE) |
| sharpen | [pstack/sharpen](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) | [MIT](skills/sharpen/LICENSE) |
| tb-mode | [pstack/poteto-mode](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md) | [MIT](skills/tb-mode/LICENSE) |
| why | [pstack/why](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md) | [MIT](skills/why/LICENSE) |

tbstack is an independent project and is not affiliated with Cursor or pstack.
