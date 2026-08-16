# CLAUDE.md

This file provides guidance to Claude Code when working with this project.

## Project Overview

**Name:** DEM
**Location:** `/claude/github/DEM`

## Quick Start

```bash
cd /claude/github/DEM
# Add project-specific commands here
```

## Key Files

| Path | Purpose |
|------|---------|
| `README.md` | Project documentation |

---

## Project Command Center

All projects are tracked in the **Project Command Center** dashboard for unified task management.

### Access Points

| Service | URL | Purpose |
|---------|-----|---------|
| Dashboard | http://localhost:10001 | Main UI |
| API | http://localhost:8000 | REST API |
| API Docs | http://localhost:8000/docs | Swagger UI |

### Task Management

**View tasks for this project:**
```bash
# Via API
curl -s "http://localhost:8000/api/tasks?project_name=$(basename $(pwd))" | python3 -c "import sys,json; [print(f'[{t[\"priority\"]}] {t[\"title\"]}') for t in json.load(sys.stdin)['tasks']]"
```

**Create a new task:**
```bash
# Get project ID first
PROJECT_ID=$(curl -s "http://localhost:8000/api/projects" | python3 -c "import sys,json; print(next((p['id'] for p in json.load(sys.stdin)['projects'] if p['name']=='$(basename $(pwd))'), 'not-found'))")

# Create task
curl -X POST http://localhost:8000/api/tasks \
  -H "Content-Type: application/json" \
  -d "{\"title\": \"Task description\", \"project_id\": \"$PROJECT_ID\", \"priority\": \"medium\", \"status\": \"todo\"}"
```

**Quick task creation (copy-paste ready):**
```bash
# Replace TASK_TITLE and PRIORITY (low/medium/high/critical)
curl -X POST http://localhost:8000/api/tasks -H "Content-Type: application/json" \
  -d '{"title": "TASK_TITLE", "priority": "medium", "status": "todo"}'
```

### Keeping Tasks Updated

When working on this project:
1. Check existing tasks: Visit http://localhost:10001/tasks
2. Mark completed tasks done via the UI checkbox
3. Add new tasks discovered during development
4. Update task priorities as requirements change

### Scanning for New Projects

```bash
# Trigger a scan to discover new projects
curl -X POST http://localhost:8000/api/projects/scan

# Check scan results
curl -s http://localhost:8000/api/projects | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'Total projects: {d[\"total\"]}')"
```

### Project Command Center Source

Located at `/claude/github/project-command-center/` - contributes to its own task tracking.

---

## Reference Documentation

| Document | Description |
|----------|-------------|
| [LANGUAGES.md](docs/LANGUAGES.md) | Programming language selection guide |
| [DATABASE.md](docs/DATABASE.md) | Database selection guide |


---

## Task Tracking

**IMPORTANT:** Always use the TaskCreate/TaskUpdate tools for any multi-step implementation work. This provides visual progress tracking with checkboxes.

- **Before starting work:** Create tasks using `TaskCreate` to break down the work into trackable items
- **While working:** Update tasks with `TaskUpdate` - mark as `in_progress` when starting, `completed` when done
- This helps track progress and ensures nothing is forgotten


## Coding Discipline

@.claude/CODING_DISCIPLINE.md

Four rules — think before coding, simplicity first, surgical changes,
goal-driven execution. Identical across every project, so
`bootstrap.sh --sync-tooling` refreshes it. Edit it upstream in
`/github/ClaudeTemplate`, not here.

## Using the Toolset

@.claude/TOOLSET.md

How to use PCC and ProjectAssessment from a session — claim a port rather than
picking one, check decisions before re-arguing them, and load the
`cmux-orchestrate` skill before spawning agent panes. Fleet-identical and
refreshed by `--sync-tooling`; edit it upstream in `/github/ClaudeTemplate`.
