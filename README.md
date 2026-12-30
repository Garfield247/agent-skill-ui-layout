# agent-skill-ui-layout

> 📐 中后台管理端与高密度工作台 UI 排版防返工规范 Agent Skill。治理弹窗定高与唯一滚动域、表格列宽与筛选栏防压盖、信息密度与首屏锁定、容器语义纯净、统一控件体系及文案去噪。

## 🌟 核心特性 (Features)

- **弹窗定高稳态与唯一滚动容器**：固定异步列表/详情弹窗高度防止窗口跳动，锁定 `Header / Filter / Footer` 不滚、仅 Body 挂载 `flex-1 min-h-0 overflow-y-auto`，根治矮屏双滚动条与宽表横向溢出。
- **筛选栏防压盖与表格主次配比**：`flex-wrap` + 双时间范围独立宽度防重叠；主识别列占余宽与主字重，ID/时间/状态 `whitespace-nowrap shrink-0` 固定宽度，辅助列降级为 `12px` 灰字。
- **信息密度、首屏锁定与去噪**：同面板统一边框与背景阶梯，长辅助信息折叠让位于核心操作区，消除重复归属前缀与冗余角标。
- **容器语义边界与统一控件**：禁止非文本媒体/状态提示外包聊天气泡；统一主站矢量图标库与组件库控件（禁用 Emoji 图标与原生 `<input type="date">`）；删光说明书式废话长句。

## 📦 安装与多 Agent 使用指南 (Installation & Multi-Agent Usage)

### 1. Google Antigravity / Gemini Code Assist
```bash
git clone git@github.com:Garfield247/agent-skill-ui-layout.git ~/.gemini/config/skills/ui-layout
```

### 2. Anthropic Claude / Cursor / Codex
```bash
git clone git@github.com:Garfield247/agent-skill-ui-layout.git ~/.claude/skills/ui-layout
# 或接入项目工作区
git clone git@github.com:Garfield247/agent-skill-ui-layout.git .agents/skills/ui-layout
```

## 📄 开源协议 (License)
本项目采用 [MIT License](LICENSE) 授权。
