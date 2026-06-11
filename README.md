# Chat history skill

<p align="center">
  <b><a href="#中文">[ 中文</a></b> | <b><a href="#english">English ]</a></b>
</p>

让 Claude Code / Codex 读取自己的历史聊天记录 —— 列出会话、按时间查找、关键词搜索、局部读取，跨新会话无缝续命。

A skill that lets Claude Code / Codex read their own past conversations — list, search by time or keyword, and read sessions partially, so you can seamlessly continue work in a fresh session.

---

## 中文

### 快速开始

把这句话发给你的 Claude Code 或 Codex：

```
帮我安装这个 skill：https://github.com/fengerwoo/chat-history-skill
```

装好后，直接用自然语言就行：

- **"继续我上个会话的任务"**
- **"看下我最近都聊了什么"**
- **"找一下上周关于数据库优化的那次对话"**
- **"把上个会话的结论总结一下"**

### 为什么需要它

**1. 大任务防"上下文雪崩"**

做大任务时，一个会话越聊越长，每轮都拖着全部历史，上下文窗口被撑爆，模型越来越笨、越来越贵。有了这个 skill，随时开一个全新会话，说一句"继续上个会话的任务"，agent 自己去读上次聊到哪了——轻装上阵，无缝接续。

**2. 管理和分析自己的会话**

聊过的内容散落在 `~/.claude` 和 `~/.codex` 的 JSONL 文件里，肉眼根本没法翻。现在可以让 agent 帮你列出所有会话、按项目/时间筛选、全文搜索关键词，甚至分析你的提问习惯。

### 功能

| 能力 | 说明 |
|---|---|
| 列出会话 | 按项目、时间段筛选，Claude Code 和 Codex 的记录统一展示 |
| 读取会话 | 支持只读前 N 条、后 N 条、第 A~B 条、只看某一方发言，大会话不爆上下文 |
| 搜索 | 关键词秒搜提问索引，也可全文搜索会话内容 |
| 上个会话 | 自动定位当前项目的上一个会话（智能跳过正在进行中的会话） |

### 手动安装

```bash
git clone https://github.com/fengerwoo/chat-history-skill.git

# Claude Code
cp -r chat-history-skill ~/.claude/skills/chat-history

# Codex（支持 SKILL.md 格式的版本）
cp -r chat-history-skill ~/.codex/skills/chat-history
```

零依赖：只需要 Node.js（装了 Claude Code / Codex 命令行的机器一定有），无需 npm install，macOS / Linux / Windows 通用。

### 直接当命令行工具用

不通过 agent 也能直接跑：

```bash
node scripts/chat_history.js list --cwd --limit 10        # 当前项目最近 10 个会话
node scripts/chat_history.js search "读写分离"             # 关键词搜索
node scripts/chat_history.js show <会话id前缀> --tail 10   # 看某会话最后 10 条
node scripts/chat_history.js last                          # 上一个会话聊了什么
node scripts/chat_history.js --help                        # 完整用法
```

---

## English

### Quick Start

Send this to your Claude Code or Codex:

```
Install this skill for me: https://github.com/fengerwoo/chat-history-skill
```

Then just talk naturally:

- **"Continue the task from my last session"**
- **"What have I been chatting about recently?"**
- **"Find that conversation about database optimization from last week"**
- **"Summarize the conclusions from my previous session"**

### Why you need it

**1. Avoid context-window meltdown on big tasks**

On a long task, a single session keeps dragging its entire history into every turn — the context window blows up, the model gets dumber and more expensive. With this skill, just open a fresh session and say "continue my last session": the agent reads where things left off and picks up seamlessly, with a clean context.

**2. Manage and analyze your own sessions**

Your conversations are scattered across JSONL files under `~/.claude` and `~/.codex` — impossible to browse by hand. Now the agent can list all sessions, filter by project or time range, full-text search keywords, or even analyze your prompting habits.

### Features

| Capability | Details |
|---|---|
| List sessions | Filter by project and time range; Claude Code and Codex history unified in one view |
| Partial reading | Read only the first/last N messages, a range A:B, or one side of the conversation — large sessions won't blow your context |
| Search | Instant keyword search over the prompt index, or full-text search across session content |
| Last session | Auto-locates the previous session of the current project (smartly skips the one still in progress) |

### Manual Install

```bash
git clone https://github.com/fengerwoo/chat-history-skill.git

# Claude Code
cp -r chat-history-skill ~/.claude/skills/chat-history

# Codex (versions supporting the SKILL.md format)
cp -r chat-history-skill ~/.codex/skills/chat-history
```

Zero dependencies: only Node.js is required (any machine running the Claude Code / Codex CLI already has it). No `npm install`. Works on macOS / Linux / Windows.

### Use as a standalone CLI

Works without an agent too:

```bash
node scripts/chat_history.js list --cwd --limit 10        # last 10 sessions of current project
node scripts/chat_history.js search "replication"         # keyword search
node scripts/chat_history.js show <session-id-prefix> --tail 10
node scripts/chat_history.js last                          # what the previous session was about
node scripts/chat_history.js --help                        # full usage
```

## License

MIT
