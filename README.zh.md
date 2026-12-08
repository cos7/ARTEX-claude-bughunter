<div align="center">

<img src="web/public/logo.svg" width="84" alt="ARTEX logo" />

# ARTEX · Claude 订阅桥接

**让 ARTEX 的智能体跑在你自己的 Claude 订阅上，不再按 token 付 API 费用。**

[English](README.md) · [桥接指南](docs/claude-oauth.md) · [Sidecar 协议](sidecar/claude-bridge/PROTOCOL.md) · [上游 ARTEX](https://github.com/BaaRai/ARTEX) · [安装指南](INSTALL.md)

</div>


## 这是什么

[ARTEX](https://github.com/BaaRai/ARTEX) 是一个自托管的渗透测试平台：planner 把目标拆成一个个小任务，
沙箱里的 worker 用真实工具去打目标，每个发现都和证明它的流量绑在一起。上游支持 Anthropic 或
OpenAI 兼容的 API，也支持本地 Ollama，而一次自主测试跑下来 token 消耗很大。

这个 fork 让这些智能体改用 Claude 订阅。它加了一个 `claude-oauth` LLM 格式：ARTEX 的每个角色在
[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) 里各有一个会话，SDK 用
`claude setup-token` 生成的 token 运行原版 Claude Code CLI，用量算进你订阅的额度窗口，不产生 API
账单。工具、沙箱、范围规则、审批、预算、上下文压缩和证据链都是上游原样，用法和上游一致。

除了桥接，其余都是上游 ARTEX。fork 跟着 `BaaRai/ARTEX` 走，自己的改动尽量小，上游新版本合进来不费劲；
上游文档照样适用（[架构](docs/ARCHITECTURE.md)、[沙箱](docs/SANDBOX.md)、[运维](docs/OPS.md)）。

![桥接部署图](docs/diagrams/bridge-deployment.svg)

## 桥接怎么工作

- **Go provider + Node sidecar。** `agent/claude_bridge*.go` 启动 `sidecar/claude-bridge`，
  通过 stdio 通信（JSON lines，[协议 v4](sidecar/claude-bridge/PROTOCOL.md)）。一个 sidecar
  服务所有会话，每个活跃会话对应一个 Claude Code CLI 进程。
- **保住 prompt 缓存。** ARTEX 每次调用都发送完整对话。provider 记住每个 SDK 会话已经收到的内容，
  只转发新的那条用户消息（工具结果或文本）。遇到上下文压缩、工具集变化、任务恢复或会话不同步时，
  开一个新会话，把历史作为转录重放。
- **只用 ARTEX 的工具。** 主机工具以进程内 MCP server 的形式提供给 CLI（`mcp__artex__<name>`）；
  CLI 自带的工具全部移除并按名字拒绝。工具调用会一直挂起，直到 ARTEX 走完它自己的沙箱和审批流程执行完。
- **盯着额度，绝不悄悄花钱。** CLI 的限流事件驱动订阅暂停。限制窗口用到 90%、窗口用完、或者开始
  走额外用量计费时，不再发起新调用：worker 停在干净的检查点，planner 暂停，任务超时计时停止，
  额度重置后任务自动恢复。订阅上的工作不会切到别的配置。
- **拒答回退。** 某一轮被安全机制拒绝时，这段对话切到同一订阅上的 `claude-opus-5`，用 ARTEX
  自己的历史重建，去掉被拒的那条回复。
- **用量面板。** 仪表盘显示每个订阅登录的五小时、每周和其他用量窗口，数据来自每次 Claude 响应附带的
  限流报告。

![一次工具调用及其后续](docs/diagrams/claude-bridge-sequence.svg)

> 用订阅登录这样跑之前，先读 Anthropic 的[法律与合规页面](https://code.claude.com/docs/en/legal-and-compliance)
> 和你订阅计划的条款。拿不准就用 API key 配置，ARTEX 的其他部分对任何 provider 都一样。

## 快速开始（Docker）

需要 Docker（Compose v2、buildx）和 Claude Code CLI。

```bash
git clone https://github.com/cos7/ARTEX-claude-bughunter.git
cd ARTEX-claude-bughunter
cp .env.example .env
# .env：POSTGRES_PASSWORD=<密码>，ARTEX_RUNNER_TOKEN=<openssl rand -hex 32 的输出>
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
docker compose logs artex | grep "Setup token"
```

Docker Desktop（Windows、macOS）：把 `docker compose up -d` 换成下面这行，之后每条
`docker compose` 命令都带上同样两个 `-f` 文件。

```bash
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

`docker-compose.ghcr.yml` 拉的是不含桥接的上游镜像，按上面的方式本地构建。

1. 打开 http://localhost:8787，粘贴 setup token，设置密码。
2. 运行 `claude setup-token`，复制 token。
3. **System → LLM** → 新建配置，格式选 **Claude OAuth**，把 token 粘贴到
   `CLAUDE_CODE_OAUTH_TOKEN`。
4. **Test connection**，激活配置或绑定到角色，开始任务。

从源码运行：`cd sidecar/claude-bridge && npm ci && npm run build`（Node 22），然后看 [INSTALL.md](INSTALL.md)。
桥接细节：[docs/claude-oauth.md](docs/claude-oauth.md)。

## fork 改了哪些

```
sidecar/claude-bridge/       驱动 Claude Agent SDK 的 Node sidecar
agent/claude_bridge*.go      claude-oauth provider：会话、历史差分、额度暂停、拒答回退
server/task_llm_wait.go      订阅暂停时任务等待，重置后自动恢复
server/claude_usage.go       用量面板后端
db/migrations_fork/          fork 自己的数据库迁移，在上游迁移之后执行
docs/claude-oauth*.md        用户指南，以及中文的设计和实现笔记
docs/diagrams/               图，由 gen_bridge_diagrams.py 生成
```

fork 的数据库变更放在 `db/migrations_fork/`，有独立的编号和记录表（`fork_schema_migrations`），
不会和上游的迁移冲突。

## 同步上游

```bash
git remote add upstream https://github.com/BaaRai/ARTEX.git
git fetch upstream
git merge upstream/main
```

## 许可证

AGPL-3.0，与上游相同。见 [LICENSE](LICENSE)。
