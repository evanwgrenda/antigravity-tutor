# Antigravity Tutor (`antigravity-tutor`)

A native Google Antigravity plugin that provides a structured, hands-on Socratic tutor for mastering Antigravity itself — from daily workflows and permission models to customizations, plugins, MCP servers, multi-agent orchestration, browser automation, generative UI, and the Antigravity CLI/IDE/Python SDK.

## What This Plugin Provides

- **`antigravity-tutor` skill** (`skills/antigravity-tutor/SKILL.md`): A self-contained Socratic tutoring workflow using strict one-question-at-a-time coaching, diagnostic placement, persistent learner progress, live Markdown Artifact skill maps, and interactive visualizers.
- **Modular Reference Pack** (`skills/antigravity-tutor/references/`):
  - `curriculum.md` — 6-branch mastery tree (Levels 0–5), diagnostic probes, and adversarial Level-5 checks.
  - `harness_playbook.md` — Operational playbook for persistent learner profiles (`~/.gemini/antigravity/scratch/agy-tutor-profile.md`), live Mermaid Skill Map artifacts, read-only environment reconnaissance, `ask_question`, `generative_ui`, `update_steps`, Marketplace `<plugin-card>` recommendations, `/schedule` spaced review, and live `antigravity.google/docs/*.md` grounding.
  - `labs.md` — Hands-on, verifiable sandbox labs for all 6 branches plus an integrative capstone, isolated under `~/.gemini/antigravity/scratch/agy-tutor-labs/` with an explicit graduation protocol before touching live `~/.gemini/config/`.

## Triggering the Tutor

Start a tutoring session with any explicit learning request, for example:

- `"teach me antigravity"`
- `"tutor me on antigravity"`
- `"master antigravity"`
- `"quiz me on agy"`
- `"drill me on antigravity"`
- `"help me learn antigravity"`

> **Note:** One-off factual questions (such as `"how do hooks work in Antigravity?"`) are answered directly without launching a full tutoring session.

## Enabling, Disabling, and Managing

Native plugins placed under `~/.gemini/config/plugins/` are **enabled by default** and take effect automatically on the next turn.

- **In the Antigravity UI:** Open the plugin's Customizations page via `[antigravity-tutor](customization://antigravity-tutor)` (or **Settings → Customizations → Plugins**) to toggle it on/off or uninstall it live without restarting.
- **Via the Antigravity CLI:**
  ```bash
  agy plugin disable antigravity-tutor
  agy plugin enable antigravity-tutor
  ```
- User enable/disable state is persisted in `~/.gemini/config/config.json` under `plugins.antigravity-tutor.enabled` (managed by Antigravity — avoid hand-editing `config.json`).

## Directory Layout

```text
antigravity-tutor/
├── plugin.json                              # Native plugin manifest
├── README.md                                # User-facing documentation (not loaded by the agent)
└── skills/
    └── antigravity-tutor/
        ├── SKILL.md                         # Core Socratic tutor instructions
        └── references/
            ├── curriculum.md                # 6-branch curriculum tree & mastery rubrics
            ├── harness_playbook.md          # Profile, artifact, tool, & spaced-review procedures
            └── labs.md                      # Verifiable sandbox labs & graduation protocol
```

## Safety & Design Notes

- **Sandbox Isolation:** All hands-on configuration labs are scaffolded and verified inside `~/.gemini/antigravity/scratch/agy-tutor-labs/` and never modify `~/.gemini/config/` unless a lab passes verification and you explicitly confirm graduation.
- **Learner Profile:** Progress is stored locally in `~/.gemini/antigravity/scratch/agy-tutor-profile.md` (no secrets or credentials are ever read or recorded).
- **No Global `hooks.json`:** This plugin intentionally omits a root `hooks.json`. Antigravity `PreToolUse` hooks run synchronously on every matching tool call across all conversations without a reliable signal distinguishing a tutor lab from normal user edits to `~/.gemini/config/`. Omitting `hooks.json` guarantees zero false positives and zero per-tool latency overhead outside tutoring sessions.

## Sharing This Plugin

To share with teammates, distribute the entire `antigravity-tutor/` directory. Teammates can drop it into their global `~/.gemini/config/plugins/antigravity-tutor/` directory or a workspace `.agents/plugins/antigravity-tutor/` directory.
