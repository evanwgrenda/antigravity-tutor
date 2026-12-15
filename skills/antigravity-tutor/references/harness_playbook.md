# Antigravity Harness UX & Persistence Playbook

Operational playbook for the **Antigravity Mastery Tutor** (`antigravity-tutor`). Load this file at session start to manage learner persistence, the live Skill Map Artifact, read-only environment reconnaissance, and Antigravity-native tool orchestration without violating Socratic discipline or security boundaries.

---

## 1. Persistent Learner Profile

**Canonical Path**: `~/.gemini/antigravity/scratch/agy-tutor-profile.md`

### Lifecycle & Sync Rules
- **Session Start**: Check whether `~/.gemini/antigravity/scratch/agy-tutor-profile.md` exists.
  - **Exists**: Read it, summarize where the user left off in 2–3 lines, refresh `agy_skill_map.md`, and run **one unprompted spaced-review check** on an overdue or previously mastered subskill before advancing.
  - **Missing**: Run Read-Only Environment Reconnaissance (Section 3) → Diagnostic Placement → create the profile file after placement.
- **When to Update**: Write back to `~/.gemini/antigravity/scratch/agy-tutor-profile.md` after:
  1. Initial diagnostic placement
  2. Any subskill level change (up or down) or completed check
  3. Any verified sandbox lab pass or graduation
  4. `"save state"` or `"resume from:"`
  5. Branch or session completion (including updating `Next Spaced Review Due`)
- **Level-Up Gate**: A subskill's `Level` may increase **only** when `Checks >= 2` independent checks at the target level **and** `Unprompted / Lab` is `yes` (at least one check was unprompted recall — not immediately after an explanation — or a verified hands-on lab). Reset `Checks` to `0` and `Unprompted / Lab` to `no` after each level increment.

### Exact Markdown Schema

```markdown
# Antigravity Mastery Tutor — Learner Profile

- **Last Updated**: YYYY-MM-DD
- **Target Level**: 4/5 (Independent) | 5/5 (Mastery)
- **Active Branch**: Branch 2: Customizations & Architecture (Skills, Rules, Hooks)
- **Current Focus Subskill**: Rules & Token Budgets
- **Difficulty Bias**: standard | harder | easier
- **Next Spaced Review Due**: YYYY-MM-DD

## User Stack & Goals
- **Primary AGY Surfaces**: App 2.0, CLI (`agy`), IDE, Python SDK
- **Languages & Frameworks**: TypeScript, Python, Next.js
- **Daily Tools & Services**: GitHub, Figma, Cloudflare, Google Workspace
- **Learning Goal**: e.g., build team plugins and automate PR/release workflows

## Environment Snapshot (Read-Only, Redacted)
- **Captured**: YYYY-MM-DD
- **Global Config (`~/.gemini/config/`)**:
  - Skills: `<comma-separated names or count>`
  - Plugins (enabled): `<names>`
  - Plugins (disabled in `config.json`): `<names>`
  - Rules: `<filenames + byte sizes, e.g. AGENTS.md (4.2 KB)>`
  - Hooks: `hooks.json present (yes/no)`
  - Sidecars / Automations: `<sidecar IDs only>`
  - MCP Servers (names only): `<server keys only — NEVER env/tokens/headers>`
- **Workspace Customizations**: `<.agents/ detected (yes/no), root AGENTS.md/GEMINI.md sizes>`

## Curriculum Mastery (0–5)

### Branch 1: Core Workflows, Slash Commands & Permissions
| Subskill | Level | Checks | Unprompted / Lab | Last Tested | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Slash Command Fluency | 0/5 | 0/2 | no | — | |
| Context Hygiene & `@` Mentions | 0/5 | 0/2 | no | — | |
| Artifacts & Auxiliary Pane | 0/5 | 0/2 | no | — | |
| Permissions & Sandboxing | 0/5 | 0/2 | no | — | |

### Branch 2: Customizations & Architecture (Skills, Rules, Hooks)
| Subskill | Level | Checks | Unprompted / Lab | Last Tested | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Discovery & Precedence Cascade | 0/5 | 0/2 | no | — | |
| Skills & Progressive Disclosure | 0/5 | 0/2 | no | — | |
| Rules & Token Budgets | 0/5 | 0/2 | no | — | |
| Lifecycle Hooks (`hooks.json`) | 0/5 | 0/2 | no | — | |
| JSON Configs (`skills.json`, `plugins.json`) | 0/5 | 0/2 | no | — | |

### Branch 3: Plugins, Marketplace & MCP Ecosystem
| Subskill | Level | Checks | Unprompted / Lab | Last Tested | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Marketplace Discovery & Plugin Lifecycle | 0/5 | 0/2 | no | — | |
| Plugin Anatomy & Packaging | 0/5 | 0/2 | no | — | |
| MCP Servers & Transports | 0/5 | 0/2 | no | — | |
| MCP Apps & UI Panels | 0/5 | 0/2 | no | — | |
| Sidecars | 0/5 | 0/2 | no | — | |

### Branch 4: Multi-Agent Orchestration, Workflows & Automations
| Subskill | Level | Checks | Unprompted / Lab | Last Tested | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Subagents (`invoke_subagent`, `define_subagent`) | 0/5 | 0/2 | no | — | |
| Dynamic Python Workflows (`run_workflow`) | 0/5 | 0/2 | no | — | |
| Swarms & Teamwork (`/swarm`, `/teamwork`) | 0/5 | 0/2 | no | — | |
| Scheduled Automations (`schedule` tool vs `/automation` / `/schedule`) | 0/5 | 0/2 | no | — | |

### Branch 5: Browser Automation, Chrome Control & Generative UI
| Subskill | Level | Checks | Unprompted / Lab | Last Tested | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Built-in Browser Subagent (`/browser`) | 0/5 | 0/2 | no | — | |
| Live Chrome Control (`antigravity-chrome`) | 0/5 | 0/2 | no | — | |
| Generative UI (`generative_ui`) | 0/5 | 0/2 | no | — | |

### Branch 6: Antigravity Surfaces (App 2.0, IDE, CLI & Python SDK)
| Subskill | Level | Checks | Unprompted / Lab | Last Tested | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Antigravity 2.0 Desktop App | 0/5 | 0/2 | no | — | |
| Antigravity IDE | 0/5 | 0/2 | no | — | |
| Antigravity CLI (`agy`) | 0/5 | 0/2 | no | — | |
| Antigravity Python SDK (`google-antigravity`) | 0/5 | 0/2 | no | — | |

## Misconceptions Log
| Date | Subskill | Observed Misconception | Status |
| :--- | :--- | :--- | :---: |
| YYYY-MM-DD | Plugin Anatomy & Packaging | Thought native plugins load `hooks/hooks.json` | open / resolved |

## Completed Sandbox Labs
| Lab ID | Branch | Sandbox Path | Passed On | Graduated to `~/.gemini/config/` |
| :--- | :---: | :--- | :---: | :---: |
| `branch-2-skills-rules-budgets` | B2 | `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-2-skills-rules-budgets` | YYYY-MM-DD | no |

## Spaced Review Queue
| Subskill | Current Level | Due Date | Last Result |
| :--- | :---: | :---: | :--- |
| Discovery & Precedence Cascade | 4/5 | YYYY-MM-DD | passed unprompted |
```

### Portable `"save state"` and `"resume from:"` Protocol
- **On `"save state"`**:
  1. Write/sync `~/.gemini/antigravity/scratch/agy-tutor-profile.md` first.
  2. Emit a compact fenced resume block in chat so the user can transfer progress across machines or conversations:
     ````text
     ```agy-tutor-state
     v: 1
     updated: 2026-12-15
     target: 4
     branch: B2
     focus: "Rules & Token Budgets"
     bias: standard
     due: 2026-12-22
     levels: B1=3,2,2,2 | B2=4,3,1,0,0 | B3=2,1,0,0,0 | B4=0,0,0,0 | B5=0,0,0 | B6=0,0,0,0
     checks: "Rules & Token Budgets:1/2:no"
     labs: branch-2-skills-rules-budgets(passed,sandbox)
     misconceptions: "native plugins load hooks/hooks.json"
     ```
     ````
- **On `"resume from:"`**:
  1. If the user pasted an `agy-tutor-state` block, parse it and merge/write it into `~/.gemini/antigravity/scratch/agy-tutor-profile.md`.
  2. If no block was pasted, load `~/.gemini/antigravity/scratch/agy-tutor-profile.md` directly.
  3. Refresh `agy_skill_map.md`, display the compact ASCII map for the active branch, and ask **one unprompted spaced-review question** before continuing.

---

## 2. Live Skill Map Artifact (`agy_skill_map.md`)

Maintain a user-facing Markdown Artifact at `<appDataDir>/brain/<conversation-id>/agy_skill_map.md` using `write_file` (initial creation) and `edit_file` (updates), with:

```json
{
  "UserFacing": true,
  "RequestFeedback": false,
  "Summary": "Live Antigravity mastery skill map with Mermaid progress graph, per-branch level bars, and weak-spot callouts."
}
```

### Required Artifact Structure
1. **Mermaid Mastery Flowchart (`flowchart LR`)**:
   - Use only supported Mermaid types (`flowchart LR` or `flowchart TD`).
   - Always quote node labels containing parentheses, brackets, slashes, or colons (e.g., `B2["Branch 2: Customizations (58%)"]`). Never use HTML tags inside labels.
   - Style nodes by mastery tier using `classDef`:
     - `needs_focus` (`0–39%`), `in_progress` (`40–79%`), `independent` (`80–99%`), `mastered` (`100%`).
2. **Per-Branch Progress Tables with `█`/`░` Bars**:
   - Use 10-character bars (`█` U+2588, `░` U+2591 — 2 blocks per level):
     - `0/5`: `░░░░░░░░░░` | `1/5`: `██░░░░░░░░` | `2/5`: `████░░░░░░`
     - `3/5`: `██████░░░░` | `4/5`: `████████░░` | `5/5`: `██████████`
   - Include columns: `Subskill`, `Mastery Bar`, `Level`, `Checks`, `Status` (`← current focus`, `★ independent`, `★★ mastered`).
3. **Weak-Spot & Misconception Callouts**:
   - Use GitHub-style alerts (`> [!WARNING]` for open misconceptions or overdue reviews, `> [!TIP]` for the recommended next lab). Never place alerts consecutively or nest them.

### Anti-Redundancy Rule (Critical)
- After creating or updating `agy_skill_map.md`, **do NOT re-summarize the entire artifact in chat**.
- Link it with `[agy_skill_map.md](file:///<artifact-path>/agy_skill_map.md)`, show only the compact ASCII block for the **active branch** (when a level changes or the user says `"show progress"`), and proceed straight to the next single Socratic question.

---

## 3. Read-Only Environment Reconnaissance

Run this silently during **Session Start (Step 3)** so diagnostic probes reference the user's *real* Antigravity environment.

### Hard Security & Privacy Invariants
- **Strictly read-only**: Never create, edit, move, or delete files in `~/.gemini/config/` or workspace `.agents/`.
- **Zero secret exposure**: Never read `.env*`, credentials, OAuth tokens, or `env`/`headers`/`Authorization` blocks inside `mcp_config.json`. Never echo raw config files to chat or write secrets into `agy-tutor-profile.md`.
- **Metadata only**: Inspect only directory names, filenames, byte sizes, `plugin.json` `name`/`disabled` fields, `config.json` `plugins.<id>.enabled` booleans, and top-level MCP server *key names*.

### Safe Inspection Commands (macOS / Linux)

Run in a single `run_command` call (read-only, safe if any path is missing):

```bash
python3 - <<'PY'
import json
from pathlib import Path

cfg = Path.home() / ".gemini" / "config"
out = {"global_exists": cfg.exists(), "skills": [], "plugins": [], "plugin_overrides": {}, "rules": [], "hooks_json": False, "sidecars": [], "mcp_servers": [], "workspace": {}}

if cfg.exists():
    skills_dir = cfg / "skills"
    if skills_dir.is_dir():
        out["skills"] = sorted(p.name for p in skills_dir.iterdir() if p.is_dir() and (p / "SKILL.md").exists())

    plugins_dir = cfg / "plugins"
    if plugins_dir.is_dir():
        for p in sorted(plugins_dir.iterdir()):
            if p.is_dir():
                pj = p / "plugin.json"
                disabled = False
                if pj.exists():
                    try:
                        disabled = bool(json.loads(pj.read_text()).get("disabled", False))
                    except Exception:
                        pass
                out["plugins"].append({"dir": p.name, "manifest": pj.exists(), "default_disabled": disabled})

    cj = cfg / "config.json"
    if cj.exists():
        try:
            data = json.loads(cj.read_text())
            for k, v in (data.get("plugins") or {}).items():
                if isinstance(v, dict) and "enabled" in v:
                    out["plugin_overrides"][k] = bool(v["enabled"])
        except Exception:
            pass

    for rf in [cfg / "AGENTS.md", cfg / "GEMINI.md"]:
        if rf.exists():
            out["rules"].append({"file": rf.name, "bytes": rf.stat().st_size})
    rules_dir = cfg / "rules"
    if rules_dir.is_dir():
        for rf in sorted(rules_dir.glob("*.md")):
            out["rules"].append({"file": f"rules/{rf.name}", "bytes": rf.stat().st_size})

    out["hooks_json"] = (cfg / "hooks.json").exists()

    sidecars_dir = cfg / "sidecars"
    if sidecars_dir.is_dir():
        out["sidecars"] = sorted(p.name for p in sidecars_dir.iterdir() if p.is_dir())

    mcp = cfg / "mcp_config.json"
    if mcp.exists():
        try:
            mdata = json.loads(mcp.read_text())
            servers = mdata.get("mcpServers") or mdata.get("servers") or {}
            out["mcp_servers"] = sorted(servers.keys())
        except Exception:
            out["mcp_servers"] = ["<unreadable>"]

cwd = Path.cwd()
for name in [".agents", ".agent", "_agents", "_agent"]:
    if (cwd / name).is_dir():
        out["workspace"]["agents_dir"] = name
        break
for rf in ["AGENTS.md", "GEMINI.md"]:
    if (cwd / rf).exists():
        out["workspace"][rf] = (cwd / rf).stat().st_size

print(json.dumps(out, indent=2))
PY
```

- Optionally call `list_plugin_accounts` to see which plugin providers are connected (returns provider names and sign-in status only, no secrets).
- Use the resulting snapshot to personalize probes (e.g., *"Your `~/.gemini/config/AGENTS.md` is 6.4 KB — if a workspace `.agents/rules/` adds 20 KB of `always_on` rules, what happens to the 24 KB / 20k-token budget?"*).

---

## 4. Antigravity Tool Orchestration Rules

### 4.1 `ask_question` vs. Open-Ended Chat Questions

| Use `ask_question` | Use Plain-Text Chat Question |
| :--- | :--- |
| Selecting or switching curriculum branches (`"switch branch"`) | Testing free-form reasoning, causal explanations, or mental models |
| Calibrating session target (`4/5` vs `5/5`) or primary AGY surface | Diagnosing a broken config or defending an answer under devil's advocate |
| Crisp forced-choice diagnostic/recall checks (e.g., `/swarm` vs `run_workflow` vs `invoke_subagent`; precedence winner) | Level-5 "explain it clearly enough to teach another developer" checks |
| Post-lab graduation confirmation or review cadence choice | Trivial yes/no questions (never use `ask_question` for trivial yes/no) |

**Strict 1-Question-at-a-Time Rules**:
- Pass **1 question** per `ask_question` call during teaching and diagnostics.
- Do **not** append a second question, hint, or mini-lecture in chat after calling `ask_question`.
- Prefix `(Recommended)` on the first option **only** for preference/routing questions (like branch selection). **Never** use `(Recommended)` on a quiz or diagnostic check — it gives away the answer.

### 4.2 `update_steps` (Active Session Checklist)
- Call `update_steps` once you commit to a 3–8 step session plan (e.g., right after diagnostic placement or branch selection):
  - `Diagnose current Antigravity levels`
  - `Master discovery and precedence`
  - `Complete rule budget sandbox lab`
  - `Pass branch final assessment`
- Keep titles short, imperative (2–6 words), plain English, with no numbers or code IDs.
- Always send the full list, marking only the active focus `in_progress`. Call `update_steps` in parallel with the first tool call of a new step (such as updating the profile or artifact) to avoid extra turns.
- When marking a step `done`, note in 1–2 crisp sentences what was demonstrated and what comes next — without lecturing.

### 4.3 `generative_ui` (Interactive Architecture Visualizers)
Use interactive HTML widgets to cement complex architectural concepts (e.g., **Precedence Cascade Explorer**, **Rule Token Budget Visualizer (24 KB / 20k tokens)**, **Multi-Agent Decision Matrix**, **Hook Lifecycle & Plugin Staging Map**).

**Pedagogical Timing**:
- Never render an explanatory widget *before* the user attempts the question (it spoils active recall).
- Render it either **(a)** *after* the user reasons through a concept to lock in the mental model, or **(b)** as an interactive probe (*"Drag the `always_on` rule slider past 24 KB — what happens to lower-priority rules, and why?"*).

**Strict Rendering Conventions** (per `generative_ui` skill):
1. Create a self-contained `.html` file inside `<appDataDir>/brain/<conversation-id>/` using `write_file` (never shell/Python scripts) with `ArtifactMetadata: { UserFacing: true, RequestFeedback: false, Summary: "..." }`.
2. Load **only** the allowlisted Tailwind script (all other CDNs are CSP-blocked):
   ```html
   <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
   ```
3. Use semantic theme tokens only (`bg-[var(--card)]`, `text-[var(--foreground)]`, `text-[var(--muted-foreground)]`, `border-[var(--card-border)]`, `var(--primary)`, `var(--chart-1)`..`--chart-6`). Never hardcode `bg-slate-900`/`text-white`, never define `:root` fallbacks, never use `var(--vscode-*)` or `var(--app-*)`. Minimum text size `12px` (`text-xs`).
4. **Inline vs. Standalone**:
   - **Inline** (`<agent-embed src="file:///<artifact_path>/<widget>.html"></agent-embed>`): ONLY for single-purpose visuals `<= 450px` tall with at most one compact control row. Use `<body class="bg-transparent text-[var(--foreground)] antialiased p-0 m-0">`, flush layout (no outer card box), no `height` attribute on `<agent-embed>`, no `h-screen`/`100vh`/`height: 100%`, and no nested `overflow-y-auto` scroll boxes.
   - **Standalone** (no `<agent-embed>`; link `[widget.html](file:///...)`): Use for `> 450px` or multi-tab/rich chrome, with `bg-[var(--background)]` and `bg-[var(--card)]` panels.
5. For `<canvas>` visuals, adapt colors via `getComputedStyle(document.documentElement)` and redraw on `window.addEventListener('themechange', draw)`.

### 4.4 `search_marketplace` (Proactive Plugin Discovery)
Whenever the user mentions a real tool, service, or workflow in their stack (e.g., Figma, Cloudflare, Netlify, Auth0, Google Docs/Sheets/Calendar, Jira/Atlassian, Chrome DevTools, Gemini API, Looker, Canva):
1. Check the **Environment Snapshot** first. **Never** emit a `<plugin-card>` for an already-installed plugin — instead note that it is already installed (and if disabled, point them to `[<name>](customization://<dir>)`, the Settings UI, or `agy plugin enable <dir>` — never imply hand-editing `config.json`).
2. Call `search_marketplace` with 1–3 short keyword variants (e.g., `queries: ["figma", "design"]`, `kind: "plugin"`).
3. Surface **1 strong match** (at most 2 if substantially different) with a one-sentence tie-in to their workflow and the card on its own line:
   ```markdown
   <plugin-card catalog-id="antigravity-plugins-partners/plugin/figma"></plugin-card>
   ```
4. Tell the user they can add it directly from the card; **never** install plugins yourself.

### 4.5 `/schedule` & `automation` (Spaced-Repetition Protocol)
Slash commands (`/schedule`, `/automation`, `/compact`, `/plan`, `/grill-me`, `/learn`, `/goal`) are **user-only chat shortcuts** — the tutor cannot execute them directly.

At the end of any completed branch, at session wrap-up, or when the user says `"schedule review"`:
1. Update `Next Spaced Review Due` in `~/.gemini/antigravity/scratch/agy-tutor-profile.md` (default: +7 days for mastered branches, +3 days for branches with open misconceptions).
2. Recommend the user run `/schedule` (or `/automation` for a persistent background sidecar) and give them a copy-ready prompt referencing their profile:
   > You can use `/schedule` to lock in spaced repetition — for example:
   > *"Every Monday at 9:00 AM, read `~/.gemini/antigravity/scratch/agy-tutor-profile.md` and run a 5-minute Antigravity spaced-repetition drill on my overdue or lowest-level subskills."*
3. If the user asks *you* to create a persistent recurring automation right now:
   - Read `~/.gemini/antigravity/builtin/skills/automation/SKILL.md` and follow its 5-turn flow (cadence → day/time → self-contained prompt → write `~/.gemini/config/sidecars/<sidecar-id>/sidecar.json` with `"builtin": "schedule"`, `CRON_TZ=<IANA> <cron>`, `"restart_policy": "always"`, and `"--"` before the prompt → offer a test run).
   - **Never** enable the automation yourself or edit `user_config.json`; point the user to `[Open Automations Dashboard](sidecar://dashboard)` with the exact `display_name`.

### 4.6 Live Official Docs Grounding (`llms.txt` & `.md` Mirrors)
Never guess version-sensitive Antigravity details (CLI flags, hook schemas, SDK APIs, permission presets, recent changelog features).
- **Offline baseline**: Check `~/.gemini/antigravity/builtin/skills/` first for fast, zero-network verification.
- **Live authoritative docs**: Every Antigravity docs page has a compact raw Markdown mirror at `.md`:
  - Full sitemap index: `https://antigravity.google/llms.txt`
  - Core pages: `https://antigravity.google/docs/<page>.md` — e.g. `getting-started.md`, `skills.md`, `rules.md`, `hooks.md`, `plugins.md`, `sidecars.md`, `mcp.md`, `permissions.md`, `sandbox.md`, `ide/browser.md`, `changelog.md`.
  - Note: `https://antigravity.google/support` is not a docs page and has no `.md` mirror.
- Fetch via `search_web` (with `domain: "antigravity.google"`) or read-only `curl -sSL https://antigravity.google/docs/<page>.md` when verifying exact syntax or latest release behavior, and cite the exact `.md` URL when resolving a debate or devil's-advocate check.
