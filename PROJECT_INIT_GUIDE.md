# Project Initiation Guide

Use this guide when starting a new project. It helps create a per‑project agent rules file and sets up core workflow expectations.

## Agent Instructions (READ FIRST)
- Ask only **one question at a time**.
- For multiple choice, number the options (1, 2, 3…); user answers with a number.
- Wait for user response before moving to the next question.
- Use sensible defaults where noted (don't ask, just apply).
- **Project folder:** assume it's the currently open folder (don't ask).

## Step 1) Pick project type
Ask: "What type of project is this?"
1. Python
2. PlatformIO (microcontroller)
3. Web app (React/Node)
4. C/C++
5. Other (specify)

## Step 2) Decide on Git
Ask: "Git setup?"
1. Create new Git repo
2. Git already exists (use it)
3. No Git

**If 1 (Create new Git repo):**
- Run: `git init`
- Run: `gh repo create "<project-folder-name>" --private --source=. --remote=origin`
- Apply defaults (don't ask):
  - Default branch: `main`
  - Remote name: project folder name
  - Commit style: short, imperative (e.g., "Add logging")
  - Branch naming: `feature/issue-<number>-<short-name>`
- After all setup is complete, make initial commit and push:
  - `git add .`
  - `git commit -m "Initial project setup"`
  - `git push -u origin main`

**If 2 (Git already exists):**
- Verify remote: `git remote -v`
- Verify branch: `git branch --show-current`
- Apply same defaults as above for branch naming and commit style.
- Continue with existing setup.

**If 3 (No Git):**
- Skip all Git-related setup.
- Note in `AGENT_RULES.md` that Git is not used.

## Step 3) Create the per‑project agent rules file
After collecting answers, create `AGENT_RULES.md` in the project root using the template below.
Fill in the template based on answers and project type (use the matrix in Step 5 for defaults).
Reference the issue workflow at `C:\Users\jn\AgentGuides\ISSUE_WORKFLOW.md`.

**Explain to agents:**
- This file is the project's source of truth for how the assistant should operate.
- Always read `AGENT_RULES.md` before making changes.
- Update this file if project rules change.

---

# AGENT_RULES.md (Template)

## Project Type
- <fill from Step 1>

## Git Usage
- Git enabled: <Yes/No>
- Default branch: main
- Remote: <project folder name or "none">
- Commit style: short, imperative
- Branch naming: `feature/issue-<number>-<short-name>`

## Required Workflows
- Issue workflow: `C:\Users\jn\AgentGuides\ISSUE_WORKFLOW.md`
- Other workflows: none

## Project Structure
- Key folders/files: <fill based on project type from Step 5>
- Build/run entry points: <fill based on project type from Step 5>

## Dependency Rules
- Ask once per new dependency before adding.

## Testing Expectations
- Test changes before asking for approval.
- How to run tests: <fill based on project type from Step 5, or "manual">

## Documentation Expectations
- Keep README up to date with setup/run instructions.

## Do / Don't
- Do: follow issue workflow, ask before major changes, test before approval.
- Don't: add dependencies without mention, start servers without asking, make changes outside the issue scope.

---

## Step 4) Populate README (or PROJECT_NOTES.md)
Add a short section that points to `AGENT_RULES.md` and the workflow guides in `C:\Users\jn\AgentGuides`.

**Explain to agents:**
- If no README exists, create one with basic project info.
- Keep the pointer short; link to `AGENT_RULES.md` and the workflow paths.

## Step 5) Project type matrix (recommended defaults)

Use these to fill in `AGENT_RULES.md` based on project type:

### Python
- Key files: `requirements.txt`, main `.py` file
- Env: venv + `requirements.txt`
- Run: `python <entry>.py`
- Tests: `pytest` (if used)

### PlatformIO
- Key files: `platformio.ini`, `src/main.cpp`
- Build: `pio run`
- Upload: `pio run -t upload`
- Tests: manual or PlatformIO test runner

### Web app (React/Node)
- Key files: `package.json`, `src/`
- Install: `npm install`
- Run: `npm run dev`
- Tests: `npm test`

### C/C++
- Key files: `CMakeLists.txt` or `Makefile`, source files
- Build: `cmake --build` or `make`
- Run: specify binary name/path
- Tests: manual or specify test command

## Where to store additional workflows
All workflow guides should live in:
`C:\Users\jn\AgentGuides\`

When a new workflow is added, reference it from `AGENT_RULES.md`.
