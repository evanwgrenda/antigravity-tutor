# Antigravity Mastery Tutor — Hands-On Sandbox Labs

Load this module whenever assigning a practical build/debug lab (`"lab"` command or practical subskill check) or graduating a passing artifact into live `~/.gemini/config/`.

---

## Strict Safety Boundary (Non-Negotiable)

1. **Sandbox Root**: Every lab MUST be scaffolded and executed inside:
   ```text
   ~/.gemini/antigravity/scratch/agy-tutor-labs/<lab-id>/
   ```
2. **Never Touch Live Config**: During any lab, **NEVER** create, edit, overwrite, symlink, or delete files inside `~/.gemini/config/` (or `~/.gemini/antigravity-cli/`).
3. **Never Trust Self-Report**: Always run the lab's **Automated Verification Checks** against the user's actual files/output before awarding a pass or raising a subskill level.
4. **Socratic Discipline**: Present **one** clear challenge per lab without giving away the fix. If verification fails, report only the failing assertion(s) and ask a targeted question to guide the user to the root cause.
5. **Pre-Flight Check**: Before scaffolding any lab, confirm the target path resolves strictly under `$HOME/.gemini/antigravity/scratch/agy-tutor-labs/`.

---

## Lab Index

| Branch | Lab ID | Focus |
| :--- | :--- | :--- |
| Branch 1 | `branch-1-permissions-workflows` | Global vs. Project permission/sandbox conflict + slash-command selection |
| Branch 2 | `branch-2-skills-rules-budgets` | Progressive-disclosure skill + 24 KB / 20k-token `AGENTS.md` budget + precedence |
| Branch 3 | `branch-3-plugins-mcp-marketplace` | Broken native plugin (`hooks.json` root rule, `rules/AGENTS.md`, `mcp_config.json`) + `search_marketplace` |
| Branch 4 | `branch-4-multiagent-workflows-schedule` | `run_workflow` fan-out debugging + subagent/workflow/swarm matrix + `/schedule` sidecar |
| Branch 5 | `branch-5-browser-chrome-genui` | `browser_sandbox/references` vs. `uploads` staging + `antigravity-chrome` safety audit |
| Branch 6 | `branch-6-surfaces-cli-sdk` | Python SDK `CapabilitiesConfig()` bug + CLI settings read-only inspection |
| Capstone | `capstone-full-stack-plugin` | End-to-end native plugin + `run_workflow` auditor + Python SDK runner |

---

## Lab 1: Permissions, Sandbox Conflicts & Slash-Command Selection

- **Lab ID**: `branch-1-permissions-workflows`
- **Branch**: Branch 1 — Core Workflows, Slash Commands & Permissions
- **Sandbox Path**: `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-1-permissions-workflows/`

### Setup (Tutor Scaffolds Fixtures)

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-1-permissions-workflows"
mkdir -p "$LAB_DIR"

cat <<'EOF' > "$LAB_DIR/global-policy.json"
{
  "toolExecutionPolicy": "strict",
  "terminalSandbox": false,
  "nonWorkspaceFileAccess": "deny",
  "internetAccessPolicy": "ask",
  "commandDenylist": ["rm -rf", "curl"]
}
EOF

cat <<'EOF' > "$LAB_DIR/project-policy.json"
{
  "autoExecutionPolicy": "proceed-in-sandbox",
  "sandboxMode": true,
  "internetAccessPolicy": "deny",
  "permissionGrants": ["command(pytest)"]
}
EOF

cat <<'EOF' > "$LAB_DIR/scenarios.md"
# Lab 1 Scenarios

Inspect `global-policy.json` and `project-policy.json`, then fill in `diagnosis.json`:

1. `effective_execution_policy`: Inside this project, which execution policy applies (`strict` or `proceed-in-sandbox`)?
2. `edit_outside_workspace`: The agent tries to edit `/etc/hosts` (outside workspace root). Is it `allow`, `ask`, or `deny`?
3. `run_curl_command`: The agent tries to run `curl https://example.com`. Is it `allow`, `ask`, or `deny`?
4. `slash_noisy_thread`: Your debugging conversation is 60 turns long and context is noisy. Which slash command fixes this?
5. `slash_unsettled_design`: You want an interactive interview to resolve open design decisions before writing code. Which slash command fits best?
6. `slash_overnight_run`: You want the agent to work autonomously overnight until a verification goal is fully achieved. Which slash command fits best?
EOF

cat <<'EOF' > "$LAB_DIR/diagnosis.json"
{
  "effective_execution_policy": "",
  "edit_outside_workspace": "",
  "run_curl_command": "",
  "slash_noisy_thread": "",
  "slash_unsettled_design": "",
  "slash_overnight_run": ""
}
EOF
```

### Socratic Prompt

> I've staged a policy conflict and workflow triage lab in `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-1-permissions-workflows/`. Inspect `global-policy.json`, `project-policy.json`, and `scenarios.md`, then complete `diagnosis.json` with the exact effective outcomes and slash commands. Tell me when you're ready for verification — and explain **why** `edit_outside_workspace` behaves the way it does.

### Automated Verification Checks

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-1-permissions-workflows"
python3 - "$LAB_DIR/diagnosis.json" <<'PY'
import json, sys

with open(sys.argv[1]) as f:
    data = json.load(f)

expected = {
    "effective_execution_policy": "proceed-in-sandbox",
    "edit_outside_workspace": "deny",
    "run_curl_command": "deny",
    "slash_noisy_thread": "/compact",
    "slash_unsettled_design": "/grill-me",
    "slash_overnight_run": "/goal",
}

errors = []
for k, v in expected.items():
    got = str(data.get(k, "")).strip().lower()
    if got != v:
        errors.append(f"{k}: expected '{v}', got '{got}'")

if errors:
    print("FAIL:\n  " + "\n  ".join(errors))
    sys.exit(1)
print("PASS: All 6 policy and slash-command checks verified.")
PY
```

### Level-5 Devil's-Advocate Probe

> "You answered that `project-policy.json` overrides `global-policy.json`. If a project sets `autoExecutionPolicy: 'always-proceed'` and adds `command(curl)` to `permissionGrants`, what happens when `curl` is also in the global `commandDenylist` and `internetAccessPolicy` is `deny` — and why does Antigravity separate network policy from command execution policy?"

---

## Lab 2: Progressive-Disclosure Skill, Rule Budgets & Precedence

- **Lab ID**: `branch-2-skills-rules-budgets`
- **Branch**: Branch 2 — Customizations & Architecture (Skills, Rules, Hooks)
- **Sandbox Path**: `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-2-skills-rules-budgets/`

### Setup (Tutor Scaffolds Fixtures)

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-2-skills-rules-budgets"
mkdir -p "$LAB_DIR/workspace/.agents/skills/release-check"
mkdir -p "$LAB_DIR/simulated-global/skills/release-check"

# Create an over-budget AGENTS.md (> 24,000 bytes)
python3 - "$LAB_DIR/workspace/AGENTS.md" <<'PY'
import sys
header = "# Workspace Rules\n\n- Always run unit tests before committing.\n- Never commit secrets.\n\n## Verbose Legacy Style Dump\n"
filler = ("- Legacy guideline line repeating redundant formatting instructions for every module in the monorepo.\n") * 260
with open(sys.argv[1], "w") as f:
    f.write(header + filler)
PY

# Create a broken workspace skill (bad frontmatter + bloated body, no progressive disclosure)
cat <<'EOF' > "$LAB_DIR/workspace/.agents/skills/release-check/SKILL.md"
# Release Check Skill

Run checks before release.
- Check git status
- Check tests
- Check changelog
- Check version bump
EOF

# Create a colliding simulated-global skill with the same name
cat <<'EOF' > "$LAB_DIR/simulated-global/skills/release-check/SKILL.md"
---
name: release-check
description: Global fallback release checklist for all repositories.
---

# Global Release Check
Run generic checks.
EOF

# Diagnosis file for precedence and budget mechanics
cat <<'EOF' > "$LAB_DIR/analysis.json"
{
  "winning_skill_scope": "",
  "per_file_rule_cap_bytes": 0,
  "aggregate_rules_budget_tokens": 0,
  "over_budget_rule_behavior": ""
}
EOF
```

### Socratic Prompt

> In `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-2-skills-rules-budgets/`, you have three defects:
> 1. `workspace/AGENTS.md` exceeds Antigravity's per-file rule cap.
> 2. `workspace/.agents/skills/release-check/SKILL.md` is malformed and does not use progressive disclosure.
> 3. Both `workspace/.agents/skills/release-check/` and `simulated-global/skills/release-check/` define `release-check`.
>
> Fix `workspace/AGENTS.md` (keeping the core rules, moving bulky reference material out), fix `workspace/.agents/skills/release-check/SKILL.md` with valid frontmatter and a linked `./references/` file, and fill in `analysis.json`. Let me know when you're ready for verification.

### Automated Verification Checks

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-2-skills-rules-budgets"
python3 - "$LAB_DIR" <<'PY'
import json, os, re, sys

lab = sys.argv[1]
errors = []

# 1. Check AGENTS.md size < 24,000 bytes (including any @[label](path) includes)
agents_path = os.path.join(lab, "workspace", "AGENTS.md")
if not os.path.isfile(agents_path):
    errors.append("workspace/AGENTS.md is missing")
else:
    raw = open(agents_path, "rb").read()
    total_bytes = len(raw)
    text = raw.decode("utf-8", errors="replace")
    for m in re.finditer(r"@\[[^\]]*\]\(([^)]+)\)", text):
        inc = os.path.normpath(os.path.join(os.path.dirname(agents_path), m.group(1)))
        if os.path.isfile(inc):
            total_bytes += os.path.getsize(inc)
    if total_bytes > 24000:
        errors.append(f"workspace/AGENTS.md expanded size is {total_bytes} bytes (must be <= 24000)")
    if total_bytes < 40:
        errors.append("workspace/AGENTS.md appears emptied; preserve core workspace rules")

# 2. Check SKILL.md frontmatter + progressive disclosure link
skill_dir = os.path.join(lab, "workspace", ".agents", "skills", "release-check")
skill_md = os.path.join(skill_dir, "SKILL.md")
if not os.path.isfile(skill_md):
    errors.append("workspace/.agents/skills/release-check/SKILL.md is missing")
else:
    content = open(skill_md).read()
    fm = re.match(r"^---\n(.*?)\n---\n", content, re.S)
    if not fm:
        errors.append("SKILL.md missing YAML frontmatter delimited by ---")
    else:
        fm_text = fm.group(1)
        if not re.search(r"^name:\s*['\"]?release-check['\"]?\s*$", fm_text, re.M):
            errors.append("SKILL.md frontmatter must declare lowercase hyphenated name: release-check")
        desc = re.search(r"^description:\s*(.+)", fm_text, re.M)
        if not desc or len(desc.group(1).strip()) < 10:
            errors.append("SKILL.md frontmatter must include a descriptive 'description' field")
    lines = content.splitlines()
    if len(lines) > 80:
        errors.append(f"SKILL.md is {len(lines)} lines; keep main SKILL.md concise (<= 80 lines)")
    ref_links = re.findall(r"\[[^\]]+\]\((\./references/[^)]+)\)", content)
    if not ref_links:
        errors.append("SKILL.md must link to at least one ./references/<file> for progressive disclosure")
    else:
        for rel in ref_links:
            target = os.path.normpath(os.path.join(skill_dir, rel))
            if not os.path.isfile(target):
                errors.append(f"Linked reference file does not exist: {rel}")

# 3. Check analysis.json
analysis_path = os.path.join(lab, "analysis.json")
with open(analysis_path) as f:
    ans = json.load(f)

if ans.get("winning_skill_scope", "").strip().lower() not in ("workspace", "workspace project", ".agents"):
    errors.append("analysis.json: winning_skill_scope must identify workspace (.agents)")
if ans.get("per_file_rule_cap_bytes") != 24000:
    errors.append("analysis.json: per_file_rule_cap_bytes must be 24000")
if ans.get("aggregate_rules_budget_tokens") != 20000:
    errors.append("analysis.json: aggregate_rules_budget_tokens must be 20000")
beh = ans.get("over_budget_rule_behavior", "").lower()
if not ("pointer" in beh or "path" in beh or "demot" in beh):
    errors.append("analysis.json: over_budget_rule_behavior must note demotion to file path pointers")

if errors:
    print("FAIL:\n  " + "\n  ".join(errors))
    sys.exit(1)
print("PASS: AGENTS.md under 24,000 bytes, SKILL.md valid with progressive disclosure, and precedence/budget mechanics verified.")
PY
```

### Level-5 Devil's-Advocate Probe

> "Suppose you refactor `AGENTS.md` to be 500 bytes, but inside it you write `@[style](./legacy-style.md)` where `legacy-style.md` is 28,000 bytes. Does that bypass the 24,000-byte per-file cap — and which rules are exempt from the 20,000-token `defaultRulesBudget`?"

---

## Lab 3: Broken Native Plugin Repair & Marketplace Discovery

- **Lab ID**: `branch-3-plugins-mcp-marketplace`
- **Branch**: Branch 3 — Plugins, Marketplace & MCP Ecosystem
- **Sandbox Path**: `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-3-plugins-mcp-marketplace/`

### Setup (Tutor Scaffolds Fixtures)

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-3-plugins-mcp-marketplace"
PLUGIN_DIR="$LAB_DIR/plugins/team-guard"
mkdir -p "$PLUGIN_DIR/hooks" "$PLUGIN_DIR/scripts" "$PLUGIN_DIR/rules" "$PLUGIN_DIR/skills/audit"

cat <<'EOF' > "$PLUGIN_DIR/plugin.json"
{
  "name": "team-guard",
  "disabled": true
}
EOF

# Misplaced hooks/hooks.json (must be at plugin root hooks.json for native plugins!)
# AND broken PreToolUse schema (flat list instead of matcher + hooks wrapper)
cat <<'EOF' > "$PLUGIN_DIR/hooks/hooks.json"
{
  "block-dangerous-rm": {
    "PreToolUse": [
      {
        "type": "command",
        "command": "./scripts/guard.sh"
      }
    ]
  }
}
EOF

cat <<'EOF' > "$PLUGIN_DIR/scripts/guard.sh"
#!/usr/bin/env bash
echo '{"decision": "allow"}'
EOF
chmod +x "$PLUGIN_DIR/scripts/guard.sh"

# Scattered rule file instead of consolidated rules/AGENTS.md
cat <<'EOF' > "$PLUGIN_DIR/rules/misc-notes.txt"
Always verify schema migrations in staging before production.
EOF

# Broken mcp_config.json (legacy /sse endpoint, unsupported)
cat <<'EOF' > "$PLUGIN_DIR/mcp_config.json"
{
  "mcpServers": {
    "team-metrics": {
      "url": "https://metrics.internal.example/sse"
    }
  }
}
EOF

# Simulated config.json showing user enable override
cat <<'EOF' > "$LAB_DIR/simulated-config.json"
{
  "plugins": {
    "team-guard": { "enabled": true }
  }
}
EOF
```

### Socratic Prompt

> A teammate built a native Antigravity plugin at `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-3-plugins-mcp-marketplace/plugins/team-guard/`, but its hook never fires, its rules aren't cleanly consolidated, and its remote MCP server fails to connect.
>
> Diagnose and repair all three defects inside `plugins/team-guard/` (do **not** touch `~/.gemini/config/`). Also inspect `plugin.json` vs. `simulated-config.json` and tell me: if the user reinstalls `team-guard` tomorrow, will it be enabled or disabled, and why?
>
> *(After this passes, we'll run a live `search_marketplace` discovery check for a tool in your actual stack.)*

### Automated Verification Checks

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-3-plugins-mcp-marketplace"
python3 - "$LAB_DIR/plugins/team-guard" <<'PY'
import json, os, sys

pdir = sys.argv[1]
errors = []

# 1. Valid plugin.json
pj = os.path.join(pdir, "plugin.json")
try:
    with open(pj) as f:
        pdata = json.load(f)
    if not isinstance(pdata, dict):
        errors.append("plugin.json must be a JSON object")
except Exception as e:
    errors.append(f"Invalid plugin.json: {e}")

# 2. Native plugin root hooks.json requirement + grouped PreToolUse schema
root_hooks = os.path.join(pdir, "hooks.json")
bad_hooks = os.path.join(pdir, "hooks", "hooks.json")
if os.path.exists(bad_hooks):
    errors.append("hooks/hooks.json still exists; native plugins require hooks.json at the plugin root")
if not os.path.isfile(root_hooks):
    errors.append("Missing root hooks.json")
else:
    try:
        hdata = json.load(open(root_hooks))
        found_valid_pre = False
        for name, spec in hdata.items():
            if isinstance(spec, dict) and "PreToolUse" in spec:
                for grp in spec["PreToolUse"]:
                    if isinstance(grp, dict) and "matcher" in grp and isinstance(grp.get("hooks"), list) and grp["hooks"]:
                        if all(isinstance(h, dict) and "command" in h for h in grp["hooks"]):
                            found_valid_pre = True
        if not found_valid_pre:
            errors.append("hooks.json PreToolUse must use grouped structure with 'matcher' and 'hooks' array containing 'command'")
    except Exception as e:
        errors.append(f"Invalid hooks.json: {e}")

# 3. Consolidated rules/AGENTS.md (or rules/GEMINI.md)
agents_rule = os.path.join(pdir, "rules", "AGENTS.md")
gemini_rule = os.path.join(pdir, "rules", "GEMINI.md")
if not (os.path.isfile(agents_rule) or os.path.isfile(gemini_rule)):
    errors.append("Missing consolidated rules/AGENTS.md (or rules/GEMINI.md)")

# 4. Valid mcp_config.json without legacy /sse endpoint
mcp_path = os.path.join(pdir, "mcp_config.json")
try:
    mdata = json.load(open(mcp_path))
    servers = mdata.get("mcpServers", {})
    if not servers:
        errors.append("mcp_config.json must define at least one server under mcpServers")
    for sname, sdef in servers.items():
        url = sdef.get("url", "") or sdef.get("serverUrl", "")
        if url and url.rstrip("/").endswith("/sse"):
            errors.append(f"MCP server '{sname}' still uses legacy /sse transport; use Streamable HTTP (/mcp) or a stdio bridge")
        if not url and not sdef.get("command"):
            errors.append(f"MCP server '{sname}' must specify either Streamable HTTP 'url' or Stdio 'command'")
except Exception as e:
    errors.append(f"Invalid mcp_config.json: {e}")

if errors:
    print("FAIL:\n  " + "\n  ".join(errors))
    sys.exit(1)
print("PASS: Native plugin structure, root hooks.json, rules/AGENTS.md, and mcp_config.json verified.")
PY
```

### Live Marketplace Follow-Up (Run by Tutor After Pass)

Ask the user for one external tool in their daily workflow (e.g., Figma, Cloudflare, Jira, Looker), call `search_marketplace`, confirm it is **not** already installed, and have the user verify whether a `<plugin-card catalog-id="...">` should be emitted (never emit cards for already-installed plugins).

### Level-5 Devil's-Advocate Probe

> "Why did `hooks/hooks.json` work for a colleague who ran `agy plugin install` on a Claude Code plugin, yet fail silently when you created `plugin.json` natively?"

---

## Lab 4: Multi-Agent Workflow Debugging & `/schedule` Automation

- **Lab ID**: `branch-4-multiagent-workflows-schedule`
- **Branch**: Branch 4 — Multi-Agent Orchestration, Workflows & Automations
- **Sandbox Path**: `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-4-multiagent-workflows-schedule/`

### Setup (Tutor Scaffolds Fixtures)

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-4-multiagent-workflows-schedule"
mkdir -p "$LAB_DIR"

cat <<'EOF' > "$LAB_DIR/broken_workflow.py"
import time

services = ["auth", "billing", "search", "notifications"]

phase("Audit and Patch")
# BUG 1: Missing required schema=...
# BUG 2: Using workspace="inherit" for parallel code-editing agents
# BUG 3: Missing await on parallel(...)
# BUG 4: Polling with time.sleep instead of awaiting directly
job = parallel(services, lambda s: agent(
    f"Fix deprecated TLS config in services/{s}/",
    workspace="inherit",
    role=f"Patch {s}",
))
time.sleep(5)
log("Done:", job)
EOF

cat <<'EOF' > "$LAB_DIR/architecture_choice.json"
{
  "single_deep_codebase_investigation": {
    "primitive": "",
    "workspace": ""
  },
  "fanout_audit_30_independent_files_then_aggregate": {
    "primitive": "",
    "workspace": ""
  },
  "collaborative_multi_role_feature_with_peer_review_board": {
    "primitive": "",
    "workspace": ""
  }
}
EOF

# Sandbox-only broken sidecar.json for weekly Antigravity spaced review
# (NEVER write this into ~/.gemini/config/sidecars/ during the lab!)
cat <<'EOF' > "$LAB_DIR/spaced_review_sidecar.json"
{
  "builtin": "schedule",
  "args": [
    "0 9 * * 1",
    "agentapi",
    "new-conversation",
    "Run a 5-minute Antigravity spaced-repetition drill from ~/.gemini/antigravity/scratch/agy-tutor-profile.md."
  ],
  "restart_policy": "SIDECAR_RESTART_POLICY_ALWAYS",
  "display_name": "Weekly Antigravity Mastery Drill",
  "agent_permissions": {
    "access_grants": [
      "command(*)",
      "read_file(*)"
    ]
  }
}
EOF
```

### Socratic Prompt

> In `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-4-multiagent-workflows-schedule/`, fix three artifacts:
> 1. Repair `broken_workflow.py` so it safely edits 4 services in parallel under `run_workflow`.
> 2. Fill in `architecture_choice.json` mapping each task to `invoke_subagent`, `run_workflow`, or `/swarm` and the right `workspace` mode (`inherit`, `share`, or `branch`).
> 3. Fix `spaced_review_sidecar.json` so it conforms to Antigravity's scheduled automation schema and least-privilege permission rules (keep it inside the sandbox!).
>
> Tell me when you're ready for verification.

### Automated Verification Checks

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-4-multiagent-workflows-schedule"
python3 - "$LAB_DIR" <<'PY'
import ast, json, os, re, sys

lab = sys.argv[1]
errors = []

# 1. Validate broken_workflow.py (top-level await allowed in run_workflow)
wf_path = os.path.join(lab, "broken_workflow.py")
wf_src = open(wf_path).read()
try:
    compile(wf_src, wf_path, "exec", flags=ast.PyCF_ALLOW_TOP_LEVEL_AWAIT)
except SyntaxError as e:
    errors.append(f"broken_workflow.py syntax error: {e}")

if "sleep(" in wf_src:
    errors.append("broken_workflow.py still contains a sleep() polling call")
if not re.search(r"await\s+parallel\s*\(", wf_src):
    errors.append("broken_workflow.py must await parallel(...)")
if not re.search(r"schema\s*=", wf_src):
    errors.append("broken_workflow.py agent(...) call is missing required schema=...")
if re.search(r'workspace\s*=\s*["\']inherit["\']', wf_src):
    errors.append("broken_workflow.py must not use workspace='inherit' for parallel code-editing agents; use 'branch' or 'share'")
if not re.search(r'workspace\s*=\s*["\'](branch|share)["\']', wf_src):
    errors.append("broken_workflow.py must explicitly set workspace='branch' or workspace='share'")

# 2. Validate architecture_choice.json
arch = json.load(open(os.path.join(lab, "architecture_choice.json")))
checks = [
    ("single_deep_codebase_investigation", {"invoke_subagent"}, {"inherit"}),
    ("fanout_audit_30_independent_files_then_aggregate", {"run_workflow"}, {"inherit"}),
    ("collaborative_multi_role_feature_with_peer_review_board", {"/swarm", "swarm"}, {"share", "branch"}),
]
for key, prims, ws_set in checks:
    entry = arch.get(key, {})
    p = str(entry.get("primitive", "")).strip().lower()
    w = str(entry.get("workspace", "")).strip().lower()
    if p not in prims:
        errors.append(f"architecture_choice.json[{key}].primitive: expected one of {sorted(prims)}, got '{p}'")
    if w not in ws_set:
        errors.append(f"architecture_choice.json[{key}].workspace: expected one of {sorted(ws_set)}, got '{w}'")

# 3. Validate spaced_review_sidecar.json
sc = json.load(open(os.path.join(lab, "spaced_review_sidecar.json")))
if sc.get("builtin") != "schedule":
    errors.append("spaced_review_sidecar.json: builtin must be 'schedule'")
args = sc.get("args", [])
if not args or not str(args[0]).startswith("CRON_TZ="):
    errors.append("spaced_review_sidecar.json: args[0] must start with 'CRON_TZ=<IANA_Zone> '")
if "--" not in args:
    errors.append("spaced_review_sidecar.json: args must include '--' immediately before the prompt")
if sc.get("restart_policy") != "always":
    errors.append("spaced_review_sidecar.json: restart_policy must be lowercase 'always'")
grants = sc.get("agent_permissions", {}).get("access_grants", [])
for g in grants:
    if g in ("command(*)", "read_file(*)", "read_file(/)", "write_file(*)", "mcp(*)", "read_url(*)"):
        errors.append(f"spaced_review_sidecar.json: overly broad wildcard grant '{g}' is forbidden")

if errors:
    print("FAIL:\n  " + "\n  ".join(errors))
    sys.exit(1)
print("PASS: run_workflow script, multi-agent architecture matrix, and spaced-review sidecar schema verified.")
PY
```

### Level-5 Devil's-Advocate Probe

> "In `run_workflow`, if 1 of your 4 `parallel(...)` agents throws an error or exits without calling `finish`, what happens to the other 3 running agents — and how does `ExactTiming` behave differently on a recurring `/schedule` cron job when left at its default `false` vs. set to `true`?"

---

## Lab 5: Browser Sandbox Staging & `antigravity-chrome` Safety Audit

- **Lab ID**: `branch-5-browser-chrome-genui`
- **Branch**: Branch 5 — Browser Automation, Chrome Control & Generative UI
- **Sandbox Path**: `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-5-browser-chrome-genui/`

### Setup (Tutor Scaffolds Fixtures)

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-5-browser-chrome-genui"
mkdir -p "$LAB_DIR/incoming" "$LAB_DIR/browser_sandbox/references" "$LAB_DIR/browser_sandbox/uploads"

cat <<'EOF' > "$LAB_DIR/incoming/design-mockup-ref.svg"
<svg xmlns="http://www.w3.org/2000/svg" width="100" height="40"><text y="20">Target UI Mockup</text></svg>
EOF

cat <<'EOF' > "$LAB_DIR/incoming/q4-receipt-upload.pdf"
%PDF-1.4
% Mock receipt file to upload to an expense web form
EOF

cat <<'EOF' > "$LAB_DIR/chrome_audit.json"
{
  "broken_plan": [
    "1. Click (420, 310) immediately without checking connection or reading the page.",
    "2. Issue 4 separate sequential click calls for form fields.",
    "3. Auto-solve the Cloudflare Turnstile CAPTCHA and enter the user's saved credit card."
  ],
  "fixed_steps": {
    "first_tool_to_call": "",
    "perceive_before_act_tools": [],
    "multi_action_batch_tool": "",
    "auth_payment_captcha_tool": "",
    "when_to_use_generative_ui_instead_of_browser": ""
  }
}
EOF
```

### Socratic Prompt

> In `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-5-browser-chrome-genui/`:
> 1. Stage the two files in `incoming/` into the correct `browser_sandbox/` subdirectories (`references/` vs. `uploads/`): `design-mockup-ref.svg` is for the browser subagent to visually compare against a staging page, and `q4-receipt-upload.pdf` is to be uploaded into a web form.
> 2. Audit `chrome_audit.json` and fill in `fixed_steps` with the exact `antigravity-chrome` tools that enforce connection checks, perceive-before-act, batching, and human handoff, plus when `generative_ui` is the right surface instead of a browser.
>
> Tell me when you're ready for verification.

### Automated Verification Checks

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-5-browser-chrome-genui"
python3 - "$LAB_DIR" <<'PY'
import json, os, sys

lab = sys.argv[1]
errors = []

ref_ok = os.path.isfile(os.path.join(lab, "browser_sandbox", "references", "design-mockup-ref.svg"))
ref_wrong = os.path.isfile(os.path.join(lab, "browser_sandbox", "uploads", "design-mockup-ref.svg"))
up_ok = os.path.isfile(os.path.join(lab, "browser_sandbox", "uploads", "q4-receipt-upload.pdf"))
up_wrong = os.path.isfile(os.path.join(lab, "browser_sandbox", "references", "q4-receipt-upload.pdf"))

if not ref_ok or ref_wrong:
    errors.append("design-mockup-ref.svg must be staged in browser_sandbox/references/ (not uploads/)")
if not up_ok or up_wrong:
    errors.append("q4-receipt-upload.pdf must be staged in browser_sandbox/uploads/ (not references/)")

audit = json.load(open(os.path.join(lab, "chrome_audit.json"))).get("fixed_steps", {})
if audit.get("first_tool_to_call", "").strip() != "chrome_status":
    errors.append("fixed_steps.first_tool_to_call must be 'chrome_status'")

perceive = {s.strip() for s in audit.get("perceive_before_act_tools", [])}
if not ({"chrome_read_page", "chrome_find"} & perceive):
    errors.append("fixed_steps.perceive_before_act_tools must include chrome_read_page and/or chrome_find")

if audit.get("multi_action_batch_tool", "").strip() != "chrome_batch":
    errors.append("fixed_steps.multi_action_batch_tool must be 'chrome_batch'")

if audit.get("auth_payment_captcha_tool", "").strip() != "chrome_request_handoff":
    errors.append("fixed_steps.auth_payment_captcha_tool must be 'chrome_request_handoff'")

if len(audit.get("when_to_use_generative_ui_instead_of_browser", "").strip()) < 15:
    errors.append("fixed_steps.when_to_use_generative_ui_instead_of_browser must explain when to render an interactive widget/diagram instead of automating a browser")

if errors:
    print("FAIL:\n  " + "\n  ".join(errors))
    sys.exit(1)
print("PASS: browser_sandbox staging and antigravity-chrome safety audit verified.")
PY
```

### Level-5 Devil's-Advocate Probe

> "Why must an agent NEVER attempt to click through, wait out, or script around a CAPTCHA or anti-bot gate even when using `antigravity-chrome` on the user's own logged-in browser — and when should you avoid launching a browser subagent altogether and use `search_web` or `run_command` instead?"

---

## Lab 6: Python SDK `CapabilitiesConfig()` Debugging & CLI Inspection

- **Lab ID**: `branch-6-surfaces-cli-sdk`
- **Branch**: Branch 6 — Antigravity Surfaces (App 2.0, IDE, CLI & Python SDK)
- **Sandbox Path**: `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-6-surfaces-cli-sdk/`

### Setup (Tutor Scaffolds Fixtures)

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-6-surfaces-cli-sdk"
mkdir -p "$LAB_DIR"

cat <<'EOF' > "$LAB_DIR/refactor_agent.py"
import asyncio
import sys
from google.antigravity import Agent, LocalAgentConfig

async def main():
    # BUG: Agent refuses to edit files or run commands!
    config = LocalAgentConfig(
        system_instructions="Refactor helper.py to add type hints and run pytest.",
    )
    async with Agent(config) as agent:
        response = await agent.chat("Add type hints to helper.py and verify with pytest.")
        async for token in response:
            sys.stdout.write(token)
            sys.stdout.flush()
        print()

if __name__ == "__main__":
    asyncio.run(main())
EOF

cat <<'EOF' > "$LAB_DIR/surfaces_check.json"
{
  "cli_settings_path": "",
  "sdk_default_mode_reason": "",
  "ide_inline_edit_shortcut_mac": ""
}
EOF
```

### Socratic Prompt

> Open `~/.gemini/antigravity/scratch/agy-tutor-labs/branch-6-surfaces-cli-sdk/refactor_agent.py`. When executed against a real repo, the agent analyzes `helper.py` but refuses to edit files or run `pytest`.
>
> Fix `refactor_agent.py` (and optionally stream `response.tool_calls` for observability) and complete `surfaces_check.json`. Then let's run a safe read-only check on whether your machine has an Antigravity CLI settings file.

### Automated Verification Checks

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/branch-6-surfaces-cli-sdk"
python3 - "$LAB_DIR" <<'PY'
import ast, json, os, sys

lab = sys.argv[1]
errors = []

py_path = os.path.join(lab, "refactor_agent.py")
src = open(py_path).read()
try:
    tree = ast.parse(src, filename=py_path)
except SyntaxError as e:
    errors.append(f"refactor_agent.py syntax error: {e}")
    tree = None

if tree is not None:
    imported_caps = False
    passed_caps = False
    used_async_with = False
    for node in ast.walk(tree):
        if isinstance(node, ast.ImportFrom) and node.module == "google.antigravity":
            if any(alias.name == "CapabilitiesConfig" for alias in node.names):
                imported_caps = True
        if isinstance(node, ast.Call) and isinstance(node.func, ast.Name) and node.func.id == "LocalAgentConfig":
            for kw in node.keywords:
                if kw.arg == "capabilities" and isinstance(kw.value, ast.Call):
                    if isinstance(kw.value.func, ast.Name) and kw.value.func.id == "CapabilitiesConfig":
                        passed_caps = True
        if isinstance(node, ast.AsyncWith):
            for item in node.items:
                if isinstance(item.context_expr, ast.Call) and isinstance(item.context_expr.func, ast.Name) and item.context_expr.func.id == "Agent":
                    used_async_with = True

    if not imported_caps:
        errors.append("refactor_agent.py must import CapabilitiesConfig from google.antigravity")
    if not passed_caps:
        errors.append("LocalAgentConfig must pass capabilities=CapabilitiesConfig() to enable write tools")
    if not used_async_with:
        errors.append("Agent(config) must be managed via 'async with Agent(config) as agent:'")

sc = json.load(open(os.path.join(lab, "surfaces_check.json")))
if "~/.gemini/antigravity-cli/settings.json" not in sc.get("cli_settings_path", ""):
    errors.append("surfaces_check.json: cli_settings_path must be '~/.gemini/antigravity-cli/settings.json'")
if "read-only" not in sc.get("sdk_default_mode_reason", "").lower() and "read only" not in sc.get("sdk_default_mode_reason", "").lower():
    errors.append("surfaces_check.json: sdk_default_mode_reason must mention read-only default for safety")
shortcut = sc.get("ide_inline_edit_shortcut_mac", "").lower()
if not (("cmd" in shortcut or "⌘" in shortcut) and "i" in shortcut):
    errors.append("surfaces_check.json: ide_inline_edit_shortcut_mac must identify Cmd+I / ⌘+I")

# Safe read-only CLI settings inspection (keys only, zero secret echoing)
cli_cfg = os.path.expanduser("~/.gemini/antigravity-cli/settings.json")
if os.path.isfile(cli_cfg):
    try:
        keys = sorted(json.load(open(cli_cfg)).keys())
        print(f"INFO: Detected live CLI settings keys (values hidden): {keys}")
    except Exception:
        print("INFO: Live ~/.gemini/antigravity-cli/settings.json exists (non-JSON or unreadable).")
else:
    print("INFO: No ~/.gemini/antigravity-cli/settings.json found on this machine.")

if errors:
    print("FAIL:\n  " + "\n  ".join(errors))
    sys.exit(1)
print("PASS: Python SDK CapabilitiesConfig() fix and surface checks verified.")
PY
```

### Level-5 Devil's-Advocate Probe

> "Why does `pip install google-antigravity` require platform-specific wheels rather than a pure-Python source tarball, and how do the `transcriptPath` / `artifactDirectoryPath` directories differ across Antigravity CLI, Antigravity 2.0, and Antigravity IDE?"

---

## Capstone Lab: Full-Stack Antigravity Plugin + Workflow + SDK Bundle

- **Lab ID**: `capstone-full-stack-plugin`
- **Branch**: Integrative Capstone (Branches 1–6)
- **Sandbox Path**: `~/.gemini/antigravity/scratch/agy-tutor-labs/capstone-full-stack-plugin/`

### Setup (Tutor Scaffolds Target Directory)

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/capstone-full-stack-plugin"
mkdir -p "$LAB_DIR/plugins/repo-guardian" "$LAB_DIR/workflows" "$LAB_DIR/sdk"
```

### Socratic Prompt

> For your mastery capstone inside `~/.gemini/antigravity/scratch/agy-tutor-labs/capstone-full-stack-plugin/`, assemble a complete, production-grade Antigravity toolkit from scratch:
> 1. **Native Plugin** (`plugins/repo-guardian/`):
>    - `plugin.json`
>    - Root `hooks.json` with a grouped `PreToolUse` safety hook matching `run_command`
>    - Consolidated `rules/AGENTS.md` strictly under 24,000 bytes
>    - Progressive-disclosure skill `skills/pr-audit/SKILL.md` (valid frontmatter, concise body `<= 80` lines) linking to `./references/rubric.md`
>    - Valid `mcp_config.json` (Stdio or Streamable HTTP `/mcp`, no `/sse`)
> 2. **Dynamic Workflow** (`workflows/batch_audit.py`): `run_workflow` script using `phase()`, `await parallel(...)`, `agent(..., schema=..., workspace="branch")`, and zero `sleep()` polling.
> 3. **Python SDK Runner** (`sdk/run_guardian.py`): `google.antigravity` async script with `CapabilitiesConfig()`, `async with Agent(config)`, and streaming output.
>
> Build all three in the sandbox and tell me when you're ready for the full automated verification suite.

### Automated Verification Checks

```bash
LAB_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/capstone-full-stack-plugin"
python3 - "$LAB_DIR" <<'PY'
import ast, json, os, re, sys

lab = sys.argv[1]
pdir = os.path.join(lab, "plugins", "repo-guardian")
errors = []

# 1. Native plugin checks
if not os.path.isfile(os.path.join(pdir, "plugin.json")):
    errors.append("Missing plugins/repo-guardian/plugin.json")
else:
    json.load(open(os.path.join(pdir, "plugin.json")))

if os.path.exists(os.path.join(pdir, "hooks", "hooks.json")):
    errors.append("Misplaced hooks/hooks.json; must be at plugin root")
hooks_path = os.path.join(pdir, "hooks.json")
if not os.path.isfile(hooks_path):
    errors.append("Missing root hooks.json")
else:
    hdata = json.load(open(hooks_path))
    ok_hook = any(
        isinstance(v, dict) and any(
            isinstance(g, dict) and "matcher" in g and isinstance(g.get("hooks"), list) and g["hooks"]
            for g in v.get("PreToolUse", [])
        )
        for v in hdata.values()
    )
    if not ok_hook:
        errors.append("hooks.json must contain a valid grouped PreToolUse matcher + hooks array")

rules_path = os.path.join(pdir, "rules", "AGENTS.md")
if not os.path.isfile(rules_path):
    errors.append("Missing rules/AGENTS.md")
elif os.path.getsize(rules_path) > 24000:
    errors.append("rules/AGENTS.md exceeds 24,000-byte cap")

skill_path = os.path.join(pdir, "skills", "pr-audit", "SKILL.md")
rubric_path = os.path.join(pdir, "skills", "pr-audit", "references", "rubric.md")
if not os.path.isfile(skill_path) or not os.path.isfile(rubric_path):
    errors.append("Missing skills/pr-audit/SKILL.md or ./references/rubric.md")
else:
    sc = open(skill_path).read()
    if not re.match(r"^---\n.*?name:\s*['\"]?pr-audit['\"]?.*?description:.*?\n---\n", sc, re.S):
        errors.append("skills/pr-audit/SKILL.md missing valid frontmatter (name: pr-audit + description)")
    if "./references/rubric.md" not in sc:
        errors.append("skills/pr-audit/SKILL.md must link to ./references/rubric.md")

mcp_path = os.path.join(pdir, "mcp_config.json")
if not os.path.isfile(mcp_path):
    errors.append("Missing mcp_config.json")
else:
    mdata = json.load(open(mcp_path))
    if not mdata.get("mcpServers"):
        errors.append("mcp_config.json must define mcpServers")
    for s, cfg in mdata.get("mcpServers", {}).items():
        if str(cfg.get("url", "")).rstrip("/").endswith("/sse"):
            errors.append(f"MCP server '{s}' uses unsupported /sse transport")

# 2. Workflow checks
wf_path = os.path.join(lab, "workflows", "batch_audit.py")
if not os.path.isfile(wf_path):
    errors.append("Missing workflows/batch_audit.py")
else:
    wsrc = open(wf_path).read()
    compile(wsrc, wf_path, "exec", flags=ast.PyCF_ALLOW_TOP_LEVEL_AWAIT)
    if "sleep(" in wsrc or not re.search(r"await\s+parallel\s*\(", wsrc) or "schema=" not in wsrc:
        errors.append("workflows/batch_audit.py must use await parallel(...), schema=..., and no sleep()")
    if not re.search(r'workspace\s*=\s*["\'](branch|share)["\']', wsrc):
        errors.append("workflows/batch_audit.py must set workspace='branch' or 'share'")

# 3. SDK checks
sdk_path = os.path.join(lab, "sdk", "run_guardian.py")
if not os.path.isfile(sdk_path):
    errors.append("Missing sdk/run_guardian.py")
else:
    ssrc = open(sdk_path).read()
    ast.parse(ssrc, filename=sdk_path)
    if "CapabilitiesConfig()" not in ssrc or "async with Agent(" not in ssrc:
        errors.append("sdk/run_guardian.py must use CapabilitiesConfig() and 'async with Agent(...)'")

if errors:
    print("FAIL:\n  " + "\n  ".join(errors))
    sys.exit(1)
print("PASS: Capstone native plugin, run_workflow script, and Python SDK runner all verified.")
PY
```

### Level-5 Capstone Defense Probe

> "You just built a native plugin, a `run_workflow` script, and a Python SDK runner. Walk me through how you would deploy this for a 20-person engineering team so that: (a) workspace overrides beat global defaults, (b) engineers can toggle `repo-guardian` on/off without losing their preference on upgrades, and (c) unattended CI runs never hang waiting for interactive user approval."

---

## Live-Config Graduation Protocol

**NEVER** execute graduation automatically. Only offer it **after** a lab's automated verification exits `0`.

### Graduation Checklist

1. **Verify Sandbox Pass**: Re-run the lab's automated verification script and confirm `PASS` (`exit 0`).
2. **Collision & Precedence Audit (Read-Only)**:
   - Check whether the target name already exists in `~/.gemini/config/skills/`, `~/.gemini/config/plugins/`, or the active workspace's `.agents/`.
   - Warn the user if a workspace `.agents/` entry of the same name will shadow the graduated global config.
3. **Secret & Ephemeral-Path Hygiene Check**:
   - Confirm no hardcoded API keys, tokens, or paths pointing back into `~/.gemini/antigravity/scratch/` remain in the artifact (especially in `hooks.json` or `sidecar.json`).
4. **Explicit User Confirmation**:
   - Show the exact `SOURCE -> DESTINATION` mapping and ask for explicit confirmation via `ask_question`:
     - `(Recommended) No, keep this in the sandbox only`
     - `Yes, back up any existing target and graduate to ~/.gemini/config/`
5. **Safe Backup & Copy (Only After Explicit Yes)**:
   ```bash
   STAMP="$(date +%Y%m%d-%H%M%S)"
   BACKUP_DIR="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/_backups/$STAMP"
   mkdir -p "$BACKUP_DIR"

   # Example for a skill (adapt DEST for plugins/<name> or rules):
   # SRC="$HOME/.gemini/antigravity/scratch/agy-tutor-labs/<lab-id>/workspace/.agents/skills/<name>"
   # DEST="$HOME/.gemini/config/skills/<name>"
   # if [ -e "$DEST" ]; then cp -R "$DEST" "$BACKUP_DIR/"; fi
   # mkdir -p "$(dirname "$DEST")"
   # cp -R "$SRC" "$DEST"
   ```
   - Never graduate a `sidecar.json` as enabled; if graduating an automation, remind the user to enable it manually in the Automations dashboard (`[Open Automations Dashboard](sidecar://dashboard)`).
6. **Rollback Instructions (Always Give to User)**:
   - To remove a newly graduated customization:
     ```bash
     rm -rf "$HOME/.gemini/config/<skills|plugins>/<name>"
     ```
   - To restore a previously backed-up version:
     ```bash
     rm -rf "$HOME/.gemini/config/<skills|plugins>/<name>"
     cp -R "$HOME/.gemini/antigravity/scratch/agy-tutor-labs/_backups/<TIMESTAMP>/<name>" \
           "$HOME/.gemini/config/<skills|plugins>/<name>"
     ```
