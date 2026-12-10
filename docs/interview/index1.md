---
outline: deep
---

# HTML & CSS

## 📖 本篇导读

::: tip 一句话定位
HTML 打底、CSS 定胜负：覆盖语义化、布局与渲染原理，适合面试前 1~2 天快速过一遍。
:::

| 板块 | 题量 | 核心内容 |
|------|------|----------|
| HTML 基础 | 6 | 语义化、HTML5 新特性、浏览器渲染流程 |
| CSS 核心 | 14 | 盒模型、定位与层叠、Flex/Grid、BFC、重排重绘 |

**怎么用这篇笔记**

- **赶时间**：只看标 🔥 的题，每题先读开头那句"一句话"。
- **系统复习**：按编号顺序读，CSS 的重心在"定位 → 层叠 → Flex → Grid"这一串。
- **面试前**：翻各节的"陷阱/口诀"，比重背属性更有效。

## 一、HTML基础

### 1、DOCTYPE是什么？

> 💡 **简单来说**，DOCTYPE是告诉浏览器是哪个版本的HTML来写这个网页的声明。它必须放在HTML文档的最顶部，在`<html>`标签之前。

**🎯 核心作用**：
- 告诉浏览器用哪种标准来解析和渲染页面
- 避免浏览器进入"怪异模式"，保证页面在不同浏览器中显示一致
- HTML5的DOCTYPE非常简单：`<!DOCTYPE html>`

::: warning ⚠️ 面试要点
没有DOCTYPE，浏览器可能用老版本的标准解析页面，导致样式错乱、布局问题，这是前端开发的基础常识。
:::

### 2、什么是HTML语义化？

> 📝 **定义**：语义化就是根据内容的含义选择合适的HTML标签，而不是只考虑外观效果。

**🔍 举个例子**：
- 用`<header>`、`<footer>`、`<nav>`等标签来表示页面的不同部分
- 用`<strong>`表示重要内容，用`<em>`表示强调，而不是直接用`<b>`、`<i>`

**🏢 为什么企业这么重视语义化**：
1. **🔍 SEO友好**：搜索引擎更容易理解页面结构，提升排名
2. **♿ 有利于无障碍访问**：屏幕阅读器能更好地为视障用户朗读内容
3. **🛠️ 代码维护性高**：团队协作时别人一看就懂每个区域的用途
4. **🎨 样式与结构分离**：便于后期重构和样式调整

::: tip 💼 面试回答技巧
强调语义化是现代Web开发的基础，体现了开发者的专业素养。
:::

### 3、HTML5有哪些重要的新特性？

::: tip ✨ 革命性变化
HTML5带来了革命性变化，这些是面试官最喜欢问的：
:::

**🏷️ 新的语义化标签**：
- 结构标签：`<header>`、`<footer>`、`<nav>`、`<main>`、`<article>`、`<section>`、`<aside>`
- 让代码更有意义，利于SEO和无障碍访问

**🎬 多媒体支持**：
- `<audio>`、`<video>`标签，告别Flash时代
- 原生支持音频视频播放

**📝 表单增强**：
- 新的input类型：`email`、`date`、`number`、`tel`等
- 新属性：`placeholder`、`required`、`pattern`（正则表达式验证）等
- 内置验证功能，减少JavaScript代码

**🎨 图形和存储**：
- `<canvas>`：绘图API，可以画图、做游戏
- `localStorage`、`sessionStorage`：客户端存储
- 离线应用支持

**🚀 新API**：
- 地理定位、拖拽、WebSocket等

::: tip 💬 面试重点
HTML5让Web应用变得更强大，减少了对第三方插件的依赖。
:::

### 4、行内元素 vs 块级元素，怎么转换？

| 类型 | 📱 行内元素（inline） | 📦 块级元素（block） |
|------|----------------------|-------------------|
| **布局特性** | 不会单独占一行，和其他元素排在一行 | 独占一行，默认占满父容器宽度 |
| **尺寸设置** | 普通行内元素不能设width、height，margin上下无效（左右有效） | 可以设置width、height、margin等 |
| **常见标签** | `<span>`、`<a>`、`<strong>` | `<div>`、`<p>`、`<h1>-<h6>`、`<ul>`、`<li>` |

> ⚠️ **例外**：`<img>`、`<input>`、`<video>` 属于**替换元素**，虽然默认是 inline，但可以设置宽高，上下 margin 也有效。面试时说出这个例外是加分项。

**🔄 转换方式**：
```css
/* 块级转行内 */
div { display: inline; }

/* 行内转块级 */
span { display: block; }

/* 两全其美：行内块 */
span { display: inline-block; }
```

> 💡 **补充**：现在还有`flex`、`grid`等显示模式，Flexbox和Grid布局在现代开发中更常用。

### 5、Cookie vs LocalStorage vs SessionStorage

> 📊 **重要对比表格**，面试时直接说：

| 特性 | 🍪 Cookie | 💾 LocalStorage | 📋 SessionStorage |
|------|----------|----------------|------------------|
| **大小限制** | 4KB左右 | 5-10MB | 5-10MB |
| **生命周期** | 可设置过期时间 | 永久保存（除非手动清除） | 仅当前标签页有效 |
| **作用域** | 同域名下所有窗口 | 同源下所有页面 | 仅当前标签页 |
| **HTTP请求** | 每次都会自动携带 | 不会 | 不会 |
| **安全性** | 相对较低，易被劫持 | 较安全 | 较安全 |

**🎯 实际应用场景**：
- **🍪 Cookie**：用户登录状态、购物车信息、个性化设置
- **💾 LocalStorage**：用户偏好设置、离线数据缓存
- **📋 SessionStorage**：表单数据临时保存、页面间数据传递

::: info 💡 面试回答技巧
现在更推荐使用LocalStorage/SessionStorage，除非必须与服务器交互才用Cookie。
:::

### 🔥 6、浏览器渲染页面的过程是什么？

::: danger 🔥 高频考点
这是一个高频面试题，考察对浏览器工作原理的理解。
:::

**🔄 简单来说的渲染流程**：

1. **解析HTML** → 构建DOM树
2. **解析CSS** → 构建CSSOM树
3. **合并DOM和CSSOM** → 生成渲染树
4. **布局Layout** → 计算每个节点的几何信息
5. **绘制Paint** → 填充像素，将元素的视觉样式（颜色、边框、阴影等）绘制到位图中
6. **合成Composite** → 将各个绘制好的图层按照正确的顺序合成到最终的屏幕画面上

**⚡ 关键优化点**：
- CSS会**阻塞渲染**（不阻塞HTML解析），所以首屏关键CSS要内联、非关键CSS异步加载
- JS会**阻塞HTML解析**，普通 `<script>` 会打断解析；加 `defer`（解析完按顺序执行）或 `async`（下载完立即执行）可避免
- 重排和重绘会影响性能，能用 `transform/opacity` 就不要改 `width/top`

## 二、CSS核心知识

### 1、CSS3有哪些新特性？

> 💡 **一句话概括**：CSS3把样式模块化，重点补齐了「动画、布局、图形、响应式」四块能力。

**🎯 核心新特性**：

| 分类 | 新特性 | 说明 |
|------|--------|------|
| **🖱️ 选择器** | 属性选择器、伪类伪元素 | `:nth-child()`、`::before`、`[type="text"]` 等，减少 class 依赖 |
| **📦 盒模型** | `box-sizing` | `border-box` 让宽高包含 padding 和 border，布局更直观 |
| **🎨 视觉效果** | 圆角/阴影/渐变/多背景 | `border-radius`、`box-shadow`、`linear-gradient`、`filter` |
| **✍️ 文字** | `@font-face`、`text-shadow` | 自定义字体、文字阴影、文字换行控制 |
| **🔄 变换** | `transform` | 2D/3D 位移、旋转、缩放，配合 GPU 加速 |
| **⏱️ 过渡** | `transition` | 属性变化时自动补间，替代简单 JS 动画 |
| **🎬 动画** | `animation` + `@keyframes` | 关键帧动画，可以定义多段、循环、延时 |
| **📐 布局** | `flex`、多列布局、`grid` | 弹性布局是现代布局的主力，`grid` 适合二维布局 |
| **📱 响应式** | 媒体查询 `@media` | 按屏幕尺寸适配样式，是移动端适配的基础 |
| **🌈 颜色** | `rgba`、`hsl` | 支持透明度与更符合直觉的色相模型 |

**🔥 面试常被追问的两点**：
- **`transition` 和 `animation` 的区别**：前者需要触发（如 hover）且只能首尾两态；后者可自动播放、支持多关键帧和循环。
- **`transform` 为什么性能好**：不改变文档流、不触发重排重绘，可交给合成层 GPU 处理。

:::: tip 💬 面试重点
回答时按「选择器 → 盒模型 → 视觉效果 → 动画 → 布局 → 响应式」分层说，比零散罗列更有条理，也方便被追问时展开。
::::

### 2、CSS选择器优先级

::: warning 📚 必背知识点
CSS选择器优先级，这个必须背下来！
:::

**🔥 优先级从高到低**：
1. `!important`（慎用，会让维护变得困难）
2. **内联样式** `style="color: red"`
3. **ID选择器** `#header`
4. **类选择器/属性选择器/伪类** `.class`、`[type="text"]`、`:hover`
5. **元素选择器/伪元素** `div`、`::before`
6. **通配选择器** `*`

**🧠 简单记忆法**：
- 内联 > ID > 类/属性 > 标签 > 通配
- 相同优先级时，后面的覆盖前面的
- 可以用计算器类比：内联(1000) + ID(100) + 类(10) + 标签(1)（只是记忆模型，规范里按 (a,b,c) 三元组逐位比较）

**⚠️ 一个容易被追问的坑**：`!important` 只在**同一个层叠上下文**内比较；`0,0,2,0` 永远大于 `0,1,0,0` 吗？不是——ID 那一位是"高位"，所以 `#nav` 依然胜出。另外 `:is()`、`:not()` 取**括号里最具体**的那个选择器的权重，和直觉不同。

**❓ 面试常见问题**：
```css
/* 优先级：0,0,2,0（两个类选择器） */
.nav .item { color: blue; }

/* 优先级：0,1,0,0（一个ID选择器） */  
#nav { color: red; } /* 🔴 红色会胜出 */
```

### 3、CSS3盒模型是什么？box-sizing怎么用？

> 📦 **盒模型就是网页元素的"包装盒"**，每个元素都是一个矩形盒子，从外到内包含：

**外边距（Margin）** → **边框（Border）** → **内边距（Padding）** → **内容区（Content）**

**⚖️ 两种盒模型标准**：

**🔷 标准盒模型（content-box，默认）**：
- `width`和`height`只包含内容区域
- 总宽度 = width + padding + border + margin

**🔶 IE盒模型（border-box）**：
- `width`和`height`包含内容、内边距和边框
- 总宽度 = width + margin

**💡 实际开发建议**：
```css
/* 现代开发推荐使用border-box */
*, *::before, *::after {
    box-sizing: border-box;
}
```

> ✅ **为什么推荐border-box**：计算更直观，不会因为加了padding和border而意外撑大容器。

### 4、px、em、rem有什么区别？

| 单位 | 📏 px（像素） | 📐 em | 🌍 rem（root em） |
|------|-------------|-------|------------------|
| **类型** | 绝对单位，固定大小 | 相对单位：用于 font-size 时相对父级字号，用于其他属性时相对自身字号 | 相对单位，相对于根元素`<html>`的字体大小 |
| **计算方式** | 固定值 | 2em = 当前字号基准的2倍（会逐层继承放大） | 1rem = html字体大小（通常设置为16px） |
| **优点** | 精确，兼容性好 | 组件内部可整体缩放，不依赖全局 | 全局统一，方便整体缩放 |
| **缺点** | 不利于响应式设计和用户缩放 | 嵌套会层层复合，字号越套越大，难心算 | 需要计算 |

**💻 现代开发最佳实践**：
```css
/* 设置基础字体大小 */
html {
    font-size: 16px;
}

/* 响应式调整 */
@media (max-width: 768px) {
    html { font-size: 14px; }
}

/* 使用rem单位 */
.container {
    width: 20rem;  /* 320px */
    margin: 1rem;  /* 16px */
}

/* 边框、阴影等固定尺寸用px */
.button {
    border: 1px solid #ddd;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
```

**面试回答技巧**：推荐使用rem配合媒体查询做响应式，px用于固定尺寸，em慎用。

### 🔥 5、CSS中的定位及作用

::: danger 🎯 必考题目
定位是 CSS 中控制元素位置的一种方式，通过 position 属性实现。
:::

**static（默认定位）**
- 按文档流正常排列
- 无法使用 `top/left/right/bottom` 调整位置

**relative（相对定位）**
- 相对于自身原始位置偏移
- 不影响其他元素布局
- 常用场景：绝对定位的父容器

**absolute（绝对定位）**
- 相对于最近的有定位（非static）的祖先元素定位
- 脱离文档流，不占空间
- 常用场景：弹窗、下拉菜单、悬浮按钮

**fixed（固定定位）**
- 相对于浏览器窗口定位
- 滚动时位置固定
- 常用场景：导航栏、回到顶部按钮

**sticky（粘性定位）**
- 在指定范围内表现为 relative，超出范围变为 fixed
- 常用场景：吸顶导航栏、表格表头

### 6、层叠上下文和 z-index（高频补充）

**一句话**：`z-index` 不是"谁大谁在上"，而是**先比层级（谁在同一个层叠上下文里），再比数值**。

**形成层叠上下文的常见条件**：

- 根元素 `<html>`
- `position` 为 `relative/absolute/fixed/sticky` 且 `z-index` 不为 `auto`
- `opacity` 小于 1
- `transform`、`filter`、`perspective`、`will-change` 不为 `none`
- `isolation: isolate`、`contain: paint`

**同一上下文内的层叠顺序（从下到上）**：

```
背景/边框 → 负 z-index → 块级元素 → 浮动元素 → 行内元素 → z-index: 0/auto → 正 z-index
```

**最常见的坑**：父元素加了 `transform` 或 `opacity: 0.9`，就自成一个上下文；子元素 `z-index: 9999` 也压不过**兄弟父元素**里 `z-index: 1` 的元素。排查思路是往上找"谁创建了新的层叠上下文"，而不是继续加大数字。

### 7、Flex 布局核心（高频补充）

::: warning 🎯 面试高频
Grid 都讲了，Flex 更不能缺——日常布局 90% 用的是它。
:::

**一根轴想清楚**：`flex-direction` 决定主轴，`justify-content` 管主轴，`align-items` 管交叉轴。

**必须记住的四个点**：

1. **`flex: 1` 等于 `flex: 1 1 0%`**：可放大、可收缩、基准宽度为 0。所以它和 `width: 100%` 完全不同。
2. **`flex-basis` 优先级高于 `width`**：同时设置时以 `flex-basis` 为准。
3. **子项默认 `min-width: auto`**：内容超长时不会收缩，会出现"撑破布局"。解决：给子项加 `min-width: 0`（或用 `overflow: hidden`）。
4. **`margin: auto` 也能居中**：`margin: auto` 会吃掉主轴剩余空间，是做"左右两端对齐"的巧办法。

```css
.container {
    display: flex;
    justify-content: space-between; /* 主轴分布 */
    align-items: center;            /* 交叉轴居中 */
    gap: 12px;                      /* 替代 margin，推荐 */
}
.item { flex: 1; min-width: 0; }    /* 等分且不被内容撑破 */
```

**常见追问**：`align-items` 和 `align-self` 的区别？前者管所有子项，后者只覆盖某一个子项。

### 8、Grid 网格布局

**核心概念**：二维布局系统，可同时控制行和列

**基本语法**：
```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;  /* 三列等宽 */
    grid-template-rows: 100px auto;     /* 两行 */
    gap: 20px;                          /* 间距 */
}
```

**常用属性**：
- `grid-template-columns/rows`：定义行列（支持 `fr`、`repeat()`、`minmax()`）
- `gap`：单元格间距
- `grid-area`：指定单元格位置
- `justify-content/align-content`：整体对齐

**优势**：
- 比Flex更强大，适合复杂布局
- 代码简洁，无需嵌套
- 响应式友好

**典型应用**：网页整体布局、图片网格、仪表盘

### 9、元素水平垂直居中的N种方法

::: danger 🎯 面试必考题
这是面试必考题，建议掌握前3种：
:::

**1. 🌟 Flexbox方法（最推荐）**：
```css
.parent {
    display: flex;
    justify-content: center;  /* 水平居中 */
    align-items: center;      /* 垂直居中 */
}
```

**2. 🎯 Grid方法（简单优雅）**：
```css
.parent {
    display: grid;
    place-items: center;  /* 一行搞定 */
}
```

**3. 📍 绝对定位 + transform（兼容性好）**：
```css
.parent {
    position: relative;
}
.child {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```

**📋 其他方法了解即可**：
- 绝对定位 + margin（需要知道子元素尺寸）
- 表格布局（老方法，不推荐）
- line-height（仅适用于单行文本）

::: tip 💡 面试选择策略
优先说Flexbox，次选Grid，最后提transform作为兼容方案。
:::

### 10、如何实现一个三栏布局？

::: danger 🎯 必考题目
三栏布局是网页经典布局，左右固定、中间自适应，现代开发优先用 Flexbox 或 Grid
:::

**1. 🌟 Flexbox方案（最推荐）**：

左右固定宽度、中间用 `flex: 1` 吃掉剩余空间。注意中间栏要加 `min-width: 0`，否则内容过长会把两侧挤变形。

```css
.container { display: flex; }
.left, .right { width: 200px; flex-shrink: 0; }
.main { flex: 1; min-width: 0; }
```

**2. 🎯 Grid方案（代码最少）**：

`1fr` 表示"剩下的都给我"，一行声明就搞定三列。

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
}
```

**3. 🏛️ 圣杯布局 / 双飞翼布局（经典，考"中间栏优先渲染"）**：

两者的共同点是：**HTML 里中间栏写在最前面**，这样正文先被解析，利于 SEO 和首屏。

- **圣杯布局**：容器留出左右 `padding`，三栏都浮动、中间栏 `width: 100%`，左右栏用负 margin 拉到 padding 区域，再用 `position: relative` 微调。
- **双飞翼布局**：中间栏内部再套一层，用 `margin: 0 200px` 给左右让位，左右栏只需要负 margin，不用 relative。

```css
/* 双飞翼核心 */
.container { padding: 0; overflow: hidden; }
.center { float: left; width: 100%; }
.center-inner { margin: 0 200px; }      /* 给左右让位 */
.left  { float: left; width: 200px; margin-left: -100%; }
.right { float: left; width: 200px; margin-left: -200px; }
```

> 💡 **一句话区分**：圣杯靠"容器 padding + relative"，双飞翼靠"中间栏内部 margin"。现代项目直接用 Flex/Grid 的 `order` 即可实现同样效果。

### 11、BFC到底是什么？什么时候用？

> 🌍  **BFC（Block Formatting Context，块级格式化上下文）** 是Web页面中一个独立的渲染区域，拥有独立的布局规则：

```mermaid
graph LR
    A[BFC内部] -.隔离.-> B[BFC外部]
    C[外部元素] -.不影响.-> D[BFC内部]
```

- BFC内部元素的布局不会影响外部
- 外部元素也不会影响BFC内部
- 就像一个隔离的布局环境

**⚙️ 如何创建BFC**：
- `overflow: hidden/auto`（最常用）
- `display: flex/grid`
- `position: absolute/fixed`
- `float: left/right`

**🔧 BFC能解决什么问题**：

1. **🌊 清除浮动**：父容器加`overflow: hidden`
2. **📏 防止margin重叠**：相邻元素用一个包起来
3. **📱 两栏自适应布局**：左边浮动，右边触发BFC

::: tip 💡 面试回答技巧
BFC主要用于解决布局问题，现在有了Flexbox和Grid，BFC用的相对少了，但理解它对调试布局bug很有帮助。
:::

### 12、移动端适配怎么做（高频）

**四件套**：

1. **viewport**：`<meta name="viewport" content="width=device-width, initial-scale=1.0">`，不加这行移动端会按 980px 渲染。
2. **尺寸单位**：`rem`（配合动态设置根字号）或 `vw`（`1vw = 屏幕宽度的 1%`），也可以用 `postcss-px-to-viewport` 自动转换。
3. **1px 边框**：高清屏下 `1px` 会变粗，用 `transform: scaleY(0.5)` 或 `box-shadow: inset 0 -1px 0` 解决。
4. **安全区**：刘海屏用 `padding-bottom: env(safe-area-inset-bottom)`，并加 `viewport-fit=cover`。

```css
/* 典型移动端页面 */
html { font-size: calc(100vw / 375 * 16); }  /* 以 375 设计稿为基准 */
.footer { padding-bottom: env(safe-area-inset-bottom); }
```

**加分点**：现在更推荐 `vw` + `clamp()` 做弹性字号，避免 rem 在超大屏上字号失控；`100dvh` 比 `100vh` 更适合移动端（能避开地址栏遮挡）。

### 13、重绘和重排的区别？

| 类型 | 🔄 重排（Reflow/回流） | 🎨 重绘（Repaint） |
|------|---------------------|-------------------|
| **触发条件** | 元素的尺寸、位置发生改变 | 元素的外观发生改变，但位置不变 |
| **具体例子** | 修改width、height、margin、display等 | 修改color、background、visibility等 |
| **影响范围** | 重新计算整个页面的布局 | 只需要重新绘制受影响的区域 |
| **性能消耗** | 消耗很大，要尽量避免 | 消耗相对较小 |

### 14、CSS预处理器与 CSS 变量

> 💡 **简单来说**，CSS预处理器就是用编程的方式写样式，最后编译成浏览器能识别的CSS代码。

**🎯 常见工具**：Sass/SCSS（最流行）、Less、Stylus。

**✨ 主要作用**：
1. **变量**：定义颜色、字体等，一处修改全局生效
2. **嵌套**：子样式写父样式内部，结构更清晰
3. **混合（Mixin）**：封装常用样式，按需复用
4. **函数和运算**：支持数学计算
5. **模块化**：拆分文件，便于维护

**🆚 和原生 CSS 变量的区别（常被追问）**：

| 对比项 | Sass/Less 变量 | CSS 变量 `--color` |
|---|---|---|
| 生效时机 | 编译时，打包后就是固定值 | 运行时，可用 JS 动态修改 |
| 作用域 | 编译期作用域 | 遵循 DOM 继承，可在组件内覆盖 |
| 主题切换 | 需要编译多套样式 | 改一个变量即可，天然支持换肤 |

```css
:root { --primary: #3b82f6; }
.button { background: var(--primary); }
/* 换主题只改这一行 */
[data-theme="dark"] { --primary: #60a5fa; }
```

**💼 面试回答**：预处理器让 CSS 有了变量、嵌套和复用能力；但主题切换、动态换肤这类需求，用原生 CSS 变量更合适，两者经常一起用。
