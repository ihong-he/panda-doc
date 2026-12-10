---
outline: deep
---

# 📚 ES6核心与网络请求

## 📖 本篇导读

::: tip 一句话定位
ES6 语法 + HTTP 网络两块拼图：前者决定代码写得好不好，后者决定面试聊得深不深。
:::

| 板块 | 题量 | 核心内容 |
|------|------|----------|
| ES6 | 5 | 声明、箭头函数、Promise/async、模块化 |
| 网络请求 | 10 | URL、HTTP、状态码、缓存、跨域、WebSocket、TCP |
| Node.js | 2 | 运行时特点、Express 中间件 |

**怎么用这篇笔记**

- 网络部分先记主线：**URL → HTTP → 状态码 → 缓存 → 跨域**；
- "输入 URL 全过程"是综合题，建议读完前面再用它自测；
- 缓存和跨域是区分度最高的两块，别只背名词。

## 一、ES6（必考重点）

### 1、ES6新特性

::: danger 🔥 重要提醒
ES6（ECMAScript 2015）是JavaScript的一次重大更新，引入了大量新特性。面试时重点掌握以下核心内容！
:::

**ES6 主要新特性** ✨

1. **变量声明** 📝
   - `let` 和 `const`（块级作用域）
   - 替代 `var`，解决作用域和变量提升问题

2. **箭头函数** ➡️
   - 简化函数写法
   - `const add = (a, b) => a + b`
   - 没有自己的 `this`

3. **模板字符串** 💬
   - 使用反引号 `` ` ``
   - 支持变量插值 `${name}`
   - 支持多行字符串

4. **解构赋值** 🎁
   ```javascript
   // 数组解构
   const [a, b] = [1, 2];
   // 对象解构
   const {name, age} = {name: '张三', age: 18};
   ```

5. **扩展运算符** 📢
   - `...` 用于展开数组/对象
   ```javascript
   const arr = [1, 2, 3];
   const newArr = [...arr, 4]; // [1, 2, 3, 4]
   ```

6. **类和继承** 🏛️
   - `class` 关键字定义类
   - `extends` 实现继承
   ```javascript
   class Person {
     constructor(name) {
       this.name = name;
     }
     say() {
       console.log(this.name);
     }
   }
   ```

7. **Promise** 🤝
   - 解决回调地狱
   - 链式调用处理异步

8. **async/await** ⏳
   - 同步方式写异步代码
   - 更优雅的异步处理

9. **模块化** 📦
   - `import` 导入
   - `export` 导出

10. **Map 和 Set** 🗺️
    - `Map`：键值对集合，键可以是任意类型
    - `Set`：不重复的集合

11. **其他特性** 🛠️
    - `Symbol`（新的原始类型）
    - `for...of`（遍历可迭代对象）
    - 默认参数 `function(a = 1) {}`
    - 剩余参数 `function(...args) {}`

### 2、let、const、var区别（经典面试题）

::: warning 🚨 经典面试题
这个是面试必考题！一定要记住这3个关键区别：
:::

**作用域不同** 🌐
- var：函数作用域，在函数内部都有效
- let/const：块级作用域，只在`{}`内有效

**变量提升** ⬆️
- var：会提升，声明前可用（值是undefined）
- let/const：**有提升，但处于"暂时性死区"（TDZ）**——从块开始到声明语句之间访问会报错 `Cannot access before initialization`

> 💡 别说成"不提升"：它们确实被提升到块顶部，只是不能访问。这个细节是区分"背过"和"真懂"的地方。

**重复声明** 🔄
- var：可以重复声明，后声明的会覆盖前面的
- let/const：不能重复声明，会报错

**const的特殊性** 🔒
- 基本类型：值不能改
- 引用类型：地址不能改，但内容可以改！
```javascript
const arr = [1, 2, 3];
arr.push(4); // ✅ 可以
arr = [4, 5]; // ❌ 报错，改变了地址
```

::: tip 💡 面试技巧
记住"用const优先，需要重新赋值时用let，基本不用var"这个原则！
:::

### 3、箭头函数 VS 普通函数（超级重点）

::: danger 🔥 超级重点
这个区别每年面试都会考，特别是this的指向问题！
:::

**核心区别1：语法简洁** ✨
- 箭头函数一行搞定：`const add = (a, b) => a + b`
- 普通函数需要写function和return

**核心区别2：this指向** 🎯
- 箭头函数：没有自己的this，继承外层的this
- 普通函数：this由调用方式决定（谁调用就指向谁）

**核心区别3：构造函数** 🏗️
- 箭头函数：不能当构造函数，不能用new
- 普通函数：可以当构造函数

**核心区别4：arguments** 📋
- 箭头函数：没有arguments，可以用剩余参数代替
- 普通函数：有arguments对象

::: tip 🎯 面试经典场景
```javascript
const obj = {
  name: '张三',
  sayName: function() {
    console.log(this.name); // 张三
    setTimeout(() => {
      console.log(this.name); // 张三（箭头函数继承外层this）
    }, 100);
  }
};
```
:::

::: info 💡 记忆口诀
"箭头函数this靠继承，外层作用域就是它；
普通函数this看调用，谁调用指向谁"
:::

### 🔥 4、Promise 和 async/await（异步编程必考）

::: danger 🔥 必考内容
异步编程是现代前端开发的核心，Promise + async/await是必备技能！
:::

**Promise基础** 🔄
- 三种状态：pending（等待）→ fulfilled（成功）或 rejected（失败）
- 状态一旦确定就不能再改
- 链式调用：then().catch().finally()

**async/await优势** ⚡
- Promise的语法糖，让异步代码看起来像同步
- 更容易阅读和维护
- 错误处理用try/catch，比catch更直观

**🎯 面试重点**
1. **并发执行**：Promise.all() vs Promise.race()
   - all：全部成功才成功，**任意一个失败就立即失败**
   - race：第一个**落定（settled）**的结果决定结果——不管是成功还是失败，谁先结束听谁的
   - 补充：`allSettled` 等全部结束并返回每项状态（不短路）；`any` 任意一个成功即成功（全失败才失败）

2. **错误处理**
   - Promise用catch捕获错误
   - async/await用try/catch
   - 别忘了 `await` 要放在 try 里，否则会变成未处理的 rejection

3. **执行顺序**
   - 同步代码 > 微任务(Promise) > 宏任务(setTimeout)

::: tip 💡 实际应用
现在的项目基本都是Promise + async/await混合使用，这个一定要会！
:::

### 5、ES6模块与CommonJS的区别？

::: danger 🔥 必考区别题
这是模块化面试的高频考点，理解二者的差异很重要！
:::

**核心区别** 🔄

**1. 语法不同** 📝
- **ES6模块**：`import/export`
  ```javascript
  import { name } from './module';
  export default function() {}
  ```
- **CommonJS**：`require/module.exports`
  ```javascript
  const { name } = require('./module');
  module.exports = function() {}
  ```

**2. 加载时机** ⏰
- **ES6模块**：编译时确定依赖关系（静态）
- **CommonJS**：运行时加载（动态）

**3. 值的引用** 🔗
- **ES6模块**：值的引用，原始值变化会反映
- **CommonJS**：值的拷贝，获取时就是当时的值

**🎯 面试重点**

**静态 vs 动态**
```javascript
// ES6静态 - 可以在编译时优化
import { utils } from './utils'; // ✅ 编译时确定

// CommonJS动态 - 运行时才能确定
const utils = require('./utils'); // ❓ 运行时确定
```

**实际应用** 💡
- **浏览器环境**：主要使用ES6模块
- **Node.js环境**：传统用CommonJS，现在也支持ES6模块
- **构建工具**：webpack等工具会将ES6模块转换为CommonJS等格式

::: tip 💡 面试回答技巧
强调"ES6模块是静态的，CommonJS是动态的"这个核心差异，以及由此带来的性能优化优势。
:::

## 二、网络请求（前端必知必会）

### 1、URL组成（基础概念题）

::: info 📝 基础概念
这个比较简单，但一定要答完整！
:::

**URL的6个组成部分** 🔗

**协议** 🌐：怎么访问（http/https/ftp）

**域名** 🏠：访问谁（www.baidu.com）

**端口** 🚪：哪个门（http默认80，https默认443）

**路径** 📍：具体位置（/user/login）

**参数** 📋：额外信息（?id=1&name=test）

**锚点** 🔗：页面内定位（#section1）

::: tip 🎯 实例解析
```
https://www.example.com:8080/api/user?id=123#profile
```
- 协议：https
- 域名：www.example.com  
- 端口：8080
- 路径：/api/user
- 参数：id=123
- 锚点：#profile
:::

::: info 💡 记忆口诀
"协议域名端口，路径参数锚点"
:::

### 🔥 2、HTTP VS HTTPS（基本概念题）

::: tip 📚 基础概念
这个现在算是送分题，但一定要答对！
:::

**核心区别：安全性** 🔒
- HTTP：明文传输，像明信片一样谁都能看
- HTTPS：加密传输，像保险箱一样安全

**其他区别** 📋
1. **端口号不同** 🔌
   - HTTP：80端口
   - HTTPS：443端口

2. **证书验证** 📜
   - HTTP：没有证书，无法验证身份
   - HTTPS：有SSL证书，验证服务器身份

3. **性能差异** ⚡
   - HTTP：没有加密开销，但只能跑 HTTP/1.1
   - HTTPS：多一次 TLS 握手，但 **HTTP/2、HTTP/3 都必须基于 HTTPS**，实际页面往往更快
   - 现在还可以用 TLS 1.3 + 会话复用 + 0-RTT，把握手开销降到很小

::: info 💡 现状
现在基本所有网站都用HTTPS，HTTP已被浏览器标记为"不安全"！
:::

### 3、GET VS POST（高频面试题）

::: warning 🚨 高频面试题
这是面试必考题，特别是面试官喜欢问区别！
:::

**核心区别1：参数位置与可见性** 🔐
- GET：参数拼在 URL 上，会留在浏览器历史、服务器日志、Referer 里，敏感信息（密码、token）别放 GET
- POST：参数放在请求体里，不直接暴露在地址栏
- ⚠️ 注意：**两者在 HTTP 下都是明文传输**，POST 并不会自动加密，安全要靠 HTTPS

**核心区别2：数据大小** 📏
- GET：HTTP 规范没限制长度，是**浏览器/服务器在限制**（IE 约 2083 字符，Chrome 约 8KB 以上）
- POST：也有限制，受服务器 `body` 大小配置约束（如 Nginx `client_max_body_size`），只是上限大得多

**核心区别3：幂等性** 🔄
- GET：幂等，多次请求结果一样
- POST：非幂等，每次提交可能创建新数据

**核心区别4：缓存** 💾
- GET：默认可被浏览器/CDN 缓存
- POST：默认不缓存，但显式设置 `Cache-Control` 后也能缓存

::: tip 🎯 面试技巧
记住"GET查数据，POST提交数据"这个基本原则！
:::

::: info 💡 实际应用
- 搜索、分页用GET
- 登录、注册、文件上传用POST
:::

### 4、HTTP状态码

::: tip 📚 必备知识
面试不用背全部状态码，记住下面这些就够用，重点说清 304、401/403 的区别。
:::

**2xx成功类** ✅
- 200：请求成功，返回内容
- 201：创建成功（POST 新增资源常用）
- 204：成功但没有响应体（如 DELETE 成功）

**3xx重定向/缓存类** 🔄
- 301：永久重定向，浏览器和搜索引擎会记住新地址
- 302：临时重定向，下次还请求旧地址
- 304：**资源没变，用本地缓存**（协商缓存命中，不返回 body，最省流量）
- 307/308：临时/永久重定向，且**保持原请求方法**（POST 不会变成 GET）

**4xx客户端错误（常见！）** ❌
- 400：请求参数有误
- 401：没登录 / 凭证失效，需要身份验证
- 403：登录了但没权限访问
- 404：资源不存在

**5xx服务器错误** 🚨
- 500：服务器内部错误（代码报错）
- 502：**网关/代理收到上游的无效响应**（后端服务挂了或返回了非法内容）
- 504：网关等待上游**超时**（后端太慢，别和 502 混）

::: warning 💡 面试重点
重点说401/403/404的区别，这个面试官特别喜欢问！
:::

### 5、HTTP 缓存机制（强缓存 + 协商缓存）

**一句话**：先问"能不能直接用本地的"（强缓存），不行再问"服务器资源变了没"（协商缓存）。

| 类型 | 由谁判断 | 相关头 | 结果 |
|---|---|---|---|
| **强缓存** | 浏览器自己 | `Cache-Control: max-age=3600`、`Expires` | 命中就**不发请求**，直接 200（from disk/memory cache） |
| **协商缓存** | 服务器 | `ETag/If-None-Match`、`Last-Modified/If-Modified-Since` | 没变返回 **304**（不带 body），变了返回 200 |

```http
# 强缓存：1 小时内不再请求
Cache-Control: public, max-age=3600

# 协商缓存：资源指纹没变就回 304
ETag: "abc123"
# 下次请求自动带上
If-None-Match: "abc123"
```

**实战配置口诀**：
- HTML：`no-cache`（每次都校验，保证能拿到新版本）
- JS/CSS/图片：文件名带 hash + `max-age=31536000`（一年），靠改文件名失效
- `ETag` 比 `Last-Modified` 更精确（能识别"1 秒内改两次"），但计算有开销

> 💡 追问"刷新页面缓存还生效吗"：普通刷新会走协商缓存；强制刷新（Ctrl+F5）会跳过缓存重新请求。

### 🔥 6、跨域解决方案（必考实战题）

::: info ❓ 什么是跨域？
浏览器出于安全考虑，不允许不同源（协议、域名、端口不同）的页面之间互相访问。
:::

::: info 🛡️ 为什么会有跨域？
防止恶意网站窃取用户信息，保护用户安全。
:::

**三种主要解决方案** 🛠️

**1. CORS（最常用）** 🌐
- 服务器配置响应头，告诉浏览器"我允许这个域访问我"
- 简单请求（GET/HEAD/POST + 简单头）：只要 `Access-Control-Allow-Origin`
- 复杂请求（`PUT/DELETE`、自定义头、`application/json`）：浏览器先发 **OPTIONS 预检**，需要返回：
  ```http
  Access-Control-Allow-Origin: https://your-site.com
  Access-Control-Allow-Methods: GET, POST, PUT
  Access-Control-Allow-Headers: Content-Type, Authorization
  Access-Control-Allow-Credentials: true   # 带 cookie 时必须
  Access-Control-Max-Age: 86400            # 预检结果缓存时间
  ```
- ⚠️ 两个高频坑：① 带 cookie 时 `Allow-Origin` **不能写 `*`**，必须写具体域名；② 预检失败时代码里看不到响应体，只在 Network 面板报 CORS 错误

**2. 代理服务器（开发常用）** 🔄
- 前端请求自己的服务器，自己的服务器再去请求真实API
- `webpack-dev-server` / Vite 的 `server.proxy`，或线上用 Nginx 反向代理
- 原理：**浏览器只看到同源请求**，跨域发生在服务器之间（服务器不受同源策略限制）

**3. JSONP（古老方法，了解即可）** 📜
- 只支持GET请求，利用 `<script>` 不受同源策略限制
- 现在基本不用（有 XSS 风险、无法拿到状态码）

> 💡 其他方案：`postMessage`（窗口间通信）、`document.domain`（同主域子域，已废弃）、WebSocket（不受同源策略限制）。

::: tip 🎯 面试重点
- 跨域是浏览器限制，服务器之间不存在跨域
- CORS是主流方案，代理是开发便捷方案
- 记住"预检 + 允许凭证时不能用星号"这两个细节，比背概念得分高
:::

### 7、输入URL到页面显示全过程（经典流程题）

::: danger 🔥 经典流程题
这个题考察对整个浏览器工作原理的理解，按顺序说清楚就好！
:::

**完整流程（6步记熟）** 🔄

**第1步：DNS解析** 🔍
- 把域名（www.baidu.com）变成IP地址
- 顺序：浏览器缓存 → 系统 hosts/缓存 → 本地 DNS 服务器 → 根/TLD/权威 DNS

**第2步：建立连接** 🤝
- 先 TCP 三次握手：SYN → SYN+ACK → ACK
- 如果是 HTTPS，还要 **TLS 握手**（校验证书、协商密钥），之后才是加密通信
- HTTP/2 会在一个连接上多路复用多个请求；HTTP/3 走 UDP（QUIC）

**第3步：发送HTTP请求** 📤
- 浏览器发送请求报文：请求行、请求头、请求体
- 先看**强缓存**是否命中（`Cache-Control`/`Expires`），命中就直接用本地资源

**第4步：服务器处理响应** 📥
- 服务器处理请求，返回状态码、响应头、响应体
- 如果是 **304**，说明资源没变，浏览器继续用本地缓存（协商缓存）

**第5步：页面渲染** 🎨
- 解析HTML → 构建DOM树
- 解析CSS → 构建CSSOM树  
- 合并成渲染树 → 布局 → 绘制 → 合成
- 遇到普通 `<script>` 会阻塞解析，加 `defer/async` 可避免

**第6步：加载子资源** 📦
- 图片、字体、JS、CSS 继续请求，可能触发新的渲染和重排

::: tip 🎯 关键点
- DNS 解析是第一步，HTTPS 多一次 TLS 握手
- 缓存命中可以跳过请求（强缓存）或只回 304（协商缓存）
- 渲染过程会涉及重排和重绘，JS 会阻塞解析
- 能顺带说出 HTTP/2 多路复用、HTTP/3 基于 QUIC，说明知识是新的
:::

::: info 💡 加分项
可以提一下HTTP缓存、CDN、浏览器的重排重绘优化等。
:::

### 🔥 8、WebSocket理解（实时通信）

::: tip 🚀 现代技术
WebSocket是现在很火的实时通信技术！
:::

**WebSocket是什么？** 📡

一种全双工通信协议，客户端和服务器可以互相主动发消息。

**和HTTP的区别** ⚡
- HTTP：只能客户端问，服务器答（单向）
- WebSocket：客户端和服务器都能主动发消息（双向）
- HTTP：请求-响应模型，服务器不能主动推；HTTP/1.1 虽然是长连接（keep-alive），但每次交互仍要带完整头部
- WebSocket：一次握手后保持长连接，帧头只有 2~14 字节，开销小

**主要优势** ✨
1. **实时性强**：消息立即推送，不用轮询
2. **开销小**：握手一次，之后只传数据帧
3. **双向通信**：服务器也能主动推送消息

**使用场景** 🎯
- 聊天室（微信网页版）
- 在线协作（多人编辑文档）
- 实时数据（股票价格、游戏状态）
- 在线教育（直播弹幕）

**连接过程** 🔗
1. 客户端发 HTTP 请求，带上 `Upgrade: websocket`、`Sec-WebSocket-Key`
2. 服务端返回 **101 Switching Protocols**，完成握手
3. 之后双方用 WebSocket 帧通信；实际项目还要加**心跳（ping/pong）**和**断线重连**

::: tip 🎯 面试重点
对比 HTTP 长轮询（浪费连接、有延迟），说明 WebSocket 的优势是"一次握手、真正双向、低开销"；再补一句"弱网要自己做心跳保活和重连"，会显得有实战经验。
:::

### 9、TCP 三次握手与四次挥手

**三次握手（为什么不是两次）**：双方都要确认"我能发、你能收，你能发、我也能收"。

```
客户端 → SYN(seq=x)              → 服务器
客户端 ← SYN+ACK(seq=y, ack=x+1) ← 服务器
客户端 → ACK(ack=y+1)            → 服务器
```

两次不够：服务器无法确认客户端能收到自己的包，也无法防止"历史失效连接"浪费资源。

**四次挥手（为什么是四次）**：TCP 是全双工，两个方向要分别关闭。

```
主动方 → FIN  → 被动方   （我没数据要发了）
被动方 → ACK  → 主动方   （知道了，但我可能还有数据要发）
被动方 → FIN  → 主动方   （我也发完了）
主动方 → ACK  → 被动方   （确认）
```

**加分点**：主动关闭方最后要等 `2MSL` 才真正关闭，是为了保证最后一个 ACK 能到达，并让旧连接的数据包在网络中消失。

### 10、HTTP/1.1、HTTP/2、HTTP/3 的区别

| 版本 | 传输层 | 核心改进 | 解决的问题 |
|---|---|---|---|
| **HTTP/1.1** | TCP | 长连接 keep-alive、管道化（实际很少用） | 减少建连；但仍有**队头阻塞** |
| **HTTP/2** | TCP | 二进制分帧、**多路复用**、头部压缩（HPACK）、服务端推送 | 应用层队头阻塞解决，但 TCP 层丢包仍会阻塞所有流 |
| **HTTP/3** | **UDP（QUIC）** | 0-RTT 建连、流级独立、连接迁移 | 彻底解决 TCP 队头阻塞，弱网切换更平滑 |

**一句话记忆**：1.1 是"一条队排到底"，2 是"一条连接跑多条队"，3 是"每条队各走各的路"。

## 三、Node.js

### 1、Node.js是什么？

Node.js是一个基于Chrome V8引擎的JavaScript运行时环境，允许开发者使用JavaScript编写服务器端代码。它采用事件驱动、非阻塞I/O模型，使得构建高性能、可扩展的网络应用变得简单高效。

**主要特点**：
- **异步非阻塞**：高效的事件驱动架构，能够处理大量并发连接。
- **跨平台**：支持Windows、macOS、Linux等操作系统。
- **丰富的生态系统**：拥有庞大的npm包库，便于快速开发。

**使用场景**：
- 实时应用（聊天室、在线游戏）
- 微服务架构
- 数据处理和分析
- 实时监控系统

### 2、express 如何使用？

Express 是 Node.js 上最轻量的 Web 框架，核心就两件事：**路由 + 中间件**。

```bash
npm install express
```

```javascript
const express = require('express')
const app = express()

app.use(express.json())                       // 解析 JSON 请求体
app.get('/', (req, res) => res.send('Hello')) // 路由
app.post('/api/user', (req, res) => res.json({ ok: true, body: req.body }))
app.use(express.static('public'))             // 静态文件服务

app.listen(3000, () => console.log('http://localhost:3000'))
```

**必须理解的中间件机制**：

1. 中间件按 `app.use` 的**注册顺序**依次执行，形成一条"管道"。
2. 调用 `next()` 才会交给下一个；不调用就"卡住"（可用于鉴权拦截）。
3. `next(err)` 会跳到错误处理中间件 `(err, req, res, next)`。
4. 路由本质也是中间件，所以"先注册的静态路由会拦截后面的同路径请求"。

**一句话总结**：Express = 路由 + 中间件管道，轻量灵活、生态最大；团队规范要求高时再考虑 Egg / Nest。
