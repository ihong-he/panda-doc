---
outline: deep
---

# 📱 小程序 & 📊 可视化大屏

## 📖 本篇导读

::: tip 一句话定位
小程序与数据大屏两块独立业务：前者考"工程与性能"，后者考"适配与图表"。
:::

| 板块 | 题量 | 核心内容 |
|------|------|----------|
| 小程序 | 10 | 文件结构、生命周期、登录、头像昵称、分包、启动优化 |
| 可视化大屏 | 3 | 图表选型、屏幕适配、大数据量渲染 |

**怎么用这篇笔记**

- 小程序优先看 **生命周期、登录、分包、启动优化** 四题，其余按项目经历挑；
- 大屏记住一条主线：**选图 → 适配 → 性能**，适配方案答"缩放 + 图表 resize"最稳；
- 政策类内容（头像昵称、包体积）答题时加一句"以当前官方文档为准"。

## 📱 一、小程序

### 1、小程序有哪些文件类型，各自干啥的？

::: tip 📋 文件类型速记
微信小程序开发时会接触到这几种文件，记住它们的作用很重要：
:::

**文件类型一览：**

| 文件 | 类型 | 作用 | 说明 |
|------|------|------|------|
| `.json` | <Badge type="tip" text="配置" /> | 定义全局/页面配置 | `app.json`全局配置，页面配置管单个页面 |
| `.wxml` | <Badge type="info" text="结构" /> | 页面结构层 | 类似HTML，支持数据绑定、条件判断 |
| `.wxss` | <Badge type="info" text="样式" /> | 页面样式层 | 相当于CSS，支持微信特有写法 |
| `.js` | <Badge type="warning" text="逻辑" /> | 业务逻辑层 | JavaScript代码，CommonJS规范 |
| `.wxs` | <Badge type="warning" text="脚本" /> | 辅助计算脚本 | 轻量级JS，独立运行，性能更好 |

> 💡 **记忆口诀**：配置→结构→样式→逻辑

### 2、小程序生命周期有哪些？什么时候触发？

::: tip ⏰ 生命周期理解
生命周期就像人的一生，不同阶段做不同事：
:::

**🔄 页面生命周期：**

| 阶段 | 方法 | 触发时机 | 执行次数 |
|------|------|----------|----------|
| 🐣 出生 | `onLoad()` | 页面加载时 | **仅一次** |
| 🎓 成年 | `onReady()` | 页面渲染完成 | **仅一次** |
| 💼 上班 | `onShow()` | 页面显示时 | **每次显示** |
| 🏠 下班 | `onHide()` | 页面隐藏时 | **每次隐藏** |
| 👋 退休 | `onUnload()` | 页面卸载时 | **仅一次** |

::: danger 🔥 面试高频考点
- `onLoad`只执行一次，适合做初始化
- `onShow`每次都执行，适合做页面刷新
- 跳转方式会影响生命周期：`navigateTo`会触发`onHide`，`redirectTo`会触发`onUnload`
:::

### 3、最常用的组件和API有哪些？

::: danger 📚 必考知识点
这五大组件和五大API是面试常问的核心内容，必须熟练掌握！
:::

**🎨 五大组件（面试常问）：**

```html
<!-- 1. 万能容器：相当于 div -->
<view class="box">布局容器</view>

<!-- 2. 文本：只有 text 里的文字才能被长按选中、被 copy -->
<text>一段文字</text>

<!-- 3. 按钮：open-type 可以做授权、分享、客服 -->
<button bindtap="handleClick">点我</button>

<!-- 4. 图片：默认 320x240，必须显式给宽高或 mode -->
<image src="{{ imgUrl }}" mode="aspectFill" />

<!-- 5. 输入框：bindinput 拿实时输入 -->
<input placeholder="请输入" bindinput="onInput" />
```

> 💡 记忆点：小程序没有 `div/span/p`，容器用 `view`、文字用 `text`、图片用 `image`；`text` 是唯一支持长按选中的文本组件。

**⚡ 五大API（必须掌握）：**

| API | 功能 | 使用场景 |
|-----|------|----------|
| `wx.navigateTo` | 页面跳转，保留当前页 | 导航跳转 |
| `wx.request` | 发HTTP请求 | 获取数据 |
| `wx.showToast` | 弹提示 | 用户反馈 |
| `wx.getStorageSync` | 本地存储 | 数据持久化 |
| `wx.getLocation` | 获取位置 | 定位功能 |

> 💡 **核心原则**：组件负责"显示"，API负责"功能"，搭配使用开发效率才高。

### 4、页面之间怎么传数据？三种方式

::: warning 🔗 数据传递
页面间数据传递是小程序开发的必备技能，掌握这三种方式就够了！
:::

**🌟 方式一：全局变量（简单粗暴）**

<Badge type="warning" text="适合：公共数据" />

```js
// app.js
App({
  globalData: {
    userInfo: null
  }
})

// 页面里用
const app = getApp()
app.globalData.userInfo = '用户信息'
```

**🚀 方式二：URL传参（最常用）**

<Badge type="tip" text="最适合：规范传参" />

```js
// 发送页
wx.navigateTo({
  url: '/pages/detail/detail?id=123&name=张三'
})

// 接收页
onLoad: function(options) {
  console.log(options.id, options.name)
}
```

**💾 方式三：本地缓存（数据持久化）**

<Badge type="info" text="最适合：长期保存" />

用`wx.setStorageSync`存，`wx.getStorageSync`取，关了小程序数据还在。

::: tip 💬 面试技巧
问哪种方式好？URL传参最规范，全局变量适合存公共数据，缓存适合需要长期保存的数据。
:::

### 5、小程序登录流程是怎样的？

<!-- ![An image](/img/wx-login.jpg) -->

::: tip 🔐 登录流程
登录流程就像进门验证身份，必须严格按照步骤来：
:::

**🔑 登录五步走：**

```mermaid
graph LR
    A[前端调用wx.login] --> B[获取临时code]
    B --> C[发送code给后端]
    C --> D[后端换取openid]
    D --> E[生成自定义token]
    E --> F[前端存储token]
```

**📋 详细步骤：**

1. 🔐 **获取临时凭证code** - 前端调用`wx.login()`拿到code，<Badge type="danger" text="只能用一次" />
2. 📡 **发送给服务器** - 通过`wx.request()`把code发给你的后端
3. 🔄 **换取用户标识** - 后端用code向微信服务器换取`openid`和`session_key`
4. 🎫 **生成自定义登录态** - 服务器生成`token`返回给小程序
5. 💾 **存储登录状态** - 小程序存储token，后续请求带上这个token

**⚠️ 关键点记住：**
- code是**一次性**的，有效期约 5 分钟，用完就废
- openid是用户**唯一标识**，永久有效；**unionid** 用于同主体下多应用打通
- session_key是**解密密钥**，只能保存在服务器，绝不能下发前端
- 登录态管理用**token**，并给 token 设过期时间

**🔁 登录态会过期，怎么续？**

1. 前端启动时调 `wx.checkSession()`，检查微信侧登录态是否还有效；
2. 失效就重新 `wx.login()` 拿新 code，走一遍换 token；
3. 业务接口返回 401 时，静默重新登录并重试一次，别直接弹登录页；
4. token 建议放 `storage`，请求拦截器统一带上。

```js
wx.checkSession({
  success() { /* 仍然有效 */ },
  fail() { wx.login({ success: ({ code }) => relogin(code) }) }
})
```

::: warning ❓ 面试常问
code过期了怎么办？重新调用`wx.login()`获取新code。
:::

### 🔥 6、怎么获取用户头像和昵称？（2022-10 起的新规）

::: warning ⚠️ 政策变化
微信政策一直在变，现在不能直接获取用户信息了，必须用户主动操作！
:::

**👤 头像获取（新版）：**

用户点击按钮选择头像后，通过 `bind:chooseavatar` 拿到**临时文件路径**。

```html
<button open-type="chooseAvatar" bind:chooseavatar="onChooseAvatar">
  <image src="{{ avatarUrl }}" />
</button>
```

```js
onChooseAvatar(e) {
  const { avatarUrl } = e.detail
  // 注意：这是临时路径，必须上传到自己的服务器/OSS 再存永久 URL
  this.setData({ avatarUrl })
}
```

**✍️ 昵称获取（新版）：**

`input` 设置 `type="nickname"`，用户输入时微信会给出昵称建议，内容仍由用户确认。

```html
<input type="nickname" placeholder="请输入昵称" bindblur="onNicknameBlur" />
```

**📜 政策演变（一张表记住）：**

| 阶段 | 能力 | 结果 |
|---|---|---|
| 2018-2021 | `wx.getUserInfo` | 可一键授权拿到真实头像昵称 |
| 2021-2022 | `wx.getUserProfile` | 仍需按钮触发，但可拿到信息 |
| 2022-10 起 | `getUserProfile` 能力回收 | 返回**匿名数据**，头像昵称必须用户主动选择/输入 |
| 现在 | `open-type="chooseAvatar"` + `type="nickname"` | 头像用户选、昵称用户填，最合规 |

::: danger 🔑 记住这个变化
- ❌ 别再写 `wx.getUserInfo` 拿真实头像昵称，现在拿不到
- ✅ 头像用 `chooseAvatar`，昵称用 `type="nickname"`
- ⚠️ 头像拿到的是临时路径，**必须上传后再保存**
:::

::: tip 💬 面试加分项
说清楚这个演变过程，体现你对技术发展的关注。
:::

### 7、怎么跳转到其他小程序？

::: tip 🔗 跨小程序跳转
小程序之间跳转用开放能力，实现生态联动！
:::

**🚀 小程序内部跳转：navigateToMiniProgram**

```js
wx.navigateToMiniProgram({
  appId: '目标小程序appId',
  path: 'pages/index/index?id=123',
  extraData: {
    key: 'value' // 传给目标小程序的数据
  },
  success(res) {
    // 跳转成功
  }
})
```

**🎯 应用场景：**

- 🛒 **电商小程序跳转支付小程序**
- 🔧 **工具小程序跳转主应用**
- 🌟 **多小程序生态联动**

**🌐 外部跳转：URL Scheme 与 URL Link（别搞混）**

两者的地址都是**后端调接口生成**的，不是自己拼：

| 类型 | 形态 | 特点 |
|---|---|---|
| **URL Scheme** | `weixin://dl/business/?t=<ticket>` | 只能在**微信外**（短信、邮件、H5）唤起小程序；`t` 是接口返回的一次性票据 |
| **URL Link** | `https://wxaurl.cn/<短码>` | 普通 https 链接，**微信内、外都能打开**，更适合分享 |

```js
// 服务端调用（Node 示例），不是前端拼 URL
// POST https://api.weixin.qq.com/wxa/generatescheme?access_token=xxx
// body: { jump_wxa: { path: 'pages/index/index', query: 'id=1' } }
```

**📱 适用场景：**
- 📧 **短信/邮件** → 用 URL Scheme
- 💬 **微信聊天、公众号文章** → 用 URL Link
- 🌐 **H5 页面** → 两者都可，优先 URL Link（体验更稳）

**🔙 返回处理：**

```js
// 目标小程序中处理返回
wx.navigateBackMiniProgram({
  extraData: {
    result: 'success'
  }
})
```

### 8、小程序分包怎么用？

::: tip 📦 分包加载
分包就像把大房子分成几个小房间，按需进入，解决主包体积限制问题！
:::

**🤔 为什么要分包：**

- ⚠️ **主包、单个分包都不能超过 2M**（单个分包上限）
- 📦 **所有分包总大小有上限**（20M/30M 等口径会随官方政策调整，答题时说"总量有上限，以当前官方文档为准"最稳）
- 🚀 **首屏只下载主包**，速度更快

**⚙️ 怎么配置分包（`app.json` 是纯 JSON，不能写注释）：**

```json
{
  "subPackages": [
    {
      "root": "packageA",
      "pages": ["page1", "page2"],
      "name": "pack1"
    }
  ]
}
```

- `root`：分包根目录（分包页面路径必须在这个目录下）
- `pages`：分包内页面，路径**相对 root**
- `name`：分包别名，给 `preloadRule` / `loadSubPackage` 用
- 注意：`tabBar` 页面、首页必须在**主包**里

**📁 目录结构：**

```
├── app.js
├── pages/           // 主包页面
└── packageA/        // 分包目录（root）
    ├── page1/
    └── page2/
```

**🔄 动态加载分包：**

<details>
<summary>查看加载代码</summary>

```js
wx.loadSubPackage({
  name: 'pack1',
  success() {
    // 分包加载成功
  },
  fail(err) {
    // 加载失败，可提示重试
  }
})
```

</details>

**⚡ 分包预加载：**

<details>
<summary>查看预加载配置</summary>

```json
{
  "preloadRule": {
    "pages/index/index": {
      "network": "wifi",
      "packages": ["pack1"]
    }
  }
}
```

</details>

> 💡 **加分点：独立分包**。配置 `"independent": true` 后，该分包**不依赖主包**即可运行（适合活动页、广告落地页），代价是拿不到主包的 `app.js` 全局数据和公共组件，要单独引入。

::: warning ❓ 面试常问
- 分包和主包的区别？主包必须包含首页、tabBar页面
- 分包什么时候加载？用户访问分包页面时加载
- 如何优化分包体验？设置预加载规则
:::

### 🔥 9、小程序启动慢怎么优化？

::: danger ⚡ 性能优化
小程序启动速度直接影响用户体验，这是面试高频考点！
:::

**📦 包体积优化（立竿见影）：**

- 🔄 **分包加载** <Badge type="tip" text="首选" /> - 主包只放核心页面，其他功能分包
- 🖼️ **图片压缩** - 用tinypng压缩，支持webp就更好了
- 📝 **代码复用** - 组件化开发，减少重复代码

**🌐 请求优化（用户体验）：**

- ⚡ **关键数据优先** - onLoad时先请求核心数据，次要数据后请求
- 📦 **合并请求** - 一次请求多拿数据，减少请求次数
- 💾 **缓存策略** - 不常变的数据用CDN缓存
- 🚀 **预加载** - 提前加载可能用到的数据

**🎨 渲染优化（性能提升）：**

- 🖼️ **图片懒加载** - 滚动到可视区域再加载
- ⚙️ **setData优化** - 见下方专讲，这是小程序性能第一考点
- 🌳 **减少节点** - DOM层级不要太深

::: tip 💡 记忆口诀
> 分包减体积、缓存提速度、懒加载省流量、setData要克制。
:::

**🔥 单独考点：setData 为什么慢？怎么优化？**

`setData` 不是普通赋值，它要做三件事：**把数据序列化 → 跨线程（逻辑层→视图层）传输 → 在视图层重新渲染**。所以数据越大、调用越频繁，卡顿越明显。

| 错误做法 | 正确做法 |
|---|---|
| `setData(整个大对象)` | 只用**路径更新**：`this.setData({ 'list[3].name': 'x' })` |
| 循环里频繁 `setData` | 合并成一次，或 `nextTick` 后批量提交 |
| 把不参与渲染的数据也塞进 `data` | 只把**视图要用的**放 `data`，其余挂 `this` 上 |
| 长列表一次全渲染 | 分页 + 虚拟列表 + 局部更新 |

```js
// 优化示例：只更新一行，而不是整个列表
this.setData({
  [`list[${index}].status`]: 'done'
})
```

> 💡 面试一句话：**setData 是跨线程通信，不是赋值**；优化核心是"少传、少调、传增量"。

### 10、谈谈你对uni-app的理解？

::: tip 🚀 uni-app 简介
uni-app 是 DCloud 推出的**跨端开发框架**，用一套 Vue 代码可以同时开发微信小程序、H5、App（iOS/Android）、支付宝/百度/字节跳动小程序等，实现"一次编写，多端运行"。
:::

**🎯 核心优势：**

| 优势 | 说明 | 价值 |
|------|------|------|
| 📝 **一套代码** | Vue 语法 + 条件编译 | 大幅降低开发成本 |
| 📱 **多端覆盖** | 支持 10+ 平台 | 一套业务逻辑全端复用 |
| 🧩 **丰富生态** | uni-ui 组件库 + 插件市场 | 开箱即用，开发效率高 |
| ⚡ **性能可接受** | App 端默认 webview 渲染，nvue/uni-app x 才是原生渲染 | 常规业务够用，渲染密集场景要评估 |

**🏗️ 技术架构：**

- **开发层**：开发者编写 Vue 代码，使用 uni-app API
- **编译层**：uni-app 编译器 + 条件编译 + 运行时框架
- **运行层**：微信小程序 / H5 / App / 支付宝小程序...

**💻 代码示例：**

```vue
<template>
  <view class="container">
    <text>{{ title }}</text>
    <!-- #ifdef MP-WEIXIN -->
    <button open-type="share">分享</button>
    <!-- #endif -->
  </view>
</template>

<script>
export default {
  data() {
    return {
      title: 'Hello uni-app'
    }
  },
  onLoad() {
    // 统一 API 调用，自动适配各端
    uni.request({
      url: 'https://api.example.com/data',
      success: (res) => {
        console.log(res.data)
      }
    })
  }
}
</script>
```

> ⚠️ 条件编译在**模板里必须写成注释** `<!-- #ifdef MP-WEIXIN -->`；只有 JS/CSS 里才用 `// #ifdef` 和 `/* #ifdef */`。裸写 `#ifdef` 不会被编译，而是直接当文本渲染出来。

**🔥 适用场景：**

| 场景 | 推荐理由 |
|------|----------|
| 🏢 **企业多端应用** | 需同时覆盖小程序+App+H5 |
| ⏰ **快速原型开发** | 时间紧、需求变动频繁 |
| 👥 **小团队项目** | 人员有限，减少重复开发 |

**⚠️ 注意事项：**

- 🚫 **不是所有功能都能跨端** - 平台特有功能需条件编译
- 🚫 **性能不如纯原生** - 超大型 App 建议原生或 Flutter
- 🚫 **坑比较多** - 各平台兼容性需要测试覆盖

> 💡 **面试加分项**：可以提到 uni-app 的 Vue3 版本基于 **Vue3 + Vite**，支持 Composition API；对性能要求极高的场景可以看 **uni-app x**（编译到原生，不再依赖 webview）。

## 📊 二、可视化大屏

### 1、ECharts是什么？常用图表有哪些？

::: tip 📈 ECharts简介
ECharts 是一个开源的 JavaScript 图表库，**源自百度，2018 年捐赠给 Apache 基金会，现在是 Apache 顶级项目（Apache ECharts）**，功能强大、配置灵活。
:::

**🎨 面试常问的图表类型：**

**📊 基础图表类：**

| 图表类型 | 适用场景 | 典型例子 |
|----------|----------|----------|
| 📈 **折线图（Line）** | 看趋势变化 | 用户增长、销售趋势 |
| 📊 **柱状图（Bar）** | 看数值对比 | 各城市销量、产品对比 |
| 🥧 **饼图（Pie）** | 看占比关系 | 市场份额、预算分配 |
| ⚡ **散点图（Scatter）** | 看变量关系 | 身高体重相关性 |

**🚀 高级图表类：**

| 图表类型 | 适用场景 | 特点 |
|----------|----------|------|
| 🎯 **雷达图** | 多维度数据对比 | 能力评估、产品对比 |
| 🔥 **热力图** | 数据密度和分布 | 地图人流密度 |
| 🌊 **桑基图** | 数据流向关系 | 资金流向、用户路径 |
| 📉 **漏斗图** | 转化率分析 | 用户转化流程 |

> 💡 追问 3D/地球：ECharts 基础包不含 3D，需要额外引入 `echarts-gl`；普通项目不建议上 3D，性能开销大、可读性反而差。

::: tip 💬 面试技巧
背住这几类图表的应用场景，面试时能说清楚什么数据用什么图表展示，就很有竞争力了。
:::

---

### 🔥 2、大屏怎么适配不同屏幕？（面试高频题）

::: danger ⚠️ 核心难点
大屏适配是大屏开发的核心难点，面试必问！掌握这几种方案：
:::

**🔄 方案一：整体缩放（推荐，最常用）** <Badge type="tip" text="首选" />

核心思路：按设计稿比例整体缩放，简单粗暴但有效。

<details>
<summary>查看完整代码</summary>

```css
/* 基础样式 */
html, body {
    width: 100%;
    height: 100%;
    margin: 0;
    padding: 0;
    overflow: hidden; /* 防止滚动条 */
}

#screen {
    width: 1920px;  /* 设计稿宽度 */
    height: 1080px; /* 设计稿高度 */
    transform-origin: left top;
}
```

```javascript
function setScale() {
    const scale = Math.min(
        window.innerWidth / 1920,
        window.innerHeight / 1080
    );
    const screen = document.getElementById('screen')
    screen.style.transform = `scale(${scale})`
    // 缩放后元素仍在左上角，补一个平移让它居中（黑边对称）
    screen.style.transformOrigin = 'left top'
    screen.style.left = `${(window.innerWidth - 1920 * scale) / 2}px`
    screen.style.top = `${(window.innerHeight - 1080 * scale) / 2}px`
    screen.style.position = 'absolute'
    // 关键：图表容器尺寸变了，必须让 ECharts 重新计算
    window.dispatchEvent(new Event('resize'))
}

// resize 高频触发，必须节流
let timer
window.addEventListener('resize', () => {
    clearTimeout(timer)
    timer = setTimeout(setScale, 100)
})
setScale()
```

</details>

**✅ 优点：** 实现简单，比例绝不错乱，一套设计稿通吃

**❌ 缺点：** 放大时可能变模糊（`scale` 是位图拉伸）；宽高比不同会留黑边；**内部文字/字号也会被一起缩放**，需要单独评估可读性

> 💡 加分点：用 `transform: scale` 会把整个页面变成合成层，`position: fixed` 会失效；图表要监听 `resize` 重绘，否则会糊或错位。

---

**📱 方案二：REM适配（移动端常用）**

核心思路：动态设置根字体大小，所有尺寸用rem单位。

<details>
<summary>查看代码实现</summary>

```javascript
// 设计稿宽度为1920px，设置基础字体大小为100px
function setRem() {
    const baseWidth = 1920;
    const scale = document.documentElement.clientWidth / baseWidth;
    document.documentElement.style.fontSize = scale * 100 + 'px';
}

window.addEventListener('resize', setRem);
setRem();
```

**CSS中使用：**
```css
/* 192px / 100px = 1.92rem */
.chart-container {
    width: 1.92rem;
    height: 2rem;
}
```

</details>

---

**🎨 方案三：Flex布局 + 百分比（灵活适配）**

适合组件化程度高的大屏：

<details>
<summary>查看布局代码</summary>

```css
.screen-container {
    display: flex;
    width: 100%;
    height: 100%;
}

.left-panel {
    width: 20%;    /* 左侧占20% */
    height: 100%;
}

.center-panel {
    flex: 1;       /* 中间自适应 */
    height: 100%;
}

.right-panel {
    width: 25%;    /* 右侧占25% */
    height: 100%;
}
```

</details>

---

**🖥️ 方案四：媒体查询（多设备适配）**

针对不同分辨率制定不同样式：

<details>
<summary>查看媒体查询代码</summary>

```css
/* 超大屏 */
@media (min-width: 2560px) {
    .chart-title { font-size: 24px; }
}

/* 普通大屏 */
@media (min-width: 1920px) and (max-width: 2559px) {
    .chart-title { font-size: 18px; }
}

/* 小屏 */
@media (max-width: 1919px) {
    .chart-title { font-size: 14px; }
}
```

</details>

---

**📋 实际开发经验总结：**

| 场景 | 推荐方案 | 优势 |
|------|----------|------|
| 🖥️ PC大屏 | **缩放方案** | 开发简单，效果好 |
| 📱 移动端 | **REM方案** | 适配性好 |
| 🧩 组件化 | **Flex布局** | 提高复用性 |
| ⚙️ 细节调整 | **媒体查询** | 提升体验 |

> 💡 **别忘了响应式meta标签：**
> ```html
> <meta name="viewport" content="width=device-width, initial-scale=1.0">
> ```

---

### 3、大屏数据多、图表乱怎么办？（ECharts 实战必备）

**大屏三个固定动作：初始化、自适应、销毁。**

```javascript
import * as echarts from 'echarts'

const dom = document.getElementById('chart')
const chart = echarts.init(dom)

// 1) 只更新数据，别重复 init（重复 init 会叠多个实例，越用越卡）
chart.setOption({ series: [{ data: newData }] })

// 2) 容器尺寸变化必须 resize，否则图表糊/错位
const ro = new ResizeObserver(() => chart.resize())
ro.observe(dom)

// 3) 页面销毁时释放，避免内存泄漏
// ro.disconnect(); chart.dispose()
```

**数据量大时的四个手段**：

| 问题 | 手段 |
|---|---|
| 一次渲染上万点 | `dataZoom` 分段 + `sampling: 'lttb'` 降采样 |
| 首次渲染卡顿 | `progressive` 渐进渲染、`large: true` 大数据模式 |
| 实时刷新太频繁 | 定时器合并（1~2s 一次），只 `setOption` 变化项 |
| 首屏包太大 | 按需引入：`echarts/core` + 只引所需 chart/component |

**记住三句话**：**别重复 init、记得 resize、卸载要 dispose**。这三条能解决 80% 的大屏"越跑越卡"。
