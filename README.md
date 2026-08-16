# claude-context

终端版 **Claude Code 上下文监控器**。一条命令，实时查看当前会话的 context 使用率、token 用量、大文件与优化建议。

> 零依赖，只用 Node 内置模块，直接读取 Claude Code 本地数据（`~/.claude`）。
>
> **前置依赖**：运行时需要 Node.js（`node` 在 PATH 中）。Homebrew 不强制安装 node，请自行确保本机已有。

## ✨ 功能

- 显示当前会话的 context 使用率（百分比 + 进度条）、当前/最大 token、输入/输出 token、消息数、运行时长
- 按使用率分级告警（🟢 正常 / 🟡 偏高 / 🔴 即将耗尽 / ⚠️ 建议新 Session）
- 列出占用 token 较多的大文件
- 规则化优化建议（建议 `/compact`、新建 Session 等）
- `sessions` 子命令列出当前目录下所有会话
- `--json` 输出机器可读 JSON

## 🚀 安装

### 方式一：Homebrew（推荐）

```bash
brew tap harries233/homebrew-context
brew install claude-context
```

安装后即可使用：

```bash
claude-context
```

> 首次发布前，需要先在 GitHub 建 `homebrew-context` tap 仓库并把本目录的 `Formula/claude-context.rb` 放进去，再给 `claude-context-cli` 打 release tag（见下文「发布到 Homebrew」）。

### 方式二：本地快速体验（无需 GitHub）

```bash
# 直接软链到 PATH
ln -s "$PWD/bin/claude-context" /opt/homebrew/bin/claude-context

# 或临时放到 PATH 里
export PATH="$PWD/bin:$PATH"
```

### 方式三：直接跑

```bash
node bin/claude-context
```

## 📖 用法

```bash
claude-context                  # 显示当前会话的上下文用量
claude-context sessions         # 列出当前目录下的所有会话
claude-context --json           # JSON 输出
claude-context --max-tokens 128000   # 覆盖模型 context 容量
claude-context --dir /path/to/.claude # 覆盖数据目录
claude-context --cwd /path/to/project # 指定工作目录
claude-context --no-color       # 关闭彩色输出
claude-context --help           # 帮助
```

## 🔌 数据来源

与 VS Code 插件一致：

| 数据 | 位置 |
| --- | --- |
| 运行中的 Session | `~/.claude/sessions/*.json` |
| 对话记录（含 token 用量） | `~/.claude/projects/<hash(cwd)>/<sessionId>.jsonl` |

**Context 使用率** = 最近一次 assistant 消息的 `input_tokens + cache_creation_input_tokens + cache_read_input_tokens` ÷ 模型最大 context 容量。

## 📦 发布到 Homebrew

1. 建 tap 仓库 `harries233/homebrew-context`（GitHub 上空仓库即可）。
2. 把 `Formula/claude-context.rb` 复制进去，提交推送。
3. 给本仓库打 tag 并发布 release：

   ```bash
   git tag v0.1.0 && git push origin v0.1.0
   ```

4. 算出 tarball 的 sha256 并填进 formula：

   ```bash
   curl -sL https://github.com/harries233/claude-context-cli/archive/refs/tags/v0.1.0.tar.gz | shasum -a 256
   ```

5. 用户即可 `brew tap harries233/homebrew-context && brew install claude-context`。
