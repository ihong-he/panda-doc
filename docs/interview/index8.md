---
outline: [1,3]
---

## 📖 本篇导读

::: tip 一句话定位
真实面试复盘，偏工程与实战：不考背诵，考你怎么定位问题、怎么讲清方案。
:::

| 板块 | 题量 | 核心内容 |
|------|------|----------|
| 高频面试题 | 8 | TS 类型、ESLint、构建配置、Vue 迁移、卡顿排查、虚拟列表、监控、协作 |
| 其它面试题 | 5 | 洗牌算法、渲染顺序、Vue diff、大文件、Agent/Skill/MCP |

**怎么用这篇笔记**

- **1~4 题**是工程基本功，答"配置项 + 为什么这么配"；
- **5~7 题**是排查与性能实战，尽量带数字和工具名；
- **8 题**是软技能，准备 2 个具体协作案例，别空谈"沟通良好"。

## 高频面试题

### 1、type 和 interface 的区别？

**一句话**：`interface` 擅长"描述对象、可合并、可被类实现"；`type` 擅长"表达联合、元组、映射等类型运算"。

**声明能力：**

- `type` 可以定义**任意类型**：
  - 别名：`type ID = string | number`
  - 联合类型：`type Status = 'loading' | 'success' | 'error'`
  - 元组：`type Point = [number, number]`
  - 函数类型：`type Fn = (a: number) => void`
  - 映射/条件类型：`type PartialUser = { [K in keyof User]?: User[K] }`
- `interface` 主要描述**对象结构**，也能写函数类型、索引签名、构造签名：
  ```ts
  interface Fn { (a: number): void }
  interface Dict { [key: string]: string }
  ```

**合并能力（最关键的差异）：**

- `interface` 同名会自动合并（适合扩展第三方类型、给 `Window` 加属性）
- `type` 同名直接报错

```typescript
interface User { name: string }
interface User { age: number }
// 合并后：{ name: string; age: number }

// 等价写法（type 不能合并）
type User2 = { name: string } & { age: number }
```

**扩展方式：**

- `interface` 用 `extends`，且可以 `extends` 一个对象类型的 `type`
- `type` 用交叉类型 `&`（**没有 `extends` 关键字**，别写错）

```ts
interface A { a: string }
type B = { b: number }
interface C extends A, B {}   // 可以继承 type（对象型）
type D = A & B                // 交叉类型
```

**类相关：**

- `interface` 可以被 `class implements`
- `type` 只要是对象结构，同样可以 `implements`；但联合类型/元组不行

**适用场景：**

| 场景 | 选择 |
|---|---|
| 对象、组件 props、公共 API | `interface`（可扩展、报错信息更友好） |
| 联合类型、元组、函数类型、映射类型 | `type` |
| 需要声明合并（如扩展 `Window`） | `interface` |
| 需要"类型运算" | `type` |

**实际开发建议**：团队统一即可；社区常见约定是"能 `interface` 就 `interface`，需要联合/元组/工具类型时用 `type`"。

---

### 2、ESLint 和 prettier 冲突的解决

**冲突原因：**
ESLint 和 Prettier 都有代码格式化功能，但两者的规则存在重叠且不完全一致：
- ESLint 的格式化规则（如 `vue/html-indent`）和 Prettier 的缩进规则可能冲突
- 同时运行时，两者会互相干扰，导致格式化结果不确定

**解决方案（ESLint 9 已默认 flat config，配置文件名是 `eslint.config.js`）：**

1. **安装依赖**
   ```bash
   npm install -D eslint @eslint/js eslint-config-prettier prettier
   ```

2. **用 `eslint-config-prettier` 关掉冲突规则（推荐）**
   ```js
   // eslint.config.js
   import js from '@eslint/js'
   import prettier from 'eslint-config-prettier'

   export default [
     js.configs.recommended,
     // 其他插件配置...
     prettier   // 必须放在最后，关闭所有与 Prettier 冲突的规则
   ]
   ```

   > 还在用 ESLint 8 的项目，对应写法是 `.eslintrc.js` 里 `extends: ['eslint:recommended', 'prettier']`，`prettier` 同样放最后。

3. **两条路线别混用**
   - **路线 A（推荐）**：`eslint-config-prettier` 关规则，Prettier 单独跑格式化
   - **路线 B**：`eslint-plugin-prettier` 把 Prettier 当 ESLint 规则跑（报错即格式问题），配置更省事但更慢，且格式错误会"占满" ESLint 报错

4. **分工明确**
   - ESLint：代码质量（未使用变量、逻辑错误、hooks 依赖等）
   - Prettier：代码格式（缩进、引号、换行等）

5. **IDE 配置**
   - 保存时只跑 Prettier 格式化，ESLint 负责 `--fix` 可修的规则
   - 避免两个插件同时"保存即格式化"导致来回闪烁

---

### 3、在项目中你会使用webpack 或者 vite进行哪些配置？

::: code-group
```js [Webpack 配置]
// ========== Webpack 配置 (webpack.config.js) ==========
const path = require('path')
const HtmlWebpackPlugin = require('html-webpack-plugin')

module.exports = {
  // 1. 入口和出口配置
  entry: './src/index.js',             // 入口文件
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'js/[name].[contenthash].js',  // 加哈希解决缓存
    publicPath: '/',                    // 资源的基础路径：部署到子目录要改成 '/app/'，上 CDN 写完整域名
    clean: true,                        // 清理输出目录
  },
  mode: 'production',                   // 开发/生产模式，影响压缩和 tree-shaking
  devtool: 'source-map',                // 生产保留 sourcemap 便于排查（可设 hidden-source-map）

  // 2. 开发服务器配置
  devServer: {
    port: 3000,
    hot: true,                          // 热更新
    proxy: {                            // 代理解决跨域
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true
      }
    }
  },

  // 3. 路径别名配置
  resolve: {
    extensions: ['.js', '.jsx', '.ts', '.tsx'],
    alias: {
      '@': path.resolve(__dirname, 'src')
    }
  },

  // 4. Loader 配置
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader']
      },
      {
        test: /\.(png|jpg|gif)$/,
        type: 'asset/resource'
      },
      {
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/
      }
    ]
  },

  // 5. 插件配置
  plugins: [
    new HtmlWebpackPlugin({
      template: './public/index.html'
    })
  ],

  // 6. 构建优化
  optimization: {
    splitChunks: {                      // 代码分割
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all'
        }
      }
    }
  }
}
```

``` js [Vite 配置]
// ========== Vite 配置 (vite.config.js) ==========
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  // 0. 部署基础路径：部署到子目录必须改，否则静态资源 404
  base: '/',

  // 1. 入口和出口配置
  build: {
    outDir: 'dist',                    // 输出目录
    assetsDir: 'assets',               // 静态资源目录
    sourcemap: true,                   // 生产 sourcemap，便于线上排查
    rollupOptions: {
      output: {
        // 文件名加哈希，解决缓存问题
        entryFileNames: 'js/[name].[hash].js',
        chunkFileNames: 'js/[name].[hash].js',
        assetFileNames: 'assets/[name].[hash][extname]'
      }
    }
  },

  // 2. 开发服务器配置
  server: {
    port: 3000,                        // 端口号
    host: true,                        // 允许局域网访问
    proxy: {                           // 代理配置，解决跨域
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true            // 改请求头里的 Origin，避免后端校验失败
      }
    }
  },

  // 3. 路径别名配置
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src')  // @ 代表 src 目录
    }
  },

  // 4. 环境变量：只有 VITE_ 开头的才会注入客户端
  envPrefix: 'VITE_',

  // 5. 插件：自动导入组件/API，减少手动 import
  plugins: [react()],

  // 6. 全局常量替换（如注入版本号）
  define: {
    __APP_VERSION__: JSON.stringify('1.0.0')
  }
})
```
:::

**常用配置项：**

**1. 入口和出口配置**
- `entry` 配置入口文件路径
- `output` 配置输出文件名、路径、`publicPath`（部署基础路径，不是"CDN 前缀"）
- Vite 用 `base` 设置部署路径，`build.outDir` 设置输出目录

**2. 开发服务器配置**
- 配置端口、代理接口解决跨域
- 热更新（HMR）配置

**3. 路径别名**

使用`@`替代相对路径

```js
// 简化导入路径
import { Button } from '@/components/Button'  // 不用 '../../../components/Button'
```

**4. Loader 配置**
- 处理 CSS、Sass、Less 等样式文件
- 处理图片、字体等静态资源
- 转译 TypeScript、JSX

**5. 环境变量**
- 区分开发/测试/生产环境
- 配置不同环境的 API 地址

**6. 构建优化**
- 代码分割：按路由、第三方库拆分代码
- Tree Shaking：删除未使用的代码
- 压缩代码、生成 source map

**Vite 优势：**
- 开发启动快，基于 ESM 按需编译
- 配置简单，开箱即用
- 内置 TypeScript 支持

---

### 4、vue2 项目如何迁移到 vue3？

**迁移步骤：**

1. **使用迁移工具**
   ```bash
   npm install @vue/compat
   ```
   **只装是不够的**：要把 `vue` 别名指向 compat 版本，否则兼容模式不生效。
   ```json
   // package.json
   { "dependencies": { "vue": "npm:@vue/compat@^3.4.0" } }
   ```
   ```js
   // vue.config.js
   module.exports = {
     chainWebpack: (config) => {
       config.resolve.alias.set('vue', '@vue/compat')
       config.module
         .rule('vue')
         .use('vue-loader')
         .tap((options) => ({
           ...options,
           compilerOptions: {
             compatConfig: { MODE: 2 }   // 2 = 尽量兼容 Vue2 行为
           }
         }))
     }
   }
   ```

2. **升级核心依赖**
   - vue2.x → vue3.x
   - vue-router3 → vue-router4
   - vuex3 → vuex4 或 pinia
   - element-ui → element-plus（注意 `el-*` 组件 API 与样式引入方式变化）

3. **替换破坏性语法（按频率排）**
   - `new Vue()` → `createApp()`
   - 生命周期：`beforeDestroy` → `beforeUnmount`、`destroyed` → `unmounted`
   - 全局 API：`Vue.use()` → `app.use()`、`Vue.prototype.$x` → `app.config.globalProperties.$x`
   - **事件总线**：`$on/$off/$once` 已移除，改用 `mitt` 或 Pinia
   - **`$children`、`$listeners`、`v-on.native`** 已移除，用 `$refs`、`$attrs`、`emits` 替代
   - `v-model`：`.sync` → `v-model:prop`；组件上 `value/input` → `modelValue/update:modelValue`
   - **过滤器 `filters` 已移除**，改用 `computed` 或方法
   - `functional` 函数式组件、`$scopedSlots` 写法也需替换

4. **组合式 API 重构**
   - Options API → Composition API
   - data/methods → `<script setup>` 或 `setup()`
   - 使用 ref/reactive 管理响应式数据

5. **路由与构建检查**
   - Vue Router 4：`*` 通配路由改为 `/:pathMatch(.*)*`，`router.match` 改为 `router.resolve`
   - `$router.push` 失败会抛 Promise 异常，需 `.catch(() => {})`
   - 确认 Node 版本、`vue-tsc`、ESLint 插件都已升级

**最佳实践：**
- 小项目直接重写，大项目按"路由 → 组件 → 状态"分层渐进迁移
- 开兼容模式先让项目跑起来，再逐个模块去掉 compat 警告
- 新功能用 Vue3 写，旧功能逐步重构

---

### 5、前端页面卡死如何查找原因和解决方案

**排查步骤：**

1. **打开 Chrome DevTools**
   - Performance 面板录制页面操作，查看主线程执行情况
   - Memory 面板查看内存是否持续增长（内存泄漏）
   - Network 面板查看请求是否阻塞

2. **先分清"卡死"还是"很慢"**
   - **页面完全无响应**：多半是死循环 / 超长同步任务，主线程被占满。此时 **Console 往往什么都不输出**（连报错都来不及打印），不要指望它给线索
   - **能滚动但动画掉帧**：多半是渲染量过大、频繁重排重绘

3. **定位长任务**
   - Performance 面板录制，看主线程上那段"红色长条"，点进去看调用栈
   - 代码里监听长任务，定位到具体耗时：
   ```js
   new PerformanceObserver((list) => {
     list.getEntries().forEach(e => {
       console.warn('长任务', e.duration.toFixed(0) + 'ms', e.attribution)
     })
   }).observe({ entryTypes: ['longtask'] })
   ```

4. **缩小范围**
   - `console.time/timeEnd` 给可疑函数计时
   - 注释法二分：先注释一半逻辑，看是否恢复
   - 线上用 Sentry 等监控的"卡顿/长任务"采样

**常见原因及解决方案：**

| 原因 | 解决方案 |
|------|----------|
| 死循环/无限递归 | 检查循环终止条件、递归边界；Vue 里警惕 `watch` 改自己导致循环触发 |
| 大数据量渲染 | 使用虚拟列表、分页、懒加载 |
| 频繁 DOM 操作 | 批量更新、`DocumentFragment`、防抖节流 |
| 内存泄漏 | 及时解绑事件、清除定时器、断开引用 |
| 超长同步计算 | Web Worker、时间切片（把大任务拆成小块 `yield`） |
| 大量同步 XHR / 巨型 JSON.parse | 改异步请求、流式解析、分页 |

---

### 6、虚拟列表处理不定高行的解决方案

**虚拟列表的痛点**：传统虚拟列表假设所有行高度固定，但实际项目中经常遇到不定高的内容（如多行文本、图片加载后高度变化等）。

**方案一：预估高度 + 动态缓存**

实现思路：给每行一个预估高度，等实际渲染后测量真实高度并缓存，重新计算位置。

- 初始时用预估高度计算滚动位置
- 行渲染完成后通过 `ResizeObserver` 或 ref 获取真实高度
- 缓存每行的实际高度到 Map 或数组中
- 滚动时重新计算所有行的偏移位置和总高度

**核心代码：**

```js
// 预估高度 + 动态缓存的虚拟列表
class VirtualList {
  constructor(options) {
    this.data = options.data || [];
    this.estimatedItemHeight = options.estimatedItemHeight || 50; // 预估高度
    this.viewportHeight = options.viewportHeight || 400;          // 可视区高度（必须有）
    this.bufferSize = options.bufferSize || 3;                    // 上下缓冲行数
    this.visibleCount = Math.ceil(this.viewportHeight / this.estimatedItemHeight);

    this.heights = new Map(); // key: index, value: 真实高度
    this.positions = [];      // 每行的 offsetTop / height
    this.totalHeight = 0;
    this.scrollTop = 0;
  }

  // 计算所有行的位置（O(n)）
  calculatePositions() {
    let offsetTop = 0;
    this.positions = this.data.map((item, index) => {
      const height = this.heights.get(index) || this.estimatedItemHeight;
      const pos = { index, offsetTop, height };
      offsetTop += height;
      return pos;
    });
    this.totalHeight = offsetTop;
  }

  // 获取可见区域 [start, end]
  getVisibleRange(scrollTop) {
    if (!this.positions.length) return { start: 0, end: -1 };
    this.scrollTop = scrollTop;

    const index = this.binarySearch(scrollTop);
    const start = Math.max(0, index - this.bufferSize);
    const end = Math.min(this.data.length - 1, index + this.visibleCount + this.bufferSize);
    return { start, end };
  }

  // 二分：找到第一个"底部越过 scrollTop"的行
  binarySearch(target) {
    let low = 0;
    let high = this.positions.length - 1;

    while (low <= high) {
      const mid = (low + high) >> 1;
      const pos = this.positions[mid];
      if (pos.offsetTop + pos.height <= target) {
        low = mid + 1;          // 这一行完全在视口上方，继续往下找
      } else if (pos.offsetTop > target) {
        high = mid - 1;         // 这一行完全在视口下方，往上找
      } else {
        return mid;
      }
    }
    return Math.min(low, this.positions.length - 1); // 兜底，别越界
  }

  // 行渲染完成后调用，更新真实高度
  updateItemHeight(index, height) {
    if (this.heights.get(index) !== height) {
      this.heights.set(index, height);
      // 只调整 index 之后的位置，避免每次 O(n) 全量重算（首屏 n 行就是 O(n²)）
      this.updatePositionsFrom(index);
    }
  }

  updatePositionsFrom(index) {
    const start = this.positions[index];
    if (!start) return;
    let offsetTop = start.offsetTop;
    for (let i = index; i < this.positions.length; i++) {
      const height = this.heights.get(i) || this.estimatedItemHeight;
      this.positions[i].offsetTop = offsetTop;
      this.positions[i].height = height;
      offsetTop += height;
    }
    this.totalHeight = offsetTop;
  }
}

// 使用示例
const virtualList = new VirtualList({
  data: Array.from({ length: 1000 }, (_, i) => ({ id: i, content: `第 ${i} 行` })),
  estimatedItemHeight: 60,
  viewportHeight: 600
});
virtualList.calculatePositions();

// 渲染行时记录 ref，并在高度变化时更新
function Item({ item, index, style }) {
  const itemRef = useRef(null);

  useEffect(() => {
    const el = itemRef.current;
    if (!el) return;

    const sync = () => {
      // 用 offsetHeight 比 getBoundingClientRect 少一次布局计算
      virtualList.updateItemHeight(index, el.offsetHeight);
    };

    sync(); // 首次测量

    // 关键：图片加载、字体变化都会改变高度，必须持续监听
    const ro = new ResizeObserver(sync);
    ro.observe(el);
    return () => ro.disconnect();
  }, [index]);

  return (
    <div style={style} ref={itemRef}>
      {item.content}
    </div>
  );
}
```

> ⚠️ 两个常见坑：① 只 `useEffect(() => {}, [])` 测一次，图片加载后高度变了就错位；② 每行都全量 `calculatePositions()`，1000 行首屏会明显卡顿。

---

**方案二：用现成组件的"预估行高"能力（如 Element Plus Table V2）**

核心思路：组件内部已经实现了"预估 + 动态修正"，业务只需要告诉它一个预估值。属性名以你安装的版本文档为准（Element Plus 各版本有过调整），下面是常见写法。

```vue
<template>
  <el-table-v2
    :columns="columns"
    :data="data"
    :width="700"
    :height="400"
    :row-height="getRowHeight"
    :estimated-row-height="50"
    :row-key="rowKey"
  />
</template>

<script setup>
// 动态返回某行高度：没测过的行先用预估值
const getRowHeight = ({ rowData }) => rowData.height || 50
</script>
```

**关键属性说明：**

| 属性 | 作用 |
|---|---|
| `estimated-row-height` | 未渲染行的**预估高度**，用于算总高度和滚动条 |
| `row-height` | 每行实际高度，可传数字或函数 |
| `row-key` | 行唯一标识，更新时必须稳定 |

> 💡 用组件省事，但**行高依赖内容（图片、多行文本）时仍会跳动**：常见做法是先给图片固定宽高比，或预取图片尺寸后再计算。

**优势：**
开箱即用,内置性能优化,无需手动维护高度缓存和位置计算。

---

### 7、前端监控与错误日志

**场景**：线上应用需要实时监控报错、用户行为、性能指标，以便快速定位问题和优化体验。  
**解决方案**：
- **错误捕获**：
  - `window.addEventListener('error', handler, true)` 捕获 JS 运行时错误（用捕获阶段）
  - **资源加载失败**（img/script/css）也要监听 `error`，且必须设 `capture: true`
  - 跨域脚本的报错默认只显示 `Script error.`，需要脚本加 `crossorigin` 且服务端返回 CORS 头
  - `unhandledrejection` 捕获未处理的 Promise 错误
  - 框架层：Vue `app.config.errorHandler`、React ErrorBoundary（**只能捕获渲染期错误，捕获不到异步事件里的错误**）
- **性能监控**：
  - 用 `PerformanceObserver` 采集 **LCP / INP / CLS**（现行 Core Web Vitals）以及 FCP、TTFB
  - 旧指标 TTI 已在 Lighthouse 10 中移除，别再当核心指标说
  - 用 `longtask` 观察长任务，定位卡顿
- **用户行为追踪**：埋点记录 PV/UV、点击事件、页面跳转、API 请求耗时与状态。
- **数据上报**：
  - 使用 `navigator.sendBeacon` 在页面卸载时可靠上报（**单次有大小上限，约 64KB**）
  - 配合 `visibilitychange` / `pagehide` 触发上报，别只监听 `unload`
  - 合并上报、限频、失败重试，避免影响业务请求
- **SourceMap 解析**：生产环境上传 SourceMap 到监控平台还原源码位置，但**不要公开暴露** `.map` 文件。
- **告警策略**：按错误率/影响用户数设阈值，触发邮件、钉钉、企业微信通知，并做采样避免刷屏。

---

### 8、在项目开发中，你是什么角色？是如何协作的？

**我的角色定位：**

在团队中我担任前端小组组长，主要职责包括：
1. **技术方向把控** - 负责项目的技术选型、架构设计和代码规范制定
2. **任务分配** - 根据团队成员的能力和特长合理分配任务
3. **质量把控** - Code Review 评审代码，确保代码质量和一致性
4. **技术指导** - 帮助团队成员解决技术难题，组织技术分享
5. **跨部门协作** - 与产品、后端、设计等角色沟通协作

**Code Review 流程：**

```text
开发完成 → 发起 PR → 自动化检查 → 代码评审 → 修改/合并
         ↓           ↓           ↓
      自测通过    CI 流水线    至少1人 review
```

**协作方式：**

**1. 需求阶段**
- 参与需求评审，从技术角度评估可行性和风险
- 与产品经理确认需求细节，提前识别潜在问题
- 输出技术方案文档，明确技术实现路径

**2. 开发阶段**
- 使用敏捷开发，每日站会同步进度和风险
- 建立代码规范，统一 ESLint、Prettier 配置
- 提交 PR 前自测，通过后进行 Code Review
- 使用 Git 分支策略（develop/feature/hotfix）规范版本管理

**3. 沟通协作**
- 与后端对齐接口文档，使用 Swagger 或 Apifox
- 与设计师确认 UI/UX 细节，使用 Figma/蓝湖 等协作工具
- 内部搭建组件库和工具函数库，避免重复造轮子
- 定期组织技术分享会，提升团队整体技术水平

**可量化的成果（示例，回答时换成自己的真实数据）**
- 首屏加载时间从 3.2s 优化到 1.9s（约 40%）
- 沉淀 20+ 业务组件，新页面开发工时下降约 30%
- 带 5 人前端团队，按里程碑交付 3 个项目
- 建立代码规范与组件文档，新人上手周期从 2 周缩短到 3 天

> ⚠️ 这类数字一定要能说出**怎么算的**（用什么工具测、统计口径是什么），否则面试官追问两次就露馅。

## 其它面试题

### 1、给你一个数组，如何打乱/随机顺序渲染？

**方案一：Fisher-Yates 洗牌算法（最优方案）**

**实现步骤：**

1. **从后向前遍历**：从数组最后一个位置开始，逐步向前遍历
2. **生成随机索引**：在 [0, i] 范围内生成随机整数 j
3. **交换元素**：将当前位置 i 与随机位置 j 的元素交换
4. **重复执行**：直到遍历完所有位置

**面试回答要点：**
- 核心思想是**每次从待排序元素中随机选一个与当前元素交换**
- 每个元素最终位于每个位置的概率都是 1/n，满足均匀分布
- 时间复杂度 O(n)，空间复杂度 O(1)

**代码示例**
```javascript
function shuffleArray(array) {
  // 1. 复制原数组，避免修改原数据（保持数据不可变性）
  const arr = [...array];
  
  // 2. 从数组最后一个位置开始向前遍历
  for (let i = arr.length - 1; i > 0; i--) {
    // 3. 生成 0 到 i 之间的随机整数（包括 0 和 i）
    // 这里的随机范围确保每个元素都有机会被交换到前面
    const j = Math.floor(Math.random() * (i + 1));
    
    // 4. 交换当前位置 i 和随机位置 j 的元素
    // 使用解构赋值实现值的交换，无需临时变量
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  
  // 5. 返回打乱后的新数组
  return arr;
}

// 使用示例
const data = [1, 2, 3, 4, 5];
const shuffled = shuffleArray(data);
// 输出例如: [3, 1, 5, 2, 4]（每次运行结果不同）
console.log(shuffled);
// 直接渲染 shuffled 数组即可
```

**方案二：sort 方法（简单但不推荐）**

**实现步骤：**
1. 复制原数组
2. 使用 sort 方法，传入随机比较函数
3. 比较函数返回 -0.5 到 0.5 的随机值

```javascript
const shuffled = [...array].sort(() => Math.random() - 0.5);
```

**注意事项：**
- Fisher-Yates 时间复杂度 O(n)，分布均匀，是标准做法
- sort 方法虽然简单，但洗牌不均匀，不适合要求严格的场景
- 如果是 React 列表渲染，记得给每项加唯一 key

### 2、如何控制页面的渲染顺序？比如说三栏布局先渲染中间的部分

**HTML 顺序控制 DOM 结构：**
```html
<!-- 中间栏放在最前面，先渲染 -->
<div class="container">
  <main>中间内容</main>
  <aside class="left">左侧</aside>
  <aside class="right">右侧</aside>
</div>
```

**CSS 调整布局顺序：**

**方案一：Flexbox + order**
```css
.container {
  display: flex;
}
.left { order: 1; }
main { order: 2; }
.right { order: 3; }
```

**方案二：Grid + grid-template-areas**
```css
.container {
  display: grid;
  grid-template-areas: "left main right";
  grid-template-columns: 200px 1fr 200px;
}
.left { grid-area: left; }
main { grid-area: main; }
.right { grid-area: right; }
```

**方案三：绝对定位**
```css
.container { position: relative; min-height: 100vh; }
.left { position: absolute; left: 0; width: 200px; }
main { margin: 0 200px; }
.right { position: absolute; right: 0; width: 200px; }
```

**推荐方案：**
Grid 最灵活，Flexbox 适合简单场景；绝对定位可用但不推荐（脱离文档流，后续维护麻烦）。

**SEO 与无障碍：**
- 重要内容（中间栏）HTML 排在前面，解析和抓取更早，对首屏和 SEO 有利
- ⚠️ 但 `order` / `grid-area` **只改视觉顺序**，Tab 键顺序和读屏顺序仍按 DOM 走。如果视觉与 DOM 差异过大，会造成键盘用户"跳着读"，这是可访问性缺陷
- 所以更稳的做法是：**让 DOM 顺序本身就是期望的阅读顺序**，CSS 只做视觉微调（这也正是"中间栏写最前"的原因）

> 💡 一句话：**"先渲染"严格说是"先解析、先构建 DOM"**，不代表视觉上更早出现；想让关键资源更早到，配合 `<link rel="preload">` 或 SSR 流式渲染。

### 3、Vue 中的 diff算法原理

**核心思路：**
对比新旧虚拟 DOM 树，找出差异，最小化 DOM 操作。

**Diff 过程：**

1. **同层比较** - 只比较同一层级的节点，不跨层级；跨层级变化直接"删除 + 新建"
2. **类型判断** - 节点类型不同（如 `div` → `p`）直接替换整棵子树
3. **Key 优化** - 通过 key 判断节点是否可复用，提高 diff 效率
4. **双端比较** - Vue2 用四个指针（新旧头尾）从两端向中间比较，尽量少移动
5. **Vue3 的 patch 流程** - 先处理"前缀相同/后缀相同"的部分，中间乱序区间再用 key 建索引 + **最长递增子序列（LIS）** 找出"不用移动的节点"

**为什么要用 key？**
```js
// 没有 key：Vue 按位置复用，可能错误更新
// 有 key：Vue 按 key 匹配，正确更新
```
- 唯一标识节点，避免不必要的 DOM 创建和销毁
- 推荐用稳定唯一的 key（如 `id`），**不要用 index**；但"必须"是相对的——没有动态顺序变化时用 index 也不会出错，只是有隐患

**Vue3 的编译优化（和 diff 配合）**：
- **静态提升**：静态节点提到 render 函数外，不重复创建
- **Block Tree + `patchFlag`**：只记录并遍历动态节点，跳过静态内容
- **最长递增子序列**：算出"哪些节点相对顺序没变"，只移动必须移动的节点

### 4、如何加载远程服务器上的大文件（1G 以上）？

**先问清楚方向**：是"上传 1G 文件"还是"下载 1G 文件"？两者方案不同，但核心都是**别一次性塞进内存**。

**A. 上传（分片 + 断点续传）**

1. **切片**：用 `File.slice()` 按 2~5MB 切片，每片单独上传
2. **并发控制**：同时上传 3~5 片，别把带宽打满
3. **秒传**：先算文件 hash（大文件用抽样 hash 或 `spark-md5`），服务端已有就直接返回
4. **断点续传**：服务端记录已上传分片，前端查询后只补缺失的
5. **合并**：全部分片完成后，服务端合并并校验

```js
const CHUNK = 5 * 1024 * 1024
const chunks = []
for (let start = 0; start < file.size; start += CHUNK) {
  chunks.push(file.slice(start, start + CHUNK))
}

// 1) 问服务端哪些分片已存在  2) 只传缺失的  3) 通知合并
const { uploaded } = await api.getUploaded(fileHash)
for (let i = 0; i < chunks.length; i++) {
  if (uploaded.includes(i)) continue
  await api.uploadChunk(fileHash, i, chunks[i])
}
await api.merge(fileHash, chunks.length)
```

**B. 下载（流式 + 分块）**

- **流式读取**：`fetch` + `response.body.getReader()`，边下边写，避免 `blob` 占满内存
- **分段请求**：HTTP `Range: bytes=0-1048575`，按需下载、支持拖动进度
- **写本地文件**：浏览器用 File System Access API（`showSaveFilePicker` + `createWritable`）；Electron/Node 直接写 `stream`

```js
const res = await fetch(url)
const reader = res.body.getReader()
const writer = await fileHandle.createWritable()
while (true) {
  const { done, value } = await reader.read()
  if (done) break
  await writer.write(value)   // 边下边写，不攒在内存
}
await writer.close()
```

**C. 其他必答点**
- **进度与暂停**：记录已传/已下的偏移量，暂停后从断点继续
- **完整性校验**：服务端返回文件 hash 或 `Content-MD5`，前端比对
- **超时与重试**：单分片失败只重试该片，不要整包重来
- **大文件不要用 `JSON`/`base64`**：体积会膨胀约 33%，直接传二进制

### 5、agent、skill和MCP的区别是什么？

> 💡 **一句话**：三者不在同一层——**Agent 是"谁在干活"，Skill 是"该怎么干"，MCP 是"能碰到什么"**。Agent 没有 Skill/MCP 也能改代码；反过来，Skill 和 MCP 必须靠 Agent 调用才有意义。

**先建立坐标系**

| 概念 | 本质 | 解决的问题 | 类比 |
|---|---|---|---|
| **Agent** | 能规划、循环调工具、多步执行的运行体 | 谁来做；做完一步看结果再决定下一步 | 干活的工程师 |
| **Skill** | 可复用的领域知识 + 流程说明（Markdown，可带脚本/模板），按需加载 | 怎么做才对、按什么顺序、有哪些坑 | 作业指导书 / SOP |
| **MCP** | 统一协议，把外部系统包装成标准工具暴露给模型 | 怎么接外部世界，一次接入多处复用 | USB 接口 / 工具箱 |

**放到 AI coding 里看**

- **Agent**：你开的对话窗口本身就是个 agent loop——读代码 → 改文件 → 跑 lint/test → 看报错 → 再改。它决定"这一步够不够、要不要再来一轮"。
- **Skill**：把团队约定固化成流程，比如"新增一个页面"要经过哪几步、必须读哪些文件、提交前跑哪些检查。触发后按步骤走，不用每次现场提示。
- **MCP**：让 Agent 真的能拿到外部信息——读需求文档、查数据库表结构、调 CI、用浏览器点页面做验证。没接 MCP 时，它只能靠你复制粘贴。

**四个关键区别**

1. **层次不同**：Agent 是执行主体；Skill 是喂给它的"方法"，MCP 是给它的"能力"。
2. **载体不同**：Skill 本质是文本，注入上下文；MCP 是协议 + server 进程，模型看到的是 tool 列表，调用后拿结构化结果。
3. **谁决定用**：Skill 由人显式触发（斜杠命令）或按描述匹配；MCP 工具由模型在推理中自选；Agent 决定整体循环和何时停。
4. **失败表现不同**：Skill 写得差 → 步骤错、该读的没读、上下文被撑爆；MCP 挂了 → 工具不可用、数据拿不到，但代码照写；Agent 能力不足 → 跑偏、死循环、改错文件。

**一条真实链路**

```
需求文档(MCP) → Agent 规划 → 按 Skill 的步骤改代码 → 跑测试(MCP/命令) → 人工 review
```

**常见追问**

- **有了 MCP 还需要 Skill 吗？** 需要。MCP 只给能力不给方法。同样读一份文档，"先取节点再取正文、图片要另外截"这类顺序和坑属于流程知识，只能沉淀在 Skill 里。
- **Skill 和一段长 Prompt 的区别？** 按需加载（不常驻上下文）、有明确触发条件、可版本管理、可被多个任务复用。Prompt 是一次性的，Skill 是资产。
- **Agent 和固定 Workflow 的区别？** Workflow 路径写死；Agent 每一步看上一步结果决定，灵活但不可预测，所以关键节点要加人工确认和门禁。
- **和 Function Calling 什么关系？** Function Calling 是"模型怎么调工具"的机制；MCP 是"工具怎么标准化接入"的协议，两者配合使用。

**30 秒口述版**

> Agent 是执行者，负责规划和多步调用；Skill 是它的作业指导书，把团队流程和坑写下来；MCP 是工具箱，把文档、数据库、CI 这些外部系统变成它能调用的工具。三者是"人 + 方法 + 工具"的关系，不是并列的三个概念。

::: tip 🧠 记忆口诀
**Agent 干活，Skill 教方法，MCP 递工具；没有 Agent 谁来都不动，没有 Skill 会干但不规范，没有 MCP 只能靠人喂。**
:::