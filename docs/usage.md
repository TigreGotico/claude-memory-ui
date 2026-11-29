# Usage

## Start the server

Run the `claude-memory-ui` command, then open `http://127.0.0.1:7373` in a browser. The [README](../README.md#installation--usage) shows how to install the command.

## Command-line options

The output of `claude-memory-ui --help`:

```
usage: claude-memory-ui [-h] [--host HOST] [--port PORT] [--reload]
                        [--claude-dir CLAUDE_DIR]

Claude Memory UI

options:
  -h, --help            show this help message and exit
  --host HOST           Host to bind (default: 127.0.0.1)
  --port PORT           Port to listen on (default: 7373)
  --reload              Enable auto-reload (dev mode)
  --claude-dir CLAUDE_DIR
                        Path to Claude data directory (default: ~/.claude).
                        Also reads CLAUDE_DIR env var.
```

The server has no authentication. Keep the default host `127.0.0.1` unless you add authentication in front of it.

## Data directory

The server uses these paths below the data directory:

| Path | Access |
| :--- | :--- |
| `plans/*.md` | Read, write and delete |
| `projects/<slug>/*.jsonl` | Read only (session message logs) |
| `projects/<slug>/memory/MEMORY.md` | Read and write |
| `settings.json` | Read only |

A project slug is the project path with each `/` replaced by `-`. The server decodes a slug back to a path on a best-effort basis.

## HTTP API

The UI in `static/index.html` calls these endpoints in `app.py`. A write request sends a JSON body `{"content": "<text>"}`.

| Method | Path | Result |
| :--- | :--- | :--- |
| `GET` | `/api/plans` | List of plans |
| `GET` | `/api/plans/{plan_id}` | One plan and its content |
| `PUT` | `/api/plans/{plan_id}` | Replaces the plan content |
| `DELETE` | `/api/plans/{plan_id}` | Deletes the plan |
| `GET` | `/api/projects` | List of projects |
| `GET` | `/api/projects/{slug}/memory` | Content of the project `MEMORY.md` |
| `PUT` | `/api/projects/{slug}/memory` | Replaces the project `MEMORY.md` |
| `GET` | `/api/projects/{slug}/sessions/{session_id}` | Messages of one session |
| `GET` | `/api/settings` | Content of `settings.json`, or `{}` when it is missing or not valid JSON |

An unknown plan, memory file or session gives HTTP 404.

### Example

This data directory has one plan file `plans/a.md` with the text `# Plan A`, and one project `-home-alice-myrepo` with a `MEMORY.md` that holds `- note`.

The server started with `claude-memory-ui --port 7399 --claude-dir <that directory>` returns:

```
GET /api/plans
[{"id":"a","filename":"a.md","title":"Plan A","size":9,"modified":"2026-11-29T00:45:44.332196"}]
GET /api/projects
[{"slug":"-home-alice-myrepo","path":"/home/alice/myrepo","sessions":[],"session_count":0,"has_memory":true,"memory_preview":"- note\n"}]
GET /api/settings
{}
GET /api/projects/-home-alice-myrepo/memory
{"slug":"-home-alice-myrepo","content":"- note\n"}
```
