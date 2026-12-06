# AI Coding 新手入门（ERP_WEB 项目）

> 面向第一次接触本项目 AI 编程配置的同学。
> 目标：**看完能自己跑通一条需求，并说清这套配置为什么这么设计**。
> 阅读顺序建议：§1 → §2 → §3（上手）→ §4（工作流）→ §5（质量保障）→ §7（面试）。§6 是已知坑，选读。


## 0. 30 秒版

1. `npm install` → 自动把 AI 配置链接好。
2. 打开 Claude Code（或 Antigravity），它会自动读到项目规范 `CLAUDE.md`。
3. 干活时用 `/hjerp-` 开头的团队指令。
4. **只改 `ai/` 里的文件**，不要改 `.claude/`、`.agents/`、`.gemini/`（它们只是链接，且不进 git）。
5. 卡住就 `node ai/setup.js` 看结尾是不是 `🎉 配置完成！`。

---

## 1. 先搞懂 5 个名词（用「新员工入职」类比）

| 名词 | 项目里的位置 | 类比 | 作用 |
|---|---|---|---|
| **AI 工具** | Claude Code / Antigravity / Cursor / Copilot | 新来的实习生 | 帮你写代码，但它**不了解项目** |
| **规范（Rules）** | 根目录 `CLAUDE.md` | 员工手册 | 每次会话必读：「代码必须这么写」 |
| **Skill** | `ai/skills/hjerp-*/SKILL.md` | 标准作业流程（SOP） | 一件事按哪几步做；在 Claude Code 里就是一个 `/hjerp-xxx` 指令 |
| **Memory** | `ai/memory/*.md` + `MEMORY.md` 索引 | 交接班笔记 | 以前踩过什么坑、怎么绕；**按需检索，不是全读** |
| **机械配置** | `ai/config/*.json` | 门禁卡权限 | AI 被允许跑哪些命令、能用哪些外部工具 |

**一句话**：`CLAUDE.md` 管「必须怎样」，skill 管「按什么步骤」，memory 管「别再踩坑」，config 管「能干什么」。

> 新手最容易犯的错：把「这个组件要传 `checkedRecord`」写进 memory。
> memory 是**按需读**的，AI 可能根本不翻；**硬约束要写进 `CLAUDE.md`** 才会每次生效。

---

## 2. 配置全景

### 2.1 唯一真相源 + 链接机制

```
        ai/                        （进 git，全团队共享，唯一真相源）
        ├── config/claude-settings.json  ──链接──►  .claude/settings.json      权限 + hook
        ├── config/mcp.json              ──链接──►  .mcp.json                  飞书 MCP
        ├── skills/hjerp-xxx/            ──链接──►  .claude/skills/hjerp-xxx   你的 /hjerp- 指令
        │                                ──链接──►  .agents/skills/hjerp-xxx   Antigravity
        └── memory/                      ──链接──►  ~/.claude/projects/<项目>/memory  AI 长期记忆
```

三个必须记住的结论：

- **改 AI 行为 → 改 `ai/`**，改完立刻生效，不用重启（链接是实时指向的）。
- **改 `.claude/` 等于改快捷方式**，白干，而且别人拿不到（`.claude` / `.agents` / `.gemini` / `.mcp.json` 都在 `.gitignore` 里）。
- 「别人的配置我没同步到」→ 答案永远是 `git pull` + `node ai/setup.js`，不是找人拷文件。

### 2.2 四层配置，别放反

| 层 | 文件 | 回答的问题 | 谁能改 | 进 git |
|---|---|---|---|---|
| 规范 | `CLAUDE.md` | 代码必须怎么写 | 负责人，慎改 | ✅ |
| 流程 | `ai/skills/*/SKILL.md` | 一件事按什么步骤做 | 谁沉淀谁加 | ✅ |
| 经验 | `ai/memory/*.md` | 以前踩过什么坑 | 任何人 | ✅ |
| 机械配置 | `ai/config/*` | AI 能执行什么命令 | 谨慎（影响安全） | ✅ |
| 个人覆盖 | `.claude/settings.local.json` | 我本机才需要的权限 | 你自己 | ❌ |

**个人权限写 `settings.local.json`**，别去改共享模板给全团队添堵。

### 2.3 8 个团队 Skill（`/hjerp-` 联想）

| 指令 | 什么时候用 | 备注 |
|---|---|---|
| `/hjerp-dev-squad` | 新页面 / 重构 / 多文件联动需求 | 最重、能力强；**小改动别用**（要顺序读一堆 references，又慢又贵） |
| `/hjerp-gen-list` | 要一个「查询+表格+分页+弹窗增删改」列表页 | 骨架模板 + 完形填空 |
| `/hjerp-to-setup` | 老 Options API 组件 → `<script setup>` | 无损重构 |
| `/hjerp-review` | 提交前自查 diff | 规范 + bug + 安全 + 性能 |
| `/hjerp-translate` | 硬编码中文 → `$t()` 国际化 | 3 段式 key 命名 |
| `/hjerp-gen-msg` | 根据 diff 生成 commit message | **只生成，不替你提交** |
| `/hjerp-merge-resolve` | `ai/memory/` 合并冲突 | 该目录几乎每次跨分支合并都冲突 |
| `/hjerp-modern-web-guidance` | 页面层自建结构（a11y / 图片 / 表单语义） | 严禁用它替换 hj 组件 |

> `ai/README.md` 的目录树只列了 6 个 skill，实际是 8 个；以 `ai/skills/` 实际目录为准。

---

## 3. 5 分钟上手

### 第一步：装依赖（自动建好所有链接）

```bash
npm install
```

`package.json` 的 `prepare` 脚本会自动执行 `husky install && node ai/setup.js`，于是 skill 链接、settings 链接、memory 链接、git hook（`git pull` / `checkout` 后自动重跑 setup）全部就位。

怀疑链接不对时单独补跑：

```bash
node ai/setup.js
```

**验收标准**：结尾打印 `🎉 配置完成！所有链接验证通过。`；出现 `❌ xxx 链接异常` 就是没配好。

### 第二步：选一个工具打开项目

| 工具 | 自动读到什么 |
|---|---|
| Claude Code | `CLAUDE.md`（规范）+ `.claude/skills`（指令）+ `.claude/settings.json`（权限）+ memory |
| Antigravity / Gemini | `GEMINI.md`（指向 `CLAUDE.md`）+ `.agents/AGENTS.md`、`.agents/rules` + skills |
| Copilot / Cursor | 只能用 `CLAUDE.md` 的内容，需自己指过去，本项目未自动化 |

### 第三步：自检清单（30 秒）

| 检查项 | 期望 |
|---|---|
| `.claude/settings.json` | 是链接（`ls -l` 看到 `-> ../ai/config/claude-settings.json`） |
| `.claude/skills/` | 含 `ai/skills` 下全部 8 个 `hjerp-*` |
| `.mcp.json` | 是链接，指向 `ai/config/mcp.json` |
| `~/.claude/projects/<slug>/memory` | 是链接，指向 `ai/memory` |
| `.git/hooks/post-merge` | 内容含 `ai/setup.js` |
| 输入 `/hjerp-` | 能联想出 6 个以上团队指令 |

### 常见症状 → 原因

| 症状 | 处理 |
|---|---|
| `/hjerp-xxx` 联想不出来 | `node ai/setup.js`；仍无则检查 `SKILL.md` frontmatter 是否有 `name` / `description` |
| 改了 `ai/config/claude-settings.json`，AI 还在问权限 | `.claude/settings.json` 被编辑器存成了真文件，跑 `node ai/setup.js` 重建 |
| AI 完全不提项目规范 | 工具没读到 `CLAUDE.md`：确认在**项目根目录**启动；Antigravity 走 `GEMINI.md` |
| 飞书 MCP 用不了 | `.mcp.json` 不是链接 / 没 `npm install`；MCP 需能联网拉 `npx @larksuiteoapi/lark-mcp` |
| 每条命令卡一下又没输出 | `settings.json` 的 hook 在调 `code-review-graph`（未安装时静默失败，`\|\| true` 吞掉），属已知噪音 |

### 需要重新跑 `setup.js` 的场景

- 新增了一个 skill **目录**（如 `ai/skills/erp-xxx/`）
- Windows 下往已有 skill 新增了文件
- 换电脑 / 重装依赖后（git hook 是 `npm install` 时装进 `.git/hooks/` 的，不进 git）

> 结论：**加/改 skill 后手动跑一次 `node ai/setup.js` 是最稳的习惯**，别完全依赖 `git pull` 自动同步。

---

## 4. AI Coding 工作流

### 4.1 总流程（记住这张图就够）

```
需求（禅道/飞书/腾讯文档/口头）
   ↓ ① 拿资料：读文档、抓原型、查 Apifox（禁止 WebFetch 硬抓）
   ↓ ② 读上下文：CLAUDE.md 规范 + ai/memory/MEMORY.md 索引（挑 1~2 篇）
   ↓ ③ 选 Skill：小改动=普通对话；页面级需求=/hjerp-dev-squad 等
   ↓ ④ 出方案：场景识别 → 受影响文件 → 组件树 → Hooks 接线 → 风险
   ↓ ⑤ 编码：UX/UI + 逻辑 → Service/接口
   ↓ ⑥ 自测：QA 自动接力（Playwright + lint 只跑变更文件）
   ↓ ⑦ 审查：/hjerp-review（High 必修、Low 丢弃）
   ↓ ⑧ 交付：/hjerp-gen-msg 生成提交信息 → 你自己确认后提交
   ↓ ⑨ 沉淀：新坑写 ai/memory/ + MEMORY.md 追加一行
```

### 4.2 按任务类型选路径

| 任务 | 用什么 | 为什么 |
|---|---|---|
| 改个按钮文案 / 调常量 / 改样式 | **普通对话** | 拉起 dev-squad 要顺序读一堆 references，成本高、耗时长 |
| 新页面 / 重构 / 多组件联动 | `/hjerp-dev-squad` | 需要方案设计 + 多角色协作 + 质量验收 |
| 标准 CRUD 列表页 | `/hjerp-gen-list` | 黄金模板 + 填空，产出稳定 |
| 老组件现代化 | `/hjerp-to-setup` | 有语法映射表，避免漏 method/watch |
| 提交前 | `/hjerp-review` + `/hjerp-gen-msg` | 先查问题，再写提交信息 |
| 硬编码中文 | `/hjerp-translate` | 强制 3 段式 key、优先复用既有 key |
| memory 冲突 | `/hjerp-merge-resolve` | 有脚本按内容并集判定，别手改冲突标记 |

### 4.3 `/hjerp-dev-squad` 四阶段（核心工作流）

| Phase | 角色 | 必读文档（**强制，不可跳过**） | 产出 |
|---|---|---|---|
| 1 架构师 | 方案设计 + 场景识别 | `architect.md`、`components.md`、`canonical-patterns.md` + `scenarios/*.md` | Implementation Plan + `.ai-tmp/task-<需求ID>.md` 看板 |
| 2 UX/UI + 逻辑 | 并行开发 | `ux-ui.md`、`logic-expert.md`、`components.md`、`canonical-patterns.md` | `.vue` + hooks + `config.js` |
| 3 API | 接口联调 | `api-specialist.md` | Service 文件更新 |
| 4 QA | 质量验收（**自动接力**） | `qa-expert.md`（列表页再读 `list-page-qa-test.md`） | 测试报告 + lint 结果 + 修复记录 |

三条铁律：

1. **先读文档，再写代码**。本项目有大量自定义组件封装与命名约定，不读就写 = 100% 返工。
2. **Phase 4 必须自动接力**，不能等用户催；代码改完就进 QA。
3. **Phase 1 不完成不进 Phase 2**；方案是后续所有工作的地基。

Phase 1 的「场景识别」会自动装载特化规则：重构 / 新增列表页 / 新增表单 / 详情页 / 数据看板 / 导入导出长任务。

### 4.4 资料获取：这些链接不能直接抓

| 资料类型 | 正确姿势 | 原因 |
|---|---|---|
| 飞书文档 / Wiki | 飞书 MCP：`wiki_v2_space_getNode` → `docx_v1_document_rawContent`；图片用 `node ai/scripts/feishu_doc_images.js "<URL>"` | `rawContent` 会丢图，只剩占位 |
| 腾讯 / 企微文档 | `NODE_PATH=$(pwd)/node_modules node ai/scripts/qqdoc_fetch.js "<URL>" [--depth=2]` | 正文是 canvas 渲染，WebFetch 只能拿到空壳 |
| 原型（CoDesign / Axure / 蓝湖） | `NODE_PATH=$(pwd)/node_modules node ai/playwright/fetch-prototype.js "<URL>" [--crawl] [--code=1234]` | 纯 JS SPA，必须无头浏览器渲染后提取 |
| 禅道需求 | `node ai/scripts/zentao_story.js "<URL>"` | — |
| Apifox 接口文档 | `apifox endpoint get <id> --project <projectId>`（CLI） | Apifox 是 SPA，**严禁 WebFetch/curl 抓 HTML** |

**抓到的东西必须真看**：原型/设计图的截图要逐张 Read，再翻译成交互规格；否则 UI 细节全靠猜。

**优先级（冲突时）**：需求文档（字段数据） > 公共组件（组件表现） > 设计图（视觉布局） > 自行判断。

### 4.5 写好提示词（新手收益最高的一件事）

差的提问：

```
帮我写一个列表页
```

好的提问（给上下文 + 给资料 + 给约束 + 说清验收）：

```
用 /hjerp-gen-list 生成「PO 发票监控」列表页。
需求文档：https://xxx.feishu.cn/docx/xxxx
接口文档：https://app.apifox.com/link/project/2362453/apis/api-12345
约束：只用 @/components/hj 组件；Service 放 src/service/finance/；列配置抽到 config.js
验收：查询/重置/分页/导出/批量删除可用，eslint 0 error
```

四条通用技巧：

1. **给链接，别复述**：文档/原型/接口直接甩链接，让工具按标准动作去抓。
2. **说清「不做」**：如「不要改 `src/components/hj/`」「不要新增依赖」。
3. **要求先出方案再动手**：复杂需求先要 Implementation Plan，确认后再编码。
4. **让它自证**：要求输出「引用了哪条规范 / 哪篇 memory」，能立刻发现它在瞎编。

### 4.6 无人值守管线（进阶，新人先跳过）

`ai/webhook/` 是一个 3800 端口的网关：外部平台（禅道增强平台）POST 需求 → 网关建分支 `feature/dev/ai/{需求ID}` → Claude 自动出方案 → 人工 `agree/modify/terminate` → 自动开发 → 终局验收 → 自动 commit + push。

**识别方式**：会话首条消息带 `【任务执行指令】` / `【禅道需求标题】` 等标记 = 管线模式，另一端**没有人**。此时纪律是：

1. 禁止提问、禁止索要资料（材料已随消息给全）。
2. 缺料就**臆测**，不阻塞：接口标 `"status": "guessed"`。
3. 输出契约必须齐全（见 §5.7）。

自己手敲对话不会触发管线模式；但看到这些标记时**别在中间插话**。

---

## 5. AI 质量保障

思路一句话：**不指望 AI 自觉，而是用「规范 → 自测 → 审查 → 门禁」四道关把它夹住。**

```
事前：CLAUDE.md 硬约束 + memory 避坑（让 AI 不写错）
事中：QA 自动接力（Playwright 真实浏览器 + lint）—— 让 AI 自己发现错
事后：/hjerp-review 分级审查 + E2E 验收 + 管线门禁 —— 不合格不许提交
兜底：人工验收清单 / 人工配合事项 —— 把 AI 做不到的明确交出去
```

### 5.1 第一道：规范层（`CLAUDE.md` 高频红线）

这些是 AI 最容易写错、也是 review 必查的：

| 类别 | 红线 |
|---|---|
| 语法 | 新组件必须 `<script setup>`，禁 Options API / Mixins；`<template>` 不能直接挂 `:key`（要放真实 DOM 上） |
| 组件 | **禁止原生 `el-*`**，用 `@/components/hj` 的 `Table`/`Form`/`Modal`/`Pagination`/`Wrap`/`EditTable`；Element 只能用 `E` 前缀版 |
| Hooks | `formConfig` **必须直接解构自 `useForm`**（外部自建 computed 会导致下拉永远无数据）；接线顺序 `useForm → usePagination → useFilterTag → useTable` 不可颠倒 |
| 状态 | 表单更新必须 `setFormData({ ...formData.value, key: val })` 整体替换；严禁 `formData.value[key] = val`；严禁传部分对象（内部 `cloneDeep` 会丢字段） |
| 接口 | Service 函数必须 `Http` 开头 + named export；每个请求显式 `baseURL`；分页参数 `page`/`rows`（不是 `pageNum`/`pageSize`）；GET 用 `{ params: data }` |
| 交互 | 异步按钮必须 `:loading`；成功要 `useMsg()` 的 `showMsg({ msg })`（**对象参数**）；删除/批量必须 `useConfirm()` 二次确认（`confirmAsync({ content, onOk })`，**对象参数**） |
| 体积 | 单文件 ≤ 800 行、单函数 ≤ 50 行、圈复杂度 ≤ 10、参数 ≤ 4；超长抽 hooks、配置抽 `config.js` |
| 风格 | `eslint-config-ali`：单引号、无分号、禁 `var`、禁 `==`、禁嵌套三元；注释必须中文 |
| 禁区 | **不得修改 `src/components/hj/`**（bug 一律页面层 props 规避）；临时产物只放 `.ai-tmp/`，禁 `/tmp` |

### 5.2 第二道：记忆层（避坑清单）

`ai/memory/` 有 140+ 篇，**绝不能全读**。正确姿势（`CLAUDE.md` §10）：

1. 读 `ai/memory/MEMORY.md` 索引 → 按关键词挑 1~2 篇 → 只读命中的。
2. 发现新坑 → 写 `ai/memory/<主题>.md`，并在 `MEMORY.md` **追加一行**（不要改写已有行——那是每次合并冲突的根因）。
3. 只记**共性经验**（组件陷阱、Hooks 规律、通用模式），不记具体业务功能日志。
4. 严禁写入密钥 / token。

索引里沉淀的典型坑（举例）：`hjSelect` options 要用 `name` 字段、`useTable` 首查参数坑、`Table` 配 `name` 后插槽列必须带 `field`、axios `get` 只接受 2 参、i18n 必须 3 段式 key、Apifox 禁 WebFetch……

### 5.3 第三道：QA 自动自测

QA Phase 不是「写几个断言敷衍」，而是：

- **确认变更范围**：`git diff --name-only HEAD` → 区分新增 / 重构 / 修改；重构必须做**新旧对比测试**。
- **设计图还原度对照**（有设计图时优先于功能测试）：逐区域列对照表（搜索栏字段数/顺序、按钮区、表格列、弹窗布局），任何 ❌ 视为 Bug，修复后重新对照到 100%。
- **按页面类型列测试清单**：列表页要覆盖加载/搜索/重置/分页/排序/勾选/导出/增删改/空态/错误态/FilterTag/刷新/Table `name` 规范；弹窗要覆盖新增&编辑模式、每个字段、校验、提交成功&失败、loading、取消。
- **真跑浏览器**：Playwright（`ai/playwright/auto-login.js` 自动登录、`helpers.js` 辅助函数），环境主机**不用 localhost**：
  - UAT `http://dev-erm.ehengjian.com:8443` / Test `http://test-erm.ehengjian.com:8443` / Pre / Prod
  - 路由是 **history 模式、无 `#/`、统一 `/home/` 前缀**：`{baseURL}/home/{module}/{page}`
- **lint 只跑变更文件**（禁止全局 `npm run lint` 污染无关文件）：
  ```bash
  git diff --name-only HEAD | grep -E '\.(vue|js)$' | xargs npx eslint --fix
  ```
- **发现问题自己修**，不做「报告工」。

### 5.4 第四道：`/hjerp-review` 代码审查

- **范围**：只审本次 diff 新增/修改的行；基准分支默认 `master`（**严禁用 `dev`**，已废弃）；支持 MR 编号 `!20979`、分支合并、指定 commit、当前改动。
- **四组清单**：
  - A 通用：正确性 / 安全 / 性能 / 可维护性 / 测试覆盖
  - B 前端 Vue 2.7 专项：命名拼写、死代码、硬编码、`var`/`==`、嵌套三元、Hooks 顶层调用、不可变更新、模板纯净、XSS / `eval` / 原型链污染
  - C 项目规范（`CLAUDE.md` 合规）：见 §5.1
  - D 健壮性易漏项：定时器与事件监听必须解绑、递归轮询要有上限、边界值 `0`/`''`/`null`、URL 已嵌 param 勿重复放 `params`、axios `get` 只 2 参、`fetch` 先查 `res.ok`、空 `catch` 吞错、`console.log` 清理
- **分级与降噪**：

  | 级别 | 含义 | 处理 |
  |---|---|---|
  | High ✋ | 明确 bug、安全漏洞、资源泄漏、边界错误、严重违规 | 必须改，给修复建议 |
  | Medium 💡 | 依赖上下文的担忧、性能/风格建议 | 报告 |
  | Low 📥 | 疑似误报、吹毛求疵 | **默认丢弃**，避免噪音淹没重点 |

- **交付**：生成 HTML 可视化报告到 `.ai-tmp/<主题>-审查报告.html` 并自动打开（红=原代码，绿=修复建议）。
- **纪律**：关联文件只用于**确认**问题，不把关联文件里的其他问题当本次评论主体。

### 5.5 E2E 自动化验收

**触发**：仅当会话首条消息含 `【验收测试收尾】` 段时强制生效（由网关按开关注入）。人工任务只有你明确要求跑 E2E 才适用。

设施（随分支维护，勿破坏）：

| 产物 | 位置 |
|---|---|
| 运行器 | `docs/e2e/ai/runner.js`（自包含，无新增依赖） |
| 用例 | `docs/e2e/ai/story-{禅道需求ID}.spec.js`（每需求一个，可回归） |
| 报告 | `.ai-tmp/e2e-runs/story-{id}/round-N.json` 与 `latest.json` |

运行器内置：全平台 2 并发文件锁（跨 worktree 共享）、单套件 15 分钟预算、失败重试 1 次（通过记 `flaky`）、失败自动截图 + dump。

正式运行（**禁止改用 `npx playwright test`**，项目没装那个框架）：

```bash
E2E_LOCK_DIR="<主仓库路径>/.ai-tmp/e2e-locks" node docs/e2e/ai/story-{禅道需求ID}.spec.js
```

结果只看 stdout 的 `---E2E-RESULT---` 块或 `latest.json`。

**用例质量标准**（`ai/webhook/E2E-CASE-STANDARD.md`，血泪教训：#15105 按人工步骤 1:1 抄了 6 条用例，实际漏了悬停释义、保存后重开回显、长度边界）：

- 单条要求 Q1~Q5：标题是**可判定的业务结果**；写操作必须有**数据层断言**（payload / 调用次数 / 落库）；自备数据可单独重跑；失败信息说清「期望 vs 实际」；选择器优先 `data-testid` / role / 文本。
- **七维覆盖，缺一维即不完整**：

  | 维度 | 要求 |
  |---|---|
  | D1 变更面 | `change-map.routes` 每个路由 ≥1 条正向用例 |
  | D2 字段契约 | 每个新增/变更字段 ≥1 条提交值断言 |
  | D3 业务规则 | 每条硬规则（锁定/互斥/兜底/必填/长度/权限）各 1 条 |
  | D4 回显与重入 | 保存后**重开/刷新**值与形态正确（专治前端态竞态） |
  | D5 边界 | 空值、超长、临界（0/1/上限） |
  | D6 反向断言 | 形态 A **不得**提交 B 字段，切走后不残留 |
  | D7 异常与权限 | 无权限入口不渲染；接口失败有可读提示 |

- 数量下限：`N ≥ max(6, 变更面数 × 2 + 硬规则数)`，且每个新增字段 ≥1 条 payload 断言。下限不是目标，不许凑「页面能打开」。
- 禁止项：人工步骤 1:1 转译、只断 UI 可见、一条用例混验多个不相关规则、用不存在的业务 id、用 mock 规避真实接口而不声明。

**修复循环（≤3 轮）**：功能 bug 修业务代码，用例问题修用例；每轮重跑全量；达上限仍失败就如实保留 `fail`。
**红线：严禁为通过测试放宽/删除断言、跳过用例**（确需跳过要在报告 `notes` 写理由）。

**报告语义**：`pass` 全绿 / `fail` 有失败 / `partial` 环境阻塞未完成全量；**不可虚报 `pass`**。

### 5.6 管线开关与门禁

**唯一配置入口**：`ai/webhook/pipeline-flags.json`（网关每个任务启动读一次，改完保存即对后续任务生效，无需重启）。

| 开关 | 当前值 | 取值含义 |
|---|---|---|
| `e2eAcceptance` | `manual` | `off` 不注入收尾段、AI 不落用例不跑；`smoke` 网关代跑浏览器冒烟（AI 零 token）；`full` AI 落用例并跑 Playwright 回传报告；`manual` 网关冒烟做门禁、AI 只落盘用例不执行，完整用例由人在平台按需触发 |
| `e2eGate` | `warn` | `fail` 报告 fail 即阻断提交；`warn` 只回传不阻断（新规则观察期） |
| `caseAutoRepair` | `false_positive` | 失败后自动修复策略：`off` / `false_positive`（只自动修用例写法问题，真缺陷只回传结论）/ `all`（真缺陷也自动改业务代码，最贵） |
| `autoDevServer` | `true` | 跑用例前自动确保 dev server（复用 8443-8446 或自动起 vue-cli） |
| `acceptanceCheck` | `on` | 验收条目对账：`plan.acceptance` 与实际改动/`change-map`/用例标题做确定性匹配，零 token、不阻断 |

`blocked`（dev server 不可达 / 登录失败等环境问题）**永远不阻断**。

**终局验收 `ai/webhook/verify.js`**（commit 前跑，分层自适应）：

- **L1 静态（必跑，不依赖浏览器）**：计划文件比对 / import 引用完整性 / 项目规范 / 字段清单对齐。
- **L2 浏览器视觉（环境够才跑）**：dev server 探测 + 页面截图 + 控制台红线 + 设计图粗比对（字号档位/行高/主色/横向溢出等设计系统不变量被破坏 → `high`，驱动门禁驳回）。

另有 `ai/webhook/spec-audit.js`：对落盘用例做静态审计（查 D2/D4/D5/D6/D7 是否有命中、条数是否达下限），**只给结论、不阻断**。

### 5.7 输出契约（自动化管线强制，人工会话也建议照抄）

任务最后一条消息末尾固定输出，供平台解析入库：

| 产物 | 形式 | 内容 |
|---|---|---|
| 接口清单 | ` ```api-inventory ` JSON | `[{ name, method, url, requestFields, responseFields, status, note }]`，`status` ∈ `guessed`（无文档臆测）/ `documented` / `integrated` |
| 变更影响面 | ` ```change-map ` JSON | `routes[]`（路由/页面/新增或修改/菜单）+ `entries[]`（每个按钮/字段/操作/弹窗，及其 `e2e` 覆盖用例标题，无覆盖填 `null`） |
| 提交信息 | ` ```commit-message ` JSON | `{ subject, body }`，Conventional Commits，基于**最终实际改动** |
| 人工验收清单 | `【人工验收清单】` 小节 | 只列自动化**没覆盖**、必须人工操作的步骤：`- [入口名] 路由:/path \| 步骤:xxx \| 预期:xxx` |
| 人工配合事项 | `【人工配合事项】` 小节 | `- [type] 内容`，type ∈ `permission` / `menu` / `config` / `interface` / `other` |
| 交接文档 | `docs/dev/{YYYY-MM-DD}-{禅道需求ID}-{需求标题}.md` | 需求要点 / 实现概览 / 待完善 TODO / 风险与已知限制（含臆测接口）/ 本地验证方式 / 关联产物 |
| 测试报告 | ` ```test-report ` JSON | §13 触发时追加，运行器报告**原样粘贴** |

配套的接口纪律：新接口用 `@/service/mock` 的 `mockable(realFn, mockFactory)` 包装，全局开关 `VUE_APP_API_MOCK=true`（编译期、默认关），组件内禁止出现 mock 分支。

### 5.8 人工兜底：AI 明确不做的事

- **不替你提交**：`/hjerp-gen-msg`、`/hjerp-merge-resolve` 都只给建议，`git commit` / `push` 由你确认（管线模式除外）。
- **不改 `src/components/hj/`**：组件 bug 一律页面层规避。
- **不引入新依赖**（如消毒库、测试框架）。
- **不猜原型内容**：抓不到就按文档排查（调 `WAIT_MS`、补 `--code=`、加 `--crawl`），仍不行才请人给。
- 涉及提交、推送、删文件时**自己确认一遍**——权限白名单很宽（见 §6）。

### 5.9 提交前 10 条自检

```
[ ] 1. node ai/setup.js 结尾是 🎉（配置健康）
[ ] 2. 新组件是 <script setup>，无原生 el-*，无 Options API
[ ] 3. formConfig 直接解构自 useForm；表单更新用 setFormData 整体替换
[ ] 4. Service 函数 Http 开头 + named export + 显式 baseURL；分页映射 page/rows
[ ] 5. showMsg / confirmAsync 都是对象参数；异步按钮有 :loading
[ ] 6. 单文件 ≤800 行、单函数 ≤50 行；配置抽到 config.js
[ ] 7. lint 只跑变更文件且 0 error
[ ] 8. Playwright 跑过主流程 + 边界 + 空态/错误态（重构还做了新旧对比）
[ ] 9. /hjerp-review 无 High 级问题
[ ] 10. 临时产物只在 .ai-tmp/；没有密钥/绝对路径进代码
```

---

## 6. 已知坑与不合理之处（务必知情）

| 级别 | 问题 | 建议 |
|---|---|---|
| **P0** | `ai/config/mcp.json` 明文写着飞书 `App ID` / `App Secret`，且**已进 git** | 模板只留占位符，真实值走环境变量或 `.mcp.local.json`（gitignore）；**先轮换 Secret** |
| **P0** | 共享权限过宽：`Bash(node *)` + `Bash(python3 *)` + `Bash(curl -s *)` ≈ 任意代码执行 + 任意外发 | 收窄到具体脚本，如 `Bash(node ai/scripts/*.js)`；把「AI 的安全边界 ≈ 你信任它」记在心里 |
| P0 | `settings.json` 残留无效项：`Bash(bash ai/setup.sh)`（文件已不存在）、空 `"mcpServers": {}`（MCP 实际由 `.mcp.json` 提供） | 删掉 |
| P1 | `ai/README.md` 与 `setup.js` 互相矛盾：声称「清理全局 skill 链接」（`cleanLegacy()` 是空函数）、声称「只装项目级」（实际还往 `~/.gemini/config/skills` 装）、Antigravity 发现路径 `.gemini/skills/` 与 `.agents/skills/` 两处并存、说指令来自 `commands` 配置（项目里没有） | 以 `setup.js` 实际行为为准；README 可精简为「设计原则 + 目录表 + 快速开始」 |
| P1 | `.agents/AGENTS.md` 自称「Git 追踪」，实际被 gitignore，每台机器各生成一份 | 改文案或挪到 `ai/` 再链接 |
| P1 | `MEMORY.md` 索引膨胀（最长单行 849 字符、有重复条目、有孤儿记忆） | 一行只留「标题 + ≤60 字结论」，按领域分组，新增前先 grep 同主题 |
| P1 | `.agents/rules/` 把 18+ 篇 memory 当**常驻规则**喂给 Antigravity（每次会话自动加载），而 Claude Code 侧是按需读 | rules 只放真正铁律，其余靠指令按需读 memory |
| P2 | 死代码 / 双份维护：`setupWorkflows()` 依赖不存在的 `ai/workflows/`；`ai/hooks/post-merge` 模板从未被使用（hook 由 `setup.js` 内联写）；`hjerp-dev-squad.skill` zip 快照与目录重复；`ai/memory/ai-config-system.md` 里记的旧 skill 名已不存在；根目录 `MEMORY.md` 与 `ai/memory/MEMORY.md` 同名易写错 | 逐项清理 |
| P2 | 个人配置迁移「整份照搬」，`.claude/settings.local.json` 里残留别的机器的绝对路径；`settings.json.bak.*` 无清理机制 | 只迁仍可解析的 `permissions.allow` |
| P2 | `docs/e2e/ai/` 用例只增不归档 | 按季度归档已完结需求 |

---

## 7. 面试指南

### 7.1 面试官在考什么

三类能力，答的时候按这个顺序组织：

1. **工程化思维**：能不能把「让 AI 写对代码」变成可复用的机制，而不是靠个人盯。
2. **质量意识**：知不知道 AI 会幻觉、会偷懒、会把断言改宽来让自己通过。
3. **取舍判断**：成本（token / 时间）、安全（权限 / 密钥）、效率之间的权衡。

### 7.2 必背 12 问

**Q1：这个项目的 AI 配置是怎么组织的？**
> `ai/` 是唯一真相源并进 git；`.claude/`、`.agents/`、`.gemini/`、`.mcp.json` 全是**链接**且被 gitignore。macOS/Linux 用 symlink，Windows 用 junction/hardlink，所以改 `ai/` 立刻对所有工具生效、无需重启。`setup.js` 负责建链接、装 git hook（post-merge / post-checkout）、合并个人配置。

**Q2：为什么要分四层？**
> 规范（`CLAUDE.md`，每次必读的硬约束）、流程（`skills/*/SKILL.md`，一件事的步骤）、经验（`memory/*.md`，按需检索的避坑）、机械配置（`config/*`，权限与 hook）。分层的意义是**上下文成本可控**：硬约束全量加载，经验按索引检索，避免每轮对话都背着 140 篇文档。

**Q3：Skill 是什么？和 prompt 有什么区别？**
> Skill 是带 frontmatter（`name`/`description`）的可复用工作流，Claude Code 里表现为 `/hjerp-xxx` 斜杠指令。它把「什么时候用、必读哪些文档、按哪几步做、输出什么格式」固化下来，避免每次重新描述需求；还能带 `references/` 强制文档加载和 `resources/` 模板文件。

**Q4：`/hjerp-dev-squad` 为什么设计成五个角色四阶段？**
> 模拟真实团队分工：架构师出方案（场景识别 + 组件树 + Hooks 接线）→ UX/UI 与逻辑并行编码 → API 专家封装 Service → QA 自动验收。核心是**先方案后编码**、**先读文档后写代码**，把大模型的「上来就写」冲动压住。

**Q5：怎么保证 AI 不写出不符合项目规范的代码？**
> 三层：① `CLAUDE.md` 把红线写死（`script setup`、禁原生 `el-*`、`formConfig` 必须解构自 `useForm`、Service 必须 `Http` 开头等）；② skill 里用 `[!CRITICAL]` 强制必读清单，并要求**输出中引用具体规则编号**来验证已读；③ `/hjerp-review` 在提交前做 diff 级合规检查。

**Q6：AI 幻觉怎么防？**
> 靠「证据链」而不是靠信任：Apifox/腾讯文档/原型这类 SPA **禁止 WebFetch**，必须用 CLI 或无头浏览器抓取并落盘，图片逐张 Read；抓不到就按文档排查，不许猜。无接口文档的接口必须标 `"status": "guessed"` 并写进【人工配合事项】。要求 AI 输出「引用了哪条规范/哪篇 memory」可快速识别瞎编。

**Q7：质量保障体系是什么？**
> 四道关：**事前**规范 + memory；**事中** QA 自动接力（Playwright 真浏览器 + 设计图还原度对照 + 只对变更文件跑 lint）；**事后** `/hjerp-review` 分级审查（High 必修、Medium 建议、Low 丢弃降噪）+ E2E 验收 + 管线终局门禁（`verify.js` L1 静态 + L2 视觉）；**兜底**人工验收清单与人工配合事项，把 AI 做不到的显式交出去。

**Q8：E2E 用例怎么保证不是「假测试」？**
> 用 `E2E-CASE-STANDARD.md` 卡质量：单条要满足 Q1~Q5（标题是可判定业务结果、写操作必须有数据层断言、自备数据可单跑、失败信息含期望 vs 实际、选择器不脆弱）；覆盖必须命中七个维度（变更面/字段契约/业务规则/回显重入/边界/反向断言/异常权限），条数下限 `N ≥ max(6, 变更面数×2+硬规则数)`；修复循环 ≤3 轮且**严禁放宽或删除断言**；报告 `status` 不可虚报 `pass`；另有 `spec-audit.js` 做静态审计。历史教训是 #15105：按人工步骤 1:1 抄用例，漏了悬停释义、保存后重开回显、长度边界。

**Q9：为什么 review 要丢弃 Low 级？**
> 宁精勿滥（precision over noise）。AI 审查最容易产出大量疑似误报和吹毛求疵，噪音会淹没真正的高危问题。只审 diff 新增/修改行、关联文件只用于确认问题、Low 默认不展示，是把注意力留给 High/Medium。

**Q10：memory 为什么会冲突？怎么解决？**
> `MEMORY.md` 索引约定「只追加、不改写既有行」，但多人多分支并行时仍会冲突，且历史上出现过「看冲突标记取一侧丢条目」「截断显示导致重复追加」「CRLF/LF 混用导致整文件重写」三种误判。所以有 `/hjerp-merge-resolve`：先用 `memory_merge_resolve.js` 做内容级并集判定（OURS / THEIRS / OURS_PATCH / MANUAL），`--apply` 落盘前备份并做并集校验，`--verify` 必须在 `git add` 之前跑（add 后冲突阶段丢失，无法比对）。

**Q11：这套配置有什么安全风险？你会怎么改？**
> 两个 P0：① `ai/config/mcp.json` 明文飞书 App Secret 且已进 git —— 模板只留占位符、走环境变量或 `.mcp.local.json`，并**轮换 Secret**（历史提交里旧值仍泄露）；② 共享权限 `node *` + `python3 *` + `curl -s *` 等于任意代码执行 + 任意外发，应收窄到具体脚本。原则：AI 的安全边界基本等于「你信任它」，涉及提交/推送/删除仍需人工确认。

**Q12：怎么控制成本？**
> 按任务规模选工具（改文案用普通对话，别拉 dev-squad）；memory 走索引按需读 1~2 篇而非全量；强制文档清单只在对应 Phase 读；E2E 分档（`off` / `smoke` 网关代跑零 token / `manual` 只落盘不执行 / `full` 全跑）；`acceptanceCheck` 这类对账用确定性匹配、零 token；webhook 管线任务默认不检索 modern-web-guidance。

### 7.3 高阶追问（准备好这 4 个）

- **「如果 AI 一直不按规范写，你怎么办？」** → 先看规范是否在 `CLAUDE.md`（每次必读）而不是 memory；再把规则升级成 skill 里的 `[!CRITICAL]` 必读清单 + 输出自证要求；最后在 `/hjerp-review` 清单里加对应维度，让它提交前被拦。
- **「无人值守管线怎么保证不失控？」** → 禁提问 + 缺料臆测并标记 `guessed` + 强制输出契约（`api-inventory` / `change-map` / 人工清单）+ 终局 `verify.js` L1/L2 门禁 + `e2eGate` 决定 fail 是否阻断 + `blocked` 环境问题不阻断、避免误杀。
- **「你怎么判断 AI 的产出可信？」** → 看三样：是否引用了具体规范/组件名、臆测项是否被显式标记、自动化报告是否如实 `fail` 而不是把断言改宽。
- **「这套东西的收益怎么量化？」** → 列表页从「手写半天」到「模板填空 + 自动 lint + 自测」；review 前置减少返工；memory 让同一个坑不踩第二次；管线把重复需求变成无人值守。

### 7.4 实战故事（STAR 模板，挑 2 个讲）

**故事 A：把「AI 写不对」变成机制**
- S：项目有大量自定义 `hj` 组件与 Hooks 接线约定，AI 按通用 Vue 习惯写，下拉框永远「无数据」、表单更新不刷新。
- T：要让 AI 一次写对，而不是每次人工纠正。
- A：把红线写进 `CLAUDE.md`（`formConfig` 必须直接解构自 `useForm`、表单更新必须 `setFormData` 整体替换）；在 `hjerp-dev-squad` 的 Phase 2 加 `[!CRITICAL]` 必读清单并要求输出引用规则编号；把典型坑沉淀到 `ai/memory/ai-pitfall-patterns.md` 并进索引。
- R：同类问题在 review 中基本消失，新人靠 `/hjerp-gen-list` 产出的页面能直接跑通。

**故事 B：E2E 从「看起来有测试」到「真能拦住问题」**
- S：#15105 需求，AI 按交接文档的人工步骤 1:1 写了 6 条用例，评审看似齐全。
- T：找出为什么没拦住真实缺陷。
- A：复盘发现人工步骤天然不含边界、回显、反向断言 → 制定 `E2E-CASE-STANDARD.md`（Q1~Q5 + 七维覆盖 + 数量下限 + 禁止项），补了 `spec-audit.js` 静态审计，并在 `pipeline-flags.json` 引入 `manual` 档（网关冒烟做门禁、完整用例按需人工触发）控制成本。
- R：后续需求漏维能被静态审计提前发现；`e2eGate` 观察期用 `warn` 不阻断，稳定后再切 `fail`。

### 7.5 电梯演讲（背下来）

> 我们把 AI 编程当成「带新人」来管：`CLAUDE.md` 是员工手册，`ai/skills` 是 SOP，`ai/memory` 是交接笔记，`ai/config` 是门禁权限；`ai/` 单一真相源 + 软链接让全团队零维护同步。质量上不靠 AI 自觉，而是四道关：规范约束 → QA 自动自测 → 分级 review → E2E 门禁与人工兜底清单。核心经验是：**能写进机制的别靠提示词，能静态判定的别花 token，该让人确认的别让 AI 决定。**

### 7.6 面试禁忌

- ❌ 说「AI 写完直接提交就行」——本项目明确不代提交。
- ❌ 把 memory 说成「每次都读」——它是按索引检索的，硬约束要写 `CLAUDE.md`。
- ❌ 说「测试全绿就没问题」——要提 `partial` / `flaky` / 环境阻塞，以及「严禁放宽断言」。
- ❌ 忽略安全：明文密钥 + 过宽权限是这套配置最该修的两件事，主动说出来是加分项。
- ❌ 把 README 当圣经——它和 `setup.js` 有已知矛盾，会独立验证才是资深表现。

---

## 8. 一句话总结

- **用**：`npm install` → 打开工具 → `/hjerp-` 指令；卡住跑 `node ai/setup.js`。
- **改**：只改 `ai/`，不改 `.claude/`；个人配置写 `settings.local.json`。
- **记**：共性坑写 `ai/memory/` 并在 `MEMORY.md` 追加一行；硬约束写 `CLAUDE.md`。
- **保**：规范 → 自测 → review → E2E 门禁 → 人工清单，五步别跳。
- **防**：明文密钥、过宽权限，是目前最该修的两件事。

> 更细的机制说明看 [README.md](./README.md)；当前配置里的已知问题清单看 [AI-ONBOARDING.md](./AI-ONBOARDING.md) §8。
