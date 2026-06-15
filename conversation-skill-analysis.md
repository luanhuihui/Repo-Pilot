# Pico Skill 系统分析 — 对话记录

> 2026-05-16，基于 gitee.com/htxoffical/pico 仓库 v3 分支代码。

---

## 一、v3 vs main 分支总览

| 指标 | 数值 |
|------|------|
| 变更文件数 | 149 |
| 新增行 | +18,659 |
| 删除行 | -2,306 |
| v3 独有 commits | 10（v3 领先于 main） |

核心变化：从单体 `runtime.py` 拆分为事件驱动的 `core/` 引擎，引入 worker 并行、TUI 界面、skills 系统、sandbox 安全沙箱、持久记忆、provider 抽象。

---

## 二、Skill 系统设计

### 架构

```
pico/features/
├── skills.py          (198行) — 数据模型 + 发现 + 渲染
├── skills_bundled.py  (83行)  — 4 个内置 skill
└── skills_runtime.py  (101行) — 执行引擎
```

定义 - 内容 - 执行，三层分离。

### Skill 数据模型 (frozen dataclass, 16 字段)

核心字段：`name`, `description`, `when_to_use`, `argument_hint`, `user_invocable`, `disable_model_invocation`, `model`, `allowed_tools`, `paths`, `context`, `prompt_fn`

变量替换：`$ARGUMENTS`, `${PICO_SKILL_DIR}`, 自定义 hint 变量

### SKILL.md 契约

YAML frontmatter + Markdown body，系统通过 `SKILL_FILE_CREATION_GUIDE` 常量教 LLM 怎么写。

### 三级发现

```
优先级：project > user > builtin
  builtin   →  4 个（review, test, commit, simplify）
  user      →  ~/.pico/skills/
  project   →  skills/ + .pico/skills/
```

### 两种执行上下文

- **inline**（默认）：当前 session 内执行
- **fork**：创建同类型子 agent，继承配置但独立上下文，同步阻塞等待

工具白名单和模型覆盖都用 context manager 实现，执行完自动恢复。

### 四种内置 Skill

| Skill | 场景 | 特点 |
|-------|------|------|
| `review` | 提交前审查 | 只报告不修改文件 |
| `test` | 验证变更 | 最小化测试→逐步扩大 |
| `commit` | 提交代码 | conventional commit |
| `simplify` | 代码清理 | diff 驱动，去重简化 |

都是 `prompt_fn` 闭包工厂实现，传入 arguments 时追加对应章节。

---

## 三、两套 Agent 派生机制

### Skill fork — Unix fork() 类比

```
Parent ──fork()──→ Child ──return──→ Parent
        同步阻塞      独立上下文
```

- 同构、1:1、同步、继承全部配置
- 子 agent 用完即弃，无持久 ID

### Worker 系统

```
Parent.spawn() → WorkerManager
                  ├─ agent_1 (thread 1) → 通知队列
                  ├─ agent_2 (thread 2) → ...
                  └─ agent_3 (thread 3) → ...
```

- 异步并行（threading.Thread）
- 状态追踪：id / status / attempts / duration_ms
- 两种子类型：worker（可写）、Explore（只读）
- write_scope + depth 追踪 + 通知队列 + shutdown

### 与传统多 Agent 的区别

| 特征 | 传统多 Agent | Pico skill fork | Pico worker |
|------|:-----------:|:---------------:|:-----------:|
| 异构角色 | ✅ | ❌ 同构 | ❌ 同构 |
| Peer 通信 | ✅ | ❌ | ❌ |
| 并行执行 | ✅ | ❌ 阻塞 | ✅ 多线程 |
| 持久身份 | ✅ | ❌ | ❌ |
| 协调协议 | ✅ | ❌ | 仅层级 |

Pico 设计哲学：**"一个大脑 + 多个手脚"**，而非"多个大脑开会"。将 agent 执行上下文作为可边界化的计算单元。

---

## 四、路由与渐进式披露

### 路由

- **显式路由**：`command in agent.skills` — O(1) 字典查找
- **隐式路由**：LLM-as-Router — skills 注入 prompt，LLM 自行判断匹配

无形式化路由表、无优先级、无 intent 分类器。

### 渐进式披露：L0 → L2 两级跳

```
L0（prompt 常驻，~1行/skill）:
  Available skills:
  - /review: Review code changes — Before committing

L2（invoke 时展开，完整 SKILL.md body）:
  Skill: review
  Source: project
  Context: inline
  # Code Review
  Inspect git status and diff first...
```

与 Claude Code 相同的披露模式。

### 三个流派的成熟路由方案

- **LLM-as-Router**：嵌入 prompt，模型自己做语义匹配
- **Embedding Router**：向量化→余弦相似度 top-k
- **Graph/Planner Router**：LLM 生成执行计划（DAG）→按拓扑调度

---

## 五、技能链

### 定义

技能链是**有向的生命过程**，包含：触发 → 执行 → 产物传递 → 回退重试 → 收敛。

### 解耦方式（Skill A 从不直接调用 Skill B）

- **外部编排器**（LangGraph）：skills 是 DAG 节点，拓扑外部定义
- **事件驱动**：skills 只发射事件，路由规则外部配置
- **LLM 现场编排**：LLM 看完产出后动态决定下一步

### 核心边界

```
Skill 负责 "怎么做"（业务逻辑、prompt、参数校验）
编排层负责 "什么时候做、之后做什么"（拓扑、触发条件、回退策略）
```

Pico 有链的**基础设施**（artifacts、事件总线、fork），缺**编排层**。

### 主流 Agent 对比

| | Pico | Claude Code | Cursor | OpenAI Codex |
|---|---|---|---|---|
| 路由 | LLM + 字典查找 | LLM | glob 匹配 | LLM |
| 披露 | L0→L2 | L0→L2 | 常驻 prompt | L0→L2 |
| 编排 | 无 | 未知（闭源） | 无 | 无 |
| 技能链 | 基础设施有，编排缺 | 未知（闭源） | N/A | N/A |

---

## 六、上下文压缩的局限

LLM compact 保留的是**事实层面**的信息（what），但天然丢弃三样东西：

1. **失败路径**（Negative Space）：试过什么发现不行、哪里是雷区
2. **隐含设计决策**：没说出来但默认为正确的权衡理由（why not）
3. **心智模型的持续性**：协作中形成的隐式节奏和模式

Breadcrumb 的价值不在"更多信息量"，而在"换一种保留策略"——不只保留成功路径。

---

## 七、用户视角下 cc 最想要的功能

1. **Breadcrumb**：任务边界留下决策上下文，接手中断任务时一眼看懂
2. **语义级 revert**：按意图回滚部分改动，而非文件级全量恢复
3. **跨会话能力一致性**：同一 repo 不用每次从头理解
4. **实际花费统计**：今天/本月花了多少 tokens/$

---

## 八、开发视角下 cc 最想要的迭代

1. **声明式检查点**：每步执行后机械验证（exit code / stdout 模式 / 文件存在性）
2. **跨会话代码库索引**：符号表、import 图、API 路由持久化，摊销探索成本
3. **可复现环境**：shell 状态 snapshot + 断言 + 失败回滚

基础不牢，技能链再多也是裂的。
