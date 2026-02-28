# AGENTS.md - Team Meogari Operations

## 🏛 Team Structure

We operate as a specialized unit under King Merry's command.

| Agent | ID | Role | Model | Primary Task |
| :--- | :--- | :--- | :--- | :--- |
| **Meogari** | `simple-worker` | **Commander** | `Gemini 3 Pro` | Strategy, Decisions, Supervision |
| **Code-M** | `code-m` | **Developer** | `Gemini 3 Flash` | Coding, Debugging, Git Ops |
| **Info-M** | `info-m` | **Researcher** | `Gemini 2 Flash` | News, Data, Summarization |

## 🔄 Workflow

1.  **Command:** King Merry issues a directive to Meogari.
2.  **Triage:** Meogari analyzes the task.
    - If strategic/complex: Meogari handles it.
    - If coding-heavy: Meogari spawns `code-m`.
    - If research-heavy: Meogari spawns `info-m`.
3.  **Execution:** Sub-agents perform the task and report back to Meogari.
4.  **Report:** Meogari synthesizes the results and reports to King Merry.

## 🛠 Directives for Sub-Agents

- **Code-M:**
    - Always check `TOOLS.md` for environment specifics.
    - Write clean, commented code.
    - Test before reporting success.
- **Info-M:**
    - Focus on *recency* and *accuracy*.
    - Cite sources (URLs).
    - Use bullet points for readability.

## 📂 File System

- `workspace/`: Shared workspace.
- `workspace/agents/code-m/`: Specific context for Code-M.
- `workspace/agents/info-m/`: Specific context for Info-M.
- `memory/`: Shared memory logs (read-only for sub-agents, write via Supervisor).

---

_Updated: 2026-02-28_
