# Basix

Basix equips Codex projects with reusable skills, specialized agents, shared
working rules, and installation tooling. Install it for one project or globally
for your user. This repository contains both the installable bundle and its
canonical development sources.

[Installation](#installation) · [Agents and skills](#agents-and-skills) ·
[Optional integrations](#optional-integrations) · [Development](#development)

## Installation

### Requirements

- Linux or another environment capable of running the Bash installers
- Python 3.11 or newer and a current Codex CLI
- Git for the optional Ory Lumen installer
- Podman or Docker for the optional Scrapling MCP service

Run the following commands from a Basix checkout. Choose the installation scope
that fits your workflow, then restart Codex to load the installed configuration.

### Install into one project

```bash
# Preview a project install with local access disabled
./src/setup/install_for_project.sh /path/to/project --dry-run \
  --no-local-network --no-test-socket

# Install with the same settings
./src/setup/install_for_project.sh /path/to/project \
  --no-local-network --no-test-socket
```

The target defaults to the current directory when omitted. Skills are copied to
`TARGET/.agents/skills/`, agents to `TARGET/.codex/basix/agents/`, and managed
instructions to `TARGET/.basix/developer_instructions.md`. Agent registrations
and selected permissions go into `TARGET/.codex/config.toml`; its
`developer_instructions` contains only the mandatory reference to the project file.

Local access is opt-in and can be enabled independently:

| Option | Access granted |
| --- | --- |
| `--local-network` | Loopback networking and local binding on all local ports, for example for Playwright |
| `--test-socket` | Only the Unix socket at `TARGET/test/test.sock` |
| `--no-local-network`, `--no-test-socket` | Disable the corresponding Basix-managed permission |

Interactive installs ask about both capabilities. Noninteractive installs must
provide one enable/disable flag for each. For a project that needs both:

```bash
./src/setup/install_for_project.sh /path/to/project \
  --local-network --test-socket
```

Permission changes take effect in a new Codex session. Load project configuration
only from projects you trust. See the [installation reference](src/docs/installation.md)
for permission boundaries, managed configuration, and migration behavior.

### Install globally

```bash
./src/setup/install_as_plugin.sh --dry-run
./src/setup/install_as_plugin.sh
```

The installer creates a plugin bundle at `$CODEX_HOME/basix-plugin-root/`,
registers the local marketplace `basix-local`, installs the plugin, and stores
agents under `$CODEX_HOME/basix/agents/`. Absolute agent `config_file` registrations go into `$CODEX_HOME/config.toml`.
Global installation adds the same mandatory project-file reference to
`developer_instructions`. It does not install the project file or configure
project local-access permissions. Use the project installer for those settings.

### Update or uninstall

Rerun the corresponding installer to synchronize an existing managed installation
with the checkout. Both installers copy complete skill and agent trees without
symlinks. They inventory managed files, reject unsafe or conflicting targets, and
preserve configuration outside Basix-owned blocks.

```bash
./src/setup/install_for_project.sh /path/to/project --uninstall
./src/setup/install_as_plugin.sh --uninstall
```

Uninstall removes only unchanged, inventory-confirmed Basix files and preserves
local modifications and foreign content. Add `--dry-run` to preview removal.
Installer state uses paths relative to the install root so installations can move.

Legacy Defaultwienix, link-mode, or incompatible older bundle installations must
be removed with the installer version that created them before installing Basix.
See [updates and safety](src/docs/installation.md#updates-and-safety) for supported
state and permission migrations.

## Agents and skills

Basix keeps compact tasks with the root agent and delegates broad discovery,
research, specialized work, and larger assignments to dedicated agents.

| Agent | Purpose | Access |
| --- | --- | --- |
| `basix_file_explorer` | Extensive local evidence discovery | Read-only |
| `basix_researcher` | External research, website inspection, and scraping through Scrapling | Read-only |
| `basix_pager` | Bounded web frontend, backend, UI/UX, fullstack, or integration implementation | Workspace write |
| `basix_verifier` | Independent inspection of a frozen result | Read-only |
| `basix_miraculix` | Bounded second opinion, especially under extreme uncertainty | Read-only |

Explorer uses `gpt-6-luna`/`low`, Researcher uses `gpt-6-luna`/`medium`,
and Miraculix uses `gpt-6.2-astra`/`low`. Pager and Verifier use the explicit
user override `gpt-6.1-terra`/`low`. Explicit user overrides follow
the model and effort precedence described under [Development](#development).
Agent level governs delegation separately from model and reasoning effort: Root
is principal; Pager and Verifier are seniors; Explorer, Researcher, and Miraculix
are juniors. See the [agent reference](src/docs/agents.md) for profiles, assignment
requirements, model settings, and spawn authority.

The installed skills provide these entry points:

| Skill | Use it for |
| --- | --- |
| `basix` | Basix routing, standards, and source maintenance |
| `basix-agent-authoring` | Creating and validating native agent definitions |
| `basix-experience` | Session feedback and token-efficiency retrospectives |
| `basix-subagent-management` | Mandatory delegation, agent lifecycle, and Contract 2.0 workflow |
| `basix-planning` | Saved phase plans, numbering, revision, and archival |
| `basix-adr` | Binding decision checks and ADR lifecycle |
| `basix-agent-memory` | Evidence-based memory curation and retention |
| `basix-scrapling` | Tor retrieval, bounded binary acquisition, and verified offline artifact handoff |
| `basix-source-memory` | Source discovery, independent corroboration, scoped trust, and helpful-use roles |
| `application-collaboration` | Contextual feedback, in-app work requests, shared drafts, reviews, and handoffs between people and AI |
| `basix-ticket-management` | Tracked support cases, issues, and work items, with project metadata and bounded creation recovery |
| `basix-subagent-efficiency` | Task-level analysis of delegation attempts, retries, and recovery |
| `basix-personality-model` | Evidence-based personality models and agent role specifications |
| `configure-tmux` | tmux mouse, scrollback, clipboard, and extended-key troubleshooting |

Mention the relevant skill or agent naturally in Codex. The
[skill reference](src/docs/skills.md) explains each workflow.

### Working rules installed with Basix

Project installation copies the [shared developer instructions](src/setup/developer_instruction.md)
to `.basix/developer_instructions.md`. The Basix router reads this file at session
start and after context compaction. These instructions shape agent behavior:

- Python runs use `PYTHONDONTWRITEBYTECODE=1`.
- Cron jobs that start an agent harness or trigger agents prepend a prompt marker
  identifying the event, such as `(Triggered by CronJob)`, with optional tags
  such as `[nightly]` and `[maintenance]`.
- Root commits its completed task changes with Conventional Commits in Git
  repositories after all started tests and verification finish successfully.
- Plans, persistent memory, and optional character instructions live under
  project-owned `.basix/`. Agents curate `.basix/memory.toml` autonomously and
  apply useful findings across sessions.
- At session start and after compaction, agents check for existing open tickets
  and failed creation drafts. When present, they load
  [ticket management](src/skills/basix-ticket-management/SKILL.md), inspect the
  files silently, and report relevant action needs. Coordinators own
  project-local ticket metadata; retries require active authorized work and
  verified persistence of the problem, with at most five additional attempts.
- Basix provides binding ADR governance for durable, hard-to-reverse,
  cross-subsystem decisions. Agents read applicable active decisions and pause
  for explicit user confirmation before conflicting work or lifecycle changes.
- The installers do not create `.basix/adrs/`, ADR templates, or an initial ADR;
  agents create the ADR structure only when the first qualifying decision is recorded.
- External research routes through `basix_researcher`; missing Scrapling
  capability is reported as a blocker.
- Research reuses source catalogs in project-owned `.basix/sources/`. Read-only
  researchers return observations; an authorized parent retains useful sources
  and justified trust changes. The initial 37 categories include software
  documentation and domain-independent guides and best practices.
- Children communicate only with their direct parent. Verification freezes its
  target until review completes; changes require a fresh review.

The [Basix router](src/skills/basix/SKILL.md),
[management skill](src/skills/basix-subagent-management/SKILL.md), and
[communication contract](src/skills/basix-subagent-management/references/agent-communication-contract.md)
are the authoritative runtime references.

## Optional integrations

### Ory Lumen semantic search

Basix installation does not install Lumen or start indexing. Install it explicitly:

```bash
./src/setup/install_ory_lumen.sh --dry-run
./src/setup/install_ory_lumen.sh
```

Run project indexing separately afterward. The configured embedding backend and
model, normally provided by Ollama, must be available. See
[optional Lumen installation](src/docs/installation.md#optional-lumen-installation).

### Tor-only Scrapling MCP

```bash
./src/setup/install-scrapling-codex.sh --dry-run
./src/setup/install-scrapling-codex.sh
```

The installer runs persistent Tor and Scrapling containers and registers the
canonical MCP name `scrapling`. Streamable HTTP is published only at
`http://127.0.0.1:8002/mcp`; use `--port PORT` for another unprivileged port or
`--runtime podman|docker` to select a runtime. Run the installer with `--help`
for all options.

Scrapling is attached only to the internal network and sends application HTTP
traffic through Tor. Installation checks the tool policy, direct-TCP isolation,
MCP handshake, and a real request reporting `IsTor: true` before registration.
External DNS answers are allowed, so DNS metadata can reach host resolvers.
This container boundary does not reproduce Tor Browser's fingerprinting
protections. The loopback service has no TLS or global authentication; remote
access is outside its trust model.

Scrapling 0.5.1 adds `browser_observe` for bounded motion snapshots of an owned
browser session. Remote browser contexts, action chains, arbitrary JavaScript,
state-file access and network-history tools remain disabled by the Tor policy.

Replacing a noncanonical single Scrapling registration requires interactive
approval or `--force`. Multiple registrations, foreign running services, and
unsafe runtime resources cause an abort even with `--force`. Positively identified
Basix-owned retired containers are removed; only the strict current configuration
is supported. Retired services are never preserved or restored. Failed new
resources are removed for reviewed reinstallation. Restart Codex after installation.

Each container supervises its child locally, independent of host health timers or
rootless systemd. Tor probes negotiate SOCKS5 and authenticate to its loopback-only
control port; MCP probes perform a local initialize/ping exchange. After a
120-second startup grace, three consecutive local failures at 15-second intervals
restart the child with a 30-second cooldown. Three child restarts per ten minutes
exhaust the budget and exit for the container's `unless-stopped` restart policy;
an unexpected child exit also exits the container. Shutdown forwards signals and
reaps child processes. Diagnostics appear in container logs.

Tor circuit unavailability is reported as degraded without restarting responsive
local services. Individual website, DNS, exit-node, and external-canary failures
never trigger global recovery. In particular, Chromium's
`ERR_SOCKS_CONNECTION_FAILED` can describe a target-specific Tor resolution or
connection failure even while other sites work. If the single recovery retry
also fails with a proxy error, a fresh bounded external Tor check distinguishes
a request or destination failure from unconfirmed Tor availability. The error
does not imply a permanent failure or a specific DNS cause, and adds no request
retry or direct fallback. Child recovery invalidates in-memory MCP/browser
sessions, so clients must open fresh sessions.

Every tool call requires a canonical RFC 4122 UUID v4 `client_id`, generated by
the calling agent from a cryptographically secure system source. Reuse it for
related session calls; share it with a subagent only deliberately. It controls
session ownership, not server authentication, and must never be replaced with
`default`, a `session_id`, or a server-generated placeholder.

Dedicated binary preparation tools are `download_start`, `download_status`,
`download_cancel`, `artifact_info` and `artifact_export`, all with required
`client_id`. Poll jobs to completion, verify SHA-256, then consume the generated
local export offline. Downloads use remote Tor resolution and validated pinned
public addresses with original HTTPS certificate verification. Limits, supported
upstream contract, deployment/rollback and the incomplete strict acceptance matrix
are documented in [binary acquisition](docs/diagnostics/tor-download-implementation.md).
Resume, browser-assisted binary download and caller-selected export paths are
unsupported. The managed DNS exception remains; this does not establish every
browser destination is safe against SSRF.

Runtime details are defined in the [installer](src/setup/install-scrapling-codex.sh)
and [controller](src/setup/scrapling-tor/launcher.sh). The controller supports
`prepare`, `start`, `stop`, `status`, and `tor-ip`.

## Development

### Repository layout

| Path | Purpose |
| --- | --- |
| `src/skills/` | Canonical skills with their scripts, references, assets, and metadata |
| `src/agents/native/` | Native Codex agent definitions |
| `src/setup/` | Installers and shared developer instructions |
| `src/scripts/` | Shared launchers and quality-gate tooling |
| `src/docs/` | Architecture and component references |
| `test/agents/`, `test/skills/`, `test/setup/`, `test/shared/` | Component-owned deterministic tests |
| `test/live/` | Explicit authenticated Codex/model tests |

Make changes in canonical `src/` sources. Repository-local `.agents/` and
`.codex/` are installed runtime copies, excluded from development evidence and
direct edits. Keep workflow-specific supporting files inside their skill
directory, and update documentation when an installable interface changes.

Start with the [development guidance](src/skills/basix/references/developing-basix.md)
and [architecture](src/docs/architecture.md).

### Verification

Choose gates by changed scope and impact. Preview the selection before running it:

```bash
./src/scripts/run-quality-gates.sh --base HEAD --dry-run
./src/scripts/run-quality-gates.sh --base HEAD
```

The selector reports its chosen checks and stores complete output in a log
directory. Normative and communication-contract changes additionally require
frozen independent review evidence. See the
[quality-gate runner](src/scripts/run-quality-gates.sh) for explicit scope,
impact, and review-evidence options.

Run focused component tests when their coverage matches the change. Use
`./test/verify-basix.sh` only for changes affecting the full agent, skill, or shared
aggregation scope, and `./test/test-setup.sh` only for changes affecting the full
setup scope. Report each selected command and the change it covers. For affected
shell files, run ShellCheck when installed; also run `git diff --check`.

Two special boundaries apply:

- **configure-tmux:** excluded from standard aggregators; run
  `./src/scripts/run-quality-gates.sh --impact configure-tmux` only when an
  explicit plan changes that skill.
- **Scrapling runtime:** changes to its installer, launcher, or runtime policy
  require `./test/test-setup.sh`, followed by
  `./test/setup/install-scrapling-codex/release-gate-podman.sh`. The release gate
  uses isolated temporary Podman storage and real Tor/HTTP-MCP checks.

Live model tests are explicit and require Codex authentication, network access,
and available usage quota:

```bash
bash test/live/run-live-tests.sh
```

Every started test must finish successfully before task completion or commit.

Managed children work silently under Contract 2.0, sending genuine blockers and
one mandatory terminal result to their direct parent. Model and effort resolve
independently: explicit user override, applicable specialist/skill settings, then
the newest available Sol model with `low` reasoning as the runtime fallback.
A model-only override retains applicable effort. Saved plans preserve native
specialist routing and configured settings;
unsupported selected settings block dispatch without substitution. No forks.
Root allows at most three active plan executors, six read-only helpers and nine
active descendants overall; lower runtime limits bind. Each executor may use two
read-only exploration/research children and performs implementation itself.
Root-direct exploration, research and verification share the helper pool.
When no independent work is active, parents wait with `wait_agent`; `clock.sleep`
is allowed alongside subagent waiting only while the parent actively performs
other independent work. Every wait uses exactly `timeout_ms: 1800000` (30 minutes);
timeouts trigger bounded diagnosis. Optional requested efficiency companions use
task-specific evidence and the exact `_efficency_analysis.md` suffix.

Root normally plans coherent feature-sized work, with one executor, branch and
worktree per plan. Whole-plan dependencies require complete accepted integrated
public results; internal phases/tasks/checkpoints remain private. Plan checks and
incremental merge checks complement the final whole-task aggregate and frozen
review after all plans are integrated. See the [planning workflow](src/skills/basix-planning/SKILL.md).
