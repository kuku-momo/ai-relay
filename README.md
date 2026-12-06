# AI 中转站 · API 中转站接入文档

一个 `base_url` + 一个 API Key，把 Claude Code、Codex、OpenAI 兼容客户端统一接到同一个中转端点。
支持 OpenAI 协议（`/v1/chat/completions`、`/v1/models`）与 Anthropic 协议（`/v1/messages`）两种请求形状。

## 文档

- [AI 中转站选型与接入总览](https://kuku-momo.github.io/ai-relay/) —— 中转站在替你做什么、选型该问的四个问题、四步跑通
- [base_url / Key / model 配置](https://kuku-momo.github.io/ai-relay/setup/) —— 三个字段填错分别报什么错，OpenAI 与 Anthropic 两套约定
- [Claude Code 接入](https://kuku-momo.github.io/ai-relay/claude-code/) —— `ANTHROPIC_BASE_URL` 与 `ANTHROPIC_AUTH_TOKEN` 怎么设
- [常见问题](https://kuku-momo.github.io/ai-relay/faq/) —— 计费、稳定性、key 分权、速度

## 关键约定

| | Anthropic 兼容（Claude Code） | OpenAI 兼容 |
|---|---|---|
| 路径 | `/v1/messages` | `/v1/chat/completions` |
| 鉴权头 | `x-api-key` | `Authorization: Bearer` |
| base 是否带 `/v1` | 不带 | 带 |

服务入口：[ai.tt2066.top](https://ai.tt2066.top/) · 官方文档：[ai.tt2066.top/guide/](https://ai.tt2066.top/guide/)
