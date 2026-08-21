# unity-mcp-setup

把 Unity 编辑器通过 MCP 接入 Claude Code 的安装与排错指南（skill）。装好后即可用对话操控 Unity：建物体、写脚本、搭场景、调材质、跑测试、截图。

## 这是什么

一个 Claude Code **skill**，让任何 Claude 实例一眼看懂「如何把 Unity 接到 Claude Code」并照着装成功。HTTP 模式，无需 Python/uv。

## 如何安装这个 skill

任选其一：

**方式 A — 直接放进 skills 目录**

把本仓库克隆/拷贝到 Claude Code 的 skills 目录：

```bash
# 项目级（仅当前项目生效）
git clone https://github.com/wangming123456456/claude-code-unity-mcp.git .claude/skills/unity-mcp-setup

# 或用户级（全局生效）
git clone https://github.com/wangming123456456/claude-code-unity-mcp.git ~/.claude/skills/unity-mcp-setup
```

**方式 B — 用 skills CLI**（若装了 `npx skills`）

```bash
npx skills add wangming123456456/claude-code-unity-mcp
```

装好后，对 Claude 说「帮我接 Unity MCP」或「Unity MCP 连不上」，它会自动加载本 skill 并带你走完安装。

## 安装后的完整流程（速览）

1. Unity 装插件 `MCP for Unity`（git URL）
2. 启动 HTTP Bridge（8080）
3. `claude mcp add --scope user --transport http UnityMCP http://127.0.0.1:8080/mcp`
4. `claude mcp list` 看到 ✔ Connected
5. 重启会话

详见 [SKILL.md](SKILL.md)。

## 环境说明

- 实测：Unity 2022.3.62f2 + Windows 11 + Claude Code CLI
- 插件源：<https://github.com/CoplayDev/unity-mcp.git>
