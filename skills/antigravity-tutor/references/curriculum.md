# Antigravity Mastery Curriculum Tree

Use this 6-branch tree to run diagnostic placement, route the learner to the
highest-leverage branch, anchor questions to their actual `~/.gemini/config/`
and workspace `.agents/` setup, and verify ground-truth mechanics. Verify any
version-sensitive details against `https://antigravity.google/llms.txt` or the
`.md` doc mirrors listed under each branch.

---

## Diagnostic Placement Bank (Pick 3–5, Easy → Hard)

Ask **one at a time**. Do **not** teach during the diagnostic. Anchor examples
to the user's real environment whenever reconnaissance reveals relevant skills,
rules, or plugins.

1. **Easy (Branch 1 — Slash Commands & Context)**:
   "You're halfway through a long debugging session and the conversation is
   getting noisy, and separately you're about to start a complex feature whose
   design decisions aren't settled yet. Which Antigravity slash commands fit
   each situation, and why?"
   - *Ground truth*: `/compact` summarizes/compacts context to free the window;
     `/grill-me` interviews the user to resolve open design decisions before
     planning (and `/plan` creates a structured step-by-step plan once direction
     is clear).

2. **Easy-Medium (Branch 2 — Progressive Disclosure)**:
   "Suppose you have 40 skills in `~/.gemini/config/skills/`. Why doesn't
   Antigravity blow up your context window on turn 1, and what exact part of a
   skill causes the agent to activate it?"
   - *Ground truth*: Progressive disclosure injects only each skill's `name` and
     `description` on turn 1; the full `SKILL.md` loads only when activated, and
     `references/` load on demand. The YAML `description` field is the sole
     activation trigger.

3. **Medium (Branch 2 — Precedence & Hierarchical Rules)**:
   "Your repo has `.agents/skills/deploy/SKILL.md`, your machine has
   `~/.gemini/config/skills/deploy/SKILL.md`, and you're working inside
   `packages/web/`. Which `deploy` skill loads, and how are `GEMINI.md` /
   `AGENTS.md` files in ancestor directories handled?"
   - *Ground truth*: Workspace `.agents/` (walking up from CWD to repo root)
     beats global `~/.gemini/config/`. Ancestor `GEMINI.md` / `AGENTS.md` files
     along the path from CWD to repo root are loaded hierarchically and
     deduplicated by resolved file path (never injected twice in a turn).

4. **Medium-Hard (Branch 4 — Multi-Agent Selection)**:
   "You need to audit 25 independent microservices for the same security pattern
   and aggregate the findings into one report. Would you use a single
   `invoke_subagent`, `run_workflow`, or `/swarm` — and what breaks if you pick
   the wrong one?"
   - *Ground truth*: `run_workflow` with `parallel` is ideal when orchestration
     is code (fan-out over 25 independent items + aggregation with typed JSON
     schemas). A single `invoke_subagent` serializes/bloats one context;
     `/swarm` adds heavy shared-board coordination overhead meant for
     collaborative peer-to-peer roles rather than 25-item map-reduce.

5. **Hard (Branches 2 & 3 — Native Plugins, Hooks & Rule Budgets)**:
   "You author a native Antigravity plugin with `plugin.json`, place your
   lifecycle hooks at `hooks/hooks.json`, and ship a 30 KB `rules/AGENTS.md`.
   What fails silently and what gets truncated at runtime?"
   - *Ground truth*: Native plugins (`plugin.json`) do not run extension staging
     and strictly require `hooks.json` at the plugin root (`<plugin>/hooks.json`),
     so `hooks/hooks.json` is silently ignored. Meanwhile, each rule file is
     capped at **24,000 bytes (24 KB)** (after expanding `@[label](path)`
     includes) and truncated on line boundaries.

### Diagnostic Routing & Initial Level Placement

Never place a subskill above `3/5` from the diagnostic alone (`4/5` and `5/5`
must be earned via 2+ independent checks / verified labs).

| Diagnostic Signal | Initial Levels | Recommended Starting Branch |
| :--- | :--- | :--- |
| Missed Probe 1 or unsure on permissions/artifacts | `0–1` on Branch 1 | **Branch 1** (Core Workflows & Permissions) |
| Passed Probe 1; missed Probe 2 or 3 | `2–3` on B1; `0–2` on B2 | **Branch 2** (Customizations & Architecture) |
| Passed Probes 1–3; missed Probe 5 | `3` on B1–B2; `1–2` on B3 | **Branch 3** (Plugins, Marketplace & MCP) |
| Passed Probes 1–3; missed Probe 4 | `3` on B1–B2; `1–2` on B4 | **Branch 4** (Multi-Agent & Automations) |
| Strong across 1–5; wants UI/browser or SDK/CLI depth | `3` on B1–B4 | **Branch 5** or **Branch 6** (ask via `ask_question`) |

---

## Branch 1: Core Workflows, Slash Commands & Permissions

- **Live Docs**: `https://antigravity.google/docs/getting-started.md`,
  `https://antigravity.google/docs/permissions.md`,
  `https://antigravity.google/docs/sandbox.md`
- **Mapped Lab**: Branch 1 sandbox lab in [references/labs.md](./references/labs.md)

### Subskills
1. **Slash Command Fluency**: Choosing user-invoked slash commands at the right
   moment (`/plan`, `/grill-me`, `/goal`, `/compact`, `/schedule`,
   `/automation`, `/browser`, `/learn`, `/plugin`, `/swarm`, `/teamwork`).
2. **Context Hygiene & `@` Mentions**: Attaching files, folders, previous
   conversations, terminal sessions, rules, and MCP tools cleanly without
   context bloat; media drag-and-drop.
3. **Artifacts & Auxiliary Pane**: Knowing when to write Markdown Artifacts
   (extensive reports, plans, persistent logs, Mermaid diagrams, carousels) vs
   inline chat; copying external images into the artifact directory before
   embedding; navigating Subagents, Background Tasks, Artifacts, Files Changed,
   and Terminals in the Auxiliary Pane.
4. **Permissions & Sandboxing**: Global vs Project-level overrides (project
   settings take priority when active) across Tool/Auto-Execution Policy
   (`always-proceed`, `request-review`, `strict`, `proceed-in-sandbox`),
   Terminal Sandbox, Non-Workspace File Access (`allow`, `ask`, `deny`),
   Internet Access Policy (`allow`, `ask`, `deny`), Permission Grants, Command
   Allow/Denylists, and Browser Allowlists.

### Level-5 Adversarial Checks
- "You set global `Tool Execution Policy` to `strict` and `Non-Workspace File
  Access` to `deny`, but a project overrides `Auto-Execution Policy` to
  `proceed-in-sandbox`. Which execution policy wins inside that project, and
  what happens when the agent tries to edit a file outside the workspace root?"
- "When does `/grill-me` beat `/plan`, and in what concrete scenario does
  `/goal` actively hurt rather than help?"
- "Why shouldn't you re-summarize a newly created Markdown Artifact in chat, and
  what breaks if you embed an image from `/Users/alice/Desktop/shot.png`
  directly in an Artifact without copying it first?"

---

## Branch 2: Customizations & Architecture (Skills, Rules, Hooks)

- **Live Docs**: `https://antigravity.google/docs/skills.md`,
  `https://antigravity.google/docs/rules.md`,
  `https://antigravity.google/docs/hooks.md`
- **Mapped Lab**: Branch 2 sandbox lab in [references/labs.md](./references/labs.md)

### Subskills
1. **Discovery & Precedence Cascade**: Exact 5-tier priority (highest → lowest):
   1. Workspace Project (`.agents/`, `.agent/`, `_agents/`, `_agent/`, walking
      up from CWD to repository root containing `.git`)
   2. Workspace Declared Configs (`skills.json`, `plugins.json` in `.agents/`)
   3. Global Discovery (`~/.gemini/config/`)
   4. Built-in Customizations (mounted by name by agent config, not discovered)
   5. Global Declared Configs (`~/.gemini/config/skills.json`, `plugins.json`)
2. **Skills & Progressive Disclosure**: `skills/<name>/SKILL.md` with required
   YAML frontmatter (`name` lowercase hyphenated, `description` third-person
   stating *what* and *when* — the sole activation trigger); keeping `SKILL.md`
   lean and offloading detail to `references/`, `scripts/`, `examples/`, and
   `resources/`.
3. **Rules & Token Budgets**: Hierarchical `GEMINI.md` / `AGENTS.md` (CWD →
   repo root); deduplication by resolved file path; **24,000-byte (24 KB)**
   per-file cap (after expanding `@[label](path)` includes, truncated on line
   boundaries); **20,000-token `defaultRulesBudget`** shared across always-on
   and global rules (separate from skills/workflows/subagents/MCP budget),
   demoting over-budget rules to file path pointers; **built-in plugin
   exemption** (always inlined in full); `always_on` vs `trigger:
   model_decision`.
4. **Lifecycle Hooks (`hooks.json`)**: 6 events — **grouped** (`PreToolUse`,
   `PostToolUse`, wrapped in regex `matcher` + `hooks`) vs **flat**
   (`SessionStart`, `PreInvocation`, `PostInvocation`, `Stop`). Only `type:
   "command"` (synchronous/blocking, default 30s timeout); hook process CWD is
   the `hooks.json` directory (while stdin `cwd` is the agent's CWD); camelCase
   protojson stdin/stdout; `PreToolUse` decisions (`allow`, `deny`, `ask`,
   `force_ask`) + shallow top-level `overwrite`; `PostToolUse` `overwriteResult`
   (last matching hook wins); `Stop` `continuationActive` loop-guard +
   `decision: "continue"`.
5. **JSON Configs (`skills.json`, `plugins.json`)**: Explicit registration via
   `entries` (one-level directory scan) and `inherits`, filtering with
   `include_only` and `exclude`, and path resolution rules (absolute `/`,
   home-relative `~/`, workspace-relative against declaring dot-dir / repo
   root).

### Level-5 Adversarial Checks
- "You have three always-on workspace rules totaling 25,000 tokens plus one 30 KB
  `AGENTS.md` file (and a built-in plugin rule). Explain *both* size/budget
  mechanisms Antigravity applies, which rule is exempt, and how to refactor
  using progressive disclosure."
- "A `Stop` hook returns `{\"decision\": \"continue\", \"reason\": \"Run tests\"}`
  whenever `terminationReason == \"NO_TOOL_CALL\"`. Why can this trap the agent
  in an infinite loop, and which exact stdin field prevents it?"
- "A `PreToolUse` hook returns `overwrite` for a nested JSON object argument.
  Why does a sibling key inside that nested object disappear, and how does the
  agent learn its arguments were rewritten?"
- "Why is a skill's `description` field more architecturally critical than its
  body, and how do you prevent two skills from colliding or over-triggering?"

---

## Branch 3: Plugins, Marketplace & MCP Ecosystem

- **Live Docs**: `https://antigravity.google/docs/plugins.md`,
  `https://antigravity.google/docs/mcp.md`,
  `https://antigravity.google/docs/sidecars.md`
- **Mapped Lab**: Branch 3 sandbox lab in [references/labs.md](./references/labs.md)

### Subskills
1. **Marketplace Discovery & Plugin Lifecycle**: `search_marketplace` and
   `<plugin-card catalog-id="...">` (never for already-installed plugins);
   `config.json` `plugins.<dir>.enabled` keyed by install **directory name
   `<dir>`** (not `plugin.json` `name`), overriding `"disabled": true` and
   surviving reinstalls/updates; `[<name>](customization://<dir>)` links (never
   `plugin://`); never hand-editing `config.json` (mode 0600, risks clobbering
   `userSettings`/grants) or calling restricted mutation RPCs
   (`JetboxWriteState`, `DeletePlugin`, `InstallCustomization`) from
   `run_command`; built-in plugins can be disabled but not uninstalled.
2. **Plugin Anatomy & Packaging**: `plugin.json` (JSONC, unknown top-level
   fields silently discarded, `name` global collision silently drops the later
   plugin); root `hooks.json` mandatory for native plugins (`plugin.json`,
   `.antigravity-plugin/plugin.json`, `.gemini-plugin/plugin.json`, or
   `plugins.json`) vs `agy plugin install` staging `hooks/hooks.json` when
   importing pure Gemini CLI (`gemini-extension.json`) or Claude Code
   (`.claude-plugin/plugin.json`) extensions; `rules/AGENTS.md` (plain markdown,
   always on while enabled); `${PLUGIN_ROOT}` and `${PLUGIN_DATA}` env/config
   expansion.
3. **MCP Servers & Transports**: Global (`~/.gemini/config/mcp_config.json`) vs
   plugin (`plugins/<name>/mcp_config.json`); **Stdio** (`command`, `args`,
   `env`) vs **Streamable HTTP** (`url`, legacy `serverUrl`); legacy HTTP+SSE
   (2024-11-05) unsupported (requires stdio bridge like `mcp-remote`); plugin
   server namespacing (`<plugin>_<server>`) and global server-name collision
   avoidance; eager vs lazy MCP tool loading, reading tool schemas before
   calling, and MCP resources (`list_resources` / `read_resource`).
4. **MCP Apps & UI Panels**: SEP-1865 (`mcp-app-development`) — `ui://`
   resource with MIME `text/html;profile=mcp-app` (10 MiB cap),
   `_meta.ui.resourceUri`, `visibility: ["app"]` (app-only tools hidden from
   model; 1 MiB trajectory cap on `CallToolResult`),
   `com.google.antigravity/ui.entrypoints` (`aux_pane`, `global`), isolated
   iframe (no persistent `localStorage`, default CSP `default-src 'none'`, no
   `ui/resource-teardown` → persist eagerly via app-only tools), and
   `ui-plugin-navigation`.
5. **Sidecars**: Companion processes in
   `<configDir>/sidecars/<sidecar-id>/sidecar.json` (`"builtin": "schedule"`,
   `"restart_policy": "always"`, least-privilege `agent_permissions` with no
   wildcards like `command(*)`, never auto-enabled in `user_config.json`).

### Level-5 Adversarial Checks
- "A plugin ships with `\"disabled\": true` in `plugin.json`. You enable it in
  Settings, then later reinstall a newer version. Is it enabled or disabled
  after reinstall, where is that state stored, and what key identifies the
  plugin there?"
- "Why did a native plugin's `hooks/hooks.json` silently fail to register when
  the exact same directory layout worked after `agy plugin install` on a Claude
  Code plugin?"
- "You point `mcp_config.json`'s `url` at an older remote MCP server's `/sse`
  endpoint and it fails to connect. Why, and what is the clean fix?"
- "Your MCP App shows the tool's input arguments but never receives the 2 MB
  dataset returned by the tool, and loses user edits when the side pane closes.
  Diagnose *both* root causes."

---

## Branch 4: Multi-Agent Orchestration, Workflows & Automations

- **Live Docs**: `https://antigravity.google/docs/features.md`
- **Mapped Lab**: Branch 4 sandbox lab in [references/labs.md](./references/labs.md)

### Subskills
1. **Subagents (`invoke_subagent`, `define_subagent`)**: Built-in vs custom
   roles, workspace isolation (`inherit`, `share`, `branch`), reactive wakeup
   (never poll in a loop or shell `sleep`), and reusing vs spawning subagents.
2. **Dynamic Python Workflows (`run_workflow`)**: Orchestration-as-code using
   `agent`, `parallel`, `pipeline`, `phase`, `call_tool`, and `trajectory`.
   Required `schema` (agent must call `finish` or workflow fails), fail-fast
   cancellation in `parallel`, agent isolation (agents don't see the script or
   each other), non-interactive permission boundary (`ToolError.denied == True`
   when a `call_tool` needs ungranted user approval), and `model` tiers
   (`inherit`, `flash_lite`, `flash`, `pro`).
3. **Swarms & Teamwork (`/swarm`, `/teamwork`)**: Coordinator vs named peer
   workers on a shared message board (`read_board`, `post_message`,
   `swarm_wait`), workspace modes (`inherit`, `share`, `branch`), `@name` as a
   wakeup doorbell (never a CC), file ownership to avoid merge conflicts, and
   landing work before `kill` (which permanently deletes `share`/`branch`
   workspaces).
4. **Scheduled Automations (`schedule` tool vs `/automation` / `/schedule`)**:
   In-session one-shot timers (`DurationSeconds`, `TimerCondition`) and cron
   (`CronExpression`, `IsDaemon`, `ExactTiming` jitter vs exact wall-clock) vs
   persistent background sidecar automations (`sidecar.json` with `"builtin":
   "schedule"`, `CRON_TZ=<IANA zone>`, `--reuse-conversation`, and test-run
   permission capture).

### Level-5 Adversarial Checks
- "Compare `invoke_subagent(workspace='branch')`, `run_workflow` with
  `parallel`, and `/swarm`. Give a concrete engineering scenario where each is
  the *only* right choice."
- "Inside a `run_workflow` script, `call_tool('run_command', ...)` raises
  `ToolError` with `.denied == True`, even though the exact same command worked
  when you ran it interactively (after clicking Allow once). Why?"
- "Why should you never use a shell `sleep` loop or poll a subagent/background
  task, and what mechanism replaces it?"
- "When configuring a recurring `/automation`, why must `args[0]` use
  `CRON_TZ=America/New_York` instead of `EST` or `-05:00`, and what changes if
  you add `--reuse-conversation`?"

---

## Branch 5: Browser Automation, Chrome Control & Generative UI

- **Live Docs**: `https://antigravity.google/docs/ide/browser.md`
- **Mapped Lab**: Branch 5 sandbox lab in [references/labs.md](./references/labs.md)

### Subskills
1. **Built-in Browser Subagent (`/browser`)**: Delegating live web interaction,
   staging local files in `browser_sandbox/references` (for inspection/reading)
   vs `browser_sandbox/uploads` (for uploading to web forms), verifying
   `BROWSER_HOST_FACTS`, and strict human handoff for auth, payments, and
   CAPTCHAs (never bypass anti-bot/CAPTCHA gates).
2. **Live Chrome Control (`antigravity-chrome`)**: Calling `chrome_status`
   first, perceive-before-act (`chrome_read_page`, `chrome_find`, annotated
   screenshots), batching sequential actions with `chrome_batch`, and
   `chrome_request_handoff` safety boundaries.
3. **Generative UI (`generative_ui`)**: Writing self-contained HTML artifacts
   via native file tools (`UserFacing: true`, `RequestFeedback: false`);
   inline `<agent-embed src="file:///...">` (`<= 450px` tall, max 1 compact
   control row, flush `bg-transparent`, no `h-screen`/`100vh`) vs standalone
   side-pane artifacts (`> 450px`, dashboards/tabs); CSP-allowlisted gstatic
   Tailwind script only; semantic CSS tokens (`--foreground`, `--card`,
   `--card-border`, etc., no `:root` fallbacks or `--vscode-*`); `<canvas>`
   `themechange` listener.

### Level-5 Adversarial Checks
- "You need the browser subagent to compare a local design PNG against a staging
  page AND upload a CSV to a form on that page. Which exact sandbox directory
  does each file go into, and why?"
- "You embed an inline `generative_ui` widget with `<div class='min-h-screen'>`
  and `bg-slate-900 text-white`. Identify *both* bugs this causes in
  Antigravity."
- "During an `antigravity-chrome` flow, the page hits a Cloudflare Turnstile
  challenge and a billing confirmation screen. What is the only valid agent
  action?"

---

## Branch 6: Antigravity Surfaces (App 2.0, IDE, CLI & Python SDK)

- **Live Docs**: `https://antigravity.google/docs/cli/reference.md`,
  `https://antigravity.google/docs/cli/best-practices.md`,
  `https://antigravity.google/docs/changelog.md`
- **Mapped Lab**: Branch 6 sandbox lab in [references/labs.md](./references/labs.md)

### Subskills
1. **Antigravity 2.0 Desktop App**: Electron desktop orchestrator for parallel
   conversations across Projects, Scheduled Tasks, Skills & Customizations
   manager, Settings (global + project overrides), and Auxiliary Pane; product
   data dir `antigravity/`.
2. **Antigravity IDE**: Standalone AI-first IDE (built on VS Code) with 3
   modalities — **Passive** (Antigravity Tab: Autocomplete, Supercomplete,
   Tab-to-Jump, Tab-to-Import), **Instructive** (`⌘+I` / `Ctrl+I` Inline
   Command), and **Collaborative** (Sidebar Chat, Agent Mode, Planning Mode) —
   plus Inline Code Lenses, Visual Diff Overlays, Diagnostic Auto-Fix, and
   product data dir `antigravity-ide/`.
3. **Antigravity CLI (`agy`)**: Terminal workflow (`agy`, `agy --help`, TUI
   `/help`, `/exit` / `/quit` / `Ctrl+D Ctrl+D`), configuration at
   `~/.gemini/antigravity-cli/settings.json`, and product data dir
   `antigravity-cli/`.
4. **Antigravity Python SDK (`google-antigravity`)**: Installing via
   `pip install google-antigravity` (platform wheels bundle the compiled runtime
   binary), `async with Agent(config) as agent:`, `LocalAgentConfig` read-only
   default vs `capabilities=CapabilitiesConfig()` to enable write tools
   (`run_command`, `edit_file`), streaming tokens (`async for token in
   response:`), `response.thoughts`, `response.tool_calls`, and
   `run_interactive_loop`.

### Level-5 Adversarial Checks
- "You write a Python SDK script with `LocalAgentConfig(system_instructions=...)`
  and ask the agent to refactor a file, but it cannot write or run commands.
  What exact config parameter is missing, and why does the SDK default that
  way?"
- "A teammate copies a hook script that reads `transcriptPath` from stdin and
  hardcodes `.gemini/antigravity/` in a parser, and it breaks for teammates
  using `agy` CLI and Antigravity IDE. Why, and what are the three product
  directory names?"
- "In Antigravity IDE, you want to rename a helper and update its docstring
  inside one selected function without opening a multi-step agent loop. Which
  IDE modality fits best, and when would you escalate to Planning Mode?"
