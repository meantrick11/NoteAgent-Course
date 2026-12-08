# 实验五：NoteAgent 系统详细设计

## 1. 范围与代码依据

本实验细化[实验四的概要设计](experiment-04-outline-design.md)，以已实现的“对话生成笔记草稿—人工审核—写入正式笔记—同步检索索引”为核心业务。图中类、方法、路由和当前数据库字段均以本仓库代码为准，不把历史音视频构想画入现状。所有图均提供可编辑 Mermaid `.mmd`、PNG 和 SVG。

| 内容 | 主要代码依据 |
| --- | --- |
| 对话与草稿类 | `src/noteagent/chat/agent.py`、`drafts.py`、`history.py`、`tools.py` |
| API 与审核流程 | `src/noteagent/chat/router.py` 的 `/chat`、`/chat/review`，`drafts.py` 的 `commit_review` |
| 正式笔记与索引 | `src/noteagent/notes/repository.py`、`src/noteagent/retrieval/service.py` |
| 当前关系表 | `src/noteagent/db/models.py`、`alembic/versions/` |

## 2. 核心类图

![核心类图](diagrams/experiment-05-class.png)

[SVG](diagrams/experiment-05-class.svg) · [Mermaid 源图](diagrams/experiment-05-class.mmd)

`Conversation`、`Message` 继承 SQLAlchemy `Base`。`Conversation.messages` 与 `Message.conversation` 构成一对多 ORM 关系，删除会话时消息随之删除。`ChatAgent` 持有由装配层注入的存储、笔记仓库和可选检索服务；`DraftStore` 复用 `ConversationStore`，将 `NoteDraft` 序列化到会话的 `pending_draft`。图中空心菱形表示注入并复用对象，不表示由 `ChatAgent` 独占或销毁。

## 3. 关键业务时序

### 3.1 生成待审草稿

![生成待审草稿时序图](diagrams/experiment-05-sequence-draft.png)

[SVG](diagrams/experiment-05-sequence-draft.svg) · [Mermaid 源图](diagrams/experiment-05-sequence-draft.mmd)

`POST /chat` 创建或读取会话，写入用户消息，再调用 `ChatAgent.stream`。模型可以调用 `propose_note`；该工具校验操作和目标文件后，只把草稿放入 `conversations.pending_draft`，不会写正式 Markdown。路由通过 SSE 返回回答和可选草稿，并在回答非空时保存 assistant 消息。已有会话 ID 无效时，路由返回 404，流程在进入 Agent 前结束。

### 3.2 人工审核与写入

![草稿审核时序图](diagrams/experiment-05-sequence-review.png)

[SVG](diagrams/experiment-05-sequence-review.svg) · [Mermaid 源图](diagrams/experiment-05-sequence-review.mmd)

`POST /chat/review` 经 `ChatAgent.review` 进入 `commit_review`。拒绝直接清除草稿；同意或覆盖先确定写入操作，再由 `FileNoteRepository` 写入、追加、覆盖或删除正式笔记。参数或写盘失败时将草稿放回。写盘成功后，检索服务按文件更新或删除索引；索引失败会记录异常，但不回滚已写入的 Markdown，接口仍返回 `written`。因此 `written` 不代表索引一定成功。

## 4. 数据库 E-R 设计

### 4.1 当前实现：两张关系表

![当前数据库 ER 图](diagrams/experiment-05-er-current.png)

[SVG](diagrams/experiment-05-er-current.svg) · [Mermaid 源图](diagrams/experiment-05-er-current.mmd)

当前业务表为 `conversations`、`messages`。主键分别是 `id`；`messages.conversation_id` 是非空外键，指向 `conversations.id`，删除会话时级联删除消息。`conversations.updated_at` 及消息的 `(conversation_id, created_at)`、`(conversation_id, turn_id)` 建有索引。`role` 的合法值主要由写入路径校验，当前 ORM 没有数据库 `CHECK` 约束。`turn_id` 和 `summary_watermark_turn_id` 是业务标识，当前不是外键。正式笔记存放在 `notes/*.md`，Chroma 是检索索引，二者不是这两张关系表。

### 4.2 第三范式逻辑设计：尚未实施

![第三范式逻辑 ER 图](diagrams/experiment-05-er-3nf.png)

[SVG](diagrams/experiment-05-er-3nf.svg) · [Mermaid 源图](diagrams/experiment-05-er-3nf.mmd)

当前 `pending_draft` 和 `citations` 是 JSON 列，草稿中的 `similar`、`existing_files` 是数组。若按严格关系模型实现第三范式，应拆为 `pending_drafts`、`draft_similar_notes`、`draft_existing_files`、`message_citations`。前者以 `conversation_id` 作主键兼外键，草稿列表以 `(conversation_id, position)` 作复合主键，引用以 `(message_id, citation_index)` 作复合主键。每个非键字段只依赖所在表的完整主键，不依赖其他非键字段。该图是**基于当前数据结构提出的逻辑设计**，不是现有表或已执行的迁移。

逻辑设计建议在数据库层增加 `role IN ('user','assistant','tool')`、草稿 `action IN ('append','create','replace','delete')`、`position >= 0`、`citation_index >= 1` 等 `CHECK` 约束，当前均未落地。`summary_watermark_turn_id` 在现有代码中是逻辑水位，不能直接指向 `messages.turn_id` 建外键，因为一个 turn 可以对应多条消息，`turn_id` 不是唯一键。

## 5. 审核流程图

![草稿审核流程图](diagrams/experiment-05-flow-review.png)

[SVG](diagrams/experiment-05-flow-review.svg) · [Mermaid 源图](diagrams/experiment-05-flow-review.mmd)

流程图突出审核操作、正式 Markdown 写盘、索引同步三处关口。待审草稿在拒绝或写盘成功后消失；参数和写盘错误会恢复草稿。索引错误不会恢复草稿，因为正式 Markdown 已写入。

## 6. 实验检查点

- 类图覆盖已实现的核心类及属性、方法，并区分继承、关联、聚合与会话消息的组合关系。
- 两张时序图分别覆盖草稿产生和人工审核，包含主要失败分支及用户反馈。
- 当前 E-R 图与 ORM 字段一致；第三范式逻辑图明确标为设计方案，给出主键、外键及建议约束。
- Mermaid 源图可编辑，PNG 可插入实验报告，SVG 可放大检查。
