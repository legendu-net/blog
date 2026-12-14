---
title: Agent Orchestration
created: '2026-08-08T22:19:59.650925-07:00'
date: '2026-12-13T18:27:30-08:00'
authors:
  - bendu
label: agent-orchestration
license: CC-BY-4.0
tags:
  - AI
  - agent
  - harness
  - orchestration
  - graph
  - engineering
---

**Things on this page are fragmentary and immature notes/thoughts of the author. Please read with your own judgement!**

Agent orchestration can mean managing existing coding agents or building an application
whose agents coordinate through code. For running a fleet of Claude Code, Codex,
OpenCode, or other installed agents, start with a session manager or agent workspace.
A multi-agent application framework serves a different purpose.

## Coding Agent Managers

The comparison below focuses on launching, monitoring, and steering existing agents.
Capabilities were checked against the linked official documentation on November 3, 2026
(with Orca and Paseo re-checked on December 13, 2026).
Development activity is marked Unknown where a recent commit date could not be verified.

```{list-table} Coding Agent Manager Comparison
---
header-rows: 1
name: coding-agent-manager-comparison
widths: 15 10 22 18 18 17
---
* - Agent Manager
  - Development Status
  - Agents and Authentication
  - Parallel Work
  - Mobile and Remote Access
  - Best Fit
* - [Orca](https://github.com/stablyai/orca)
  - Active (December 2026)
  - Terminal agents; existing subscriptions
  - Isolated Git worktrees; compare results
  - Mobile companion; SSH workspaces
  - Integrated fleet workspace
* - [Paradev](https://github.com/ParadevAI/Paradev)
  - Unknown
  - CLI agents; existing subscriptions
  - Worktrees; monitoring; diff review
  - Remote hosts; cloud; iOS[^mobile-paradev]
  - Closest overall Orca alternative
* - [Happy](https://github.com/slopus/happy)
  - Unknown
  - Claude, Codex, Grok, Gemini; existing subscriptions[^auth-happy]
  - Multi-provider tasks and subagents
  - Encrypted phone access; own server
  - Phone access and shared sessions
* - [Agent of Empires](https://github.com/agent-of-empires/agent-of-empires)
  - Unknown
  - Installed agent CLIs and their authentication
  - Persistent tmux sessions; worktrees; containers
  - TUI and web dashboard; phone browser
  - Linux and self-hosted servers
* - [Emdash](https://github.com/generalaction/emdash)
  - Unknown
  - Installed CLI agents
  - Worktrees; issue intake; diff review
  - Linux/macOS/Windows desktop; SSH/SFTP
  - Cross-platform desktop and ticket workflows
* - [Agentastic](https://www.agentastic.dev/)
  - Unknown
  - CLI agents; provider subscriptions or keys
  - Worktrees; containers; manager agents
  - Native macOS; iPhone beta; SSH/cloud
  - Native Mac workspace and delegated work
* - [Conductor](https://www.conductor.build/)
  - Active (October 2026 releases)
  - Claude Code, Codex, Cursor, OpenCode; subscriptions or keys
  - Cloud microVMs; shared workspaces
  - macOS; iOS; API
  - Cloud execution and team collaboration
* - [Nimbalyst](https://github.com/Nimbalyst/nimbalyst)
  - Active (October 2026 releases)
  - Claude Code, Codex; OpenCode/Copilot in alpha
  - Worktrees; visual editing; task board
  - Linux/macOS/Windows; iOS companion
  - Specs, diagrams, and rendered diff review
* - [Herdr](https://github.com/herdrdev/herdr)
  - Unknown
  - Existing agents in their own terminals
  - Persistent panes; status; socket API
  - Linux/macOS/Windows terminal; SSH hosts
  - Terminal-based fleet control
* - [Paseo](https://github.com/getpaseo/paseo)
  - Active (December 2026)
  - Installed agent CLIs and credentials
  - Worktrees; cross-provider orchestration
  - Daemon; desktop/web/CLI; iOS/Android
  - Self-hosted runtime across devices
* - [OpenChamber](https://github.com/openchamber/openchamber)
  - Unknown
  - OpenCode runtime and its provider configuration
  - Multi-run; optional worktrees; scheduled goals
  - Desktop/web/VS Code; iOS/Android; remote access
  - Visual workspace for OpenCode
* - [CLI Agent Orchestrator](https://github.com/awslabs/cli-agent-orchestrator)
  - Unknown
  - External CLI providers; supervisor/worker profiles
  - tmux windows; handoffs; assignments; messaging
  - CLI; API/MCP; browser dashboard
  - Programmatic delegation across CLI agents
* - [Vibe Kanban](https://github.com/BloopAI/vibe-kanban)
  - Sunsetting
  - Multiple authenticated coding-agent CLIs
  - Task board; branches; inline review
  - Web UI; remote deployment
  - Existing installations; evaluate sunset plans first
```

### My Recommendation: Paseo

My requirements for an agent manager are:

1. Manage local AI agent CLIs (Claude Code, Codex, OpenCode, Antigravity CLI, etc.).
1. Use hosted LLM APIs.
1. Use local LLMs.
1. Run on Linux and macOS, with an Android app (must-have).
1. Manage sessions launched on my Linux/macOS machines remotely from the Android app (must-have).
1. Free (preferred).
1. Automatically switch an agent to a different model
   when its quota for the current model runs out (nice to have).

Based on these requirements, **[Paseo](https://github.com/getpaseo/paseo) is my
recommendation**.

- **Local agent CLIs**: its daemon manages supported agent CLIs installed on a workstation or server.
- **LLM APIs and local LLMs**: supported through the agent CLIs it runs, e.g., OpenCode,
  which connects to hosted APIs and to local models through its provider configuration.
- **Platforms and remote access**: desktop, web, CLI, iOS, and **Android** clients
  connect to the same daemon. An optional end-to-end encrypted relay pairs devices
  without opening firewall ports; alternatively, connect over a LAN, Tailscale/VPN,
  or a self-hosted relay.
- **Cost**: the daemon, clients (including the Android app), and relay software are
  free and open source (Apache-2.0), and the hosted relay is optional. You only pay
  for the underlying agent subscriptions or LLM API keys. You do need to run the
  daemon yourself, and the machine running it must stay awake (use an always-on
  Linux box or VPS if needed).
- **Automatic model switching on quota exhaustion**: not supported natively,
  and I found no manager above that documents it.
  Handle it in the agent CLI or in an LLM router/proxy (e.g., LiteLLM fallbacks) instead.
- **The Android app**: "Paseo - Claude Code & Codex" by Mohamed Boudra on Google Play
  (also linked from [paseo.sh](https://paseo.sh/)).

Runners-up:

- **OpenChamber**: a good choice if you standardize on OpenCode as the single agent runtime;
  it has iOS/Android apps, but it does not natively supervise arbitrary external agent CLIs.
- **Happy**: strong encrypted phone access to Claude Code, Codex, and other agents,
  and it can run on your own server; however, it focuses on specific provider integrations
  rather than arbitrary local agent CLIs, and Android support is not explicitly documented
  in the sources checked here.

Why not just use Claude Code or Antigravity CLI as the orchestrator?
Both can run shell commands,
so a prompt or a skill can make them drive other agent CLIs or call LLM APIs.
Claude Code even has mobile apps with Remote Control, but that requires a paid Claude subscription.
Paseo still has several advantages:

- Session management itself consumes no LLM tokens,
  so the control layer stays available even when a supervisor model's quota runs out.
- Every agent gets its own first-class session in the app
  (diffs, permission approvals, prompts),
  instead of being tunneled through a single supervisor chat.
- Worktree isolation and session lifecycle are built in,
  instead of hand-rolled tmux/worktree scripts.

The two approaches combine well:
use Paseo for session management, worktrees, and remote control from Android,
and use Claude Code/Antigravity CLI skills inside it when AI judgment is needed
to decompose and delegate tasks.

### Paseo vs. Orca

[Orca](https://github.com/stablyai/orca) is the most feature-rich alternative on this list,
so it is worth comparing it against [Paseo](https://github.com/getpaseo/paseo) in detail
(checked against both repositories and documentation on December 13, 2026).
For my workflow—especially running the daemon inside Linux containers / Toolbx and
connecting from a browser or Android phone without creating an account—Paseo remains the better fit.

```{list-table} Paseo vs. Orca Comparison
---
header-rows: 1
name: paseo-vs-orca-comparison
widths: 24 38 38
---
* - Aspect
  - [Paseo](https://github.com/getpaseo/paseo)
  - [Orca](https://github.com/stablyai/orca)
* - Development Status
  - Active
  - Active
* - Architecture / Daemon
  - Daemon-first (`paseo`); desktop, web, mobile, and CLI are thin clients
  - Desktop-first (Electron); headless `orca serve` / `orcad` in beta[^daemon-orca]
* - Hosted Public Web UI
  - Y[^pubweb-paseo]
  - N
* - Self-Hosted Web UI
  - Y[^selfweb-paseo]
  - Y[^selfweb-orca]
* - Official Container Image
  - Y[^docker-paseo]
  - N[^docker-orca]
* - Podman / Toolbx Fit
  - Native (pure Node daemon + web UI)
  - Awkward when web UI is needed[^toolbx-orca]
* - Mobile App
  - Full app (iOS/Android); plugins & hands-free voice[^mob-paseo]
  - Companion app (iOS/Android/APK); Quick Commands & account hot-swap[^mob-orca]
* - Remote Relay & Account
  - Optional self-hostable E2EE relay; no account required
  - Orca Relay requires an Orca account[^relay-orca]
* - Plugins
  - Panels, screens, slash commands, providers; run on mobile too
  - Themes, editors, TSX panels, worker commands; desktop-only
* - Programmatic API
  - CLI, skills, `@getpaseo/client` SDK, MCP server (`/mcp/*`)
  - CLI and agent skills only
* - Custom / ACP Providers
  - Y[^acp-paseo]
  - N[^acp-orca]
* - Browser / Emulator / Computer-Use
  - Built-in browser
  - Built-in browser + Design Mode, iOS/Android emulators, desktop computer-use
* - Telemetry
  - None
  - Opt-out PostHog telemetry[^tel-orca]
* - Language
  - TypeScript
  - TypeScript
* - License
  - Apache-2.0
  - MIT
* - Popularity (Stars)
  - ~28.0k ★
  - ~180.0k ★
```

#### Why Paseo Still Fits My Workflow Better

- **Daemon-first and container-friendly:** Paseo ships a pure Node daemon + static web UI
  and an official container image, so running it inside Podman or Toolbx containers works out of the box
  with all spawned agents inheriting the container's dev environment.
  See also [](#using-paseo-paseo-cli-and-paseo-hub-safely).
- **Both hosted and self-hosted web UI:** Paseo provides a public hosted web app (`app.paseo.sh`)
  that pairs over its E2EE relay, as well as a daemon-served web UI (`features.webUi.enabled`).
  Orca has no hosted web app—its browser client is only served directly by your own Orca host
  over a reachable network path (LAN, Tailscale, SSH tunnel, or reverse proxy).
- **Zero-account, self-hostable E2EE relay & zero telemetry:** Paseo's relay requires no account
  and can be self-hosted (`paseo-relay`). Orca's relay requires signing the host into an Orca account,
  and Orca sends opt-out PostHog telemetry by default.
- **Full-app mobile client with plugin parity:** Paseo's iOS/Android app shares the same codebase
  as desktop and web, so daemon plugins render on phones too, and it includes hands-free voice mode.
- **Hackable automation surface:** Paseo exposes a published TypeScript SDK (`@getpaseo/client`),
  an MCP server (`/mcp/*`), provider plugins, and custom ACP providers via `~/.paseo/config.json`.
  Orca's programmatic surface is limited to its CLI and agent skills.

#### Orca's Headless Daemon, Web UI, and Toolbx/Podman Caveats

Orca *can* run as a headless background daemon on Linux and macOS (not yet as a Windows service)
via `orca serve`—named `orca-ide serve` on Linux to avoid colliding with GNOME Orca's `/usr/bin/orca`—with
built-in service management (`orca-ide serve service install --port 6768`, which creates a `systemd --user`
unit or macOS `LaunchAgent`). However, several details make it rougher than Paseo for container-based Linux setups:

- **Server tarball vs. full desktop package for web UI:** Orca's lightweight 60 MB
  `orca-server-linux-{x64,arm64}.tar.gz` tarball omits the web client bundle (`web-index.html` and assets),
  so it only serves desktop, mobile, and CLI clients. Serving the paired web UI
  (`http://<host>:<port>/web-index.html#pairing=...`) requires the full desktop package
  (`.rpm`, `.deb`, or AppImage) installed on disk so `orca-ide serve` can pass the bundled web root to `orcad`
  (no GUI window needs to open, though `orca-ide serve` still invokes the Electron binary with
  `ELECTRON_RUN_AS_NODE=1` during startup).
- **Toolbx / Podman friction:** Installing the full desktop `.rpm` on the Linux host and running
  `orca-ide serve` inside Toolbx hits path/library mismatches across `/run/host` (Electron's shared
  library dependencies aren't present in a lean Toolbx image), lacks `systemd --user` inside the
  container (so `serve service install` and per-terminal cgroup memory limits don't work natively),
  and risks colliding with a host desktop instance on the shared `$HOME` profile unless isolated via
  `ORCA_USER_DATA_PATH`. Installing the `.rpm` directly inside Toolbx works but pulls desktop
  library bloat into the dev container.

#### Where Orca Is Ahead

Orca has a broader out-of-the-box desktop IDE feature set: iOS Simulator and Android emulator bridging,
desktop computer-use, Design Mode, per-workspace Cloud VM recipes (Vercel Sandbox, Fly, Modal, SSH,
local Docker), first-class SSH worktrees, Slack/GitHub/Linear bots with Markdown soul/memory files,
and usage/rate-limit tracking with account hot-swapping. Its mobile companion also adds handy extras
such as Quick Commands, swapping Claude/Codex accounts on the go, and viewing desktop browser tabs
from your phone.

### Choosing a Manager

**Orca** combines terminals, worktrees, agent monitoring, and diff review in one
workspace. Its SSH workspaces run agents on another machine, and its mobile
companion lets you monitor progress and send follow-ups. Its terminal-based approach
accommodates agents beyond a fixed provider list. See the
[official feature overview](https://github.com/stablyai/orca#features) and
[the Paseo vs. Orca comparison](#paseo-vs-orca-comparison) above.

**Paradev**, formerly Superset, is the closest overall alternative in this shortlist.
It supports independent worktrees, persistent terminals, agent status indicators,
and reviewing changes before merging. Its CLI, SDK, and MCP server allow scripts
and agents to manage workspaces; automations add scheduled or event-triggered work.
Desktop support prioritizes macOS, with experimental Linux builds and no Windows
build at the time checked. See the
[official README](https://github.com/ParadevAI/Paradev).

**Happy** is a strong choice when phone access matters. Its mobile app can send
prompts, answer permission requests, stop turns, and inspect changes. Session
synchronization between devices is end-to-end encrypted. Happy Agent can run on
your own server so work continues while your laptop sleeps. The original Happy CLI
also offers remote access to terminal Claude Code and Codex sessions. See the
[mobile guide](https://happy.engineering/mobile-app/) and
[remote-server guide](https://happy.engineering/guides/remote-server/).

**Agent of Empires** is particularly suitable for Linux and server workflows.
It is written in Rust and uses tmux for persistent agent sessions, with optional
Git worktrees and container isolation. Its terminal and browser interfaces manage
the same sessions, including a phone-friendly web view. See the
[official documentation](https://github.com/agent-of-empires/agent-of-empires/blob/main/docs/index.md).

**Vibe Kanban** combines task planning, multiple coding-agent backends, workspace
isolation, and inline feedback. However, its
[README](https://github.com/BloopAI/vibe-kanban) explicitly announces that it is
sunsetting. Prefer another candidate for a new setup unless you intend to maintain
your own deployment.

### Additional Alternatives

**Emdash** is an Apache-2.0 desktop app for Linux, macOS, and Windows. It detects
installed coding-agent CLIs, gives tasks separate worktrees and branches, and
imports tickets from services including Linear, GitHub, and Jira. SSH/SFTP support
extends the workflow to remote projects. It is a strong candidate for cross-platform
desktop use. See its [official README](https://github.com/generalaction/emdash).

**Agentastic.dev** provides a native macOS workspace for coding agents, code review,
and an embedded browser. Agents can use Git worktrees or Docker/Apple containers;
Manager Agents can assign and steer workers. SSH and cloud execution support
remote work, and an iPhone TestFlight companion supports approvals and follow-ups.
See the [official product overview](https://www.agentastic.dev/).

**Conductor** at conductor.build runs Claude Code, Codex, Cursor, and OpenCode using
your subscriptions or keys. Its cloud workspaces use isolated microVMs, and teams
can share a workspace and prompt agents together. macOS, iOS, and API access make
it a candidate for hosted execution and collaborative work. See the
[official overview](https://www.conductor.build/). This is distinct from Microsoft's
Conductor CLI and the Conductor workflow engine.

**Nimbalyst** is an MIT-licensed visual workspace for Linux, macOS, and Windows,
with an iOS companion. It combines parallel agent worktrees with Markdown,
Mermaid, Excalidraw, and mockup editors, plus rendered diff review and task tracking.
Claude Code and Codex are supported; its README labels OpenCode and Copilot
integrations alpha. Prefer it when planning documents and visual artifacts are
central. See the [README](https://github.com/Nimbalyst/nimbalyst) and
[recent releases](https://github.com/Nimbalyst/nimbalyst/releases).

**Herdr** is an Apache-2.0 Rust runtime that manages agents' terminals through a
background server. Its terminal interface shows agent status and supports
persistent sessions, remote SSH machines, and CLI/socket control by other agents.
The project also offers a [separate desktop app](https://github.com/herdrdev/herdr-app);
the terminal runtime is the relevant option for avoiding a GUI. See the
[upstream README](https://github.com/herdrdev/herdr).

**Paseo** uses a daemon to manage installed agent CLIs on your workstation or server.
Desktop, web, CLI, iOS, and Android clients connect to the same runtime. Agents can
create worktrees, launch other agents, and communicate across providers; a
TypeScript SDK supports custom orchestration. An optional encrypted relay helps
pair devices. Its desktop client uses Electron, so the daemon/web/CLI deployment
is the option for avoiding a desktop GUI. See the
[official README](https://github.com/getpaseo/paseo).

**OpenChamber** is an MIT-licensed workspace built around OpenCode, with desktop,
web, VS Code, iOS, and Android interfaces. Multi-run sends a task to several models
in separate sessions, optionally with separate worktrees. Session Goals and
scheduled prompts support continued work, while remote access connects other
devices to the host. Model access comes through OpenCode's provider configuration;
shell access alone does not establish native supervision of arbitrary external
agent CLIs. See the [official README](https://github.com/openchamber/openchamber).

**CLI Agent Orchestrator (CAO)** from AWS Labs coordinates supervisor and worker
agents in separate tmux windows. It supports synchronous handoffs, asynchronous
assignments, direct messaging, scheduled flows, MCP tools, and a browser dashboard.
Documented CLI providers include Claude Code, Codex, Kiro, OpenCode, and Copilot.
Its supervisor is itself backed by a CLI provider; the documentation does not
establish a separate raw-model API supervisor. Terminal/context isolation also
should not be confused with separate working files. See the
[official introduction](https://awslabs.github.io/cli-agent-orchestrator/docs/intro/).

Existing subscriptions authenticate the underlying agents; they do not imply that
all manager features or hosted runtimes are free. Also distinguish a remote control
from a remote runtime: controlling a laptop from a phone still requires the laptop
to stay awake. Running the agent on a server removes that dependency.

## Frameworks and Other Related Projects

**[Aider](https://github.com/Aider-AI/aider)** is a coding agent that can serve as
a worker in a scripted orchestration workflow. It connects to hosted model APIs
and local models through Ollama or OpenAI-compatible endpoints. Its
[`--message` option](https://aider.chat/docs/scripting.html) performs one task and
exits, making it usable from supervisor scripts. Parallel worktree creation,
scheduling, and fleet monitoring belong to the surrounding manager or scripts.
See its [model connection documentation](https://aider.chat/docs/llms.html).

The following links cover building agent systems and harnesses beyond the fleet
management comparison above. They are retained as further research candidates.

- [MetaGPT](https://github.com/FoundationAgents/MetaGPT)
- [AutoGen](https://github.com/microsoft/autogen)
- [CrewAI](https://github.com/crewaiinc/crewai)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [OpenHarness](https://github.com/HKUDS/OpenHarness)
- [Omnigent](https://github.com/omnigent-ai/omnigent), which describes itself as an
  agent framework and meta-harness for orchestrating existing coding agents.
- [Restate](https://github.com/restatedev/restate)

## References

- [Agentastic: Orca Alternatives](https://www.agentastic.dev/alternatives/orca)
- [Paradev: Orca Alternative](https://paradev.com/compare/orca-alternative)
- [Agent Orchestration Tools Explained](https://share.gemini.google/ge87HRlhor2p)
- [我用 Rust 撸了个自编排的 Agent，它拥有了"自我完善"的能力，群友：这难道是传说中的Graph Engineering ？](https://mp.weixin.qq.com/s/YECoz0HODWz3CqC6D4SCDw?poc_token=HN8TeGqjUsi2tX34IA8ztkasvAfF_ZoLNYVMHHfg)

[^mobile-paradev]: [Paradev's README](https://github.com/ParadevAI/Paradev)
    documents iPhone/iPad support requiring Pro and iOS/iPadOS 26 or later.
    Access to a workspace on your own machine requires that host to remain online.

[^auth-happy]: [Happy's overview](https://happy.engineering/) documents Claude,
    Codex, and Grok subscription sign-in, plus Gemini through Google sign-in via
    Antigravity. Support depends on the provider and harness integration.

[^daemon-orca]: Linux uses `orca-ide serve` (and `orca-ide serve service install`
    for a `systemd --user` unit); macOS uses `orca serve` with a `LaunchAgent`.
    Background service installation is not yet available on Windows.

[^pubweb-paseo]: Hosted at [app.paseo.sh](https://app.paseo.sh) and connects to
    your daemon over Paseo's end-to-end encrypted relay.

[^selfweb-paseo]: Enabled via `features.webUi.enabled` or `PASEO_WEB_UI_ENABLED=true`,
    serving the full web UI directly from the daemon.

[^selfweb-orca]: Served at `http://<host>:<port>/web-index.html#pairing=...` only
    when the full desktop package's web bundle is present; the server-only Linux
    tarball returns `404` for HTTP requests and omits the paired web client.

[^docker-paseo]: Official image published at `ghcr.io/getpaseo/paseo` with daemon
    and web UI included.

[^docker-orca]: No official container image for hosting Orca itself; Docker is
    documented only as a Cloud VM recipe provider.

[^toolbx-orca]: Running the 60 MB server tarball inside Toolbx works for mobile/desktop/CLI
    clients, but serving the web UI requires the full desktop package's assets (and Electron
    shared libs when launched via `orca-ide serve`). `systemd --user` service install and
    per-terminal cgroup limits also do not work inside Toolbx.

[^mob-paseo]: Native iOS and Android app sharing the same codebase and plugin
    contributions as desktop and web.

[^mob-orca]: Beta companion app; supports Chat UI, raw terminal with modifier
    keys, Quick Commands, remote browser view, and account/rate-limit switching,
    but desktop plugins do not run on mobile.

[^relay-orca]: Direct LAN/Tailscale pairing works without an account, but Orca
    Relay (`*.relay.onorca.dev`) requires signing the host in via `orca auth login`
    or desktop Settings.

[^acp-paseo]: Configurable via `~/.paseo/config.json` (`extends: "acp"` with custom
    binaries, model labels, and tool policies).

[^acp-orca]: Supports a large built-in list of agent CLIs and any CLI inside a
    terminal, but custom agent providers are not user-configurable.

[^tel-orca]: Pseudonymous PostHog telemetry; opt out via Settings, `DO_NOT_TRACK=1`,
    or `ORCA_TELEMETRY_DISABLED=1`.
