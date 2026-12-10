---
outline: [1,3]
---

# 💻 手写代码

## 📖 本篇导读

::: tip 一句话定位
12 道手写题按难度递进：从"能写出来"到"能讲清边界和复杂度"，后者才是区分点。
:::

| 难度 | 题目 | 考察点 |
|------|------|--------|
| 入门 | 1~3 去重、扁平化、深浅拷贝 | 数组/对象操作、边界处理 |
| 算法 | 4~5 冒泡、快排 | 分治、复杂度分析 |
| 函数 | 6~8 防抖节流、柯里化、call/bind | 闭包、this、参数收集 |
| 数据 | 9~10 URL 参数、对象转树 | 字符串/哈希表 |
| 异步 | 11~12 Promise、并发控制 | 微任务、状态机、调度 |

**怎么用这篇笔记**

- 先自己写，再看"关键点/陷阱"，最后对照复杂度；
- **Promise 与并发控制**区分度最高，建议优先攻；
- 面试时主动补一句"边界情况怎么处理"，比写完就停更加分。

## ✍️ 一、手写代码

### 🔥 1、数组去重

::: danger 🔥 面试必考
数组去重是JavaScript面试中的高频基础题，必须掌握多种实现方式！
:::

#### **🎯 方法对比与选择**

| 方法 | 时间复杂度 | 空间复杂度 | 推荐指数 | 特点 |
|------|------------|------------|----------|------|
| **Set方法** | O(n) | O(n) | ⭐⭐⭐⭐⭐ | 最简洁，ES6+首选 |
| **filter+indexOf** | O(n²) | O(n) | ⭐⭐⭐ | 兼容性好，性能较差 |
| **for循环** | O(n²) | O(n) | ⭐⭐⭐ | 基础实现，易于理解 |

::: info 📖 复杂度说明
- **时间复杂度**：算法执行时间与输入规模的关系
  - O(n)：线性时间，与数据量成正比（如遍历一次数组）
  - O(n²)：平方时间，数据量翻倍时时间翻4倍（如双重循环）
- **空间复杂度**：算法所需内存与输入规模的关系
  - O(n)：需要与数据量成正比的额外空间（如创建新数组）
:::

#### **✅ 方法 1：使用 Set（最推荐）**

```javascript
function uniqueArray(arr) {
    return [...new Set(arr)];
}

// 测试
console.log(uniqueArray([1, 2, 2, 3, 4, 4])); // [1, 2, 3, 4]
```

::: tip 💡 记忆口诀
**Set天生去重，扩展运算符对象转数组**
:::

---

#### **🔍 方法 2：使用 filter + indexOf**

```javascript
function uniqueArray(arr) {
    return arr.filter((item, index) => arr.indexOf(item) === index);
}
```

::: info 💡 原理说明
**过滤首次出现，相同项只留第一个**。indexOf只返回第一个匹配项的索引。
:::

---

#### **🔄 方法 3：传统 for 循环**

```javascript
function uniqueArray(arr) {
    const result = [];
    for (let i = 0; i < arr.length; i++) {
        if (!result.includes(arr[i])) {
            result.push(arr[i]);
        }
    }
    return result;
}
```

::: info 💡 原理说明
**遍历检查是否存在，不存在就push**。最基础的实现方式。
:::

---

#### **🚀 面试加分项：对象数组去重**

```javascript
// 保留"第一次出现"的那条（推荐）
function uniqueByKey(arr, key) {
    const map = new Map()
    for (const item of arr) {
        if (!map.has(item[key])) map.set(item[key], item)
    }
    return [...map.values()]
}

const users = [
    { id: 1, name: '张三' },
    { id: 2, name: '李四' },
    { id: 1, name: '张三重复' }
]

console.log(uniqueByKey(users, 'id'))
// [{ id: 1, name: '张三' }, { id: 2, name: '李四' }]
```

::: warning ⚠️ 一个反直觉的点
`[...new Map(arr.map(i => [i.id, i])).values()]` 也能"去重"，但它保留的是**最后一条**，输出是 `张三重复`，而且顺序可能和原数组不同。面试时先说清"要保留首条还是末条"，再写代码。
:::

::: tip 🎯 核心技巧
用 Map 的键唯一性：先判断 `has` 再 `set` 就是保留首条；直接 `set` 覆盖就是保留末条。
:::

---

### 2、数组扁平化

::: danger 🔥 面试高频
数组扁平化是JavaScript面试中的经典算法题，考察递归思维和数组操作能力！
:::

#### **🎯 核心概念**
数组扁平化就是把嵌套数组拍平成一维数组：
```
[1, [2, [3, 4], 5], 6] → [1, 2, 3, 4, 5, 6]
```

#### **📊 方法对比**

| 方法 | 实现难度 | 时间复杂度 | 可读性 | 推荐指数 |
|------|----------|------------|--------|----------|
| **递归实现** | 中等 | 最坏 O(n²)，`flat` 近似 O(n) | 高 | ⭐⭐⭐⭐⭐ |
| **reduce递归** | 较难 | 最坏 O(n²) | 中 | ⭐⭐⭐⭐ |
| **ES6 flat()** | 简单 | 近似 O(n)，引擎优化更好 | 极高 | ⭐⭐⭐⭐⭐ |

> ⚠️ 复杂度别写死 O(n)：递归版每层都用 `concat` 新建数组，深度越大越接近 O(n²)。面试时说"递归版实现简单但会反复复制数组，生产用 `flat()`"更稳。

---

#### **🔄 方法1：递归实现（最直观）**

```javascript
function flattenArray(arr) {
  let result = [];
  
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      // 是数组就递归，然后拼接结果
      result = result.concat(flattenArray(arr[i]));
    } else {
      // 不是数组就push
      result.push(arr[i]);
    }
  }
  return result;
}

// 测试
const nestedArray = [1, [2, [3, 4], 5], 6];
console.log(flattenArray(nestedArray)); // [1, 2, 3, 4, 5, 6]
```

::: tip 💡 核心思路
**是数组就继续递归，不是数组就收集结果**
:::

---

#### **⚡ 方法2：reduce + 递归（函数式风格）**

```javascript
const flatten = arr => 
  arr.reduce((acc, cur) => 
    Array.isArray(cur) ? acc.concat(flatten(cur)) : acc.concat(cur)
  , []);

// 测试
console.log(flatten([1, [2, [3, 4], 5], 6])); // [1, 2, 3, 4, 5, 6]
```

::: info 🎨 亮点
使用reduce展示函数式编程能力，代码更简洁！
:::

---

#### **🚀 方法3：ES6 flat()（生产环境首选）**

```javascript
// 指定深度，Infinity表示无限深度
const result = [1, [2, [3, 4], 5], 6].flat(Infinity);
console.log(result); // [1, 2, 3, 4, 5, 6]
```

| 参数 | 说明 |
|------|------|
| **flat(1)** | 扁平化一层 |
| **flat(2)** | 扁平化两层 |
| **flat(Infinity)** | 完全扁平化 |

#### **🎯 面试要点**

- 🧠 **递归思维**：必须掌握递归思路
- 🎨 **函数式编程**：reduce版本展示编程素养  
- 📚 **ES6特性**：了解flat()方法的使用
- 🔍 **边界情况**：空数组、非数组元素、循环引用

#### **💡 记忆口诀**

- **递归思想**：是数组就继续，不是就收集
- **reduce思路**：累积器+递归，简洁高效  

::: tip 🚀 推荐策略
面试用手写递归，生产环境用flat()！
:::

---

### 3、浅拷贝和深拷贝

::: warning 🎯 核心区别
一句话区分：**浅拷贝只复制表面，深拷贝复制到底！**
:::

#### **📋 对比表格**

| 特性 | 浅拷贝 | 深拷贝 |
|------|--------|--------|
| **复制深度** | 只复制一层属性 | 递归复制所有层级 |
| **引用类型** | 复制引用（共享内存） | 创建新对象（独立内存） |
| **修改影响** | 影响原对象 | 不影响原对象 |
| **性能开销** | 小 | 大 |
| **实现复杂度** | 简单 | 复杂 |

---

#### **🔍 浅拷贝 - 只复制一层**

```javascript
// 方法1：Object.assign() /əˈsaɪn/
const shallowCopy = (obj) => Object.assign({}, obj);

// 方法2：展开运算符（推荐）
const shallowCopy = (obj) => ({ ...obj });

// 示例
const obj = { a: 1, b: { c: 2 } };
const copy = shallowCopy(obj);
copy.b.c = 99;  // 修改copy，原对象也会变！
console.log(obj.b.c); // 99 - 这就是浅拷贝的问题
```

::: danger ⚠️ 浅拷贝陷阱
引用类型（对象、数组）仍然是共享的，修改会影响原对象！
:::

---

#### **💪 深拷贝 - 完全独立**

#### **方法1：JSON方法（最简单，有限制）**
```javascript
const deepCopy = (obj) => JSON.parse(JSON.stringify(obj));

// 局限（面试常追问，要说全）：
const obj = {
  a: 1,
  fn: () => {},              // 函数：直接丢弃
  date: new Date(),          // Date：变成 ISO 字符串，不是 Date 对象
  reg: /abc/g,               // RegExp：变成 {}
  undef: undefined,          // undefined / Symbol：丢弃
  nan: NaN                   // NaN / Infinity：变成 null
};
console.log(deepCopy(obj));
// { a: 1, date: '2024-01-01T00:00:00.000Z', reg: {}, nan: null }

// 循环引用会直接抛错
const a = { }; a.self = a;
// JSON.parse(JSON.stringify(a))  // TypeError: Converting circular structure
```

#### **方法2：递归实现（面试常考，支持循环引用）**
```javascript
function deepCopy(obj, cache = new WeakMap()) {
  // 基本类型和 null 直接返回（函数按引用返回）
  if (obj === null || typeof obj !== 'object') return obj

  // 命中缓存，说明遇到循环引用，直接复用已克隆的对象
  if (cache.has(obj)) return cache.get(obj)

  let copy
  if (Array.isArray(obj)) copy = []          // 数组必须单独处理，否则会丢 length 和数组行为
  else if (obj instanceof Date) copy = new Date(obj)
  else if (obj instanceof RegExp) copy = new RegExp(obj.source, obj.flags)
  else if (obj instanceof Map) {
    copy = new Map()
    obj.forEach((v, k) => copy.set(deepCopy(k, cache), deepCopy(v, cache)))
  } else if (obj instanceof Set) {
    copy = new Set()
    obj.forEach(v => copy.add(deepCopy(v, cache)))
  } else {
    // 用原型创建，保留 Object.create(null) 这类对象
    copy = Object.create(Object.getPrototypeOf(obj))
  }

  cache.set(obj, copy)

  // Reflect.ownKeys 能同时拿到字符串键和 Symbol 键
  for (const key of Reflect.ownKeys(obj)) {
    const desc = Object.getOwnPropertyDescriptor(obj, key)
    if (desc && desc.enumerable) {
      copy[key] = deepCopy(obj[key], cache)
    }
  }
  return copy
}
```

**💡 关键点**

1. `WeakMap` 缓存解决**循环引用**（否则无限递归爆栈）；
2. `Reflect.ownKeys` 才能复制 **Symbol 键**，`for...in` 会漏；
3. 用 `Object.getPrototypeOf` 保留原型，避免把类实例拍平成普通对象；
4. `Map/Set/Date/RegExp` 要单独处理，它们不是普通对象。

#### **方法3：structuredClone（现代浏览器首选）**
```javascript
const deepCopy = (obj) => structuredClone(obj)
// 原生支持循环引用、Map、Set、Date、RegExp 等
```

> ⚠️ `structuredClone` 也有边界：**不能克隆函数、DOM 节点、Symbol、原型链上的方法**，克隆类是"降级成普通对象"；Chrome 98+ / Node 17+ 才可用。

#### **🎯 面试要点**

- 🧠 **理解原理**：浅拷贝复制引用，深拷贝复制值
- ✍️ **手写递归**：记住边界条件判断
- ⚡ **性能考虑**：深拷贝比浅拷贝开销大
- 🛠️ **选择标准**：根据实际需求选择合适方法

::: tip 💡 记忆技巧
**浅拷贝 = 复制地址，深拷贝 = 复制内容**
:::

---

### 4、冒泡排序

::: info 🫧 排序基础
冒泡排序是最基础的排序算法，理解其原理对掌握其他排序算法很有帮助！
:::

#### **🌊 核心原理**
冒泡排序就像气泡一样，**大的往上冒，小的往下沉**！

```javascript
function bubbleSort(arr) {
  const n = arr.length;
  for (let i = 0; i < n - 1; i++) {
    // 提前退出标志位，性能优化
    let swapped = false;
    for (let j = 0; j < n - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        // 交换相邻元素，ES6解构赋值最简洁
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
        swapped = true;
      }
    }
    // 如果本轮没交换，说明已经排好了
    if (!swapped) break;
  }
  return arr;
}

// 测试
const array = [5, 2, 9, 1, 5, 6];
console.log('排序前：', array);
console.log('排序后：', bubbleSort(array));
```

**💡 代码解析**

- **外层循环 ( i )**: 控制要排多少轮，n 个数需要 n-1 轮
- **内层循环 ( j )**: 每轮比较相邻的两个元素，`n - 1 - i` 表示每轮减少比较次数，因为后面的元素已排好
- **交换逻辑**: `[arr[j], arr[j + 1]] = [arr[j + 1], arr[j]]` 使用 ES6 解构赋值，一行代码完成交换
- **swapped 标志**: 性能优化，如果某一轮都没有交换，说明已经排好序，直接退出

**排序示例**

```
原始数组: [3, 1, 2]

第1轮:
比较 3 和 1 → 交换 → [1, 3, 2]
比较 3 和 2 → 交换 → [1, 2, 3]  (3 冒泡到最后)

第2轮:
比较 1 和 2 → 不用交换
没交换，提前结束

结果: [1, 2, 3]
```

**时间复杂度**: 平均/最坏 O(n²)，最好 O(n)（数组已有序，一轮没交换直接退出）

::: warning ⚠️ 面试陷阱
一定要记得加上swapped标志位优化，这是面试加分项！
:::

---

### 5、快速排序

::: danger 🚀 高频考点
快速排序是面试中最常考的排序算法，必须掌握分治思想！
:::

#### **⚡ 核心思想**
**选个基准，左边小右边大，递归搞定！**

```javascript
// 【第1步：递归出口条件】
function quickSort(arr) {
  if (arr.length <= 1) {
    return arr;  // 数组为空或只有一个元素，无需排序，直接返回
  }

  // 【第2步：选择基准值】
  const pivot = arr[Math.floor(arr.length / 2)];  // 取中间元素作为基准
  // 注意：取中间只是"通常表现更好"，并不能保证避免最坏情况
  // 想真正降低最坏概率，要随机选或三数取中

  // 【第3步：初始化三个数组】
  const left = [];   // 存放比基准小的元素
  const right = [];  // 存放比基准大的元素
  const equal = [];  // 存放和基准相等的元素

  // 【第4步：遍历分组】
  for (const num of arr) {
    if (num < pivot) {
      left.push(num);      // 比基准小，进左组
    } else if (num > pivot) {
      right.push(num);     // 比基准大，进右组
    } else {
      equal.push(num);     // 和基准相等，进相等组
    }
  }

  // 【第5步：递归合并】
  return [...quickSort(left), ...equal, ...quickSort(right)];
  // 左边递归排序 + 相等组 + 右边递归排序
  // ...是展开运算符，把数组中的元素一个一个拿出来
}
```

**执行示例**：排序 `[5, 2, 9, 1, 5, 6]`（按代码真实执行顺序）

```
第一轮：length=6，pivot 取索引 3 → 1
  left:  []
  equal: [1]
  right: [5, 2, 9, 5, 6]      （保持原顺序，> 1）

递归处理 [5, 2, 9, 5, 6]：length=5，pivot 取索引 2 → 9
  left:  [5, 2, 5, 6]
  equal: [9]
  right: []

递归处理 [5, 2, 5, 6]：length=4，pivot 取索引 2 → 5
  left:  [2]
  equal: [5, 5]
  right: [6]

[2] 和 [6] 长度为 1，直接返回

最终合并：[] + [1] + ([2] + [5,5] + [6]) + [9]
结果：[1, 2, 5, 5, 6, 9]
```

#### **⭐ 面试要点**

- ❌ **稳定性**：不稳定排序（相等元素可能改变顺序；本实现把相等元素集中放中间，恰好保序，但标准快排不保证）
- 💾 **空间复杂度**：**O(n)**。本实现每层都新建 `left/equal/right` 数组，总额外空间是 O(n)；递归栈深度平均 O(log n)、最坏 O(n)
- ⏱️ **时间复杂度**：平均 O(n log n)，最坏 O(n²)（每次都取到极值）

::: tip 💡 基准选择技巧
- 随机选择：让最坏情况变成小概率事件
- 三数取中：取首、中、末的中位数，对已排序数组更友好
- 实际应用：直接用内置 `sort()`，手写只用来说明原理
:::

---

### 6、防抖和节流

::: danger 🔥 面试必考
防抖和节流是性能优化的核心手段，理解其区别和应用场景是面试必备技能！
:::

#### **🎯 核心概念对比**

| 特性 | 🛡️ 防抖 (Debounce) | ⏱️ 节流 (Throttle) |
|------|-------------------|-------------------|
| **执行时机** | 停止触发后延迟执行 | 固定时间间隔执行 |
| **触发次数** | 可能只执行1次 | 会执行多次 |
| **核心思想** | 延迟执行，重置计时 | 频率控制，定期执行 |
| **经典场景** | 搜索框、resize事件 | 滚动加载、按钮防连点 |
| **生活比喻** | 等你停手了再发送 | 水龙头滴水的频率 |

---

#### **🛡️ 防抖（Debounce）- 等你停手了再执行**

::: tip 💡 生活比喻
防抖就像打字时的延迟发送，你不停输入，就一直等，停了才发送。
:::

```javascript
function debounce(func, delay) {
  let timer;  // 延迟执行的定时器
  
  return function (...args) {
    // 每次触发都清除上一个定时器
    clearTimeout(timer);
    
    // 重新设置定时器
    timer = setTimeout(() => {
      func.apply(this, args);  // 保持this指向
    }, delay);
  };
}

// 使用场景：搜索框输入
const searchInput = document.getElementById('search');
searchInput.addEventListener('input', debounce((e) => {
  console.log('搜索：', e.target.value);
  // 发送API请求
}, 500));
```

**🎯 适用场景：**
- 🔍 **搜索框输入**：用户停止输入再发送请求
- 📱 **手机号验证**：输入完成后验证
- 🪟 **窗口resize**：用户调整完窗口大小再计算

---

#### **⏱️ 节流（Throttle）- 固定时间间隔执行**

::: tip 💡 生活比喻  
节流就像水龙头，不管你怎么拧，水滴都是固定频率流出来的。
:::

#### **方法1：定时器版本（推荐）**
```javascript
function throttle(func, delay) {
  let timer = null;
  
  return function (...args) {
    if (!timer) {
      timer = setTimeout(() => {
        func.apply(this, args);
        timer = null;  // 执行完后重置
      }, delay);
    }
  };
}
```

#### **方法2：时间戳版本**
```javascript
function throttleTimestamp(func, delay) {
  let lastTime = 0;
  
  return function (...args) {
    const now = Date.now();
    if (now - lastTime >= delay) {
      func.apply(this, args);
      lastTime = now;
    }
  };
}

// 使用场景：滚动事件
window.addEventListener('scroll', throttle(() => {
  console.log('滚动位置：', window.scrollY);
  // 更新进度条、懒加载等
}, 100));
```

**🎯 适用场景：**
- 📜 **页面滚动**：固定时间更新滚动位置
- 🖱️ **鼠标移动**：限制事件触发频率
- 🔘 **按钮防连点**：避免快速重复点击

---

#### **🔍 实现对比**

| 实现方式 | 执行时机 | 缺点 |
|----------|------|------|
| **定时器版** | **尾部执行**：首次会等一个 delay，但保证最后一次一定执行 | 第一次响应有延迟 |
| **时间戳版** | **头部执行**：首次立即执行 | 最后一次可能被丢掉（比如滚动停止的那一刻） |
| **结合版** | 首次立即执行 + 末尾补一次 | 代码稍多，生产中推荐 |

```javascript
// 结合版：leading 立即执行，trailing 补最后一次
function throttleFull(fn, delay) {
  let last = 0
  let timer = null
  return function (...args) {
    const now = Date.now()
    const remaining = delay - (now - last)
    if (remaining <= 0) {
      clearTimeout(timer)
      timer = null
      last = now
      fn.apply(this, args)
    } else if (!timer) {
      timer = setTimeout(() => {
        last = Date.now()
        timer = null
        fn.apply(this, args)
      }, remaining)
    }
  }
}
```

---

#### **⭐ 面试要点**

- 🎯 **this指向**：都要正确处理this指向（使用apply/call）
- 🎨 **参数传递**：使用rest参数确保所有参数都能传递
- 📚 **场景区分**：理解各自的适用场景
- 🧠 **原理理解**：防抖是"延迟执行"，节流是"频率控制"

#### **💡 记忆口诀**

- **防抖**：等你停了再动 ⏳
- **节流**：定时来一次，不管你怎么折腾 ⏱️

::: tip 🚀 进阶技巧
面试时可以讨论**立即执行版防抖**和**节流防抖结合**的高级用法！
:::

---

### 7、函数柯里化（面试高阶题）

::: danger 🎓 高阶函数
函数柯里化是JavaScript面试中的高阶题目，考察函数式编程思想和闭包理解！
:::

#### **🎯 核心概念**

柯里化就是把一个多参数函数，转换成一系列单参数函数的调用：

```javascript
// 原函数：add(1, 2, 3) → 6
// 柯里化后：curriedAdd(1)(2)(3) → 6
```

#### **📋 柯里化 vs 偏函数**

| 特性 | 柯里化 | 偏函数 |
|------|--------|--------|
| **参数处理** | 每次只接收一个参数 | 可以接收多个参数 |
| **调用方式** | `f(a)(b)(c)` | `f(a, b)(c)` |
| **返回值** | 总是返回函数 | 参数够了返回结果 |
| **复杂度** | 较高 | 较低 |

---

#### **🔧 基础柯里化实现**

```javascript
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    } else {
      return function (...args2) {
        return curried.apply(this, args.concat(args2));
      };
    }
  };
}

// 使用示例
function add(a, b, c) {
  return a + b + c;
}

const curriedAdd = curry(add);
console.log(curriedAdd(1)(2)(3)); // 6
console.log(curriedAdd(1, 2)(3)); // 6
console.log(curriedAdd(1)(2, 3)); // 6
```

::: info 💡 核心原理
- **闭包机制**：保持对原函数和累积参数的引用
- **参数累积**：通过`args.concat(args2)`收集所有参数
- **递归调用**：直到参数数量满足要求才执行原函数
:::

---

#### **🎨 实用场景**

#### **场景1：创建专用函数**
```javascript
// 注意：curry 靠 fn.length 判断"参数够了没"
// add(a,b,c) 的 length 是 3，所以 add10 只预置了 1 个参数
const add10 = curriedAdd(10)
console.log(add10(5)(5))   // 20   → 10 + 5 + 5
console.log(add10(20)(30)) // 60   → 10 + 20 + 30
// console.log(add10(20))  // 返回的是函数，不是 30（参数还没凑够）

// 只想要"加 10"这种二元偏函数，用 curry 包装二元函数更直观
const add = curry((a, b) => a + b)
const add10Only = add(10)
console.log(add10Only(20)) // 30

// 乘法柯里化
const multiply = curry((a, b) => a * b)
const double = multiply(2)
console.log(double(5))     // 10
```

> ⚠️ `fn.length` 只统计**第一个默认参数之前**的形参数量，遇到 `function f(a, b = 1) {}` 时 `length` 是 1，柯里化会提前执行——这是手写 curry 的经典坑。

#### **场景2：表单验证**
```javascript
const validate = (rules) => (value) => {
  return rules.every(rule => rule(value));
};

// 创建专用验证函数
const validateEmail = validate([
  v => v.includes('@'),
  v => v.includes('.'),
  v => v.length > 5
]);

const validatePhone = validate([
  v => /^\d{11}$/.test(v),
  v => v.startsWith('1')
]);

console.log(validateEmail('test@example.com')); // true
console.log(validatePhone('13800138000'));     // true
```

#### **场景3：数据处理管道**
```javascript
// 数据处理柯里化
const process = curry((fn1, fn2, fn3, data) => 
  fn3(fn2(fn1(data)))
);

const toUpper = s => s.toUpperCase();
const trim = s => s.trim();
const addPrefix = prefix => s => prefix + s;

const processName = process(trim, toUpper, addPrefix('Hello, '));
console.log(processName('  john  ')); // "Hello, JOHN"
```

---

#### **🚀 进阶柯里化实现**

::: details 点击查看完整版本

```javascript
// 支持占位符的柯里化
function curryAdvanced(fn, placeholder = '_') {
  return function curried(...args) {
    const realArgs = args.filter(arg => arg !== placeholder);
    const placeholdersCount = args.length - realArgs.length;
    
    if (realArgs.length >= fn.length && placeholdersCount === 0) {
      return fn.apply(this, args);
    }
    
    return function (...args2) {
      const newArgs = [];
      let argIndex = 0;
      
      for (let i = 0; i < args.length; i++) {
        if (args[i] === placeholder) {
          newArgs.push(args2[argIndex++]);
        } else {
          newArgs.push(args[i]);
        }
      }
      
      newArgs.push(...args2.slice(argIndex));
      return curried.apply(this, newArgs);
    };
  };
}

// 使用占位符
const curriedAddAdvanced = curryAdvanced((a, b, c) => a + b + c);

console.log(curriedAddAdvanced('_', 2, 3)(1));  // 6
console.log(curriedAddAdvanced(1, '_', 3)(2));  // 6
console.log(curriedAddAdvanced('_', '_')(1, 2, 3)); // 6
```

:::

---

#### **⭐ 面试要点**

| 考察点 | 重点内容 |
|--------|----------|
| **闭包理解** | 函数作用域链和参数保持 |
| **递归思维** | 参数收集和递归调用 |
| **函数式编程** | 高阶函数的概念和应用 |
| **实际应用** | 参数复用、延迟执行、函数组合 |

#### **💡 核心优势**

- 🔄 **参数复用**：创建专用的配置化函数
- ⏱️ **延迟执行**：函数配置与执行分离
- 🎨 **函数组合**：构建复杂的数据处理管道
- 🧹 **代码复用**：提高代码的可维护性

::: tip 🚀 记忆技巧
**柯里化 = 分步骤收集参数 + 闭包保持状态 + 递归调用执行**
:::

---

### 8、手写 call / apply / bind

**一句话原理**：把函数临时挂到目标对象上调用，`this` 自然就指向它了（"谁调用指向谁"）。

```javascript
Function.prototype.myCall = function (context, ...args) {
  // 非严格模式下 null/undefined 会指向全局对象
  context = context == null ? globalThis : Object(context)

  const key = Symbol('fn')       // 用 Symbol 避免覆盖对象上的同名属性
  context[key] = this            // this 就是调用 myCall 的那个函数
  const result = context[key](...args)
  delete context[key]            // 用完必须删，否则污染对象
  return result
}

Function.prototype.myApply = function (context, args = []) {
  return this.myCall(context, ...args)
}

Function.prototype.myBind = function (context, ...args) {
  const fn = this
  // bind 返回的函数还能被 new，所以要判断是否作为构造函数
  function bound(...rest) {
    const isNew = this instanceof bound
    return fn.apply(isNew ? this : context, [...args, ...rest])
  }
  if (fn.prototype) bound.prototype = Object.create(fn.prototype)
  return bound
}
```

> 💡 三个记忆点：`apply` 收数组、`call` 收参数列表、`bind` 返回**新函数**（且可被 `new`，此时 this 失效）。

---

### 9、提取 URL 参数

::: info 🔗 URL解析
提取URL参数是前端开发中的常见需求，处理路由、API请求等场景必备技能！
:::

#### **🎯 标准答案：URLSearchParams（一行搞定）**

```javascript
function getQueryParams(url) {
  const search = new URL(url, location.origin).searchParams
  return Object.fromEntries(search)
}

getQueryParams('https://example.com/page?name=John&age=30&city=New%20York')
// { name: 'John', age: '30', city: 'New York' }
```

浏览器原生 API 会正确处理 `=`、`+`（转空格）、`#` 片段和中文编码，**实际项目优先用它**。

#### **🛠 手写实现（面试让你"不调 API"时用）**

```javascript
function parseQueryParams(url) {
  // 先去掉 hash，否则 # 后面的内容会混进参数
  const queryString = url.split('#')[0].split('?')[1]
  if (!queryString) return {}

  const params = {}
  for (const pair of queryString.split('&')) {
    if (!pair) continue
    const idx = pair.indexOf('=')
    // 用 indexOf 找第一个 =，值里剩下的 = 会保留
    const key = idx === -1 ? pair : pair.slice(0, idx)
    const value = idx === -1 ? '' : pair.slice(idx + 1)
    const k = decodeURIComponent(key.replace(/\+/g, ' '))
    const v = decodeURIComponent(value.replace(/\+/g, ' '))
    // 同名参数（tag=a&tag=b）合并成数组
    params[k] = k in params ? [].concat(params[k], v) : v
  }
  return params
}
```

> ⚠️ 面试官常挖的三个坑：① `split('=')` 会截断 `token=a==` 这种值；② 不处理 `#` 片段；③ `+` 在表单编码里代表空格，`decodeURIComponent` 不会自动转。

#### **📋 解析结果**

```json
{
  "name": "John",
  "age": "30", 
  "city": "New York"
}
```

#### **🔍 解析步骤详解**

| 步骤 | 操作 | 示例 | 结果 |
|------|------|------|------|
| **1** | `split('?')` | `url.split('?')` | `['https://example.com/page', 'name=John&age=30&city=New%20York']` |
| **2** | `split('&')` | `'name=John&age=30'.split('&')` | `['name=John', 'age=30', 'city=New%20York']` |
| **3** | `split('=')` | `'name=John'.split('=')` | `['name', 'John']` |
| **4** | `decodeURIComponent()` | `'New%20York'` | `'New York'` |

#### **💡 关键要点**

- ✅ **URL解码**：必须使用`decodeURIComponent()`处理特殊字符
- 🛡️ **边界处理**：处理无参数、空值、未编码字符等情况  
- 🔧 **扩展功能**：可以支持数组参数、嵌套对象等复杂场景

#### **🚀 进阶版本**

::: details 点击查看增强版实现

```javascript
function parseQueryParamsAdvanced(url) {
  const queryString = url.split('?')[1];
  if (!queryString) return {};

  const params = {};
  const pairs = queryString.split('&');

  pairs.forEach(pair => {
    let [key, value] = pair.split('=');
    key = decodeURIComponent(key);
    value = value ? decodeURIComponent(value) : '';

    // 处理数组参数：key[]
    if (key.endsWith('[]')) {
      const arrayKey = key.slice(0, -2);
      if (!params[arrayKey]) params[arrayKey] = [];
      params[arrayKey].push(value);
    }
    // 处理嵌套对象：key[subKey]
    else if (key.includes('[')) {
      const [mainKey, subKey] = key.match(/([^[]+)\[(.+)\]/).slice(1);
      if (!params[mainKey]) params[mainKey] = {};
      params[mainKey][subKey] = value;
    }
    // 普通参数
    else {
      params[key] = value;
    }
  });

  return params;
}

// 测试复杂场景
const complexUrl = 'https://example.com?name=John&tags[]=tag1&tags[]=tag2&user[age]=25&user[city]=Beijing';
console.log(parseQueryParamsAdvanced(complexUrl));
```

:::

#### **⭐ 面试要点**

- 🧠 **核心原理**：字符串分割与URL解码
- 🛡️ **安全性**：防范XSS攻击，注意参数验证
- 📚 **现代API**：`URLSearchParams`、`new URL()`等浏览器原生API
- ⚡ **性能考虑**：大数据量时的处理策略

::: tip 🎯 实际应用
- 🛒 **电商网站**：商品筛选、分页参数
- 🔍 **搜索功能**：关键词、过滤条件
- 📊 **数据分析**：UTM参数、统计标识
:::

---

### 10、JS对象转为树形结构

::: info 🌳 数据结构转换
扁平数组转树形结构是前端开发中的常见需求，特别适用于菜单、目录、组织架构等场景！
:::

#### **🎯 核心思路**

将扁平数据转换为树形结构的关键是：**建立父子关系映射**！

| 步骤 | 操作 | 目的 |
|------|------|------|
| **1** | 创建Map映射 | O(1)时间复杂度查找节点 |
| **2** | 遍历建立关系 | 将子节点挂载到父节点 |
| **3** | 提取根节点 | 获取最终的树形结构 |

```javascript
function buildTree(data) {
  const tree = [];
  const map = new Map();

  // 初始化哈希表，用 id 作为键
  data.forEach(item => {
    map.set(item.id, { ...item, children: [] });
  });

  // 构建树
  data.forEach(item => {
    const node = map.get(item.id);
    // 判断根节点：父级不在数据里，就是根
    // 比 === null 更稳：真实接口常用 0 / '' / undefined 表示根
    if (!map.has(item.parentId)) {
      tree.push(node);
    } else {
      // 非顶级节点，加入父节点的 children
      const parent = map.get(item.parentId);
      parent.children.push(node);
    }
  });

  return tree;
}
```

> ⚠️ 两个边界面试官爱问：① `parentId` 用 `0`、`''`、`undefined` 表示根时，`=== null` 会把所有数据丢掉；② 父节点不存在（脏数据）的"孤儿节点"，用 `!map.has(parentId)` 判断后会自动归到根，不会丢。

#### **📋 测试数据与结果**

```javascript
// 测试数据
const input = [
  { id: 1, name: '根节点', parentId: null },
  { id: 2, name: '子节点 1', parentId: 1 },
  { id: 3, name: '子节点 2', parentId: 1 },
  { id: 4, name: '子节点 1-1', parentId: 2 },
  { id: 5, name: '子节点 2-1', parentId: 3 },
];

const tree = buildTree(input);
console.log(JSON.stringify(tree, null, 2));
```

::: details 🌲 输出结果展示

```json
[
  {
    "id": 1,
    "name": "根节点",
    "parentId": null,
    "children": [
      {
        "id": 2,
        "name": "子节点 1",
        "parentId": 1,
        "children": [
          {
            "id": 4,
            "name": "子节点 1-1",
            "parentId": 2,
            "children": []
          }
        ]
      },
      {
        "id": 3,
        "name": "子节点 2",
        "parentId": 1,
        "children": [
          {
            "id": 5,
            "name": "子节点 2-1",
            "parentId": 3,
            "children": []
          }
        ]
      }
    ]
  }
]
```

:::

#### **📊 算法分析**

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **时间复杂度** | O(n) | 两次遍历，Map查找O(1) |
| **空间复杂度** | O(n) | Map存储和结果数组 |
| **稳定性** | 稳定 | 保持原始数据顺序 |

#### **⭐ 面试要点**

- 🧠 **Map的优势**：O(1)查找，比数组遍历更高效
- 🎯 **边界情况**：处理不存在的父节点、循环引用
- 🛠️ **实际应用**：菜单渲染、权限树、目录结构
- 🔄 **反向操作**：树形结构转扁平数组

#### **💡 应用场景**

| 场景 | 数据特点 | 应用举例 |
|------|----------|----------|
| **🗂️ 菜单系统** | 有层级关系 | 导航菜单、右键菜单 |
| **📁 文件系统** | 递归嵌套 | 资源管理器、目录树 |
| **🏢 组织架构** | 上下级关系 | 部门架构、员工层级 |
| **🔧 分类系统** | 多级分类 | 商品分类、标签体系 |

::: tip 🚀 进阶技巧
可以扩展支持**排序**、**过滤**、**搜索**等高级功能！
:::

---

### 11、Promise手写实现（面试高频）

::: danger 🔥 面试必考
Promise手写实现是JavaScript面试中的经典高难度题目，必须掌握其核心原理和实现细节！
:::

#### **🎯 Promise核心概念**

| 状态 | 说明 | 转换方向 |
|------|------|----------|
| **Pending** ⏳ | 初始状态，等待结果 | → Fulfilled / Rejected |
| **Fulfilled** ✅ | 成功完成，有结果 | ← Pending（不可逆） |
| **Rejected** ❌ | 失败完成，有原因 | ← Pending（不可逆） |

#### **🏗️ 核心设计要点**

```mermaid
graph TD
    A[创建Promise] --> B[状态: Pending]
    B --> C{执行executor}
    C -->|resolve| D[状态: Fulfilled]
    C -->|reject| E[状态: Rejected]
    C -->|异常| E
    D --> F[执行成功回调]
    E --> G[执行失败回调]
    F --> H[返回新Promise]
    G --> H
```

---

#### **💻 Promise完整实现**

```javascript
const isFn = (v) => typeof v === 'function'

// Promise 回调是"微任务"，不是"宏任务"
const microtask = typeof queueMicrotask === 'function'
  ? queueMicrotask
  : (fn) => setTimeout(fn, 0)   // 老环境降级，面试时说明即可

class MyPromise {
  constructor(executor) {
    this.state = 'pending'
    this.value = undefined
    this.onFulfilledCallbacks = []
    this.onRejectedCallbacks = []

    const resolve = (value) => {
      if (this.state !== 'pending') return

      // 关键：resolve 一个 thenable/Promise，要继续展开，而不是当成值
      if (value && (typeof value === 'object' || typeof value === 'function') && isFn(value.then)) {
        return value.then(resolve, reject)
      }

      this.state = 'fulfilled'
      this.value = value
      this.onFulfilledCallbacks.forEach(fn => fn())
    }

    const reject = (reason) => {
      if (this.state !== 'pending') return
      this.state = 'rejected'
      this.value = reason
      this.onRejectedCallbacks.forEach(fn => fn())
    }

    try {
      executor(resolve, reject)
    } catch (e) {
      reject(e)
    }
  }

  then(onFulfilled, onRejected) {
    // 参数不是函数就"透传"
    onFulfilled = isFn(onFulfilled) ? onFulfilled : v => v
    onRejected = isFn(onRejected) ? onRejected : e => { throw e }

    const promise2 = new MyPromise((resolve, reject) => {
      const handle = (handler, val) => microtask(() => {
        try {
          const x = handler(val)
          if (x === promise2) {
            return reject(new TypeError('Chaining cycle detected'))  // 返回自己会死循环
          }
          if (x && (typeof x === 'object' || typeof x === 'function') && isFn(x.then)) {
            x.then(resolve, reject)   // then 返回 Promise 时继续展开
          } else {
            resolve(x)
          }
        } catch (e) {
          reject(e)
        }
      })

      if (this.state === 'fulfilled') {
        handle(onFulfilled, this.value)
      } else if (this.state === 'rejected') {
        handle(onRejected, this.value)
      } else {
        // pending：先存起来，等 resolve/reject 时再统一走微任务
        this.onFulfilledCallbacks.push(() => handle(onFulfilled, this.value))
        this.onRejectedCallbacks.push(() => handle(onRejected, this.value))
      }
    })

    return promise2
  }

  catch(onRejected) {
    return this.then(null, onRejected)
  }

  finally(cb) {
    return this.then(
      v => MyPromise.resolve(cb()).then(() => v),
      e => MyPromise.resolve(cb()).then(() => { throw e })
    )
  }

  static resolve(value) {
    if (value instanceof MyPromise) return value
    return new MyPromise(resolve => resolve(value))
  }

  static reject(reason) {
    return new MyPromise((_, reject) => reject(reason))
  }

  static all(list) {
    return new MyPromise((resolve, reject) => {
      const res = []
      let count = 0
      if (!list.length) return resolve(res)
      list.forEach((p, i) => {
        MyPromise.resolve(p).then(v => {
          res[i] = v
          if (++count === list.length) resolve(res)
        }, reject)
      })
    })
  }

  static allSettled(list) {
    return new MyPromise(resolve => {
      const res = []
      let count = 0
      if (!list.length) return resolve(res)
      list.forEach((p, i) => {
        MyPromise.resolve(p).then(
          v => { res[i] = { status: 'fulfilled', value: v }; if (++count === list.length) resolve(res) },
          e => { res[i] = { status: 'rejected', reason: e }; if (++count === list.length) resolve(res) }
        )
      })
    })
  }

  static race(list) {
    return new MyPromise((resolve, reject) => {
      list.forEach(p => MyPromise.resolve(p).then(resolve, reject))
    })
  }
}
```

---

#### **🔍 关键实现细节**

#### **1. 状态管理**
```javascript
// 状态只能从pending改变，且不可逆
if (this.state === 'pending') {
  this.state = 'fulfilled'; // 或 'rejected'
  this.value = value;       // 或 this.reason = reason
}
```

#### **2. 异步执行（最容易答错）**
```javascript
// then 回调必须是"微任务"，用 queueMicrotask（或 Promise.resolve().then）
microtask(() => {
  // 这里才是 then 的回调
})
```

> ⚠️ 千万别用 `setTimeout` 代替：那会变成宏任务，`Promise.then` 与 `setTimeout` 的执行顺序会全错（经典输出题必翻车）。

#### **3. 链式调用**
```javascript
// then 返回新 Promise；回调的返回值决定新 Promise 的状态
// 如果返回值本身是 Promise/thenable，要"展开"它，而不是当成普通值
```

#### **4. 错误处理**
```javascript
try {
  const result = callback(value);
  resolve(result);
} catch (error) {
  reject(error);
}
```

---

#### **⭐ 面试要点**

| 考察点 | 重点内容 |
|--------|----------|
| **状态机制** | 三种状态转换，不可逆特性 |
| **异步执行** | 回调必须放**微任务**（`queueMicrotask`），不能用 `setTimeout` |
| **链式调用** | `then` 返回新 Promise，并对 thenable 做展开 |
| **错误处理** | 异常捕获 + 错误穿透（`catch` 本质是 `then(null, fn)`） |
| **静态方法** | `all` 短路失败、`allSettled` 不短路、`race` 取第一个落定 |

#### **🎯 核心优势**

- 🔄 **异步流程控制**：避免回调地狱
- ✅ **错误统一处理**：统一的错误处理机制
- ⛓️ **链式调用**：流畅的代码组织方式
- 🛡️ **异常安全**：完善的错误捕获机制

---

#### **📋 使用示例**

```javascript
// 基本使用
const promise = new MyPromise((resolve, reject) => {
  setTimeout(() => resolve('成功！'), 1000);
});

promise
  .then(value => {
    console.log(value); // "成功！"
    return '下一步';
  })
  .then(value => {
    console.log(value); // "下一步"
  })
  .catch(reason => {
    console.log('错误:', reason);
  });

// 静态方法使用
MyPromise.resolve('直接成功')
  .then(value => console.log(value));

MyPromise.reject('直接失败')
  .catch(reason => console.log(reason));
```

::: tip 💡 记忆要点
**Promise = 状态机 + 回调队列 + 异步执行 + 链式调用**
:::

::: warning ⚠️ 面试陷阱
- **异步执行**：回调必须放微任务（`queueMicrotask`），**不能用 `setTimeout`**
- **状态不可逆**：pending 只能改变一次
- **参数校验**：then 的回调参数可能是非函数，要做透传
- **错误穿透**：`catch` 的本质是 `then(null, onRejected)`
- **thenable 展开**：`resolve(promise)` 不能把 Promise 当普通值存起来
:::

---

### 12、并发控制（限制并发请求数）

**场景**：100 个请求不能一把梭，最多同时发 5 个。核心是**维护一个"在跑任务"池，完成一个补一个**。

```javascript
async function limitConcurrency(tasks, limit = 5) {
  const results = []
  let index = 0

  async function worker() {
    while (index < tasks.length) {
      const current = index++         // 取任务要同步自增，避免并发取到同一个
      results[current] = await tasks[current]().catch(e => ({ error: e }))
    }
  }

  // 起 limit 个 worker，各自不断取任务
  await Promise.all(Array.from({ length: limit }, worker))
  return results
}

// 用法
const tasks = urls.map(url => () => fetch(url).then(r => r.json()))
const data = await limitConcurrency(tasks, 5)
```

> 💡 面试要点：结果要**按原顺序**放回 `results[当前索引]`；任务用"函数数组"而不是"Promise 数组"，否则 Promise 在创建时就已经并发执行了。
