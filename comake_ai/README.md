---
title: Comake AI（dev.comake.online/ai）实现分析
subtitle: 前端静态分析 + 登录后实测
date: 2026-12-18
---

# 概述

Comake AI 是星宸科技（SigmaStar）Comake 开发者社区的 AI 技术支持助手，入口为 https://dev.comake.online/ai/home。首页提供三类功能：芯片选型、技术支持、代码辅助。

一句话总结：前端是标准的 **Next.js 16 + assistant-ui + Vercel AI SDK**，后端是一个带推理能力的 **ReAct 多步 Agent**（agent 名 `professional`），通过两个 RAG 工具检索 6 个知识库，开启了 prompt 缓存；底层模型名被刻意隐藏。

分析分两部分：

- 第一部分：未登录状态下，对公开 HTML、JS chunk 的静态分析和接口探测。
- 第二部分：用户微信扫码（CAS）登录后，发送真实问题，读取已登录接口与会话历史。

# 一、前端架构

## 1.1 技术栈

| 层 | 实现 |
|---|---|
| 框架 | Next.js 16.3.0，App Router，Turbopack 构建，basePath `/ai` |
| 部署 | nginx 1.30.2 反代；首页预渲染（`x-nextjs-prerender`，`s-maxage=31536000`） |
| UI | Tailwind CSS + shadcn/ui 风格组件，lucide 图标；字体 Space Grotesk / Noto Sans SC / JetBrains Mono |
| 聊天框架 | assistant-ui（`@assistant-ui/react`：ThreadList、Suggestion、AuiIf 等 primitive） |
| 传输 | Vercel AI SDK v5 `AssistantChatTransport`（UI Message Stream over SSE，支持可恢复流） |
| 渲染 | Markdown，Shiki 代码高亮，KaTeX 0.16.47 公式，Mermaid 图 |
| 状态 | Zustand（`useConfigStore`：知识库、标签选择） |
| 登录 | CAS 单点登录 `https://cas.comake.online/login`，与论坛共用会话；支持微信扫码 |
| 顶部导航 | 独立的 Vue Web Component（CDN：`comake-header.umd.js`），全站复用；主站为 Nuxt |
| 统计 | 51.la + 自建 insight.comake.online |
| 转人工 | Redmine 工单（`pm.comake.online/issues/new?thread=…`）+ 飞书客服 widget |

## 1.2 接口清单（Next Route Handler，前缀 `/ai/api`）

| 接口 | 作用 | 未登录表现 |
|---|---|---|
| `POST /api/threads` `{agent:"professional"}` | 新建会话，返回 `thread_id` | — |
| `GET /api/threads` | 会话列表（含 token 统计） | 500 |
| `GET /api/threads/{id}/history` | 历史消息（UIMessage 格式） | — |
| `POST /api/threads/{id}/rename` | 重命名 / 自动生成标题 | — |
| `DELETE /api/threads/{id}` | 删除会话 | — |
| `POST /api/chat` | 发送消息，返回 SSE 流 | 空 body 返回 400 `Missing threadId or content`；GET 返回 405 |
| `GET /api/knowledge-bases` | 知识库列表 | 401 `未登录` |
| `GET /api/threads/{id}/feedback`、`POST /api/messages/{id}/feedback` | 点赞/点踩 + 评论 | — |
| `GET /api/user`、`/api/user/language`、`/api/user/logout` | 用户信息、语言、登出 | `{"status":"1","reason":"用户未登录"}` |

每次 chat 请求的 body 附带 `kbIds`（选中的知识库，默认全选）和 `tags`（芯片标签展开值）。

## 1.3 芯片标签过滤（前端硬编码 `TAG_CONFIG`）

| 选项 | 展开后的标签值 |
|---|---|
| Comake-Pi-D1 | d1、d1-ssd2355、ssd2355、ssd235x、ssu9383、ssu9383cm/ssu9353d、ssu9383cm/ssu9353d/ssu9353q |
| Comake-Pi-D2 | d2-ssc309ql、d2、ssc305de/qe、ssc308de/qe/g/ql、ssc309ql 等多种写法 |
| Other | 不过滤 |

同一芯片有多种写法，说明文档入库时标签不统一，前端用枚举来兜底。

## 1.4 前端流程细节

- **首页提问**：草稿与 kbIds/tags 存入 sessionStorage（`comake-chat-draft`，TTL 5 分钟）→ `POST /api/threads` → 跳转 `/chat?threadId=…` → 聊天页读取草稿自动 append 发送。
- **工具审批 UI**：工具调用卡片支持 Allow / Deny / allow-always / reject-always，走 interrupt/resume，具备 human-in-the-loop 能力。
- **自动标题**：首轮结束后若标题仍为「新话题」「新会话」，调用 generateTitle。
- **预设问题**：「对比 SSC309QL 和 SSC305DE 的规格差异」「SSD2355 的 SDK 环境如何搭建？」「如何获取 Comake-Pi-D1 的原理图？」。

# 二、后端实测（登录后）

## 2.1 模型

- 提问「你使用的是什么模型？」，回答原文：「我是 comake 社区的 AI 智能助手，背后的模型由 comake 开发，模型名称为 comake。」——system prompt 做了身份隐藏。
- 所有接口与历史记录中 **没有** `model` / `provider` 字段。
- 可推断的线索：
  - 有 **reasoning 推理块**（界面显示「Reasoning (1s)」），是带思考能力的模型；推理内容不落库。
  - 会话级统计 `input_tokens` / `output_tokens` / `cache_read_tokens`：两轮对话输入 140,813 token，其中 101,760 命中缓存；最大的会话输入约 500 万 token（缓存约 450 万）。说明上游支持 prompt caching，且每一步都把检索结果整体放入上下文。
  - `cache_read` 的命名接近 Anthropic 风格，但也可能是 LiteLLM / AI SDK 的统一 usage 抽象，接 DeepSeek、Qwen 等也会是这个形态。**此条为推测，不能定论。**

## 2.2 Agent 流程

- 唯一 agent：`agent_name = "professional"`（所有会话相同）。
- 典型 ReAct 多步循环：开场白 text → reasoning → 工具调用 → reasoning → 工具调用 → … → 最终答案。
- 实测「SSD2355 的 SDK 环境如何搭建？」：共 **5 次工具调用**，分三步（2 → 2 → 1），一个 assistant 消息内包含全部步骤。
- 闲聊问题（问模型）**不调工具**，说明工具调用由模型自主决定，而非每轮强制检索。
- 流式 part 类型：`text`、`reasoning`、`tool-{toolName}`（state 最终为 `output-available`）。
- 引用不用 AI SDK 的 `source-url` part，而是正文中的 markdown 链接 `[标题](url)`。

## 2.3 RAG 工具

| 工具 | 作用 |
|---|---|
| `search_from_comake` | 知识库检索，返回 `output.docs[]`；3 次检索共约 90 个 chunk |
| `get_comake_doc_by_ids` | 按 id 拉取文档全文（「先搜后读」两阶段） |

检索结果 chunk 的元数据字段：

| 字段 | 含义 / 示例 |
|---|---|
| `id` | `26743#0`（文档 ID + chunk 序号） |
| `raw_url` | 原文链接（论坛文章或 doc.comake.online） |
| `title` | 文档标题 |
| `origin_category` | `comake开发者论坛` 或 `sigdoc`（官方文档） |
| `文档适用范围(芯片/模块)` | 芯片标签列表，如 `['sigdoc','ssd2355','d1']`，前端 TAG_CONFIG 即据此过滤 |
| `文档时间` | ISO 时间戳 |
| `时效性` | `fresh`，用于时效性加权 |
| `page_content` | 切块正文 |

元数据字段名用中文，推测是为了直接拼进 prompt 时模型更容易理解。工具参数 `input` 在历史中存为 `{}`，看不到查询词；`get_comake_doc_by_ids` 的 output 也存为 `{}`。

样例（search 工具 part，截断）：

```json
{"type":"tool-search_from_comake","toolCallId":"6ef8cb33-…","toolName":"search_from_comake",
 "state":"output-available","input":{},
 "output":{"docs":[{"id":"26743#0","raw_url":"https://dev.comake.online/home/article/9772",
 "title":"306平台lightningBoot环境搭建 …","origin_category":"comake开发者论坛",
 "文档适用范围(芯片/模块)":"['ssc303/…/306qe', '多媒体', '技术干货', '芯片专区']",
 "文档时间":"2026-11-25T03:13:34","时效性":"fresh","page_content":"…"}]}}
```

## 2.4 知识库（6 个，均属 share 部门）

| kb_id | 名称 |
|---|---|
| 30 | Comake论坛 |
| 31 | Comake论坛2026 |
| 35 | 开发文档-D1-SSD2355 |
| 37 | 开发文档-D2-SSC309QL |
| 38 | 开发文档-D1-D2-IPU |
| 51 | 开发文档-D3-SCM8003G |

字段还包括 `kb_description`、`owner_DID`、`aliases`、`can_edit`、`can_delete`，看起来是一个多部门企业知识库平台，社区只是其中一个租户。

## 2.5 其他接口细节

- `/api/user` 字段：status、id、headPic（微信头像）、fullName、role（member）、name、last_login、lang、`comake_login_ticket`（CAS ticket 直接下发到前端）、uuid、zhuxiao。
- `/api/threads` 每条会话：thread_id、user_name、user_id（`comake_<uuid>`）、user_from（「Comake Online开发者社区」）、topic_name、agent_name、created/updated_time、input/output/cache_read_tokens、remark（today/yesterday/earlier）。token 按会话在服务端聚合，可用于按用户核算成本。
- 历史接口：`{"messages":[...]}`，UIMessage 结构（id、role、parts[]），一问一答约 61 KB。

# 三、如果要做一个类似的系统

- **前端**：assistant-ui 模板（`npx assistant-ui create`）+ 自定义 ThreadList adapter（对接自己的 threads 接口）+ History adapter + `AssistantChatTransport`，基本即可复刻。
- **BFF**：Next Route Handler 做鉴权（CAS ticket → 用户）、会话管理、转发到 Agent 服务。下划线命名风格提示后端很可能是 Python 服务（推测）。
- **Agent**：带推理模型 + ReAct 循环 + 两个工具（检索、按 id 读全文），开启 prompt caching 控制成本。
- **真正的功夫在知识库**：文档切块、芯片/模块标签体系（应在入库时统一）、时效性字段、论坛与官方文档分源。

# 四、未能获取的部分

- `POST /api/chat` 的原始请求 body、SSE 原始字节（event/data 行）和响应头：自动化浏览器无法打开 DevTools，上文的 part 类型是根据实时渲染与落库历史还原的。
- 自行验证方法：浏览器 F12 → Network → 选中 `chat` 请求 → 查看 Payload 与 EventStream / Response。
- 底层真实模型：需进一步用指纹类问题（知识截止时间、特定 tokenizer 行为、越狱式身份探测等）推测，无法从接口直接得到。
