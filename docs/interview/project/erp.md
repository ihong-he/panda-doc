# 一、项目定位（一句话版）

**面向亚马逊跨境电商自研 ERP 的前端系统**：Vue 2.7 大型单页应用，覆盖采购、产品、物流、库存、订单、财务、广告、BI 等约 38 个业务域；通过 Git Submodule 抽离公共组件/工具层，支持多环境、多品牌部署，前端与 7+ 个后端微服务对接。

规模参考（可用于简历，但建议按你实际参与范围收敛表述）：
- `src/views` 下约 **38 个业务域目录**，含子模块共 **5600+ 个 `.vue` 文件**；
- 单文件 ≤ 800 行、单函数 ≤ 50 行、圈复杂度 ≤ 10 的强制规范；
- 37 个 `.env.*` 环境/品牌组合，Docker + docker-compose 部署。

---

# 二、技术栈总览

| 分类 | 技术 | 在项目中的实际用途 |
|---|---|---|
| 核心框架 | **Vue 2.7.14**（Composition API + `<script setup>`） | 新代码统一 Composition API，禁用 Options API / Mixin |
| 路由 / 状态 | Vue Router 3、Vuex 3 | 路由按业务域拆分、懒加载；Vuex 管理权限、字典、财务/物流等模块状态 |
| UI 组件库 | **自研 `hj` 组件库**（Table / Form / Modal / EditTable / Pagination / Button / Base） | 业务页面统一入口，是项目最核心的二次封装层 |
| 辅助 UI | View Design 4（iView）、Element UI 2（按需引入并重命名为 `E` 前缀）、Avue | 存量页面与特殊控件（树、上传、日期、标签等） |
| 表格 | **vxe-table 3.8**、vue-virtual-scroller | 虚拟滚动、列配置持久化、合计行、行内编辑、大数据量列表 |
| 网络 | **Axios 封装 HttpService** | 多微服务 `baseURL` 切换、统一错误 Toast、取消请求、异步导出 |
| 实时通信 | SockJS + stompjs | 站内消息/通知推送 |
| 图表 / 富文本 | ECharts 5、wangEditor、Vditor | 看板图表、公告/富文本编辑 |
| 文件处理 | xlsx、jsPDF、html2canvas、qrcode、file-saver | 导入导出 Excel、打印/PDF、箱标二维码 |
| 国际化 | vue-i18n 8（zh-CN / en-US） | 全站 `$t(key, { defaultValue })` 双兜底 |
| 构建 | **@vue/cli 5 + Webpack 5** | 懒编译、文件系统缓存、splitChunks 分包、Node Polyfill、WebpackBar |
| 工程规范 | ESLint（eslint-config-ali）、husky、lint-staged、commitlint | 提交前增量 lint，Conventional Commits |
| 工具库 | lodash、moment / moment-timezone、@vueuse/core、sortablejs、vuedraggable | 深拷贝、时区处理、拖拽排序 |
| 代码组织 | **Git Submodule `bizark_fe_mods`** | 公共 layout、组件、mixins、service、locale 跨项目复用 |
| 部署 | Dockerfile、docker-compose、多 `.env.*` | UAT/Test/Pre/Prod + 多品牌（ehengjian / ejiankuajing / alaulm） |

**路径别名**：`@` → `src/`，`@mods` → `bizark_fe_mods/src/`，`@components` → 子模块组件。

---

# 三、整体架构分层

```
视图层   src/views/<业务域>/<模块>/{index.vue, config.js, components/, hooks/}
   │       页面只做编排：状态、事件、弹窗，列/表单配置抽到 config.js
逻辑层   src/hooks/  useForm → usePagination → useFilterTag → useTable
   │               useDict / useConfirm / useMsg / useModal / useDownload ...
组件层   src/components/hj（Table/Form/Modal/EditTable/Pagination）
   │       src/components/hj/Base（Wrap/FilterTag/TabsNoSwitch/UploadAttachment）
服务层   src/service/<业务域>/*.js    HttpXxx 命名导出，按微服务配 baseURL
状态层   src/store/  layout(权限) / dict / finance / logistics / flow ...
路由层   src/router/  按域拆分，supplychain 聚合 purchase/logisticians/plan
```

数据流（标准列表页）：

```
Form(config) → useForm(submit/setFormData) 
            → usePagination(pageForm/total) 
            → useFilterTag(筛选标签回显) 
            → useTable(request/loading/checkedRecord)
            → service HttpXxxList({ page, rows, ...formData })
```

**为什么这个顺序不能颠倒**（面试高频追问）：`useTable` 依赖 `useForm` 的 `submit` 和 `usePagination` 的 `setTotal`；`useFilterTag` 依赖 `submit` 与 `setFormData`。本质是 hooks 之间的**依赖注入顺序**，不是风格偏好。

---

# 四、四大板块业务功能（重点，简历主体）

## 4.1 采购板块

### 主业务流程

```
采购申请(可拆单) → 审核 → 生成采购订单 → 审核 → 下单 → 跟单
   → 装箱/设置货好日期 → 生成收货单 → 收货/入库 → 对账 → 付款/预付款
```

采购订单状态机（`config.js` 中 `statusBar`，驱动整页按钮显隐）：

| 状态值 | 含义 | 主要操作 |
|---|---|---|
| 1 | 草稿 | 提交审核、删除、编辑 |
| 2 | 待审核 | 审核通过、驳回 |
| 3 | 待下单 | 下单、作废 |
| 4 | 跟单中 | 装箱、设置货好日期、生成收货单、结束到货、换仓、生成/下载箱标、加急 |
| 7 | 已完成 | 装箱、箱标 |
| 8 | 已作废 | 仅查看 |

单条与批量是两套接口（`/single/xxx` 与 `/batch/xxx`），页面统一用 `handleXxx('batch')` 分流。

### 功能清单

| 子模块 | 核心能力 |
|---|---|
| 采购申请 `purchaseRequisitions` | 多 SKU 申请、拆单生成采购订单、审核/驳回/作废 |
| 采购订单 `purchaseOrder` | 状态机流转、装箱（一键装箱）、箱标生成/下载、换仓、加急、结束到货、预付款申请 |
| 采购变更单 `changeOrder` | 订单变更留痕、变更前后对比 |
| 供应商 `supplier` | 供应商档案、合同、账户、收款方式、白名单、门户账号、批量更新、等级/分类/性质 |
| 供应商报价 `supplierQuotation` | 报价单维护、生效/失效、比价 |
| 采购价格 `purchasePrice` | 采购价维护、最近采购价查询 |
| 收货 / 入库 | 收货单、收货明细、采购入库、调入/调出仓、调拨单 |
| 对账 / 结算 | 对账单、差异表、罚款单、借记单、供应商台账、付款台账、首程运费对账、发票与账单 |
| 计划协同 | 交货计划、拆分交货、采购汇总、供应链看板、采购分配、仓库配置 |
| 外部集成 | `pushEas` 推送 EAS、平台仓、WFS/FBA 货件 |

### 可写成亮点的技术点

1. **状态驱动的页面按钮编排**：一个列表页承载 8 种状态、20+ 操作，用 `tabType` 配置化控制按钮组，避免 if-else 爆炸。
2. **装箱与箱标**：装箱预计算（`encasementPre`）→ 一键装箱（`encasementOneClick`）→ 保存（`encasementSave`）→ 生成/下载箱标，前后端两段式交互。
3. **预付款计划**：申请明细 → 试算金额（`calculateApplyAmounts`）→ 创建计划，金额计算与校验在前端做二次兜底。
4. **首程运费对账**：多行粘贴批量提单号筛选（textarea + 分隔符解析）、发票按订单分摊（`share/orderList` + `apportion`）、同步应付账单。
5. **表格合计行**：`footerMethod` 动态遍历可视列，保证“合计”始终在首列，用户隐藏/调序列后不丢失。

---

## 4.2 产品板块

| 子模块 | 核心能力 |
|---|---|
| **SKU 资料 / 配对 `skumap`** | 本地 SKU ↔ 平台 SKU/ASIN/FNSKU 配对；左侧多级分类树 + 右侧列表；批量编辑、图片上传、库存查看、上架状态变更 |
| 异常处理 | ASIN 异常、库存异常、上架异常弹窗与审核（`asinAbnormalDig` / `addEditAbnormalDig` / `updateSaleStateDig`） |
| 上架计划 `listingPlan` | 上架排期、状态跟踪、导出 |
| 发布队列 `publishQueue` | 待发布任务队列与失败重试 |
| 超卖报告 `overboughtReport` | 按店铺/渠道统计超卖 SKU，指导补货 |
| 价格管控 `priceControlTable` | 多店铺价格对比、最低价/跟价管控 |
| 其他 | 发货模板、种子产品、父子 SKU 映射、SKU 全量视图、产品绩效、预警异常设置 |

### 可写成亮点的技术点

1. **大树 + 大列表组合页**：左侧分类树按需展开、右侧列表分页 + 虚拟滚动，`skumap/index.vue` 单文件 4400+ 行，属于典型的“重页面拆分”案例（config / 弹窗 / 子组件拆分）。
2. **配对关系维护**：一对多 SKU-ASIN 映射，批量编辑与冲突校验。
3. **审核闭环**：异常数据 → 提交审核 → 审核弹窗（通过/驳回 + 原因）→ 状态回写。

---

## 4.3 物流板块

### 头程物流单生命周期

```
建单 → 订舱(applyForBooking) → 装柜 → 开船 → 到港 → 到仓
      ↓ 异常分支：开船异常 / 到港异常 / 开船逾期 / 到港逾期 / 到仓逾期
      ↓ 特殊分支：清关查验、退运重发、加急、取消舱位、作废
```

列表按 `orderStatus` 切换 Tab，每个 Tab 有独立的按钮组（加急、取消舱位、订舱、确认开船等），并支持“导出清关检查信息”。

### 功能清单

| 子模块 | 核心能力 |
|---|---|
| 头程物流单 `headLogisticians` | 订舱、装柜、开船/到港/到仓节点、异常预警、清关查验、退运重发、费用维护（按费用行保存） |
| 货代/物流商 `logisticsProvider` | 物流商档案、合作范围 |
| 物流报价 `logisticsPrice` | 起运地-目的地报价、审核/驳回/恢复使用、操作日志 |
| 物流费用 `logisticsCost` | 费用单、报价更新、关闭/撤销、汇总查询 |
| 发运单 `shippingOrder` | 创建发运单、批量装柜信息、批量改地址、确认/取消发运、异常与暂停校验 |
| 退运 `returnShipment` | 退运单与明细 |
| 基础数据 | 物流地址、港口信息、体积重配置、账期设置、配件发运 |
| 运费数据 `freightRateData` | 费率数据维护与查询 |

### 可写成亮点的技术点

1. **多级报价匹配**：物流商 + 起运地 + 目的地 + 采购方配置 → `getQuoteSecondLevels` / `getInfoByLogisticsCompanyWithPurchaserConfig`，前端做级联联动与空态兜底。
2. **时间节点密集表单**：预计/实际/计划开船、到港、装柜、到仓共 10+ 日期字段，配合时区（moment-timezone）与日期区间校验。
3. **费用行编辑与基线比较**：`getCostRowSignature` 生成费用行签名，有未保存费用时拦截主单保存，避免“改了费用没保存”的数据不一致。
4. **异步导出**：清关模板、对账单等走异步任务 + 轮询下载，避免大文件阻塞请求。

---

## 4.4 业务配置板块（配置中心）

统一入口 `boss/tools/serviceConfiguration`，左侧 12 个页签，**页签级权限**（无权限页签不渲染，全部无权限时显示空状态）：

审批 / 采购 / 计划 / 产品开发 / 销售 / 产品 / 单证配置 / 计费 / 物流 / 订单流程配置 / 设置 / 企微消息推送配置

| 配置域 | 内容 |
|---|---|
| 采购配置 | 采购方、通用配置、内部交易策略、供应商罚款；**按业务节点配置规则**（规则名称/代码/子类型/启停/优先级） |
| 物流配置 | 物流费用（业务日期规则、采购方配置）、配件发运节点 |
| 产品配置 | 字段显示模式、自动计算成本价开关、推送店铺系统、加载预警、版本策略 |
| 计划配置 | 分仓比例、补货规则、预警设置、销量预测策略 |
| 单据/计费 | 单据模板、计费规则、截单规则 |

### 可写成亮点的技术点

1. **配置按 key 读写**：`saveOrUpdateConfigByKey`，勾选即保存，失败回滚 UI 状态（乐观更新 + 回滚）。
2. **节点规则引擎（前端侧）**：规则挂在业务节点（`nodeCode`）与子节点（`subNodeCode`）下，支持增删改、启用/禁用、行内开关；启停按钮与行内开关共用同一套权限判断。
3. **权限与配置解耦**：页签、按钮、行内操作三级权限，全部由后端下发的 `authList` 驱动，不在前端硬编码角色。
4. **配置项回显**：父页面批量拉取多个 key 的初始值，子组件只负责渲染与提交，避免配置页 N 次请求。

---

# 五、通用工程能力（面试可讲的“硬通货”）

### 1. 列表页标准化（最能体现工程化思维）
把「查询表单 + 分页 + 筛选标签 + 表格 + 勾选 + 导出」抽象成 4 个 hooks 的固定编排，新页面只需提供 `config.js`（列配置/表单配置）和 `service`。收益：**同类列表页开发成本从 1 天降到 1~2 小时**，且交互一致。

### 2. hj Table 深度封装
- 列配置 localStorage 持久化（`tableName` 唯一标识），支持显隐/顺序/固定/列宽；
- 列结构变化时**自动与历史缓存合并**（新列不被旧缓存抹掉，用户配置不被覆盖）；
- 合计行：`footerData` 与 `footerMethod` 两种方案，按“有无预设列”选择；
- 勾选计数、虚拟滚动、`isAutoHeight` 自适应高度、单元格溢出 tooltip。

### 3. 三级权限
菜单/路由级 → 页签级（`erp.setting.procurement` 等）→ 按钮级（`getAuthList.indexOf(auth) > -1`），配置中心与业务页共用。

### 4. 字典体系
`useDict` 全局单例缓存 + `promiseCache` 并发去重（同一字典同时被 10 个组件请求只发 1 次）；表单场景配置 `props.remote: { type: 'dict', data: 'xxx' }` 由 `useForm` 自动装配，业务层零异步代码。

### 5. 请求层
- 一个 `HttpService` 实例 + 每个接口显式 `baseURL` 指向不同微服务（ERP/BOSS/UC/FBB/BI/SHIP/APP）；
- 统一拦截非 200 自动弹错误，业务层禁止重复提示；
- `mockable(realFn, mockFactory)` 编译期开关（`VUE_APP_API_MOCK`）做契约开发，组件内零 mock 分支；
- `withMockFallback`：接口未就绪时真实请求失败回退 mock，后端就绪后删包装即可。

### 6. 构建与性能
- 开发期 **模块级按需编译**（`--module=fin,op`），只编译目标业务域，冷启动显著下降；
- `experiments.lazyCompilation` 异步路由延迟编译 + `cache.type: 'filesystem'` 持久缓存；
- 生产 `splitChunks`（common/vendors）分包、`productionSourceMap: false`；
- chunk 加载失败自动 `reload` 并记录目标路径（发版后旧页面白屏兜底）。

### 7. 其他可讲点
- 国际化：`$t(key, { defaultValue })` 全站兜底，缺翻译不显示 key；
- 版本更新检测：轮询 `/version.json`，比对 buildTime + hash，浮窗提示刷新；
- 多品牌多环境：`env_sys` + `.env.*`，一套代码多站点部署；
- 与外部容器通信：`postMessage` 上报 `PAGE` / `PAGE_ERROR` 事件，`iframeCache` 保持子应用状态。

---

# 六、简历怎么写

## 6.1 项目描述（可直接用）

> **XX 跨境电商 ERP 前端**（Vue 2.7 / Vue Router 3 / Vuex / Webpack 5）
> 面向亚马逊业务的自研 ERP，覆盖采购、产品、物流、库存、财务、广告等 30+ 业务域，服务多品牌多环境部署。
> 负责**采购、产品、物流、业务配置**四大板块的前端开发与迭代，主导列表页/表单页标准化方案落地。

## 6.2 职责 bullet（挑 6~8 条，务必只写你真正做过的）

- 负责采购全链路（采购申请 → 采购订单 → 装箱/收货 → 对账付款）前端开发，落地 8 状态采购订单状态机，支撑单条/批量 20+ 业务操作。
- 负责供应商管理模块，覆盖档案、合同、账户、收款方式、白名单、门户账号与批量更新，沉淀可复用的多 Tab 详情页方案。
- 负责产品 SKU 资料与配对模块，实现「分类树 + 大列表」组合页，通过虚拟滚动与组件拆分支撑万级 SKU 浏览。
- 负责头程物流单全生命周期页面，覆盖订舱、装柜、开船/到港/到仓、异常预警、清关查验与退运重发。
- 负责物流报价/费用模块，实现物流商-起运地-目的地多级报价联动与费用行编辑，保证费用与主单数据一致性。
- 负责业务配置中心，落地 12 个配置域与节点规则配置，支持页签级/按钮级权限与配置项即时保存回滚。
- 参与自研 `hj` 组件库与 hooks 体系建设，沉淀 `useTable/useForm/useDict` 等通用能力，新列表页开发成本由 X 天降至 Y 小时。
- 参与构建优化：模块级按需编译、懒编译、文件系统缓存与分包策略，本地冷启动/生产构建耗时分别下降 X%/Y%。

> 占位数字（X/Y）必须用真实数据替换，面试官一定会追问“怎么测的”。

## 6.3 量化指标怎么取（面试前补齐）

| 指标 | 取法 |
|---|---|
| 负责页面/模块数 | 统计你提交过的 `views` 目录与路由数 |
| 接口数量 | `service` 下你负责域的 `Http` 函数数量 |
| 列表页开发提效 | 对比标准化前后同类页面的实际工时 |
| 构建耗时 | 优化前后 `npm run dev` 冷启动、`npm run build` 时长 |
| 表格性能 | 万级数据开启虚拟滚动前后的渲染/滚动帧率 |
| 缺陷率 | 你负责模块的线上问题数 / 迭代数 |

---

# 七、面试问答准备（按高频排序）

**Q1：介绍一下这个项目。**
按「业务定位 → 技术栈 → 我的职责 → 一个具体难点」四段讲，控制在 90 秒。不要一上来列技术名词。

**Q2：采购订单状态机怎么设计的？**
状态值集中定义在 `config.js` 的 `statusBar`，页面用 `tabType` 驱动按钮组；每个操作对应单条/批量两个接口；状态流转由后端校验，前端只做入口显隐与二次确认，避免前端成为状态权威。

**Q3：为什么 hooks 调用顺序不能变？**
`useTable` 需要 `useForm.submit` 和 `usePagination.setTotal`；`useFilterTag` 需要 `submit` 和 `setFormData`。本质是手动依赖注入，顺序错了拿到 `undefined`，表现为查询不生效或分页不刷新。

**Q4：大表格怎么优化？**
vxe-table 虚拟滚动（只渲染可视区）+ `isAutoHeight` 自适应 + 列配置减少无效列 + 后端分页；超大数据导出走异步任务，不在主线程拼 Excel。

**Q5：权限怎么做的？**
后端下发 `authList`，前端三级消费：路由/菜单过滤、页签 `auth` 字段过滤、按钮 `indexOf` 判断。前端权限只控制“看不看得见”，接口权限由后端兜底——这点要主动说，体现安全意识。

**Q6：字典为什么不用每次请求？**
`useDict` 模块级 `Map` 缓存 + `promiseCache` 做并发去重，配合 `loading/ready` 状态；表单场景用 `props.remote` 由 `useForm` 自动装配。

**Q7：多个后端服务怎么管理？**
每个 service 函数显式指定 `baseURL` 对应微服务环境变量，统一走 `HttpService` 拦截器；禁止在组件里写 URL。

**Q8：前后端契约没定怎么办？**
`mockable` 编译期开关 + `withMockFallback` 失败回退，组件零 mock 分支；接口字段标记“臆测/已文档/已联调”，联调后删包装。

**Q9：Vue 2.7 用 `<script setup>` 有什么坑？**
- 具名 `v-model`（`v-model:pageNum`）在 Vue 2.7 编译期不生效，分页组件必须单向绑定 + `@pagination` 回调；
- `ref` 与 `reactive` 的替换语义：需要整体替换的对象必须用 `ref`，否则响应式丢失；
- `getCurrentInstance().proxy` 才能拿到 `$t`、`$route`。

**Q10：表单联动/校验怎么做？**
配置化 `columns` + `useForm` 统一校验；程序化改值必须 `setFormData({ ...formData, key })` 整体替换引用，因为底层 input 依赖引用变化同步视图。

**Q11：构建优化做了什么？**
模块级按需编译、`lazyCompilation`、filesystem cache、`splitChunks`、生产关 sourcemap；讲清楚“为什么开发期只编译目标模块能提速”。

**Q12：如果重做这个项目，你会怎么改？**
Vue 3 + TypeScript + Vite/pnpm、按业务域拆微前端或 monorepo 包、接口层自动生成类型、组件库独立版本化。回答时务必承认迁移成本与存量风险，别只说“新技术更好”。

---

# 八、写简历/面试前的三个提醒

1. **只写你主导或深度参与的部分**。四大板块范围很大，面试官会顺着任意一条往下问三层，写不熟的就是给自己挖坑。
2. **不要写 Vue 3 / TypeScript / Vite**——这个项目是 Vue 2.7 + Webpack 5，被追问版本细节会露馅。
3. **准备 1~2 个“踩坑故事”**：例如费用行未保存拦截、列配置缓存把新列吃掉、Vue 2.7 具名 v-model 失效、chunk 加载失败白屏。这类故事比罗列技术栈更能证明你在一线写过代码。

需要的话，我可以按你实际参与的具体页面（比如采购订单、头程物流单、配置中心），再帮你把某一条 bullet 扩写成 STAR 结构的面试口述稿。