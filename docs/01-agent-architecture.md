# 01 Agent 与多智能体

### 1. 什么是通用 Agent（如 Manus）？这类通用 Agent 一般分为哪几层功能？

**参考答案：**

- 通用 Agent 指不绑定单一垂直任务、能自主规划并调用工具完成开放式目标的智能体系统，代表产品如 Manus、Devin、OpenAI Operator。
- 典型分层（从上到下）：**交互层**（对话/任务下发/进度展示）→ **规划层**（任务拆解、Plan-and-Execute、反思 Replan）→ **执行层**（ReAct 循环：推理-行动-观察）。
- **工具层**：浏览器操作、Shell/代码执行沙箱、文件读写、搜索、API 调用，Manus 本质是把一批工具封装给 LLM 调度。
- **记忆层**：短期上下文（对话历史、中间产物）+ 长期记忆（向量库/文件系统持久化用户偏好与知识）。
- **模型层**：底层 LLM/多模态模型，负责任务理解、规划生成与工具参数构造，通常支持多模型路由。
- 核心思想：LLM 作为"大脑"驱动规划，工具作为"手脚"作用于环境，循环迭代直到任务完成。

### 2. 什么是多智能体（Multi-Agent）架构？

**参考答案：**

- 多智能体架构是把一个复杂任务拆给多个职责单一的 Agent 协同完成的系统模式，每个 Agent 有独立的角色设定（System Prompt）、工具集和上下文。
- 常见组织模式：**主管-工人（Supervisor/Worker）**，由一个 Orchestrator 分发任务并汇总结果，LangGraph 的 Supervisor 模式即此类。
- **流水线/顺序模式**：Agent A 的输出作为 Agent B 的输入，如"检索 Agent → 写作 Agent → 审校 Agent"。
- **对等协作模式**：多个 Agent 通过消息互相辩论、评审，如 AutoGen 的 GroupChat。
- 通信载体通常是共享状态（LangGraph 的 StateGraph 中各节点读写同一 State）或结构化消息传递。
- 与单 Agent 的本质区别：关注点分离——每个 Agent 上下文更短、职责更聚焦，从而提升准确率与可维护性。

### 3. 为什么需要多 Agent？什么场景下需要多 Agent 架构？

**参考答案：**

- **上下文窗口压力**：单 Agent 塞入所有指令、工具和历史会导致上下文膨胀、注意力稀释，多 Agent 让每个角色只带自己需要的上下文。
- **任务天然可分角色**：如软件研发流程可拆成产品、开发、测试、评审 Agent（MetaGPT 即按 SOP 分工）。
- **需要并行处理**：多个子任务可同时由不同 Agent 执行，缩短整体时延，如同时检索多个数据源。
- **质量互检场景**：生成者与评审者分离（Generator-Critic），一个 Agent 产出、另一个挑错，显著降低幻觉。
- **异构能力组合**：不同子任务适合不同模型（规划用强模型、简单分类用小模型），多 Agent 便于按节点配模型，降本增效。
- 反面判断：任务简单、步骤线性、上下文可控时，单 Agent + 工具即可，不必引入多 Agent 的协调复杂度。

### 4. 单个 Agent 也可以分配多个职能，为什么还需要多 Agent？多 Agent 主要解决什么问题？

**参考答案：**

- 单 Agent 多职能靠 System Prompt 切换角色，但所有职能共享一条上下文，角色指令互相干扰，容易出现"角色串味"和指令遗忘。
- 多 Agent 的核心收益是**隔离**：每个 Agent 独立的 Prompt、工具白名单和上下文窗口，降低单个 LLM 调用的认知负荷。
- **解决提示词膨胀**：单 Agent 要在一个 Prompt 里写全所有职能的规则，多 Agent 把规则分散到各角色，Prompt 更短更聚焦，指令遵循率更高。
- **解决单点失败**：单 Agent 在长链路中某一步跑偏会污染后续全部推理；多 Agent 可在节点边界校验、重试、替换。
- **解决可观测与可维护性**：每个 Agent 是独立节点，可单独调试、评测、替换模型，符合软件工程的高内聚低耦合。
- 代价是引入协调成本：状态同步、消息协议、编排逻辑，因此是否拆分要权衡收益与复杂度。

### 5. 你构建过多智能体架构吗？多个 Agent 之间如何协作与通信？

**参考答案：**

- 常见协作拓扑：Supervisor 主管分发（中心式）、Handoff 接力（Agent 之间显式移交控制权，如 OpenAI Swarm 的 handoff）、Pipeline 串行传递。
- **通信方式一：共享状态**。LangGraph 中所有节点读写同一个 State 对象（TypedDict + reducer），上游 Agent 写字段、下游 Agent 读字段，是最常用的方式。
- **通信方式二：消息传递**。Agent 间以结构化消息（如 AIMessage/tool message）通信，AutoGen 用对话消息队列，跨进程可用 A2A（Agent2Agent）协议。
- **通信内容要结构化**：约定 JSON Schema 传递任务与结果，避免自然语言转述造成信息损耗。
- 工程要点： Supervisor 节点用 LLM 或规则决定下一个节点；子 Agent 结果回写 State 后由 reducer 合并；每个节点记录 trace 便于排查。
- 实践陷阱：通信轮次过多会放大时延和 token 成本，要限制最大交互轮数并设兜底终止条件。

### 6. 多智能体系统中，如何根据条件动态路由、分配任务分支？

**参考答案：**

- 核心是**条件边（Conditional Edge）**：图执行到某节点后，由路由函数根据当前状态决定下一个节点，LangGraph 用 `add_conditional_edges(node, router_fn)` 实现。
- 路由依据可分三类：**规则路由**（按状态字段 if/else 判断，确定性最强）、**LLM 路由**（让模型输出分支标签或工具名，灵活但有不确定性）、**混合路由**（先规则过滤，不确定时交 LLM 仲裁）。
- LLM 路由常结合结构化输出：用 function calling / `with_structured_output` 让模型返回枚举值（如 `{"next": "search_agent"}`），保证可解析。
- Supervisor 模式即典型的 LLM 动态路由：主管 Agent 每轮读取各子 Agent 状态，决定把任务派给谁或宣布结束。
- 工程注意：路由分支要覆盖 default/兜底路径，设置最大循环次数防止死循环；路由决策应写入 State 以便审计与回放。
- 简单场景也可用意图分类器（小模型/embedding 相似度）前置分流，比每次走大模型便宜。

### 7. Agent 调用工具（Tool Calling）失败时怎么处理？

**参考答案：**

- **第一层：参数校验**。用 JSON Schema / Pydantic 校验模型生成的工具入参，格式错误直接让模型重生成，不真正执行。
- **第二层：重试机制**。对网络抖动等瞬时错误做指数退避重试（如 tenacity，最多 3 次），避免把临时失败上报给 LLM。
- **第三层：错误回喂**。把结构化的错误信息（错误码 + 可读描述）作为 tool message 返回给模型，让 LLM 自行修正参数或换工具——这是 ReAct 循环自愈的关键。
- **第四层：降级与兜底**。主工具失败切换备用工具（如搜索 API A 挂了换 B），或降级为让模型基于已有信息回答。
- **第五层：熔断与人工介入**。同一工具连续失败 N 次熔断该分支；涉及写操作失败或高风险动作时中断流程转人工（Human-in-the-loop，LangGraph 的 interrupt）。
- 全程要记录失败 trace（工具名、入参、异常、重试次数），便于离线分析与评测。

### 8. AG-UI 协议实现动态渲染表单/卡片的整体流程是怎样的？

**参考答案：**

- AG-UI（Agent-User Interaction 协议）是前端与 Agent 后端之间的事件协议，让 Agent 不只输出文本，还能驱动 UI 动态渲染表单、卡片等交互组件。
- 整体流程：用户发起请求 → 后端 Agent 运行并通过流式通道（SSE/WebSocket）推送事件流 → 前端按事件类型增量更新界面。
- 关键事件类型：生命周期事件（`RUN_STARTED`/`RUN_FINISHED`）、文本消息事件（`TEXT_MESSAGE_CONTENT` 增量输出）、工具调用事件（`TOOL_CALL_START/ARGS/END`）、状态同步事件（`STATE_SNAPSHOT`/`STATE_DELTA`，JSON Patch 增量）。
- 动态渲染原理：Agent 调用一个"渲染表单"类工具，其参数（JSON Schema 描述的字段、选项）通过 `TOOL_CALL_ARGS` 流式推给前端，前端将该 JSON 映射到注册的组件库（如表单生成器）渲染。
- 用户在表单中填写提交后，前端把结果作为新的用户消息/工具结果回传后端，Agent 继续后续推理，形成"Agent 出 UI、用户填数据、Agent 接着干"的闭环。
- 前端需维护事件 reducer：按事件序列把增量合并进本地状态 store，保证断线可用 `STATE_SNAPSHOT` 全量恢复。

### 9. 后端流式推送协议数据时，前端如何边接收边流式渲染？

**参考答案：**

- 传输层：SSE（`EventSource` 或 fetch + ReadableStream 读 `text/event-stream`）最常用，单向、自动重连；需要双向时用 WebSocket。
- 前端用 fetch 流式读取：`response.body.getReader()` 循环 `read()`，得到 Uint8Array 后 `TextDecoder` 解码，按 `\n\n` 切分出完整事件帧再 JSON.parse。
- 关键是不能等完整 JSON：文本 token 按增量事件直接 append 到对应消息气泡，实现打字机效果。
- 结构化数据（如工具参数、卡片 JSON）采用增量解析：容忍半截 JSON 的解析器（partial-json / best-effort-json）每收到一个 chunk 就尝试解析，能解析出多少字段就先渲染多少。
- 状态管理：每个事件帧进入 reducer 更新 store（如 React 的 useReducer/Zustand），组件订阅状态自动重渲染；用消息 ID + 序号保证乱序/重连时的幂等合并。
- 体验细节：渲染中加 loading 骨架、渲染失败回退纯文本；后端结束帧到达后再做最终校验与持久化。

### 10. 什么是 Agent Harness？它在智能体系统中承担什么角色？

**参考答案：**

- Agent Harness（智能体运行支架/执行框架）指包裹在 LLM 外围、让模型能够自主完成任务的整套运行时基础设施，模型本身只是其中的"推理引擎"。
- 承担的角色一：**循环驱动**。实现 Agent Loop——把模型输出解析为工具调用、执行工具、把结果拼回上下文再调模型，直到任务完成（ReAct 循环的执行体）。
- 角色二：**工具与环境管理**。工具注册、Schema 生成、参数校验、沙箱执行（代码在隔离容器中跑）、超时与权限控制。
- 角色三：**上下文工程**。管理 Prompt 组装、历史消息裁剪/压缩、记忆读写，保证上下文不超窗口且信息有效。
- 角色四：**可观测与控制**。记录每一步 trace、token 用量，提供中断/恢复（checkpoint）、人工介入（HITL）和失败重试能力。
- 举例：LangGraph、OpenAI Agents SDK、Claude Code 的外壳都是 Harness——同一个模型换不同 Harness，表现出的"智能程度"差异很大，所以业内说"模型能力靠 Harness 兑现"。

### 11. LangChain / LangGraph 主要用到了哪些 AI 技术？

**参考答案：**

- **LLM 调用抽象**：统一 ChatModel 接口封装 OpenAI/Anthropic 等厂商 API，含流式输出、重试、缓存。
- **Prompt 工程**：PromptTemplate / ChatPromptTemplate 模板化，Few-shot 示例注入。
- **Tool Calling / Function Calling**：把函数 Schema 传给模型，解析模型返回的结构化调用请求并执行（`@tool` 装饰器、`bind_tools`）。
- **结构化输出**：`with_structured_output` 基于 JSON Schema / Pydantic 约束模型输出，用于路由与数据抽取。
- **RAG 检索增强**：Document Loader、TextSplitter、Embedding、VectorStore Retriever 全链路组件。
- **Agent 推理范式**：ReAct（推理-行动-观察循环）、Plan-and-Execute 等模式的实现。
- **图编排与状态机**：LangGraph 用 StateGraph 把 Agent 建模为状态图，节点为计算单元、边为转移条件，支持循环、分支、并行。
- **记忆与持久化**：短期记忆 Checkpointer（如 MemorySaver/SqliteSaver）、长期记忆 Store，支撑多轮对话与人机协同中断恢复。

### 12. 为什么选择 LangChain / LangGraph？选型依据是什么？

**参考答案：**

- **生态与社区**：LangChain 是目前 Agent 框架中生态最大、集成最多（数百种模型/工具/向量库）的，踩坑资料丰富，招聘与协作成本低。
- **LangGraph 的图模型适合生产**：相比早期 LangChain Agent 的黑盒循环，StateGraph 显式定义节点与边，流程可控、可测试，支持循环——这是复杂 Agent（反思、重试、多轮工具调用）的刚需。
- **持久化与人机协同**：内置 Checkpointer 支持断点续跑、`interrupt` 人工审批，企业场景（审批流、长任务）必备。
- **流式与协议支持**：原生支持 token 级流式、事件流，便于对接前端流式渲染（如配合 AG-UI）。
- **可观测性**：配套 LangSmith 做 trace、评测与数据集管理，闭环调试 Agent 行为。
- 对比维度：AutoGen 偏对话式多 Agent 研究、CrewAI 上手快但控制粒度粗、LlamaIndex 强在 RAG——需要精细编排和生产级控制时选 LangGraph。
- 代价：抽象层多、版本变动快，简单场景可用原生 SDK + 手写循环，避免过度工程。

### 13. LangChain 不同版本和模块（langchain-core / langchain-community / LangGraph）之间有什么区别？

**参考答案：**

- **langchain-core**：基础抽象层，定义 Runnable/LCEL、ChatModel、Message、Tool 等核心接口，不含第三方集成，依赖最轻、发版稳定。
- **langchain**：主包，提供 Chain、Agent 等高层编排能力；v0.1 后大量第三方集成被迁出，本身越来越薄。
- **langchain-community**：社区维护的第三方集成大杂烩（各种向量库、模型、工具），质量参差，官方建议优先用独立的 `langchain-<partner>` 合作包（如 langchain-openai）。
- **langchain-openai / anthropic 等 partner 包**：单一厂商的官方维护集成，发版快、质量有保障，是推荐方式。
- **LangGraph**：独立库（langgraph），基于 langchain-core 但定位不同——用状态图（StateGraph）编排 Agent，支持循环、持久化、中断恢复，是构建生产级 Agent 的推荐入口。
- **LangChain 经典 Agent vs LangGraph**：旧式 `AgentExecutor` 是黑盒循环、难定制，官方已转向推荐 LangGraph；LangSmith 则是配套的可观测/评测平台（SaaS）。
- 版本注意：0.1 → 0.2/0.3 有大量 breaking change（如 pydantic v2 迁移），引用旧教程代码需核对版本。

### 14. 项目中的“抽象通用 AI 能力模块”具体做了什么？

**参考答案：**

- 定位：把散落在业务代码中的 AI 调用收敛为一个统一 SDK/服务层，对上屏蔽模型与框架差异，对下对接多家 LLM 与工具。
- **模型抽象**：统一 Chat/Stream/Embedding 接口（类似 LangChain 的 BaseChatModel），业务方通过配置切换 GPT/Claude/国产模型，不改代码。
- **Prompt 管理**：模板注册与版本化，变量注入、Few-shot 管理，支持热更新不必发版。
- **Tool 注册中心**：用装饰器/Schema 描述注册业务工具，自动生成 function calling 所需的 JSON Schema，统一参数校验与异常包装。
- **Agent 运行封装**：内置 ReAct/Graph 执行器，提供重试、超时、fallback 模型、token 统计与限流等横切能力。
- **可观测性**：统一 trace 上报（如接入 LangSmith/自建日志），记录每次调用的输入输出、耗时、成本，支撑评测与计费。
- 收益：业务方只关心"输入什么、输出什么结构"，AI 能力的替换、升级、压测都在模块内闭环，避免各业务重复造轮子。
