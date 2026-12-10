# Codex / Claude 快捷指令速查表

一个静态 HTML 速查表，用来快速查询 Codex 和 Claude / Claude Code 的斜杠命令、键盘快捷键和常用入口。

在线访问：

https://shangtianqiang.github.io/codex-claude-shortcuts/

## 截图

**Codex 全部命令（浅色）**：分区色块 + 高密度排版，点击一行展开说明、注意事项和官方来源。

![Codex 全部命令，浅色主题，展开了 /agents 的详情](docs/screenshots/codex-light.png)

**Claude 全部命令（深色）**：默认跟随系统深浅色，也可手动切换。

![Claude 全部命令，深色主题，展开了 /btw 的详情](docs/screenshots/claude-dark.png)

**快捷键 + macOS 视图**：切到 macOS 后键帽直接显示 Cmd / Option 写法，展开后对照 Windows 写法。

![Claude 键盘快捷键，macOS 视图](docs/screenshots/keyboard-mac.png)

**只看本次更新**：一键筛出相对上一版新增和变更的条目。

![只看本次更新筛选](docs/screenshots/only-updated.png)

**手机竖屏**：单列排版，复制按钮常驻。

<img src="docs/screenshots/mobile.png" alt="手机竖屏视图" width="320">

## 功能

- Codex / Claude 产品切换
- 全部 / 斜杠命令 / 键盘快捷键 / 链接入口筛选
- 中文、英文、快捷键、别名搜索（`/` 或 `Ctrl+K` 聚焦，`Esc` 清空）
- 点击任意一行展开说明、注意事项和官方来源；悬停可一键复制命令
- Windows / macOS 切换（自动识别系统），快捷键以键帽样式显示
- “新增 / 变更”标记，可只看本次更新
- 浅色 / 深色主题（默认跟随系统）
- 筛选状态写入 URL，可直接分享链接

## 维护

所有数据都在 `index.html` 的 `catalog` 对象中，每条记录格式：

```js
r(command, 中文标题, 适用范围, type, 中文说明, [注意事项], macOS写法, 来源, { status, limit })
```

- `type`：`slash` / `keyboard` / `link`
- macOS 写法与 Windows 相同时留空 `""`
- `status`：`"new"` 或 `"changed"`（可用 `NEW` / `CHG` 常量）；下次大版本更新时清掉旧标记
- `limit`：平台、账号或“已移除”等限定说明

## 官方来源

- OpenAI Codex CLI commands & shortcuts（learn.chatgpt.com）
- OpenAI Codex App commands and shortcuts
- Anthropic Claude Code commands
- Anthropic Claude Code interactive shortcuts
- Anthropic Claude Desktop Code tab shortcuts
