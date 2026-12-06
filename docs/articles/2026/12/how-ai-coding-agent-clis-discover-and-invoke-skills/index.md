---
title: How AI Coding Agent CLIs Discover and Invoke Skills
created: '2026-12-03T10:29:02.551111-08:00'
date: '2026-12-03T10:32:40-08:00'
authors:
  - bendu
label: how-ai-coding-agent-clis-discover-and-invoke-skills
license: CC-BY-4.0
tags:
  - AI
  - agent
  - skill
  - CLI
  - OpenCode
  - Claude Code
  - Codex
  - Gemini
  - Antigravity
  - Paseo
---

Agent Skills have become the first genuinely cross-vendor customization format for
coding agents. Anthropic, OpenAI, Google, GitHub, and Cursor all read the same
`SKILL.md` layout, mostly from the same `.agents/skills/` directory. What they
do *not* share is the syntax you type to invoke a skill: `/`, `@`, and `$` are
all in active use, sometimes within one vendor's own product line.

This post covers two things:

1. How OpenCode discovers skills, in detail.
1. How the other agent CLIs compare, including Gemini Apps, Antigravity, and
   Paseo, and why the sigil difference exists at all.

For where to find skills and marketplaces in the first place, see
[](#skills-for-ai-agents).

The details below reflect vendor documentation as of December 2026. This area
changes monthly, so treat versions and flags as examples rather than contracts.

## The Short Version

| Surface                 | Explicit skill invocation                                         | Manage / browse                 |
| ----------------------- | ----------------------------------------------------------------- | ------------------------------- |
| OpenCode                | `@skill-id`                                                       | `skill` tool, model auto-invoke |
| Claude Code             | `/skill-name`                                                     | `/skills`                       |
| Codex CLI               | `$skill-name`                                                     | `/skills`                       |
| GitHub Copilot CLI      | `/skill-name` (inside the prompt)                                 | `/skills list\|get\|reload`     |
| Cursor                  | `/skill-name` or `@skill-name`                                    | `/create-skill`, `/` menu       |
| Gemini CLI              | model calls `activate_skill` (no per-skill slash form documented) | `/skills list\|disable\|reload` |
| Gemini Apps (chat/task) | `/` or `@` (staged rollout)                                       | Customize → Skills              |
| Antigravity             | `/skill-name` (auto-converted)                                    | `/skills`                       |
| Paseo                   | whatever the underlying provider uses                             | inherits provider               |

A skill is both *instructions* and *a command*, which is why hosts disagree.
Each CLI mapped skills onto the gesture it already had: `/` for "run a command",
`@` for "attach context", `$` for Codex's mention syntax.

## How OpenCode Discovers Skills

OpenCode looks in a fixed set of directories, then optionally in extra sources
declared in config.

### Default search locations

| Scope                 | Sources                                |
| --------------------- | -------------------------------------- |
| Global                | `~/.config/opencode/skills`            |
| Global compatibility  | `~/.claude/skills`, `~/.agents/skills` |
| Project               | `.opencode/skills`                     |
| Project compatibility | `.claude/skills`, `.agents/skills`     |

For project sources, OpenCode walks from the current directory up to the
filesystem root and takes matches at every level.

### What counts as a skill

Only two shapes are recognized:

```text
skills/
├── review.md              # root-level .md file
└── git-release/
    └── SKILL.md           # also nested: teams/release/SKILL.md
```

- Flat Markdown files must sit at the source root, for example
  `skills/review.md`.
- Files named exactly `SKILL.md` may be nested in grouping directories.
- A directory containing `SKILL.md` is one skill. OpenCode does not recurse into
  it looking for more skills.
- Hidden files and directories, plus `node_modules`, are skipped.
- Search stops six levels below the source root.

### Adding sources

Extra local paths or HTTP catalogs go in the `skills` array of any
`opencode.json(c)`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "./team-skills",
    "~/shared/skills",
    "/opt/company-skills",
    "https://example.com/opencode/skills/",
  ],
}
```

Relative paths resolve from the active working directory, not from the config
file. Arrays from every discovered config are combined rather than replaced.

An HTTP catalog is a base URL with an `index.json` listing skills and files.
You bump `version` on an entry to make OpenCode refresh its cache.

### Precedence

Skills are selected by ID, and later sources win:

1. Built-in skills
1. `.claude/skills`, global first and then from the farthest ancestor toward the
   current directory
1. `.agents/skills`, same ordering
1. `~/.config/opencode/skills`
1. Project `.opencode/skills`, from the farthest ancestor toward the current
   directory
1. Explicit `skills` config entries, in config priority and array order

### How skills reach the model

At each model step, OpenCode advertises only the **ID, name, and description**
of permitted skills. The Markdown body stays out of context until the model calls
the `skill` tool with the exact, case-sensitive ID. OpenCode then:

1. Selects the current definition for that ID.
1. Checks the selected agent's `skill` permission.
1. Adds the Markdown body, without frontmatter, to the conversation.
1. Provides the skill's base directory and up to ten supporting file paths.

A skill with no `description`, or with `metadata.opencode/autoinvoke: false`
(or `disable-model-invocation: true`), stays registered but is not advertised.
It can still be loaded explicitly by ID.

### IDs are path-derived

The file path determines the skill ID. The frontmatter `name` is only a display
label.

| File                              | ID            |
| --------------------------------- | ------------- |
| `<source>/git-release.md`         | `git-release` |
| `<source>/git-release/SKILL.md`   | `git-release` |
| `<source>/teams/release/SKILL.md` | `release`     |

This is a common source of confusion: a skill whose frontmatter says
`name: Git Release` is still invoked as `@release` if its directory is
`release/`.

## How Other CLIs Compare

### Claude Code: commands merged into skills

Claude Code reads `.claude/skills/<name>/SKILL.md` and `~/.claude/skills/`, and
surfaces skills as `/skill-name`. Plugin skills become
`/plugin-name:skill-name`.

The important shift is that **custom commands were merged into skills**.
`.claude/commands/deploy.md` still works, but it is now the older format of a
skill; the folder name becomes the `/deploy` command. New work should use
`.claude/skills/deploy/SKILL.md`, which additionally supports scripts and
reference files.

Claude Code is therefore the clearest case of a host moving *toward* `/` as a
single user-facing namespace, not away from it.

### Codex CLI: `$`

Codex uses `$skill-name` for explicit invocation, and `/skills` to browse. The
ChatGPT desktop app uses `@` instead, so even OpenAI's own surfaces disagree.

Codex also applies a context budget to the initial skills list: by default at
most 2% of the model's context window, or 8,000 characters when the window is
unknown, configurable up to 10,000 tokens via
`skills.max_context_tokens`.

Discovery roots:

| Scope  | Location                                                        |
| ------ | --------------------------------------------------------------- |
| Repo   | `.agents/skills` from the working directory up to the repo root |
| User   | `~/.agents/skills`                                              |
| Admin  | `/etc/codex/skills`                                             |
| System | bundled skills such as `skill-creator` and `skill-installer`    |

Codex does not merge same-named skills. Both can appear in the selector.

### GitHub Copilot CLI: `/` written in prose

Copilot CLI reads `.github/skills`, `.claude/skills`, `.agents/skills`,
`~/.copilot/skills`, and `~/.agents/skills`. To force a skill, you include the
name with a forward slash in the prompt:

```text
Use the /frontend-design skill to create a responsive navigation bar in React.
```

Management is under `/skills`: `list`, `get`, `add`, `remove`, `enable`,
`disable`, `reload`. The same operations exist as `copilot skill` terminal
subcommands.

### Cursor: both

Cursor reads `.cursor/skills`, `.agents/skills`, `~/.cursor/skills`, and
`~/.agents/skills`, plus compatibility paths for Claude and Codex. Its docs
describe both gestures: type `/` followed by the skill name to run it, or type
`@` and select the skill to attach it as context. Cursor is the only major CLI
that documents both as first-class.

### Gemini CLI: activation is a tool call

Gemini CLI reads `~/.gemini/skills` or `~/.agents/skills` for user skills, and
`.gemini/skills` or `.agents/skills` for workspace skills. At session start it
injects names and descriptions into the system prompt; when a task matches, the
model calls an `activate_skill` tool, which prompts the user for consent before
adding the skill body and granting access to its directory.

There is no documented per-skill slash form. `/skills` is a management
namespace: `list`, `disable`, `enable`, `reload`, `link`. So Gemini CLI is
description-driven with a manual management surface, rather than
slash-invocation-driven.

## Gemini Apps: the one real `/` to `@` Migration

The Gemini consumer app is the exception where the original observation holds.
Google's help page for skills says:

> In the chat or task thread, enter `/` (or `@`, if you have the updated
> shortcut), then select the skill.

Both gestures currently work, with `@` being the newer shortcut rolled out
gradually. Context:

- **Gems became skills.** Gems were retired and auto-migrated to skills, with
  removal effective November 2026. Skills are now the saved-instruction unit
  across chats and tasks, and they also auto-activate by description.
- **Spark became Task.** The separate Spark surface was folded in as a Task
  toggle next to Chat, which is why the docs now say "chat or task thread."
- Skills upload as `SKILL.md` plus optional reference files, the same format as
  everywhere else, and Google ships an import path from other platforms.

So Gemini Apps is drifting from `/` toward `@`, but it is a consumer-app UX
change and still in progress. It says nothing about Gemini CLI, which keeps its
`/skills` management namespace and tool-driven activation.

## Antigravity: Firmly `/`

Antigravity is unambiguous, and you can confirm it from the installed binary:

```text
--disable-slash-commands   Disable slash command and skill expansion in print mode
```

Its documentation states that whenever you define a skill, the CLI
automatically converts it into a slash command in the TUI. A skill named
`deploy-staging` becomes `/deploy-staging`, and `/skills reload` picks up a new
one mid-session. Paseo's provider page says the same thing: Antigravity
"publishes slash commands and skills."

So OpenCode and Antigravity sit on opposite sides despite both being agent CLIs.

## Paseo: Inherits the Provider's Syntax

Paseo is not an agent CLI. It is a daemon and multi-agent harness that drives
the real provider CLIs: native integrations for some, Agent Client Protocol
(`agy acp`) for Antigravity, and so on. That has two consequences.

First, **inside a session the provider's grammar decides**. Paseo passes the
prompt through; it does not translate `@` into `/`. `$skill` works in a Codex
agent, `/skill` in Claude Code or Antigravity, `@skill` in OpenCode.

Second, **Paseo's own orchestration skills are documented as slash commands**:
`/paseo`, `/paseo-handoff`, `/paseo-committee`, `/paseo-advisor`. They are
installed into whatever skill directory the host reads, for example with
`npx skills add getpaseo/paseo`, and then surface through that host's own
mechanism.

The documentation uses `/` because that is the majority convention, not because
Paseo imposes it. The mismatch is easy to observe: in an OpenCode session those
same skills show up as `@paseo-handoff` and so on, so sending
`/paseo-handoff` to an OpenCode agent through Paseo produces literal text, not
a skill invocation.

The practical rule: **Paseo inherits the provider's syntax.**

## What Actually Converged

Despite the sigil differences, four things are now effectively standard:

1. **The format.** A skill is a directory with `SKILL.md`, optional
   `scripts/`, `references/`, and `assets/`, specified by the
   [Agent Skills](https://agentskills.io/specification) standard.
1. **The interop directory.** `.agents/skills/` is read by Codex, Gemini CLI,
   GitHub Copilot CLI, Cursor, and OpenCode. Most also read `~/.agents/skills`.
1. **Model-invoked by default.** Description-based auto-activation is universal;
   typing a sigil is a manual override.
1. **Progressive disclosure.** Only `name` and `description` enter context until
   the skill is activated.

The specification deliberately says nothing about invocation syntax. That is
why identical skill files can require `/`, `@`, or `$` depending on the host.

## Practical Takeaways

- **Author in `.agents/skills/<name>/SKILL.md`** when you want one skill to work
  in Codex, Gemini CLI, Copilot CLI, Cursor, and OpenCode.
- **Never hard-code the sigil inside `SKILL.md`.** Write "use the `pdf` skill"
  rather than "run `/pdf`", or the skill becomes non-portable.
- **Rely on description-based triggering** as the primary path. Sigils are
  convenience, and they differ.
- **Use the `description` field carefully.** It is the only thing most hosts
  show the model before activation, so front-load the trigger words.
- **Keep the body concise.** Once loaded, it stays in context; every line is a
  recurring token cost.
- **Prefer directory form over flat Markdown.** `git-release/SKILL.md` can carry
  scripts and references; `git-release.md` cannot.
- **Watch IDs, not display names.** OpenCode and most hosts derive the ID from
  the path, case-sensitively. Keep the directory name and frontmatter `name`
  aligned.
- **Use manual-only flags deliberately.** `disable-model-invocation: true` in
  Claude Code and `metadata.opencode/autoinvoke: false` in OpenCode both hide a
  skill from auto-invocation while keeping it loadable by name.

## References

- [OpenCode skills](https://opencode.ai/docs/skills/)
- [OpenCode commands](https://opencode.ai/docs/commands/)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Codex skills](https://developers.openai.com/codex/build-skills)
- [GitHub Copilot CLI skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Cursor skills](https://cursor.com/docs/agent/chat/commands)
- [Gemini CLI skills](https://geminicli.com/docs/cli/skills/)
- [Gemini Apps skills](https://support.google.com/gemini/answer/17094296)
- [Antigravity skills](https://antigravity.google/docs/skills/)
- [Paseo orchestration skills](https://paseo.sh/docs/skills)
- [Paseo Antigravity provider](https://paseo.sh/docs/supported-providers/antigravity)
- [Agent Skills specification](https://agentskills.io/specification)
