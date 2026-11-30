我来梳理项目里与 AI 编程相关的目录和机制，先看整体结构。
已读完 `ai/`、`.claude/`、`.agents/`、`.gemini/`、`.apifox/` 及配套文档。这套东西的完整度超出一般团队，本质是一套**把 AI 当成"可编排、可门禁、可度量"的工程化体系**，不是"用 Copilot 补全"。下面按"是什么 → 怎么运作 → 怎么讲"整理。

---

# 一、一句话定位

> 项目把 AI 编程从"编辑器里聊天"升级为**工程化流水线**：统一规范（CLAUDE.md）→ 可复用技能（Skill）→ 团队记忆（Memory）→ 多角色协同（Dev Squad）→ 无人值守网关（Webhook）→ 质量门禁（Verify / E2E / 对账）→ 效能度量（Metrics）。

核心特征：
- **单一来源 + 全链接分发**：`ai/` 是唯一真相源，`.claude/`、`.agents/`、`.gemini/` 全是链接，改一处全工具生效；
- **多工具同源**：Claude Code、Antigravity / Gemini 共用同一套 skill、规范、记忆；
- **人在环内 + 无人值守双模式**：开发者本地用 slash 命令，禅道需求可从平台直接触发 AI 开发到 MR。

---

# 二、资产全景

## 2.1 目录职责

| 路径 | 角色 | 是否入库 |
|---|---|---|
| `CLAUDE.md` | **AI 开发宪法**：14 章架构说明 + 强制规范（组件、hooks、Service、E2E、输出契约） | 是 |
| `GEMINI.md` | 指针文件：强制指向 `CLAUDE.md`，让 Gemini/Antigravity 遵守同一规范 | 是 |
| `ai/skills/` | 8 个项目自定义技能（`hjerp-*`），每个含 `SKILL.md` + `references/` + `scenarios/` | 是 |
| `ai/memory/` | **团队共享记忆库**：约 140 个记忆文件 + `MEMORY.md` 索引 | 是 |
| `ai/config/` | `claude-settings.json`（权限/hooks 模板）、`mcp.json`（飞书 MCP） | 是 |
| `ai/webhook/` | 无人值守开发网关：`webhook-server.js` 单文件 **7691 行**，含 E2E、验收、度量、修复子模块 | 是 |
| `ai/playwright/` | `auto-login.js`（SSO token 复用）、`fetch-prototype.js`（原型抓取）、`helpers.js` | 是 |
| `ai/scripts/` | 飞书图片、腾讯/企微文档、禅道需求、记忆冲突解决脚本 | 是 |
| `ai/setup.js` | 一键初始化：跨平台建链接、迁移个人记忆、装 git hooks、注册 MCP | 是 |
| `.claude/` | Claude Code 发现目录：skill/settings 链接 + 个人 `settings.local.json` | **忽略** |
| `.agents/` | Antigravity 发现目录：`AGENTS.md` 行为规范 + `rules/` + `skills/` 链接 | **忽略** |
| `.gemini/` | Gemini 发现目录：skills 链接 | **忽略** |
| `.apifox/` | Apifox 项目绑定、AI 分支索引（`ai-branches.json`） | 部分 |
| `.codebuddy/` | 本机 AI 会话记忆与 plans（按天归档） | 忽略 |
| `docs/prompt/` | **每个开发者的提示词日志**：需求原文 + 各阶段执行记录 + 沉淀经验 | 是 |
| `docs/dev/` | 交接文档：需求要点、实现概览、TODO、风险、人工验收清单 | 是 |
| `docs/e2e/ai/` | E2E 用例（`story-{禅道ID}.spec.js`）+ 自研 runner | 是 |
| `docs/design/` | 体系设计文档（如"任务结构化改造"） | 是 |

## 2.2 规模数字（可直接用于简历）

| 指标 | 数值 |
|---|---|
| 自定义 Skill | 8 个（`hjerp-*`），另有 8 个 Apifox 官方 skill 通过 `skills-lock.json` 锁定版本 |
| 团队记忆 | 约 140 个记忆文件，索引 144 行 |
| 开发网关 | 单文件 7691 行，覆盖任务编排、E2E、验收、自愈、度量 |
| E2E 用例 | 17 份需求级 spec |
| 交接文档 | 27 篇 |
| 提示词日志 | 173 篇（按人归档） |
| 规范条目 | `CLAUDE.md` 14 章，单章含数十条强制约束 |

---

# 三、五层能力模型（讲给面试官的骨架）

```
L5 质量门禁   verify(L1 静态/L2 浏览器) · E2E 七维标准 · spec-audit · acceptance-check · 自愈一轮
L4 执行编排   人在环内: hjerp-dev-squad 五角色四阶段
              无人值守: webhook 网关(方案评估 → 人工决策 → 开发 → 验收 → 提交)
L3 团队记忆   ai/memory 索引 + 单条记忆 + 沉淀原则 + 合并冲突脚本
L2 技能层     9 个 hjerp-* skill: 开发/审查/列表页生成/重构/翻译/提交信息/冲突解决/Web 标准
L1 规范层     CLAUDE.md(14 章) + GEMINI.md 指针 + .agents/rules
```

一句话串起来：**规范约束质量下限，技能固化最佳实践，记忆避免重复踩坑，编排放大产能，门禁兜住底线，度量证明收益。**

---

# 四、核心机制详解

## 4.1 单一来源 + 链接分发（工程化基础设施）

`ai/setup.js` 解决的是"配置漂移"问题：如果每个工具各存一份 skill/规范，改一处忘一处。

```js
// 跨平台链接策略
macOS/Linux : symlink
Windows     : 目录 junction / 文件 hardlink（均无需管理员权限）
```

建立的链接关系：

| 源（git 追踪） | 目标（工具发现路径） |
|---|---|
| `ai/skills/hjerp-*` | `.claude/skills/*`、`.agents/skills/*`、`.gemini/skills/*` |
| `ai/config/claude-settings.json` | `.claude/settings.json` |
| `ai/config/mcp.json` | `.mcp.json`（项目级 MCP） |
| `ai/memory/` | `~/.claude/projects/<项目slug>/memory`（Claude 原生记忆目录） |

自动化触发：`npm install`（prepare）→ `git pull`（post-merge hook）→ `git checkout`（post-checkout hook），全部自动跑 `setup.js`。**新增 skill 后其他人 pull 一次自动生效，无需通知。**

设计原则（值得在面试里讲）：
- **全部链接、零复制**：避免"改了源文件但工具读的是副本"；
- **分层配置**：共享模板（链接）+ 个人覆盖（`settings.local.json`，gitignore）；
- **记忆穿透写入**：Windows 下 memory 必须用 junction 而非 hardlink 镜像，否则 Claude 新增的记忆文件不会同步回 `ai/memory`。

## 4.2 技能体系：渐进式披露（Progressive Disclosure）

每个 skill 不是"一大段 prompt"，而是**分层文档**：

```
ai/skills/hjerp-dev-squad/
├── SKILL.md                  # 入口：何时用/何时不用、阶段流程、必读清单
└── references/
    ├── architect.md          # 架构规范
    ├── components.md         # 组件 API 字典
    ├── canonical-patterns.md # 代码模板
    ├── logic-expert.md       # 逻辑编码规范
    ├── qa-expert.md          # QA 流程
    └── scenarios/            # list-page / form / detail-view / dashboard / refactor / long-task
```

关键设计：**`SKILL.md` 只放触发条件和流程，细节按需 Read**，避免一次性塞满上下文。每个 Phase 都有 `[!CRITICAL]` 必读清单，且要求"方案输出中引用文档规则编号"来证明真的读了——**用可验证的产出约束替代"请仔细阅读"这种无效提示**。

8 个技能分工：

| 技能 | 解决什么问题 |
|---|---|
| `hjerp-dev-squad` | 多角色协同：架构师 → UX/UI + 逻辑 → API → QA |
| `hjerp-review` | 提交前 diff 审查：项目规范 + 阿里 open-code-review 维度，行级评论分级 |
| `hjerp-gen-list` | 列表页生成器："骨架模板 + 完形填空"，占位符替换生成 CRUD 页 |
| `hjerp-to-setup` | Options API → `<script setup>` 无损重构，含语法映射表 |
| `hjerp-translate` | 硬编码中文 → `$t` 三 段式 i18n key，输出录入清单 |
| `hjerp-gen-msg` | 从 git diff 生成 Conventional Commits，支持多标题拆分 |
| `hjerp-merge-resolve` | 解决 `ai/memory/MEMORY.md` 跨分支合并冲突（内容级并集判定） |
| `hjerp-modern-web-guidance` | 页面层自建结构的 a11y/图片/表单语义标准检索（版本锁定 `1.0.1`） |

## 4.3 Dev Squad：把"一个 AI"拆成"一个团队"

四阶段流水线，主代理做 Orchestrator：

| Phase | 角色 | 输入 | 输出 |
|---|---|---|---|
| 1 架构 | Architect | 需求 / 飞书文档 / 原型 | 场景识别、文件清单、组件树、hooks 接线图、风险 |
| 2 开发 | UX/UI + Logic（交替） | 方案 | `.vue` + `hooks` + `config.js` |
| 3 联调 | API Specialist | 代码 + Service 结构 | Service 封装、数据通路 |
| 4 验收 | QA | 变更文件 | Playwright 测试报告 + lint + 修复记录 |

两个细节很关键：
- **场景自动识别**：先判断是列表页/表单/详情/看板/重构/长任务，再加载对应 `scenarios/*.md` 增量规则，避免"通用规范套所有页面"；
- **QA 自动接力**：明确写"Phase 4 是自动接力，不是等用户催"，列表页变更必须跑 12 项标准用例（TC-01~12）。

## 4.4 团队记忆库：让 AI 不重复踩同一个坑

`ai/memory/` 的组织方式：

```
MEMORY.md                  # 索引：一行一条，链接 + 一句话摘要
ai-pitfall-patterns.md     # 9 大类高频错误（组件/语法/数值/Hooks/状态/Service/UI/路由/工具）
vue27-vmodel-arg-silent-downgrade.md
hj-table-checked-record-pattern.md
...（约 140 条）
```

单条记忆带 front-matter（`name` / `description` / `type` / `originSessionId`），可追溯来源。

三条治理规则（面试可讲）：
1. **沉淀原则**：只记"共性经验"（组件陷阱、hooks 规律、通用模式），不记具体业务功能问题——避免记忆库变成流水账；
2. **按需加载**：会话开始只读索引，命中相关领域才读正文，控制上下文成本；
3. **冲突解决工程化**：`MEMORY.md` 每次跨分支合并必冲突，于是写了 `memory_merge_resolve.js` 做内容级并集判定 + 行尾（CRLF/LF）检查 + 转义损坏兜底，并封装成 skill。

## 4.5 无人值守 Webhook 管线（最有含金量的部分）

### 时序

```
平台(禅道增强)                    网关 :3800
   │ POST /claude/develop            │
   ├────────────────────────────────►│ 建分支 feature/dev/ai/{需求ID}
   │◄──── { taskId, status } ────────┤
   │                                 │ ① 方案评估（claude -p，读需求+规范+记忆）
   │◄── evaluating + 方案全文 ────────┤    每 30s 回调 progress
   │ POST /claude/evaluate           │
   │  action=agree|modify|terminate  │
   ├────────────────────────────────►│ ② agree → 开发（Dev Squad）
   │◄── 每 30s progress ─────────────┤
   │                                 │ ③ 终局验收 → ④ 自愈一轮 → ⑤ commit+push
   │◄── completed / failed ──────────┤
```

### 关键工程决策

| 问题 | 方案 |
|---|---|
| AI 改坏主分支 | `git worktree add -b feature/dev/ai/{id}` 隔离，产物只在 worktree |
| 并发打爆机器 | `MAX_CONCURRENT = 3` + 内存队列，排队返回 `queuePosition` |
| 长任务挂死 | watchdog：空闲超时 `IDLE_LIMIT_MS` + 绝对超时 `ABSOLUTE_LIMIT_MS` |
| 进度不可见 | 解析 Claude 会话转录（`~/.claude/projects/<slug>/*.jsonl`）实时算进度，30s 覆盖式回调 |
| 上下文丢失/续跑 | 记录 `sessionId` + `--resume`；`claude -p` 只输出最后一条消息，方案正文需从转录恢复 |
| 调试要污染 master | `WEBHOOK_ENV=local` 本地模式：worktree 基于本地当前分支，不 commit/push |
| 平台侧对接 | `callbackUrl` 主动推送 + `GET /claude/tasks/:id` 轮询兜底 |

### 状态机

`evaluating`（方案评审，不占队列）→ `developing` → `completed` / `failed`；排队态 `queuePosition`。

## 4.6 结构化计划 `plan.json` + 验收对账

AI 在评估阶段除了方案正文，还要输出一个 ```plan 代码块（schema v1）：

```json
{
  "complexity": "medium",
  "acceptance": [
    { "id": "A1", "desc": "列表新增异常筛选项，选中后按值刷新", "type": "ui",
      "route": "/sales/xxx", "files": ["src/views/sales/xxx/index.vue"] }
  ],
  "files": [{ "path": "src/views/sales/xxx/index.vue", "action": "modify", "reason": "新增筛选与列" }],
  "subtasks": [{ "id": "S1", "title": "Service 补参数", "dependsOn": [] }]
}
```

价值：
- **可核对**：`acceptance-check.js` 把 `files/route/api` 与实际 `git status`、`change-map`、用例标题做**确定性匹配**，零 token 算出覆盖率；
- **不阻断**：未覆盖项只回传，不改变提交门禁，避免"为了指标造假"；
- **可降级**：解析失败自动回退到"正则抠文件清单"旧路径，不阻塞任务。

## 4.7 质量门禁：三层拦截

### L1 静态校验（必跑，0 token）
计划文件比对 → import 引用完整性 → 项目规范（Element 原生组件、`v-model:xxx`、行数上限等）→ 字段清单对齐。

### L2 浏览器验证（环境允许才跑）
- `auto-login.js` 复用 SSO token；
- 页面可导航 + `#app` 非空；
- **控制台红线**：`pageerror` + `console.error`（带噪声白名单）；
- **样式一致性**：`visual/checker.js` + `tokens.json` 扫描字号档位、色板、行高、控件高度、主色、横向溢出（约 40ms/页）；
- 截图存档到 `.ai-tmp/` 供人工复核。

### E2E 用例标准（七维，防止"把人工步骤抄一遍"）

| 维度 | 要求 |
|---|---|
| D1 变更面 | 每个改动路由至少 1 条正向用例 |
| D2 字段契约 | 每个新增/变更字段至少 1 条 payload 断言 |
| D3 业务规则 | 锁定/互斥/兜底/必填/长度/权限各 1 条 |
| D4 回显与重入 | 保存后重开/刷新值正确 |
| D5 边界 | 空值、超长（200/201）、临界 |
| D6 反向断言 | 形态 A 不得提交 B 字段 |
| D7 异常与权限 | 无权限不渲染、失败有提示 |

数量下限：`N ≥ max(6, 变更面 × 2 + 硬规则数)`。并配 `spec-audit.js` 做静态审计（检查是否命中各维度关键词），结论不阻断。

### 自愈
验收发现 high 级问题 → 带差异清单让 AI 修一轮 → 重新验收；仍失败才判定 failed。**只给一轮**，防止无限烧 token。

三种 E2E 档位（`pipeline-flags.json` 单一开关，任务启动时读取）：
- `off`：不注入验收段，零额外成本；
- `smoke`：网关代跑浏览器冒烟，AI 零产出；
- `manual`（当前默认）：冒烟照跑做门禁，用例落盘但不执行，平台按需触发；
- `full`：AI 落盘并跑 Playwright 回传 `test-report`。

## 4.8 效能度量

`claude-metrics.js` 直接解析 Claude 会话转录，不需要改造调用方式：

| 指标 | 口径 |
|---|---|
| 净工时 | 转录首条 → 末条时间戳 |
| Token | 累计 `message.usage`（input/output/cache） |
| 成本 | tokens × 单价表（Sonnet 档：3 / 15 / 3.75 / 0.3 USD per 1M） |
| 产出 | 去重文件数、工具调用次数、轮次 |
| 进度 | 进行中转录 + 任务看板完成率 + 方案文件 vs 实际改动比 |

这解释了"AI 到底省了多少人天、花了多少 token"——**面试里能拿出成本数据的人，和只会说"提效明显"的人，完全不是一个层级**。

## 4.9 外部资料接入（AI 的"感官"）

AI 拿不到需求就会瞎编，所以每条输入链路都做了专门处理：

| 来源 | 方案 | 为什么不能直接用浏览器抓 |
|---|---|---|
| Apifox | `apifox` CLI（`endpoint get/list`） | SPA，抓 HTML 只有空壳；另有 8 个官方 skill 锁定版本 |
| 飞书文档 | MCP `lark-mcp`：`wiki_v2_space_getNode` → `docx_v1_document_rawContent` | 正文图片会变成 `image.png` 占位，需配套脚本下载 |
| 腾讯/企微文档 | `ai/scripts/qqdoc_fetch.js`（递归子文档） + `qqdoc_login.js` 扫码 | canvas 渲染，WebFetch 拿不到正文 |
| 原型（CoDesign/Axure/蓝湖） | `ai/playwright/fetch-prototype.js` 双通道：拦截接口 JSON + 渲染后提取文本/热区，`--crawl` 翻页 | 纯 JS 渲染 SPA，且字段/按钮/跳转藏在原型里 |
| 禅道需求 | `ai/scripts/zentao_story.js` | 需要登录态 |

还有一条很实用的规则：**读取到的原型截图必须逐张 Read 查看**，禁止只看文本猜 UI。

## 4.10 上下文工程与交付契约

- **任务看板**：`.ai-tmp/task-<禅道ID>.md`，按任务隔离，避免多任务分支合并冲突；禁止用仓库根 `task.md`；
- **临时产物**：统一 `.ai-tmp/`（gitignore），禁止硬编码 `/tmp`（Windows 会解析到盘根）；
- **输出契约**：交付末尾必须输出结构化块，供平台解析入库：
  - ```api-inventory（接口清单：method/url/字段/状态 `guessed|documented|integrated`）
  - ```change-map（路由与功能入口影响面，`e2e` 无覆盖填 null）
  - ```test-report（E2E 报告原样粘贴）
  - 【人工验收清单】【人工配合事项】（权限/菜单/配置/接口）
- **交接文档**：`docs/dev/{日期}-{需求ID}-{标题}.md`，面向"换环境接手的开发者或其他 Agent"；
- **提示词日志**：`docs/prompt/{开发者}/`，记录需求原文 + 每阶段执行 + 踩坑 + 沉淀，既是复盘也是团队知识资产。

## 4.11 Claude Code 的 hooks 与权限

`ai/config/claude-settings.json`：

```json
{
  "permissions": { "allow": ["Bash(npm run *)", "Bash(git *)", "Read", "Edit", "Write", ...] },
  "hooks": {
    "PostToolUse": [{ "matcher": "Edit|Write|Bash",
      "hooks": [{ "command": "... code-review-graph update --skip-flows ..." }] }],
    "SessionStart": [{ "hooks": [{ "command": "... code-review-graph status ..." }] }]
  }
}
```

作用：
- **权限白名单**：AI 只能跑约定的命令，降低越权风险；
- **PostToolUse**：每次改文件/执行命令后自动更新代码评审图谱，让后续 review 有跨文件上下文；
- **SessionStart**：会话开始检查图谱状态，缺失时提示。

---

# 五、两种实际工作流（面试口述用）

## A. 开发者在环内

```
需求（禅道/飞书/原型）
  → /hjerp-dev-squad：读 CLAUDE.md + 必读 references + 团队记忆
  → 方案（组件树/hooks/文件清单）→ 人工确认
  → 并行编码 → API 联调
  → 自动 QA（Playwright 12 项）
  → /hjerp-review 审查 diff
  → /hjerp-gen-msg 生成提交信息
  → 人工提交
```

## B. 无人值守

```
禅道需求 → 平台提交 /claude/develop
  → 网关建 worktree + AI 出方案 → 人工 agree/modify
  → AI 开发 → L1/L2 验收 → 自愈一轮
  → 自动 commit + push → 回调平台 → 删除 worktree
```

---

# 六、简历怎么写

## 6.1 项目描述（可直接用）

> **ERP 前端 AI 工程化体系**（Claude Code / MCP / Playwright / Node.js）
> 为 5600+ 文件的 Vue 2.7 大型 ERP 建设 AI 编程基础设施：统一规范与技能库、团队共享记忆、多角色协同开发流程、无人值守开发网关与质量门禁。
> 参与/负责 XX 模块，AI 辅助开发覆盖率达 XX%，需求交付周期由 X 天降至 Y 天。

## 6.2 职责 bullet（按你实际参与度挑选，别全写）

- 参与建设**单一来源的 AI 配置体系**：以 `ai/` 为唯一真相源，通过跨平台 symlink/junction 分发到 Claude Code、Antigravity、Gemini，`npm install` / `git pull` 自动注册，消除多工具配置漂移。
- 参与设计**分层技能库**：将项目组件库用法、hooks 接线、Service 规范、页面模板沉淀为 8 个 Skill，采用"入口文档 + references 按需加载"控制上下文成本。
- 参与建设**团队记忆库**（约 140 条）：索引化组织高频踩坑经验，建立"只沉淀共性经验"的治理原则，并配套合并冲突自动解决脚本。
- 参与**无人值守开发网关**：实现方案评估 → 人工决策 → 开发 → 验收 → 自愈 → 提交的完整链路，支持 worktree 隔离、并发队列、30s 进度回调与中断恢复。
- 参与**质量门禁体系**：L1 静态校验（计划比对/import 完整性/规范）+ L2 浏览器校验（控制台红线/设计系统样式扫描）+ 七维 E2E 用例标准，high 级问题自愈一轮。
- 参与**AI 效能度量**：解析会话转录统计净工时、Token、成本、改动文件与轮次，为 AI 投入产出提供可量化依据。
- 参与**外部资料接入**：Apifox CLI、飞书 MCP、腾讯/企微文档脚本、原型无头浏览器抓取，解决"AI 拿不到需求就瞎编"的根因。
- 参与**交付契约设计**：接口清单、变更影响面、E2E 报告、人工验收清单的结构化输出，让 AI 产出可被平台解析入库与追踪。

## 6.3 可用的真实量化数据

| 指标 | 数值 |
|---|---|
| 网关代码量 | 7691 行（单文件，含 E2E/验收/度量子模块） |
| 技能数 | 8 个自定义 + 8 个 Apifox 官方 |
| 记忆条目 | 约 140 条 |
| 需求级 E2E 用例 | 17 份 |
| 交接文档 / 提示词日志 | 27 篇 / 173 篇 |
| 并发与回调 | 3 并发、30s 进度推送、1 轮自愈 |

## 6.4 关键词（简历/自我介绍埋点）

`Context Engineering`、`Prompt Engineering`、`Agent Orchestration`、`Multi-Agent Collaboration`、`Eval & Guardrails`、`AI-assisted Code Review`、`MCP (Model Context Protocol)`、`Playwright E2E`、`Worktree Isolation`、`Token Cost Optimization`。

---

# 七、面试问答（按被问概率排序）

**Q1：这和直接用 Copilot / Cursor 有什么区别？**
Copilot 解决"这一行怎么写"，这套解决"一个需求怎么被稳定交付"：规范约束产出形态、技能固化最佳实践、记忆避免重复犯错、门禁保证不退化、度量证明收益。本质是把 AI 从"补全工具"变成"可管理的生产资源"。

**Q2：Skill 和一段长 Prompt 有什么区别？**
三点：① 分层按需加载，不一次性占满上下文；② 有触发条件（何时用/何时不用），避免滥用；③ 可被多工具共享、可版本管理、可被 slash 命令调用。长 Prompt 是一次性的，Skill 是资产。

**Q3：怎么保证 AI 产出符合项目规范？**
不靠"请遵守规范"，靠三道硬约束：① `CLAUDE.md` 写成可判定的规则（禁用原生 Element、`v-model:xxx` 禁止、表尾 `showFooter` 必须动态绑定）；② 方案/代码产出必须引用规范文档编号；③ 提交前 `/hjerp-review` + L1 静态校验兜底。

**Q4：记忆库会不会越写越乱、越写越贵？**
会，所以有三条治理：只记共性经验（不记业务流水账）、索引 + 按需加载（不全文注入）、冲突脚本保证合并正确。另外记忆是"经验"不是"事实源"，涉及当前状态的结论仍要读代码验证。

**Q5：无人值守怎么保证质量？**
分层：静态校验（确定性、0 token）→ 浏览器冒烟（渲染/接口/控制台）→ E2E 七维用例 → 自愈一轮 → 门禁（fail 阻断或 warn 观察）。同时承认边界：**能证明"方案说的事都做了"，不能证明"方案就是需求要的"**——所以保留人工决策点和人工验收清单。

**Q6：怎么防止 AI 改坏代码 / 越权操作？**
① worktree 隔离，主分支不受影响；② 权限白名单限制可执行命令；③ 只允许在 `.ai-tmp/` 写临时产物；④ 验收不通过不允许 commit；⑤ 自愈只给一轮，防止反复试错扩大改动面。

**Q7：E2E 用例怎么保证不是"把人工步骤抄一遍"？**
用七维覆盖标准 + 数量下限公式 + `spec-audit` 静态审计。历史教训是 AI 按"最小人工步骤"写了 6 条却漏了回显、边界、反向断言，所以标准里明确"写操作必须有数据层断言"。

**Q8：Token 成本怎么控制？**
① 确定性检查优先（L1 零 token）；② 自愈只一轮；③ 渐进式披露减少上下文；④ 长任务支持 `--resume` 复用会话；⑤ E2E 分档（off/smoke/manual/full），日常用 manual 不跑全量；⑥ 用 metrics 监控 tokens/task，异常任务可定位。

**Q9：Claude、Gemini、Cursor 怎么统一？**
`ai/` 单一来源 + 链接分发。Claude 走原生 skill 发现；Gemini/Antigravity 走 `GEMINI.md` 指针 + 项目级 skill 链接；Cursor/Copilot 通过规则文件指向 `CLAUDE.md`。

**Q10：如果让你从 0 搭一套，你会怎么做？**
先立规范（可判定的规则）→ 再做最小技能（列表页模板，收益最快）→ 然后记忆库（从真实踩坑开始，不要预写）→ 最后才做自动化和门禁。顺序反了会得到一堆没人用的提示词。

**Q11：最大的坑是什么？**
三个真实坑：① 工具各存一份配置导致"改了不生效"；② `MEMORY.md` 每次合并必冲突，人工看冲突标记取一侧会丢条目；③ `claude -p` 只输出最后一条消息，方案正文会丢，必须从会话转录恢复。

---

# 八、可改进点（面试展示批判性思维）

| 问题 | 现状 | 建议 |
|---|---|---|
| 任务状态存内存 | 网关重启任务全丢，worktree 残留无法续跑 | 落盘 SQLite/JSON + 启动恢复 |
| 并发固定 3 | 挂起任务会占满槽位直到 watchdog | 按任务复杂度动态配额 |
| 方案批评者未落地 | 设计文档提到 critic，代码中未见实现 | 先做"事实核验"（接口/Schema 是否存在）再扩 |
| MCP 凭据在配置文件中 | `ai/config/mcp.json` 含飞书 app 凭据 | 改环境变量注入 + 密钥管理，历史提交轮换 |
| 记忆库规模增长 | 约 140 条，检索靠索引人工判断 | 加标签/向量检索 + 定期归档过期条目 |
| Windows 链接差异 | junction/hardlink 与 symlink 行为不完全一致 | 统一用 setup.js 自检 + CI 校验链接完整性 |

---

# 九、写简历前的三个提醒

1. **区分"团队成果"和"个人成果"**：这套体系明显是多人长期迭代的产物（`docs/prompt` 按人归档、记忆带 `originSessionId`）。写"参与建设/负责其中 X 模块"比写"我设计了整套体系"更可信，也更抗追问。
2. **准备 2~3 个能落到代码的细节**：比如"为什么 Windows 的 memory 要用 junction 不用 hardlink"、"`MEMORY.md` 冲突脚本怎么判断并集"、"L1 静态校验具体查哪几项"。能说出实现细节，可信度立刻不同。
3. **不要泄露公司内部信息**：简历/面试里用"某跨境电商 ERP"代替公司名，别贴禅道链接、内部域名、任何 token/密钥（`mcp.json` 里的飞书凭据尤其不能出现在公开材料里）。