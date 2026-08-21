---
name: unity-mcp-setup
description: Use when the user wants to control the Unity Editor from Claude Code, install or connect Unity MCP, or troubleshoot a Unity MCP connection that shows disconnected in `claude mcp list`.
triggers:
  - "Unity MCP"
  - "unity 接 claude"
  - "unity接claude"
  - "操控Unity"
  - "Unity MCP 连不上"
  - "install Unity MCP"
  - "控制 Unity 编辑器"
---

# Unity MCP 接入 Claude Code

让 Claude Code 直接操控 Unity 编辑器（建物体、写脚本、搭场景、调材质、跑测试、截图），全部通过对话完成。

**连接原理（HTTP 模式，无需装 Python/uv）：**

```
[Unity 编辑器]  ──装插件「MCP for Unity」──▶  本地 HTTP 服务 http://127.0.0.1:8080/mcp
[Claude Code]   ──────── 注册这个地址 ─────▶  连上即可对话操控 Unity
```

---

## 何时使用

- 用户想让 Claude 操控 Unity / 用对话建场景、写脚本
- 用户要安装或连接 Unity MCP
- `claude mcp list` 里 UnityMCP 显示未连接（disconnected / 报错）
- 新机器 / 重装后要恢复 Unity MCP

## 前置条件

| 项 | 要求 |
|---|---|
| Unity 编辑器 | 2022.3+ / 2023 / Unity 6 均可（实测 2022.3.62f2） |
| Claude Code CLI | `claude` 命令可用 |

> 插件的 HTTP Bridge 内部依赖 Python，但**无需手动安装或配 PATH**，插件自己处理。

---

## 安装步骤（5 步，照着做）

### 第 1 步：Unity 装插件「MCP for Unity」

两种方式任选：

**A. 图形界面**：Unity 菜单 `Window` → `Package Manager` → 左上 `+` → `Add package from git URL...`，粘贴：

```
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#v10.0.0
```

**B. 改 manifest.json**：打开 `Packages/manifest.json`，在 `dependencies` 加一行：

```json
"com.coplaydev.unity-mcp": "https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#v10.0.0"
```

等 Unity 编译完成（右下角进度条消失）再继续。

### 第 2 步：启动 HTTP Bridge（最关键）

Unity 菜单 `Tools` → `MCP For Unity`，找到 **Bridge / HTTP Server**，点 **Start**，监听 `8080` 端口。

验证端口已通：
```
curl http://127.0.0.1:8080/mcp
```

> ⚠️ **Unity 编辑器必须保持打开、Bridge 保持运行**，Claude 才连得上。这是「连不上」的第一原因。

### 第 3 步：Claude Code 注册 MCP

```
claude mcp add --scope user --transport http UnityMCP http://127.0.0.1:8080/mcp
```

等价手写配置（`~/.claude.json` 的 `mcpServers`）：
```json
"UnityMCP": {
  "type": "http",
  "url": "http://127.0.0.1:8080/mcp"
}
```

### 第 4 步：验证

```
claude mcp list
```

看到即成功：
```
UnityMCP: http://127.0.0.1:8080/mcp (HTTP) - ✔ Connected
```

### 第 5 步：重启 Claude Code 会话

新加的 MCP 工具**必须重启会话才加载**（`/exit` 重进，或关掉重开）。

---

## 快速验证能用

让 Claude 做最小操作，任选：
- 「在场景里创建一个 Cube」
- 「列出当前场景的层级结构」

能执行即全通。

---

## 排错表

| 现象 | 原因 | 解决 |
|---|---|---|
| UnityMCP 没 Connected | Unity 没开 / Bridge 没启动 | 开 Unity → 启 Bridge → 再 `claude mcp list` |
| 加完工具看不到 | 没重启会话 | `/exit` 重进 |
| 8080 连不上 / 被占 | 别的程序占了 8080 | 插件里改端口，同步改注册 URL |
| 多个 Unity 实例 | 服务端分不清连谁 | 让 AI 用 `set_active_instance` 选实例 |
| 脚本改完报错 | 没查编译结果 | 让 AI 用 `read_console` 查编译错误 |

---

## 关键坑（新手必踩）

1. **插件要用 git URL 装**（不是搜 Unity Registry）——最易装错的一步。
2. **HTTP 模式不用装 uv/uvx，不用配 Python PATH**。
3. **加完必须重启会话**才加载工具。
4. **Unity 必须开着 + Bridge 运行**，否则永远连不上。

---

## 日常使用要点（给接手的 AI）

1. **先读后改**：先读资源（`editor_state` / `project_info` / `instances`）了解状态，再用工具改引擎。
2. **改脚本必查错**：创建/修改脚本后，用 `read_console` 确认无编译错误再继续。
3. **路径约定**：路径相对项目 `Assets/`，用正斜杠 `/`。
4. **场景最小化**：新建场景记得加 Camera + Directional Light。
5. **改工具要重启**：换工具集 / 重装插件后重启会话才生效。

---

## 快速重连（已装过，只断了）

```
1. 开 Unity → 启动 MCP Bridge（确认 8080 监听）
2. claude mcp list        # 应显示 ✔ Connected
3. /exit 重进会话          # 加载 Unity 工具
```

---

## 参考参数（非通用，按需替换）

- 插件源：`https://github.com/CoplayDev/unity-mcp.git`（包 `com.coplaydev.unity-mcp`）
- 服务地址：`http://127.0.0.1:8080/mcp`
- 注册命令：`claude mcp add --scope user --transport http UnityMCP http://127.0.0.1:8080/mcp`
