# Agent 岗位面试题解（前端转 AI 方向）

> 一位 8 年前端工程师裁员后转型 AI Agent / 全栈方向，面试十几家公司全程录音，由 AI 整理出的 **169 道真实面试题**，按主题重新分类、标准化措辞，并附参考答案。

- 原帖：[【面试拷打】面试了十几家 Agent 岗位，整理了面试题～（linux.do）](https://linux.do/t/topic/2365650)
- 岗位画像：AI Agent 应用开发 / AI 全栈，穿插前端与全栈岗，薪资区间约 18~25k（广州）
- 题目特点：**Agent/多智能体、RAG、AI 工程化落地** 占比最高，传统前端八股与高并发系统设计穿插出现

## 目录

| 分类 | 题数 | 文件 |
|---|---|---|
| Agent 与多智能体 | 14 | [docs/01-agent-architecture.md](docs/01-agent-architecture.md) |
| Claude Code 与 AI 编程工具 | 10 | [docs/02-ai-coding-tools.md](docs/02-ai-coding-tools.md) |
| AI 开发工作流与工程协作 | 15 | [docs/03-ai-workflow.md](docs/03-ai-workflow.md) |
| Prompt、上下文工程与成本优化 | 10 | [docs/04-prompt-context-cost.md](docs/04-prompt-context-cost.md) |
| RAG 与检索增强 | 18 | [docs/05-rag-retrieval.md](docs/05-rag-retrieval.md) |
| 模型选型与 AI 系统落地 | 9 | [docs/06-model-selection-deployment.md](docs/06-model-selection-deployment.md) |
| 实时通信：SSE 与 WebSocket | 8 | [docs/07-realtime-sse-websocket.md](docs/07-realtime-sse-websocket.md) |
| JavaScript 与浏览器基础 | 8 | [docs/08-javascript-browser.md](docs/08-javascript-browser.md) |
| Vue 与 React 框架 | 12 | [docs/09-vue-react.md](docs/09-vue-react.md) |
| CSS、Canvas 与动画 | 7 | [docs/10-css-canvas-animation.md](docs/10-css-canvas-animation.md) |
| Node.js 后端框架 | 9 | [docs/11-node-backend.md](docs/11-node-backend.md) |
| 数据库：MySQL 与 PostgreSQL | 8 | [docs/12-database.md](docs/12-database.md) |
| 高并发、缓存与消息队列 | 15 | [docs/13-concurrency-mq.md](docs/13-concurrency-mq.md) |
| 运维部署与业务开发 | 10 | [docs/14-devops-business.md](docs/14-devops-business.md) |
| 项目经验与软技能 | 16 | [docs/15-soft-skills.md](docs/15-soft-skills.md) |

## 高频考点速览

面试官反复追问的"新八股"：

1. **为什么需要多 Agent？** 单 Agent 多职能为什么不够（几乎每家都问）
2. **Claude Code 的架构与上下文治理**（Agentic Loop、上下文压缩）
3. **MCP / Function Calling / Skills 三者的区别**
4. **RAG 全流程**：切分 → 向量化 → 混合检索（ES + 向量库）→ Re-rank → 生成
5. **AI 成本优化**：Token 消耗量化、重复推理去重、缓存策略
6. **SSE / WebSocket**：区别、断线续传、心跳重连、降级轮询
7. **AI 工作流**：如何把 AI 融入开发流程、Code Review、效率提升百分比

## 使用建议

- 答案为**参考要点**，建议结合自身项目经历改写，切忌照背
- 经验量化类问题（用户量、Token 消耗、降本比例）请换成自己项目的真实数据
- 欢迎 PR 补充新题或修正答案

## 致谢

- 题目来源：linux.do 用户 [@guava_16](https://linux.do/t/topic/2365650) 的真实面试录音整理
- 分类、标准化与参考答案：AI 辅助整理，人工校对

## License

[MIT](LICENSE)（题目版权归原作者，答案文本以 MIT 协议开放）
