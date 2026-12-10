---
outline: deep
---

# 🚀 React & Electron & 鸿蒙

## 📖 本篇导读

::: tip 一句话定位
React 主线 + Electron 桌面端 + 鸿蒙跨端：按"框架原理 → 运行架构 → 新平台"三层递进。
:::

| 板块 | 题量 | 核心内容 |
|------|------|----------|
| React | 12 | JSX、组件、虚拟 DOM/key、Hooks、状态管理、并发、性能、Next |
| Electron | 6 | 主/渲染进程、IPC、多窗口、跨平台、自动更新、性能 |
| 鸿蒙 | 3 | HarmonyOS 定位、ArkTS、ArkUI 组件 |

**怎么用这篇笔记**

- React 的分水岭在 **虚拟 DOM / key / Hooks** 三题，答不出细节容易被判定"只会用"；
- Electron 必问 **IPC 与安全配置**（`contextIsolation` + `preload`）；
- 鸿蒙记住一句关键结论：**HarmonyOS NEXT 不再兼容 Android APK**。

## ⚛️ 一、React

### 1、JSX是什么？

::: info 💡 核心概念
JSX是JavaScript XML的缩写，是React提供的一种语法扩展，允许在JavaScript代码中编写类似HTML的标记。
:::

**核心特性：**
- 语法糖：最终会被编译成 JS 函数调用。React 17 之前是 `React.createElement()`，**17+ 默认用自动运行时 `jsx/jsxs`（不再需要手动 import React）**
- 编译期检查：标签必须闭合、属性写法合法（这是**语法检查**，不是类型安全；类型安全来自 TypeScript）
- 表达能力强：可以在 `{}` 中嵌入任意 JavaScript 表达式

**示例：**
```jsx
const element = <h1>Hello, {name}!</h1>;
```

::: warning ⚠️ 注意事项
- 返回单个根元素**不再是硬性要求**：可以用 `<></>` Fragment，或直接返回数组
- 所有标签必须闭合
- 使用 className 代替 class
- 事件处理使用驼峰命名法
:::

---

### 2、React组件有哪些类型？

::: tip 📦 组件类型
React主要分为函数组件和类组件两种，现在推荐使用函数组件 + Hooks。
:::

**✅ 函数组件（推荐）：**

函数组件是纯 JavaScript 函数，接收 props 作为参数并返回 JSX 元素。配合 Hooks 使用，可管理状态和副作用。

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// 使用 Hooks 的函数组件
function Counter() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    document.title = count;
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

**📚 类组件（了解即可）：**

类组件是通过 ES6 class 定义的组件，继承自 `React.Component`，必须实现 `render()` 方法。

**使用场景：**
- 老项目维护（React 16.8 之前的代码）
- 需要使用 Error Boundaries（错误边界）
- 某些特殊场景需要生命周期方法

```jsx
class Welcome extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

---

### 3、什么是受控组件和非受控组件？

**🎮 受控组件**：表单数据由React组件管理

```jsx
function ControlledForm() {
  const [value, setValue] = useState('');

  return (
    <input
      value={value}
      onChange={(e) => setValue(e.target.value)}
    />
  );
}
```

**🔓 非受控组件**：表单数据由DOM自身管理

```jsx
function UncontrolledForm() {
  const inputRef = useRef(null);

  const getValue = () => {
    console.log(inputRef.current.value);
  };

  return (
    <>
      <input ref={inputRef} defaultValue="初始值" />
      <button onClick={getValue}>获取值</button>
    </>
  );
}
```

> 💡 **选择建议**：推荐使用受控组件，因为状态完全由React控制，更容易调试和维护。

---

### 🔥 4、什么是虚拟DOM？它有什么优势？

::: info 🧠 核心原理
虚拟DOM是React在内存中维护的一个轻量级的JavaScript对象，它是对真实DOM的抽象表示。
:::

**🔄 工作流程：**
1. 状态变化时，React创建新的虚拟DOM树
2. 比较新旧虚拟DOM树（Diff算法）
3. 计算出最小化的DOM操作
4. 批量更新真实DOM

**✨ 优势：**
- 性能优化：减少直接操作DOM的次数，把多次修改合并成一次提交
- 跨平台：同一套虚拟树可以渲染到 Web、Native（RN）、Canvas
- 开发体验：无需手动操作DOM，专注于数据状态

> ⚠️ **别背成"虚拟DOM一定更快"**：它比"手写最优 DOM 操作"慢，比"频繁直接改 DOM"快。React 的收益主要是**声明式开发 + 批量更新 + 跨平台**，性能只是副产品。

---

### 5、React中的key属性有什么作用？

::: warning ⚠️ 性能关键
key的作用直接影响React的diff算法性能，必须理解！
:::

💬 **一句话总结**：

**key的主要作用是帮助React（在虚拟DOM diff时）准确识别元素，提高渲染性能。**

如果不加`key`，React默认用数组下标作为标识，当数组元素位置变化时，可能会复用错误的DOM元素，导致状态错乱。

使用`key`时，建议用数据的唯一标识符（如id），不要用下标或随机数。

::: tip 💬 面试回答技巧
1. key帮助React识别元素身份
2. 避免不必要的DOM创建和销毁
3. 提高diff算法性能
:::

---

### 🔥 6、什么是React Hooks？常用的Hooks有哪些？

::: warning 🎣 核心特性
Hooks是React 16.8引入的特性，允许在函数组件中使用状态和其他React特性，让函数组件拥有类组件的能力！
:::

**🔥 常用Hooks：**

- **`useState`**：用于组件的内部状态管理
  - 返回状态值和更新函数的数组
  - 状态更新会触发组件重新渲染
```jsx
const [count, setCount] = useState(0);
setCount(prev => prev + 1);  // 函数式更新（推荐）
```

- **`useEffect`**：处理副作用操作（数据请求、订阅、DOM操作等）
  - 通过依赖数组控制执行时机
  - 返回清理函数用于取消订阅等
```jsx
useEffect(() => {
  fetchData();
  return () => cleanup();
}, [count]);  // count 变化时执行
```

- **`useContext`**：在不层层传递 props 的情况下访问 Context 值
  - 接收 Context 对象作为参数
  - 用于跨组件共享数据，如：主题、语言、个人信息、全局配置等

```jsx
const ThemeContext = React.createContext('light');
const theme = useContext(ThemeContext);
```

- **`useReducer`**：适用于复杂状态逻辑的场景
  - 类似 Redux 的状态管理模式
  - 通过 dispatch 派发 action 来更新状态
  - 适合多状态值关联更新的情况
```jsx
const [state, dispatch] = useReducer(reducer, initialState);
dispatch({ type: 'increment' });
```

- **`useMemo`**：缓存计算结果，避免每次渲染都重新计算
  - 只有依赖项变化时才重新计算
  - 用于优化昂贵的计算操作
```jsx
const result = useMemo(() => a * b, [a, b]);
```

- **`useCallback`**：缓存函数引用，避免子组件因"函数每次都是新的"而重渲染
```jsx
const handleClick = useCallback(() => setCount(c => c + 1), []);
```
> `useMemo` 缓存**值**，`useCallback` 缓存**函数**，本质是 `useMemo(() => fn, deps)`。

- **`useRef`**：存"不触发渲染"的值，或拿 DOM 引用
```jsx
const inputRef = useRef(null);
useEffect(() => inputRef.current.focus(), []);
```

- **`useLayoutEffect`**：DOM 更新后、浏览器绘制前执行，适合测量尺寸、避免闪烁；一般情况优先 `useEffect`。

**⚠️ 两条 Hooks 规则（必问）**：

1. **只能在函数组件或自定义 Hook 的最顶层调用**，不能放在 `if/for/普通函数` 里——因为 React 靠调用顺序匹配状态。
2. **依赖数组要写全**：漏依赖会拿到旧值（闭包陷阱），把函数/对象写进依赖又会死循环，正解是 `useCallback`/`useMemo` 或把逻辑移进 effect 内部。

```jsx
// 经典闭包陷阱
useEffect(() => {
  const timer = setInterval(() => setCount(count + 1), 1000) // count 永远是 0
  return () => clearInterval(timer)
}, [])  // 正确写法：setCount(c => c + 1)，依赖写 []
```

---

### 7、React组件通信方式有哪些？

::: danger 📚 核心考点
组件通信是React开发的必备技能，必须掌握多种通信方案！
:::

**📡 1. 父子通信（props + 回调）：**

> 最基础的通信方式，父组件通过props向下传递数据，子组件通过回调函数向上传递数据。

**🔽 父传子（单向数据流）：**
1. **父组件**：在子组件标签上绑定属性传递数据
2. **子组件**：通过函数参数 `props` 接收数据

**🔼 子传父（回调函数）：**
1. **父组件**：定义事件处理函数，并通过props传递给子组件
2. **子组件**：调用回调函数，将数据作为参数传递

```jsx
// 父组件
function Parent() {
  const [message, setMessage] = useState('');
  return <Child message={message} setMessage={setMessage} />;
}

// 子组件
function Child({ message, setMessage }) {
  return (
    <input
      value={message}
      onChange={(e) => setMessage(e.target.value)}
    />
  );
}
```

**🌉 2. 跨层级通信（Context）：**

解决props drilling（属性钻取）问题，适合全局状态管理（主题、语言等）。

**实现步骤：**
1. **创建Context** - 使用 `createContext()` 创建上下文对象
2. **提供数据** - 通过 `<Context.Provider>` 包裹根组件，通过 `value` 属性传递数据
3. **消费数据** - 在任意后代组件中使用 `useContext(Context)` 获取数据

```jsx
// 创建Context
const ThemeContext = createContext();

// 提供者
function App() {
  const [theme, setTheme] = useState('light');
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

// 消费者
function Button() {
  const { theme, setTheme } = useContext(ThemeContext);
  return <button onClick={() => setTheme('dark')}>{theme}</button>;
}
```

::: tip 💬 通信选择
- **父子通信**：props + 回调
- **跨层级通信**：Context API
- **复杂状态管理**：Redux、Zustand等状态管理库
:::

---

### 8、什么是Redux？它的工作原理是什么？

::: info 📦 状态管理
Redux是JavaScript应用程序的状态管理容器，提供可预测的状态管理，适合大型复杂应用。
:::

**💡 核心概念：**

[Redux](/up/react/react3/Redux.html) 是一个单向数据流的状态管理库，三大核心原则：
- **单一数据源**：整个应用只有一个 Store
- **状态只读**：不能直接修改 state，必须通过 action
- **纯函数修改**：使用纯函数 reducer 返回新 state

**🔄 工作原理（数据流）：**

```
UI组件 → dispatch(action) → Reducer → 更新State → 通知订阅者 → UI重新渲染
```

**核心概念：**

| 概念 | 作用 |
|------|------|
| **State** | 存储应用的状态数据（只读） |
| **Action** | 描述发生什么事情的对象（如 `{ type: 'ADD_TODO', payload: 'xxx' }`） |
| **Reducer** | 纯函数，根据 action 返回新 state |
| **Store** | 保存 state、提供方法（dispatch、subscribe、getState） |

**⚡ 快速理解：**

> Redux = 1个Store + 纯函数Reducer + 单向数据流
>
> **口诀**：改状态必须发action，reducer接收算出新state，store统一管理，组件订阅更新

**💡 替代方案：** Zustand、Jotai、Context API

::: info Redux 和 Zustand 怎么选
- **代码量**：Redux 样板代码多（action、reducer、dispatch），Zustand 几行就够
- **学习曲线**：Redux 陡峭；Zustand 几乎零成本，`create(set => ({ count: 0, inc: () => set(s => ({ count: s.count + 1 })) }))`
- **中间件/生态**：Redux 生态最全（devtools、saga、persist）；Zustand 够用且更轻
- **一句话**：大型多人协作、需要严格可追溯状态 → Redux Toolkit；中小项目、追求开发效率 → Zustand
:::

---

### 🔥 9、React和Vue的区别？

::: danger 🔥 高频考点
这是前端面试必考题，需要从多个维度进行全面对比！
:::

**🏗️ 设计理念：**
- **React**：函数式编程思想，一切皆组件，更灵活自由
- **Vue**：渐进式框架，提供更多约定和最佳实践，更易上手

**✍️ 语法差异：**
- **React**：使用JSX语法，JavaScript中写HTML
- **Vue**：使用模板语法，HTML中写JavaScript（指令如v-if、v-for）

**🔄 状态管理：**

- **React**：Hooks（useState/useReducer），复杂状态需第三方库（Redux/Zustand）
- **Vue**：响应式数据（data/ref）+ computed/watch，官方提供Vuex/Pinia

::: code-group

```jsx [React函数组件]
function Button({ onClick, children }) {
  return <button onClick={onClick}>{children}</button>;
}
```

```vue [Vue单文件组件]
<template>
  <button @click="handleClick">{{ text }}</button>
</template>

<script>
export default {
  props: ['text'],
  methods: {
    handleClick() {
      this.$emit('click');
    }
  }
}
</script>
```

:::

**⚡ 性能：**
- 两者都用虚拟 DOM，但优化路径不同
- **Vue**：编译期就生成 patchFlag、静态提升，运行时 diff 只看动态节点，"框架帮你优化"
- **React**：运行时调度更强（Fiber 时间切片、并发渲染），但组件是否重渲染**主要靠开发者控制**（`memo`/`useCallback`）
- 一句话：**Vue 靠编译器，React 靠调度器 + 手写优化**

**🎯 适用场景：**
- **React**：大型复杂应用、需要高度定制化 / 跨端（RN）、生态要求高
- **Vue**：中小型项目、快速迭代、团队约定优先、上手成本低

::: tip 💬 面试要点
重点对比设计理念、语法差异、状态管理和学习曲线，能体现你对两大框架的深入理解！
:::

---

### 10、React 18 有哪些重要更新？

**三个关键词：并发、自动批处理、Suspense。**

| 能力 | 作用 | 用法 |
|---|---|---|
| **自动批处理** | 事件、Promise、setTimeout 里的多次 `setState` 合并成一次渲染 | 无需改代码，18 自动生效 |
| **`useTransition`** | 把"不急"的更新标记为低优先级，保证输入不卡 | `startTransition(() => setList(big))` |
| **`useDeferredValue`** | 让某个值"晚一步"更新，适合搜索联想 | `const q = useDeferredValue(keyword)` |
| **Suspense** | 组件"还没准备好"时先显示 fallback | `<Suspense fallback={<Loading/>}>` |
| **`useId`** | 生成 SSR 和客户端一致的唯一 id | 表单 label 关联 |
| **并发渲染** | 渲染可中断、可恢复，长任务不再卡死输入 | 由上述 API 触发，不需要手动开 |

```jsx
// 典型：输入框不卡，列表更新稍慢一点
const [keyword, setKeyword] = useState('')
const deferred = useDeferredValue(keyword)
<input value={keyword} onChange={e => setKeyword(e.target.value)} />
<List filter={deferred} />
```

> 💡 一句话：React 18 的核心不是"更快"，而是**把更新分成优先级**，让用户输入永远优先。

---

### 11、React 性能优化怎么做？

**先定位，再优化**：React DevTools 的 Profiler 看"谁在重渲染、为什么渲染"，别上来就包 `memo`。

**四板斧**：

1. **减少重渲染**：`React.memo` 包子组件、`useCallback` 稳定函数、`useMemo` 稳定对象/数组
2. **状态下沉**：把频繁变化的 state 放到真正需要它的子组件里，别放在顶层导致整棵树重渲染
3. **列表优化**：稳定 `key`、虚拟列表（`react-window`/`react-virtuoso`）、分页
4. **按需加载**：`React.lazy` + `Suspense`、路由级代码分割、图片懒加载

```jsx
// 常见组合：memo + useCallback + 稳定依赖
const Row = React.memo(function Row({ item, onSelect }) { /* ... */ })

const onSelect = useCallback((id) => setSelected(id), [])
```

> ⚠️ 两个反模式：① 给所有组件无脑加 `memo`（比较成本可能超过收益）；② 依赖数组里写内联对象/函数，导致 `useMemo` 永远失效。

---

### 12、Next.js技术是什么

::: info 💡 核心概念
Next.js 是基于 React 的全栈框架（不只是"SSR 框架"）。**13 版起默认 App Router**，核心变化是 React Server Components（RSC）：组件默认在服务端渲染，只有标了 `"use client"` 的才下发到浏览器。
:::

**🏗️ Next.js 的核心特性（App Router 视角）：**

- **服务端组件（RSC）**：默认在服务端执行，可直接查数据库，**不打包进前端 bundle**
- **客户端组件**：文件顶部加 `"use client"`，才能用 `useState/useEffect` 和事件
- **渲染模式**：SSR（每次请求）、SSG（构建时）、ISR（定时再生）、CSR（客户端）
- **数据获取**：服务端组件里直接 `await fetch()`；`revalidate` 控制缓存时长
- **Route Handlers**：`app/api/xxx/route.js` 写后端接口（取代旧版 `pages/api`）
- **Server Actions**：表单可以直接调用服务端函数，少写一层接口
- **文件路由 + 自动代码分割 + Image 优化**

**📋 渲染模式对比：**

| 模式 | 渲染时机 | 适用场景 | SEO 效果 |
|------|---------|---------|---------|
| **SSR** | 每次请求时渲染 | 动态内容、个性化页面 | ⭐⭐⭐⭐⭐ |
| **SSG** | 构建时渲染 | 博客、文档、营销页面 | ⭐⭐⭐⭐⭐ |
| **ISR** | 定时重新生成 | 新闻、电商列表 | ⭐⭐⭐⭐ |
| **CSR** | 客户端渲染 | 管理后台、交互密集页面 | ⭐⭐ |

> 💡 **面试总结**：Next.js = React + RSC/SSR/SSG + 文件路由 + Route Handlers，既能做 SEO 站点，也能做全栈应用。

## ⚡ 二、Electron

### 1、Electron 是什么？它有哪些特点和优势？

> 💡 **一句话**：Electron = **Chromium（画界面）+ Node.js（碰系统）+ 一套桌面 API**，让你用 HTML/CSS/JS 写跨平台桌面应用。它由 GitHub 发起，现由 OpenJS 基金会维护。

**🏗️ 它由什么组成**

| 组成 | 作用 | 类比 |
|---|---|---|
| **Chromium** | 渲染页面，保证和浏览器表现一致 | 内置了一台浏览器 |
| **Node.js** | 读写文件、调系统能力、直接用 npm 包 | 给页面配了一双"系统的手" |
| **Electron API** | 窗口、菜单、托盘、剪贴板、自动更新 | 把浏览器"改装"成桌面应用 |

**最小示例（10 行就能跑起来）**

```js
const { app, BrowserWindow } = require('electron')

app.whenReady().then(() => {
  const win = new BrowserWindow({ width: 900, height: 600 })
  win.loadFile('index.html')   // 也可以 loadURL('https://...')
})
```

> 这就是桌面应用的最小闭环：`app` 管生命周期，`BrowserWindow` 管窗口，页面仍是普通网页。

**✨ 五个优势（面试按这个顺序说）**

1. **跨平台**：一套代码打包 Windows / macOS / Linux
2. **前端零门槛**：会写网页就会写桌面，DevTools 直接调试
3. **有原生能力**：文件系统、托盘、菜单、全局快捷键、剪贴板、打印等
4. **生态最大**：npm 包直接可用，`electron-builder` 打包、`electron-updater` 更新
5. **体验完整**：离线可用、自动更新、系统通知、多窗口

**⚖️ 代价也要说（体现客观，面试加分）**

| 代价 | 原因 | 缓解方式 |
|---|---|---|
| 包体积大（几十 MB 起） | 内置 Chromium + Node | 按需裁剪、ASAR 压缩、差分更新 |
| 内存占用高 | 每个窗口一个渲染进程 | 少开窗口、及时 `destroy()`、列表虚拟化 |
| 启动比原生慢 | 要初始化 Chromium/Node | 延迟加载大模块、骨架屏、缓存 |
| 安全面大 | 渲染进程一旦能碰 Node，XSS 就变 RCE | `contextIsolation: true` + `nodeIntegration: false` + preload 白名单 |

**🆚 常被追问：和 Tauri 怎么选**

- **Electron**：自带 Chromium，**各平台表现一致**、生态成熟；代价是体积和内存
- **Tauri**：用系统 WebView + Rust，**包小、内存低**；但不同系统 WebView 有差异，生态较新
- 一句话：**要一致性和生态选 Electron，要极致轻量选 Tauri**

**🎯 代表应用**：VS Code、Slack、Discord、Notion、Figma 桌面端

::: tip 🧠 记忆口诀
**Chromium 画界面，Node 碰系统；主进程管窗口，渲染进程跑页面；preload 当桥，安全别放开。**
:::

### 🔥 2、主进程和渲染是什么？他们之间是如何通信的？

**主进程**：Electron 应用的入口，运行在 Node.js 环境，负责创建和管理窗口、处理系统级操作（文件系统访问、原生菜单、托盘等）。每个应用只有一个主进程。

**渲染进程**：运行 Web 页面的进程，负责渲染 UI、执行 JavaScript、处理用户交互。每个窗口对应一个渲染进程，使用 Chromium 渲染引擎。

**通信方式**：渲染进程**不能**直接调主进程，必须走 IPC。

| 模式 | 用法 | 场景 |
|---|---|---|
| **请求-响应（推荐）** | `ipcRenderer.invoke('ch', data)` ↔ `ipcMain.handle('ch', async (e, data) => result)` | 读文件、查数据库，能拿返回值 |
| **单向发送** | `ipcRenderer.send('ch', data)` ↔ `ipcMain.on('ch', (e, data) => {})` | 通知、日志 |
| **主进程推送** | `win.webContents.send('ch', data)` ↔ `ipcRenderer.on('ch', cb)` | 更新进度、菜单事件 |

```javascript
// 主进程
ipcMain.handle('read-file', async (e, filePath) => {
  return fs.promises.readFile(filePath, 'utf-8')
})

// 渲染进程（经 preload 暴露）
const content = await window.api.readFile('/tmp/a.txt')
```

> 💡 优先用 `invoke/handle`，比 `send/on + reply` 更好写、天然支持 Promise 和错误传递。

### 🔥 3、如何创建多窗口以及实现窗口间通信？

**创建多窗口（安全写法）**：

```javascript
// 主进程
const { BrowserWindow } = require('electron')
const path = require('path')

function createWindow() {
  return new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,   // 默认就是 true，别关
      nodeIntegration: false,   // 渲染进程不要直接拿 Node 能力
      sandbox: true
    }
  })
}

const win1 = createWindow()
const win2 = createWindow()
```

```javascript
// preload.js —— 只暴露"白名单"能力
const { contextBridge, ipcRenderer } = require('electron')
contextBridge.exposeInMainWorld('api', {
  readFile: (p) => ipcRenderer.invoke('read-file', p)
})
```

> ⚠️ 千万别开 `nodeIntegration: true`：页面上一旦有 XSS，攻击者就能直接 `require('fs')` 删文件，等于把系统权限交给网页。

**窗口间通信方式**：

1. **通过主进程中转（最常用）**：A 发给主进程，主进程用 `win2.webContents.send()` 转发给 B
2. **使用 WebContents**：主进程直接向目标窗口发消息
3. **`localStorage` + `storage` 事件**：同源窗口共享数据（**注意 `sessionStorage` 不跨窗口**）
4. **BroadcastChannel API**：同源窗口间直接广播，不经过主进程

### 4、如何解决electron在Windows 和 macOS的兼容性问题？

> 以窗口管理、权限申请及 UI 适配为例

**窗口管理**：
- **窗口按钮**：macOS 窗口控制按钮在左侧，Windows 在右侧，需要使用 CSS 区分样式并动态调整位置
- **原生菜单**：Windows 使用顶部菜单栏，macOS 使用系统菜单栏，通过 `Menu.setApplicationMenu()` 配置
- **窗口状态**：macOS 有交通灯按钮和全屏行为，Windows 需要自己处理最大化/还原；用 `process.platform` 分支设置

```javascript
const isMac = process.platform === 'darwin'
new BrowserWindow({
  // macOS 用 hiddenInset 保留交通灯、隐藏标题栏；Windows 保留系统边框
  ...(isMac
    ? { titleBarStyle: 'hiddenInset', trafficLightPosition: { x: 12, y: 12 } }
    : { frame: true })
})
```

**权限申请**：
- **macOS**：访问麦克风、摄像头、录屏等必须在 `Info.plist` 声明用途描述，否则会直接崩溃；发布还需公证（notarization）
- **Windows**：尽量避免要求管理员权限；确需提权时靠**安装程序/清单文件**，不要在主进程里动态提权（`electron-sudo` 已长期不维护）
- **文件访问**：macOS 沙盒需声明路径权限；Windows 注意 UAC 与安装目录写权限

**UI 适配**：
- **字体渲染**：Windows 用 ClearType，macOS 已取消次像素抗锯齿，同字号看起来更细，需分别调 `font-weight` 和行高
- **滚动条**：macOS 默认悬浮隐藏，Windows 常驻，建议统一自定义滚动条样式
- **托盘图标**：Windows 用 `.ico`，macOS 用**模板图**（`iconTemplate.png`，自动适配深浅色）
```javascript
tray.setImage(path.join(__dirname, isMac ? 'iconTemplate.png' : 'icon.ico'))
```
- **快捷键**：Windows 用 `Ctrl`，macOS 用 `Cmd`，注册时统一写 `CmdOrCtrl`

### 5、如何实现应用自动更新？

**使用 electron-updater 实现自动更新**：

1. **服务端准备**：搭建更新服务器（如 GitHub Releases、私有服务器），存储版本信息 `latest.yml` 和安装包。

2. **配置打包工具**：在 `electron-builder` 中配置发布地址：
```javascript
"publish": {
  "provider": "github",
  "owner": "your-username",
  "repo": "your-repo"
}
```

3. **客户端实现（主线只有三步）**：
```javascript
import { autoUpdater } from 'electron-updater'

autoUpdater.autoDownload = false        // 先问用户，不偷偷下

autoUpdater.checkForUpdates()           // 1. 检查
autoUpdater.on('update-available', (info) => {
  // 2. 有新版，提示用户确认后再下载
  autoUpdater.downloadUpdate()
})
autoUpdater.on('update-downloaded', () => {
  // 3. 下载完，用户点"重启安装"
  autoUpdater.quitAndInstall()
})
autoUpdater.on('error', (err) => log(err))
```

> ⚠️ 别同时用 `checkForUpdatesAndNotify()` 和手写 `update-downloaded` 流程，会弹两次通知、下载两次。二选一。

4. **自定义更新流程**：提供"立即检查"、"后台下载"、"延迟更新"等选项，优化用户体验。

### 6、electron 应用的性能如何优化？

**启动优化**：
- 主进程里**延迟加载**大模块（`require` 放到真正用到的函数里），减少启动时的同步阻塞
- 开启代码分割和懒加载，首屏只加载必要资源
- 使用 `nodeIntegration: false` + `contextIsolation: true` + `preload`，既安全又避免渲染进程加载一堆 Node 依赖

**渲染优化**：
- 减少 DOM 节点数量，避免频繁重排重绘
- 使用虚拟列表处理大数据量渲染
- 避免昂贵的 CSS 效果（大面积模糊、阴影、复杂动画），动画优先用 `transform/opacity`
- **不要关闭 GPU 加速**：Chromium 合成依赖 GPU，关掉通常更卡（只有特定显卡驱动冲突时才临时禁用）

**内存优化**：
- 及时 `destroy()` 不用的窗口，`webContents` 用完释放
- 避免在渲染进程中加载大型依赖库
- 长时间运行的应用要排查定时器、监听器、缓存泄漏

**构建优化**：
- 使用 `electron-builder` 打包时启用压缩
- 启用 ASAR 归档，减少文件数量、加快读取

## 三、鸿蒙APP开发

### 1、什么是HarmonyOS？鸿蒙APP开发流程？

**📱 什么是HarmonyOS？**

HarmonyOS（鸿蒙）是华为的**分布式操作系统**，支持"一次开发，多端部署"，可运行在手机、平板、车机、穿戴设备上。核心特性：

- **分布式架构**：多设备协同、资源共享（如手机画面流转到车机）
- **统一生态**：早期（HarmonyOS 4.x 及以前）可兼容 Android 应用；**HarmonyOS NEXT 起不再兼容 Android APK**，只跑鸿蒙原生应用
- **方舟编译器 / 方舟运行时**：ArkTS 编译为方舟字节码，启动和运行性能更好
- **内核说明**：早期宣传"微内核"，OpenHarmony 实际是**多内核**方案（LiteOS + Linux 内核），NEXT 使用鸿蒙内核。面试时别把"微内核"说成绝对事实

---

**🚀 鸿蒙APP开发流程：**

```
1️⃣ 环境准备
   ↓
   安装 DevEco Studio（鸿蒙官方IDE）
   配置华为开发者账号

2️⃣ 创建项目
   ↓
   选择模板（Empty Ability）
   配置包名、应用名称、SDK 版本

3️⃣ 编写代码
   ↓
   使用 ArkTS + ArkUI 声明式开发
   - @Entry/@Component 定义页面组件
   - @State/@Prop/@Link 管理状态
   - @Builder/@Styles 复用UI

4️⃣ 调试测试
   ↓
   模拟器或真机调试，查看日志与性能分析

5️⃣ 打包签名
   ↓
   生成 .hap 应用包，配置签名证书

6️⃣ 上架发布
   ↓
   提交华为应用市场（AppGallery Connect）
```

**📌 关键技术栈：**
- **语言**：ArkTS（官方推荐，唯一主推）
- **UI 框架**：ArkUI（声明式），不是一门语言
- **应用模型**：Stage 模型（`UIAbility` 为入口，替代早期的 FA 模型）
- **工具**：DevEco Studio
- **环境**：HarmonyOS NEXT / API 12+（新项目按 NEXT 准备）

---

### 2、什么是ArkTS？它与TypeScript有什么区别？

**什么是ArkTS**

ArkTS 是鸿蒙的官方开发语言，**基于 TypeScript，但做了"减法 + 加法"**：去掉动态特性保证性能可预测，加上声明式 UI 和状态装饰器。

**与TypeScript的主要区别**

| 特性 | TypeScript | ArkTS |
|------|-----------|-------|
| 类型约束 | 允许 `any/unknown`、动态属性、结构化类型 | **禁用 `any/unknown`**，对象结构需显式声明，类型更严格 |
| 状态管理 | 需框架或手写 | 内置 `@State/@Prop/@Link/@Observed` |
| UI 语法 | 需框架支持 | `build()` 声明式 UI 原生支持 |
| 运行环境 | 编译成 JS 跑在 JS 引擎 | 编译为方舟字节码，跑在方舟运行时 |

> 💡 一句话：**ArkTS ≈ TypeScript 的严格子集 + 声明式 UI + 状态装饰器 + 方舟运行时**。说"装饰器必须用"不准确，装饰器是用来声明组件和状态的语法手段。

**ArkTS 核心特性**
- 声明式 UI：`build() { ... }` 函数描述界面
- 装饰器系统：`@State`、`@Prop`、`@Link` 管理状态
- 响应式更新：状态自动触发 UI 刷新
- 方舟运行时：针对鸿蒙系统深度优化

::: tip 💬 面试要点
ArkTS = TypeScript + ArkUI声明式语法 + 鸿蒙状态管理装饰器 + 方舟运行时优化
:::

---

### 3、ArkUI 常用组件有哪些？

不用背全，记住"**四个基础 + 四个布局 + 三个导航**"就够答题：

| 分类 | 组件 | 对应 Web 概念 |
|---|---|---|
| 基础 | `Text`、`Image`、`TextInput`、`Button` | span/img/input/button |
| 布局 | `Column`（纵向）、`Row`（横向）、`Stack`（层叠）、`List`（列表） | flex-column / flex-row / absolute / ul |
| 导航 | `Navigation`、`Tabs`、`Navigator` | 路由容器 / 选项卡 / 跳转 |
| 交互 | `Checkbox`、`Radio`、`Toggle`、`Slider`、`Picker` | 表单控件 |

```ts
@Entry
@Component
struct Index {
  @State count: number = 0
  build() {
    Column({ space: 12 }) {
      Text(`点了 ${this.count} 次`)
      Button('+1').onClick(() => this.count++)
    }
    .width('100%')
    .padding(16)
  }
}
```

> 💡 记忆：ArkUI 用**声明式 + 链式属性**（`.width().padding()`）描述 UI，和 SwiftUI/Flutter 的写法是一个思路。
