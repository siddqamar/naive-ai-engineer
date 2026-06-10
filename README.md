# Vibe-Architect Subagent

`vibe_architect` is a general-purpose AI subagent designed to clean up, restructure, and maintain web codebases built using the "Vibe Coding" style (where monolithic scripts or unstructured directories often emerge). It specializes in migrating codebases to a clean, professional, and scalable **split-frontend/backend** architecture.

---

## Folder Structure

```
vibe_architect/
├── agent.json          # Machine-readable custom subagent definition
├── project_spec.yaml   # Canonical project specification schema example
└── README.md           # This guide
```

---

## Core Capabilities

1. **Architecture Audit**: Scans workspace directories to find misplaced frontend assets, monolithic backend files (e.g. monolithic `main.py`), and config formats.
2. **Structural Segregation**: Automates partitioning of codebases into `frontend/` (Next.js, UI widgets, CSS) and `backend/` (FastAPI, business logic, endpoints) layers.
3. **Spec Alignment**: Enforces or updates a standard `project_spec.yaml` manifest that defines services, dependencies, execution commands, and entry points.
4. **Auto-Repair**: Safely updates imports, generates missing configurations, merges `.gitignore` files, and cleans up legacy/duplicate directory segments.

---

## How to Install into your Codex App

To make the `vibe_architect` subagent available globally in your conversation or agent context:

1. **Option A: Registry Registration (Direct Declaration)**
   Use the `define_subagent` tool in your agent console with the parameters matching `agent.json`:
   - **Name**: `vibe_architect`
   - **Description**: Copy description from `agent.json`
   - **System Prompt**: Copy content of `systemPromptSections` in `agent.json`
   - Equip it with: `run_command`, `write_to_file`, `replace_file_content`, `list_dir`, `view_file` (enable write tools).

2. **Option B: Copying files**
   Simply place the `vibe_architect` folder inside your app data folder or agent cache under `.agents/agents/vibe_architect/` (e.g. `C:\Users\Qamar\.gemini\antigravity\brain\<conversation-id>\.agents\agents\vibe_architect\`). The client workspace will automatically load it.

---

## How to Invoke

In any developer conversation, you can ask your main agent to run `vibe_architect` by invoking it as a subagent:

```json
{
  "TypeName": "vibe_architect",
  "Role": "Codebase Architect",
  "Prompt": "Review this repository layout, move any UI elements into a frontend/ folder and Python FastAPI endpoints into a backend/ folder, update imports, and generate the project_spec.yaml."
}
```

The subagent will run asynchronously in the background, clean the files, produce a detailed `architecture_report.md` in your artifact outputs, and return its status once complete.
