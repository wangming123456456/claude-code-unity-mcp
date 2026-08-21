# unity-mcp-setup

[![GitHub stars](https://img.shields.io/github/stars/wangming123456456/claude-code-unity-mcp?style=flat-square)](https://github.com/wangming123456456/claude-code-unity-mcp/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Claude Code **skill** for connecting the Unity Editor to Claude Code via MCP — install + troubleshooting, written so any Claude instance can read it and install it successfully. HTTP mode, no Python/uv needed.

[中文说明](README.zh.md) · [中文 SKILL](SKILL.zh.md)

## What this is

Once installed, you can control Unity by conversation: create objects, write scripts, build scenes, tweak materials, run tests, take screenshots.

## Install this skill

Either:

**A. Clone into the skills directory**

```bash
# project-level (current project only)
git clone https://github.com/wangming123456456/claude-code-unity-mcp.git .claude/skills/unity-mcp-setup

# or user-level (global)
git clone https://github.com/wangming123456456/claude-code-unity-mcp.git ~/.claude/skills/unity-mcp-setup
```

**B. Via the skills CLI** (if `npx skills` is installed)

```bash
npx skills add wangming123456456/claude-code-unity-mcp
```

Once installed, tell Claude "connect Unity MCP" or "Unity MCP won't connect" — it will load this skill and walk you through the setup.

## The full flow at a glance

1. Install the `MCP for Unity` plugin (git URL)
2. Start the HTTP Bridge (8080)
3. `claude mcp add --scope user --transport http UnityMCP http://127.0.0.1:8080/mcp`
4. `claude mcp list` shows ✔ Connected
5. Restart the session

See [SKILL.md](SKILL.md) for details.

## Environment

- Tested: Unity 2022.3.62f2 + Windows 11 + Claude Code CLI
- Plugin source: <https://github.com/CoplayDev/unity-mcp.git>
