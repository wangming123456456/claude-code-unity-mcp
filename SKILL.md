---
name: unity-mcp-setup
description: Use when the user wants to control the Unity Editor from Claude Code, install or connect Unity MCP, or troubleshoot a Unity MCP connection that shows disconnected in `claude mcp list`.
triggers:
  - "Unity MCP"
  - "install Unity MCP"
  - "connect Unity to Claude"
  - "control Unity from Claude"
  - "unity 接 claude"
  - "unity接claude"
  - "操控Unity"
  - "Unity MCP 连不上"
  - "控制 Unity 编辑器"
---

# Unity MCP → Claude Code Setup

Control the Unity Editor from Claude Code (create objects, write scripts, build scenes, tweak materials, run tests, screenshots) — all through conversation.

**How it works (HTTP mode, no Python/uv needed):**

```
[Unity Editor]  ──install "MCP for Unity" plugin──▶  local HTTP server http://127.0.0.1:8080/mcp
[Claude Code]   ─────── register that URL ────────▶  connected → control Unity by chat
```

中文版见 [SKILL.zh.md](SKILL.zh.md)。

---

## When to Use

- User wants to control Unity from Claude Code
- User wants to install or connect Unity MCP
- `claude mcp list` shows UnityMCP disconnected / erroring
- New machine / reinstall needs to restore Unity MCP

## Prerequisites

| Item | Requirement |
|---|---|
| Unity Editor | 2022.3+ / 2023 / Unity 6 (tested 2022.3.62f2) |
| Claude Code CLI | `claude` command available |

> The plugin's HTTP Bridge uses Python internally, but **no manual install or PATH setup is needed**.

---

## Installation (5 steps)

### Step 1: Install the "MCP for Unity" plugin

Either:

**A. UI**: Unity menu `Window` → `Package Manager` → `+` (top-left) → `Add package from git URL...`, paste:

```
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#v10.0.0
```

**B. manifest.json**: open `Packages/manifest.json`, add to `dependencies`:

```json
"com.coplaydev.unity-mcp": "https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#v10.0.0"
```

Wait for Unity to finish compiling (progress bar gone).

### Step 2: Start the HTTP Bridge (most critical)

Unity menu `Tools` → `MCP For Unity`, find **Bridge / HTTP Server**, click **Start**, listening on port `8080`.

Verify the port is up:

```
curl http://127.0.0.1:8080/mcp
```

> ⚠️ **Unity Editor must stay open and the Bridge must stay running.** This is the #1 cause of "can't connect".

### Step 3: Register MCP in Claude Code

```
claude mcp add --scope user --transport http UnityMCP http://127.0.0.1:8080/mcp
```

Equivalent manual config (`mcpServers` in `~/.claude.json`):

```json
"UnityMCP": {
  "type": "http",
  "url": "http://127.0.0.1:8080/mcp"
}
```

### Step 4: Verify

```
claude mcp list
```

Success looks like:

```
UnityMCP: http://127.0.0.1:8080/mcp (HTTP) - ✔ Connected
```

### Step 5: Restart the Claude Code session

Newly added MCP tools load only after a session restart (`/exit` and re-enter).

---

## Quick smoke test

Ask Claude to do a minimal operation, e.g.:
- "Create a Cube in the scene"
- "List the current scene hierarchy"

If it executes, everything is wired up.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| UnityMCP not Connected | Unity closed / Bridge not running | Open Unity → start Bridge → re-run `claude mcp list` |
| Tools don't show up | Session not restarted | `/exit` and re-enter |
| Port 8080 unreachable / taken | Another app on 8080 | Change port in plugin, update the registration URL |
| Multiple Unity instances | Server can't tell which to use | Ask AI to use `set_active_instance` |
| Script edit errors | Didn't check compile result | Ask AI to use `read_console` |

---

## Common mistakes (beginners hit these)

1. **Install the plugin via git URL** (not Unity Registry) — the most common wrong turn.
2. **No uv/uvx, no Python PATH setup** — HTTP mode handles it internally.
3. **Restart the session after adding** or the tools never load.
4. **Unity must be open + Bridge running** or it will never connect.

---

## Usage tips (for the AI taking over)

1. **Read before you modify**: read resources (`editor_state` / `project_info` / `instances`) first, then use tools.
2. **Check compile after script edits**: use `read_console` before continuing.
3. **Path conventions**: paths relative to project `Assets/`, forward slashes `/`.
4. **Minimal scene**: new scenes need a Camera + Directional Light.
5. **Restart after tool changes**: reload session after swapping tool sets / reinstalling.

---

## Quick reconnect (already installed, just dropped)

```
1. Open Unity → start MCP Bridge (confirm 8080 listening)
2. claude mcp list        # should show ✔ Connected
3. /exit to reload        # load Unity tools
```

---

## Reference values (non-universal, swap as needed)

- Plugin source: `https://github.com/CoplayDev/unity-mcp.git` (package `com.coplaydev.unity-mcp`)
- Server URL: `http://127.0.0.1:8080/mcp`
- Register command: `claude mcp add --scope user --transport http UnityMCP http://127.0.0.1:8080/mcp`
