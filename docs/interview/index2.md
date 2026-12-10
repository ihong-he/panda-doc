---
outline: deep
---

## 📖 本篇导读

::: tip 一句话定位
把 JS 从"类型"讲到"异步"，16 个高频点覆盖面试主战场；重点不是背结论，而是能画图、能推输出。
:::

| 板块 | 题量 | 核心内容 |
|------|------|----------|
| 类型与 API | 7 | 数据类型、检测、精度、字符串/数组方法 |
| 语言机制 | 4 | 闭包、原型链、new、this |
| 异步与事件 | 2 | 事件循环、捕获冒泡与委托 |
| 优化与对比 | 3 | 防抖节流、内存泄漏、TS vs JS |

**怎么用这篇笔记**

- **前 7 题**快速过，确保 API 不卡壳；
- **8~11 题**必须能画原型链、能手写 new；
- **12 题**要能直接推出输出顺序，这是最高频的现场题。

## 🔢 JavaScript 基础

### 1、JS数据类型

::: info 💾 数据类型概览
JS有8种数据类型，记住7个基本类型+1个引用类型就行：
:::

**7个基本类型（原始值）：**
- **Number**：数字，包括整数和小数
- **String**：字符串，用单引号或双引号包起来
- **Boolean**：布尔值，就两个值 true/false
- **Undefined**：未定义，变量声明了但没赋值
- **Null**：空值，表示"没有对象"
- **Symbol**：独一无二的值，ES6新增
- **BigInt**：大整数，ES11新增，能装超大数字

**1个引用类型：**
- **Object**：对象，包括数组、函数、日期等复杂类型

::: warning 🎯 面试重点
基本类型是值传递，引用类型是引用传递（传递内存中的地址），这是面试高频考点！
:::

### 2、如何检测数据类型

::: tip 🔍 检测方法对比
面试官经常问这个，记住这几个方法就够了：
:::

**1. typeof - 最常用**
- 优点：简单快捷，能检测基本类型
- 缺点：检测null返回"object"，数组也是"object"，有点坑
- 记住这个陷阱：`typeof null === "object"`，这是JS历史遗留问题

**2. instanceof - 检测对象类型**
- 用来判断对象是不是某个构造函数的实例
- 比如：[] instanceof Array 是true
- 坑点：不同iframe之间的数组instanceof会失败，因为构造函数不同

**3. Array.isArray() - 专门检测数组**
- ES6新增，专门用来判断是不是数组
- 比`instanceof`更可靠，跨iframe也能用

**4. Object.prototype.toString.call() - 最准确**
- 这是检测数据类型最可靠的方法
- 能准确识别各种类型，包括数组、日期等
- 写法稍微复杂，但结果最准

::: tip 💬 面试技巧
先说typeof的优缺点，再说instanceof的局限性，最后说toString.call是最完美的方案！
:::

### 3、null vs undefined

**区别：**
- `undefined`：变量声明了但没赋值，或者函数没有返回值（被动产生）
- `null`：主动设置为空值，表示"没有对象"（主动设置）

**核心区别：**
1. `typeof undefined` 是 `"undefined"`，`typeof null` 是 `"object"`（历史遗留问题）
2. `null == undefined` 是 `true`，`null === undefined` 是 `false`
3. `Number(undefined)` 是 `NaN`，`Number(null)` 是 `0`

**使用建议：**
- 变量默认不赋值就是 `undefined`
- 需要明确表示"空对象"时用 `null`

### 4、0.1+0.2 != 0.3？为什么？

::: tip 💻 经典问题
这个经典问题考察对浮点数精度的理解：
:::

**为什么会这样？**
- 计算机用二进制存储数字，0.1和0.2在二进制中是无限循环小数
- 就像10进制中1/3=0.3333...一样，无法精确表示
- 存储时会有精度丢失，计算时会产生误差

**具体过程：**
- 0.1 → 二进制：0.00011001100110011...
- 0.2 → 二进制：0.00110011001100110...
- 相加后存储的精度有限，导致结果是0.30000000000000004

**解决方案：**

1. **转换为整数计算（最常用）：**
```javascript
let result = (0.1 * 10 + 0.2 * 10) / 10
console.log(result) // 0.3
```

2. **使用toFixed格式化：**
```javascript
let result = (0.1 + 0.2).toFixed(1) // 返回字符串 "0.3"
console.log(result) // "0.3"
// 如果需要数字类型
console.log(parseFloat(result)) // 0.3
```

3. **误差范围内比较（判断"是否相等"的正确姿势）：**
```javascript
// 不要用 === 比较浮点数，而是判断差值是否小于可接受误差
function isEqual(a, b, epsilon = Number.EPSILON) {
    return Math.abs(a - b) < epsilon
}
console.log(0.1 + 0.2 === 0.3)        // false
console.log(isEqual(0.1 + 0.2, 0.3)) // true

// 需要"显示成 0.3"时，用 toFixed 或按精度四舍五入
const round = (num, precision = 10) => Number(num.toFixed(precision))
console.log(round(0.1 + 0.2)) // 0.3（Number 转回数字类型）
```

> ⚠️ 反例：`Math.round((0.1 + 0.2) / 0.00001) * 0.00001` 算出来仍是 `0.30000000000000004`，`=== 0.3` 依旧为 `false`。因为 `0.00001` 自身也存不准，乘回去误差又回来了。要真精确，就用整数（分）或 `big.js`。

**面试扩展问题：**
1. 为什么只有有些小数有这个问题？
   - 分母是2的幂次方的数可以精确表示（如0.5、0.25）

2. 其他语言也有这个问题吗？
   - 基本都有，这是浮点数存储机制导致的

3. 项目中如何避免？
   - 涉及金额计算用整数（分）
   - 或者使用专门的数学库（如big.js）

**记忆要点：**
- 这是浮点数精度问题，不是JS特有
- 用误差范围或转整数的方式解决
- 涉及金钱计算要特别注意！

### 5、字符串方法

::: info 📝 字符串方法大全
字符串方法也挺多，记住这些常用的就行：
:::

**查找相关：**
- `indexOf/lastIndexOf` - 查找位置，找不到返回-1
- `includes()` - ES6新增，判断是否包含，返回true/false
- `startsWith/endsWith()` - ES6新增，判断开头/结尾

**取子串：**
- `slice(start, end)` - 最常用，包头不包尾
- `substring(start, end)` - 和slice类似，但参数为负数时处理不同
- `substr(start, length)` - 已废弃，不建议用

**替换和分割：**
- `replace()` - 替换，默认只替换第一个
- `replaceAll()` - ES2021新增，替换所有
- `split()` - 字符串转数组

**修改大小写：**
- `toUpperCase()/toLowerCase()` - 转 大写/小写

**去除空格：**
- `trim()` - 去除首尾空格
- `trimStart()/trimEnd()` - ES6新增，分别去除开头/结尾空格

::: danger 🎯 面试重点
1. slice和substring的区别？
   - slice支持负数索引，substring负数当0处理
   - slice可以反着写slice(-3)，substring不行
:::

### 6、数组基本方法

::: info 📊 数组方法分类
数组方法是面试必考点，记住这些分类就很清晰：
:::

**改变原数组的方法（会修改原数组）：**
- `push/pop` - 尾部添加/删除
- `unshift/shift` - 头部添加/删除  
- `splice` - 截取，可以删除、替换或添加数组元素
```js
// 参数：从哪开始，删几个，加什么
array.splice(start, deleteCount, item1, item2, ...)
```

- `sort` - 排序（⚠️ 默认按**字符串**排序：`[10, 9, 1].sort()` 得到 `[1, 10, 9]`，数字要传 `(a, b) => a - b`）
- `reverse` - 反转
- `fill` - 填充
- `copyWithin` - 内部复制

**不改变原数组的方法（返回新数组）：**
- `concat` - 合并数组
- `slice` - 提取元素，不包含结束位置
- `flat/flatMap` - 扁平化 / 映射后扁平化
- `at` - 支持负数索引取元素（`arr.at(-1)` 取最后一个）
- `join` - 拼接成字符串
- `toString` - 转字符串

**查找方法：**
- `indexOf/lastIndexOf` - 查找索引，找不到返回-1
- `includes` - ES6新增，判断是否包含，返回true/false

**技巧对比：**
- slice(start, end) - 不改变原数组，包头不包尾
- splice(start, length) - 改变原数组，从哪开始删几个

**记忆口诀：**
- 增删用splice，不改变用slice
- 找位置用indexOf，判断存在用includes
- 头尾操作push/pop和unshift/shift要记牢！

### 7、数组遍历方法

::: tip 🔄 ES6+遍历方法
这是现在面试的重点，ES6+数组方法必须掌握：
:::

**遍历但不改变数组（纯遍历）：**
- `forEach()` - 就是为了遍历，没返回值，不改变原数组
- 注意：forEach不能用break，需要用for...of

**遍历并返回新数组：**
- `map()` - 最常用，一对一转换，返回新数组
- `filter()` - 过滤，返回符合条件的元素组成的新数组

**遍历并返回布尔值：**
- `some()` - 有一项满足条件就返回true
- `every()` - 所有项都满足条件才返回true

**查找元素：**
- `find()` - 返回第一个满足条件的元素
- `findIndex()` - 返回第一个满足条件的元素索引

**遍历并返回单个值：**
- `reduce()` - 累加器，最终返回一个值
- 用法：reduce(callback, initialValue)
- 常见场景：求和、求乘积、数组转对象

::: warning 🎯 面试高频问题
1. forEach和map的区别？
   - forEach没返回值，map有返回值
   - forEach不返回新数组，map返回新数组
   - map可以用链式调用，forEach不行

2. reduce的应用场景？
   - 数组求和、求平均
   - 数组转对象
   - 数组扁平化
:::

### 8、闭包函数

::: danger 🔥 面试必考点
闭包是JS中最重要也最难理解的概念之一，面试几乎必问！
:::

**一句话定义：**
闭包就是内部函数能访问外部函数的变量，而且外部函数执行完后，这些变量还不会被销毁，因为内部函数还在引用它们。

**简单例子：**
```javascript
function outer() {
    let name = '张三'
    return function() { // 这个返回的函数就是闭包
        console.log(name) // 能访问外层的name
    }
}
let fn = outer()
fn() // 输出：'张三'
```

**闭包形成的条件：**
1. 函数嵌套（内层函数在外层函数里定义）
2. 内层函数引用了外层函数的变量

> 💡 满足这两条就够了。至于"内层函数被外部引用"，那是让闭包**活得久**（变量不被回收）的原因，不是形成的必要条件——比如把内层函数挂到定时器、事件上，一样是闭包。

**常见应用场景：**

**1. 数据私有化**
```javascript
function createCounter() {
    let count = 0  // count变量在外部无法访问
    return {
        add: () => count++,  // 通过add方法修改count
        get: () => count     // 通过get方法读取count
    }
}
```

**2. 防抖节流**
```javascript
function debounce(func, delay) {
    let timer  // 闭包保存timer，不会被销毁
    return function(...args) {
        clearTimeout(timer)  // 清除上一次的定时器
        timer = setTimeout(() => func.apply(this, args), delay)
    }
}
```

**优缺点：**
- ✅ 数据私有化、保持状态、模块化
- ❌ 内存占用高，可能内存泄漏

**面试经典问题：**
- 循环var问题：`for(var i=0;i<3;i++){setTimeout(()=>console.log(i))}` 输出都是3
- 解决：用let或闭包立即执行

::: tip 🧠 记忆口诀
函数嵌套函数，内层引用外层，外层返回内层，就形成闭包！
:::

### 9、原型、原型链

::: info 🔗 继承机制
原型链是JS继承的核心，理解了它就理解了JS的对象机制：
:::

**核心概念：**
1. 每个对象都有个`__proto__`属性，指向它的原型对象
2. 每个函数都有个`prototype`属性，也是原型对象
3. 原型对象也有自己的原型，这样一层一层就形成了原型链

**白话理解：**

就像继承关系一样，儿子从父亲那里继承属性，父亲从爷爷那里继承，一直往上追溯。

**原型链查找过程：**

访问对象属性时：
1. 先在对象自己身上找
2. 没找到就去`__proto__`上找（原型对象）
3. 还没找到就去原型的`__proto__`上找
4. 一直找到`Object.prototype.__proto__`（等于null）为止

**三个重要属性：**
- `prototype` - 函数的属性，指向原型对象
- `__proto__` - 对象的属性，指向构造函数的原型
- `constructor` - 原型对象的属性，指回构造函数

::: tip 🧠 记忆技巧
- 函数有prototype，对象有__proto__
- 查找属性就沿着__proto__链往上找
- 最终都会找到Object.prototype
:::

**🔗 延伸：class / extends 到底做了什么？**

`class` 只是原型继承的**语法糖**，本质没变，但有三点必须知道：

1. `class` 内部的方法是不可枚举的（挂在 `prototype` 上，但 `enumerable: false`），用 `for...in` 遍历不到。
2. `class` 必须用 `new` 调用，直接调用会报错；而普通构造函数不会。
3. `extends` 会把子类的 `__proto__` 指向父类（静态属性也继承），并自动建立 `constructor` 关系。

```javascript
class Animal { speak() { return 'animal' } }
class Dog extends Animal {
  constructor(name) {
    super()          // 必须先调用 super()，否则 this 不可用
    this.name = name
  }
  speak() { return 'dog: ' + super.speak() }
}
const d = new Dog('wang')
d.speak()                    // 'dog: animal'
Object.getPrototypeOf(Dog) === Animal  // true（静态继承）
```

> 💡 面试回答：`class` 解决了"手写原型继承容易断 constructor、静态方法不继承"的问题，但底层依然是原型链，`instanceof`、`Object.getPrototypeOf` 的行为完全一致。

### 10、new 操作符

::: danger 🎯 高频考点
new操作符是JS中创建对象实例的核心，面试经常问它的原理：
:::

**new操作符做了什么：**
1. 创建一个空对象 {}
2. 设置这个空对象的原型（__proto__）指向构造函数的prototype
3. 执行构造函数，把this指向这个新对象
4. 如果构造函数没有返回对象，就返回这个新对象

**手动实现new：**
```javascript
function myNew(Constr, ...args) {
    // 1. 创建一个新对象，并让它继承构造函数的 prototype
    //    （比 obj.__proto__ = xxx 更标准，也不会踩 __proto__ 被改写的坑）
    const obj = Object.create(Constr.prototype)

    // 2. 执行构造函数，this 指向新对象
    const result = Constr.apply(obj, args)

    // 3. 构造函数显式返回对象/函数，就以它为准；否则返回新对象
    return (result !== null && (typeof result === 'object' || typeof result === 'function'))
        ? result
        : obj
}
```

> ⚠️ 别写成 `result instanceof Object`：如果构造函数返回 `Object.create(null)` 或来自其他 iframe 的对象，判断会失败，返回值就被丢掉了。

**常见面试题：**
```javascript
function Person() {
    this.name = '张三'
    return { name: '李四' }
}
let p = new Person()
console.log(p.name) // '李四'，因为返回了对象
```

**记忆要点：**
- new就是创建对象+设置原型+绑定this+返回对象
- 箭头函数不能用new是高频考点！

### 11、对 this 的理解

::: warning 🎯 容易混淆的概念
this是JS中最容易混淆的概念，但掌握了规则就很简单：
:::

> 💡 **this指向的核心原则**：
> 谁调用this，this就指向谁！（箭头函数除外）

**各种情况下的this：**

1. **全局调用** - 指向全局对象`window`
   ```javascript
   function fn() { console.log(this) } 
   fn() // window（非严格模式）
   ```

2. **对象方法调用** - 指向调用对象
   ```javascript
   let obj = { 
       name: '张三',
       say() { console.log(this.name) }
   }
   obj.say() // '张三'
   ```

3. **构造函数调用** - 指向新创建的对象
   ```javascript
   function Person() { this.name = '李四' }
   let p = new Person()
   ```

4. **call/apply/bind调用** - 指向指定对象
   ```javascript
   fn.call(obj) // this指向obj
   fn.apply(obj) // this指向obj
   fn.bind(obj)() // this指向obj
   ```

5. **箭头函数** - 没有自己的this，继承外层
   ```javascript
   let obj = {
       name: '王五',
       say: () => console.log(this.name) // 这里的this不是obj
   }
   ```

**面试经典问题：**
1. setTimeout 里的 this 指向谁？
   - 定时器只是"把函数交给宿主环境调用"，回调是**普通函数调用**：浏览器非严格模式下是 `window`，严格模式下是 `undefined`
   - Node.js 里不是 window（也不一定是全局对象），可能是 `Timeout` 实例，所以别依赖这个 this，用箭头函数或 `bind` 更稳

2. 如何改变this指向？
   - call/apply/bind
   - 用箭头函数（继承外层 this，最省事）
   - 用 `const that = this` 缓存（老写法，现在少用）

3. 严格模式下的this？
   - 全局函数调用时this是undefined，不是window
   - 严格模式就是在文件开头加 `'use strict'`，让JS更严格、更安全

**记忆口诀：**
普通调用看全局，对象调用看左边，new调用是新对象，箭头函数看外层，call/bind说了算！

### 🔥 12、事件循环 Event Loop

::: danger 🔥 核心机制必考
事件循环是JS的核心机制，面试必问，一定要搞懂：
:::

**为什么需要事件循环？**

JS是单线程的，为了不阻塞主线程，用异步处理耗时操作

**执行顺序（重点）：**
1. **同步代码** → 立即执行（整个 script 本身就是一个宏任务）
2. **微任务** → 当前宏任务结束后，**清空整个微任务队列**（不是只执行一个）
3. **渲染** → 浏览器择机渲染（`requestAnimationFrame` 在这一步执行，它不是宏任务）
4. **宏任务** → 取下一个宏任务，重复以上流程

**哪些是微任务？**
- `Promise.then/catch/finally`
- `queueMicrotask()`
- `async/await`（`await` 后面的代码相当于放进微任务）
- `MutationObserver`（浏览器）
- `process.nextTick`（Node.js，优先级**高于** Promise）

**哪些是宏任务？**
- `setTimeout/setInterval`
- I/O 操作
- `postMessage` / `MessageChannel`
- `setImmediate`（Node.js）

**一道必会输出题**：
```javascript
console.log(1)
setTimeout(() => console.log(2))
Promise.resolve().then(() => console.log(3))
console.log(4)
// 输出：1 4 3 2
// 解释：同步先走完 1、4；再清空微任务 3；最后才是定时器 2
```

> ⚠️ 常见误区：`requestAnimationFrame` 和"UI 渲染"**不是宏任务**，它们属于浏览器的渲染流程；`await` 也不是"阻塞等待"，而是把后面的代码挂到微任务里。

::: tip 🧠 记忆口诀
同步先执行，微任务紧跟着，宏任务最后来，一轮一轮转！
:::

### 13、事件捕获、冒泡与事件委托

**三个阶段**：捕获（从 window 往下找目标）→ 目标阶段 → 冒泡（从目标往上回到 window）。

```javascript
// addEventListener 第三个参数：true=捕获，false/省略=冒泡
box.addEventListener('click', handler, true)
// 只让当前元素响应，不再往上冒泡
e.stopPropagation()
// 阻止默认行为（如 a 标签跳转）
e.preventDefault()
```

**事件委托**：把监听器挂在父元素上，利用冒泡统一处理子元素事件。优点是**只绑一次**、动态新增的子元素也生效、省内存。

```javascript
list.addEventListener('click', (e) => {
  const li = e.target.closest('li')
  if (li) console.log('点击了', li.dataset.id)
})
```

> 💡 区分：`stopPropagation()` 阻止冒泡；`stopImmediatePropagation()` 连同级其他监听器一起阻止；`preventDefault()` 只取消默认行为，不影响冒泡。

### 14、防抖和节流

::: danger 🔥 性能优化核心手段
这是性能优化的核心手段，面试几乎必问，手写代码是重点：
:::

**防抖（Debounce）：**
- **原理**：事件触发后等一会，如果在这段时间内又触发了，就重新计时
- **生活比喻**：电梯门，有人进来就重新等一会关门
- **应用场景**：搜索框输入、按钮防止重复点击、窗口resize

**节流（Throttle）：**
- **原理**：固定时间间隔执行，不管触发多频繁，都按固定频率执行
- **生活比喻**：地铁进站，固定时间一班，人再多也按这个节奏发车
- **应用场景**：滚动事件、鼠标移动、游戏射击

**手写防抖（重点）：**
```javascript
function debounce(func, delay) {
    let timer
    return function(...args) {
        clearTimeout(timer)
        timer = setTimeout(() => {
            func.apply(this, args)
        }, delay)
    }
}
```

**手写节流（重点）：**
```javascript
function throttle(func, delay) {
    let timer = null
    return function(...args) {
        if (!timer) {
            timer = setTimeout(() => {
                func.apply(this, args)
                timer = null
            }, delay)
        }
    }
}
```

**实际项目应用：**
- 搜索防抖：用户输入停止后再发送请求
- 滚动节流：页面滚动时按固定频率加载更多

**记忆技巧：**
- 防抖 = 延迟执行 + 重置计时
- 节流 = 时间间隔 + 节制执行

> 📌 完整手写实现（含 leading/trailing 结合版）见 [手写代码 · 防抖与节流](/interview/index7)。

### 15、内存泄漏与垃圾回收

**垃圾回收**：V8 用"标记清除"——从根（window、当前调用栈）出发，能访问到的对象标记为存活，访问不到的回收。所以**只要还有引用，就回收不了**。

**四种最常见的内存泄漏**（面试就答这四类）：

| 泄漏场景 | 原因 | 解决 |
|---|---|---|
| 全局变量 | 意外挂到 window 上 | 用 `let/const`，避免隐式全局 |
| 定时器/回调 | `setInterval` 没清、闭包一直持有引用 | 组件卸载时 `clearInterval`、移除监听 |
| 事件监听 | 元素删了但监听器还在 | `removeEventListener` 或用 `{ once: true }` |
| 缓存/Map | 只增不减的缓存 | 用 `WeakMap/WeakSet`，或设上限淘汰 |

```javascript
// 典型：组件卸载必须清理，否则定时器一直跑
onUnmounted(() => {
  clearInterval(timer)
  window.removeEventListener('resize', onResize)
})
```

**排查手段**：Chrome DevTools 的 Memory 面板拍快照，对比两次快照的 "Detached DOM" 和持续增长的对象；Performance 面板看内存曲线是否只涨不降。

### 🔥 16、TypeScript 和 Javascript 的区别？

**核心区别：**

1. **类型系统** - JS是动态类型，变量可以随意赋值；TS是静态类型，编译时就能发现类型错误
2. **编译执行** - JS直接运行；TS需要编译成JS才能运行
3. **IDE支持** - TS有更好的代码提示、自动补全和重构能力

**TS的优势：**
- 提前发现bug，减少运行时错误
- 代码更易维护，团队协作更友好
- 重构更安全，改一处就知道哪里要跟着改

**一句话总结：**
TypeScript = JavaScript + 类型系统，是JS的超集，增强了代码的健壮性和开发体验。
