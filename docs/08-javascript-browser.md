# 08 JavaScript 与浏览器基础

### 1. ES6 有哪些常用特性？

**参考答案：**

- **块级作用域**：`let` / `const` 替代 `var`，解决变量提升与全局污染问题，`const` 声明常量（仅绑定不可重新赋值，对象内部仍可变）。
- **箭头函数**：词法绑定 `this`，没有自己的 `arguments` 和 `prototype`，适合回调，不能当构造函数。
- **解构与展开**：`const {a, b} = obj`、`const [x, ...rest] = arr`，配合默认参数大幅简化取值代码。
- **模板字符串**：反引号 + `${}` 插值，支持多行字符串。
- **Promise 与 async/await**：解决回调地狱，`async/await` 让异步代码写法同步化（ES2017，常以 ES6 体系一起问）。
- **模块化**：`import` / `export` 静态模块语法，替代 CommonJS 的运行时加载，支持 Tree-shaking。
- **Class 语法糖**：`class` / `extends` / `super`，本质是原型继承的语法封装。
- **其他高频**：`Symbol`、`Map`/`Set`、`Proxy`/`Reflect`、迭代器与 `for...of`、默认参数。

### 2. 什么是柯里化（Currying）函数？有什么用？

**参考答案：**

- 柯里化是把一个多参数函数拆成一串只接受单一参数的函数，每次返回新函数直到参数收集齐再执行，即 `f(a, b, c)` → `f(a)(b)(c)`。
- 通用实现（收集参数直到数量满足）：

```js
function curry(fn) {
  return function curried(...args) {
    return args.length >= fn.length
      ? fn.apply(this, args)
      : (...rest) => curried.apply(this, args.concat(rest));
  };
}
const add = curry((a, b, c) => a + b + c);
add(1)(2)(3); // 6
```

- **用途一：参数复用/预置**。先固定部分参数得到专用函数，如 `const add5 = add(5)`，日志函数预置 level。
- **用途二：延迟执行**。参数不全时不求值，适合把"配置"与"数据"分两步传入。
- **用途三：函数组合**。柯里化后每个函数都是一元函数，方便 compose/pipe 组合，是函数式编程的基础手段。
- 典型应用：lodash 的 `_.curry`、Redux 中间件 `store => next => action => {...}` 就是柯里化链。

### 3. ES5 和 ES6 构造函数分别怎么写？平时会区分吗？

**参考答案：**

- ES5 用普通函数 + 原型实现"类"，实例方法挂 `prototype`，继承靠组合 `call` + 原型链：

```js
function Animal(name) { this.name = name; }
Animal.prototype.say = function () { console.log(this.name); };
function Dog(name) { Animal.call(this, name); }
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;
```

- ES6 用 `class` 语法糖，构造器写在 `constructor` 里，继承用 `extends` + `super`：

```js
class Animal {
  constructor(name) { this.name = name; }
  say() { console.log(this.name); }
}
class Dog extends Animal {
  constructor(name) { super(name); }
}
```

- 本质相同：`class` 只是原型继承的语法糖，`typeof Dog === 'function'`，实例仍沿原型链查找方法。
- 关键差异：`class` 不存在变量提升（先声明后使用）、内部默认严格模式、必须用 `new` 调用、方法不可枚举；ES5 函数可以先调用后声明。
- 实际开发中读老代码/手写继承题目时要会 ES5 写法，新代码一律用 `class`；面试手写 `new`、`instanceof`、继承时 ES5 思维必备。

### 4. 浏览器发起 HTTP 请求经历什么过程？哪些地方会发生缓存？

**参考答案：**

- 完整过程：**URL 解析 → 缓存检查 → DNS 解析 → TCP 三次握手（HTTPS 加 TLS 握手）→ 发送 HTTP 请求 → 服务器处理并响应 → 浏览器解析渲染（HTML 构建 DOM、CSSOM、渲染树、布局、绘制）→ TCP 四次挥手**。
- **第一道缓存：强缓存**。浏览器先看本地缓存，命中 `Cache-Control: max-age=3600`（优先级更高）或 `Expires`（绝对时间，HTTP/1.0）且未过期，直接读磁盘/内存缓存，不发请求（状态码 200 from disk cache）。
- **第二道缓存：协商缓存**。强缓存失效后带 `If-None-Match`（对应响应头 `ETag`）或 `If-Modified-Since`（对应 `Last-Modified`）发请求，服务器比对未变则返回 304，浏览器复用本地副本。
- **DNS 缓存**：浏览器 → 操作系统 → hosts → 本地 DNS 服务器逐级缓存域名解析结果。
- **CDN/代理缓存**：请求链路中的 CDN 边缘节点按缓存规则直接返回资源，减少回源。
- **Service Worker 缓存**：PWA 场景下可编程拦截请求，Cache Storage 自定义缓存策略。
- 前端优化抓手：静态资源带 hash 文件名 + 长 `max-age` + `immutable`，HTML 用 `no-cache` 走协商，保证发版即更新。

### 5. 浏览器兼容需要注意哪些？CSS 兼容和 JS 兼容分别怎么处理？

**参考答案：**

- 兼容问题来源：不同浏览器（及版本）对 CSS 属性、JS API、事件模型、渲染规则的实现差异，重点是旧版 Chrome/Edge、国产双核浏览器、低版本 WebView。
- **CSS 兼容处理**：构建时用 PostCSS + Autoprefixer 按 `browserslist` 自动加 `-webkit-` 等前缀；用 normalize.css / reset 抹平默认样式差异。
- **CSS 布局兜底**：Flex/Grid 在低版本慎用，必要时降级为 float/inline-block；`@supports` 做特性检测、渐进增强。
- **JS 语法兼容**：Babel（`@babel/preset-env`）按目标环境把箭头函数、class、解构等编译成 ES5，注意 Babel 只转语法不补 API。
- **JS API 兼容**：core-js 按需注入 polyfill 补 `Promise`、`Array.from`、`Object.assign` 等新 API；`useBuiltIns: 'usage'` 按代码使用情况自动引入，减小体积。
- **API 差异兜底**：事件绑定、AJAX 等历史差异用特性检测（`if ('fetch' in window)`）而非 UA 判断，缺失时降级到 `XMLHttpRequest`。
- 验证手段：Can I Use 查支持度，真机 + BrowserStack 等多浏览器回归测试。

### 6. 低版本浏览器下，打包降级遇到过什么问题？

**参考答案：**

- **问题一：第三方依赖不兼容**。很多 npm 包的 `node_modules` 代码已用 ES6+ 语法发布，Babel 默认不编译 `node_modules`，需配置 `include` 或 `exclude: /node_modules\/(?!(pkg-a|pkg-b)\/)/` 强制转译问题依赖。
- **问题二：polyfill 体积膨胀**。`core-js` 全量引入会让包大几百 KB，改 `useBuiltIns: 'usage'` 按需注入，或拆分现代包/兼容包（module/nomodule 双包策略）。
- **问题三：`browserslist` 配置不当**。目标浏览器设错导致 Babel 没降级到位，或 Autoprefixer 加了一堆无用前缀；需以真实用户占比配置，如 `> 1%, not dead`。
- **问题四：特性无法转译**。`Proxy`、`WeakMap`、`Symbol` 等无法被 Babel 编译或 polyfill 完整模拟，用到这些特性的库（如 Vue3 的响应式）在低版本直接无解，只能换技术方案（Vue2）或放弃兼容。
- **问题五：CSS 兼容残留**。Babel 管 JS 不管 CSS，Grid、CSS 变量等需 PostCSS 插件降级或人工写兜底。
- 工程经验：降级验证必须真机跑目标浏览器，不能只信编译产物；CI 里加旧内核环境的冒烟测试。

### 7. 低版本浏览器里路由变了但页面不跳转，可能是什么原因？浏览器 API 不支持时怎么处理？

**参考答案：**

- 最典型原因：**History API 不支持**。HTML5 history 路由（`pushState`/`popstate`）在 IE9 及以下缺失，地址栏能变（或被拦截）但视图不切换——Vue Router / React Router 的 history 模式在低内核浏览器会失效。
- 解决方案一：**降级 hash 模式**。路由切到 `#/path` 形式，靠 `hashchange` 事件驱动，兼容性最好，代价是 URL 带 `#`、不利于 SEO。
- 解决方案二：**检测后兜底**。特性检测 `if (window.history && history.pushState)`，不支持时提示升级浏览器或自动回退 hash 路由，而不是静默失败。
- 其他可能原因：路由库依赖的 `Promise`（异步组件、路由守卫）没 polyfill，守卫里的 Promise 报错中断导航；或 Babel 未转译依赖包导致路由初始化脚本整体报错。
- 通用兜底手段：**特性检测优先于 UA 判断**——`if ('fetch' in window)` 否则加载 polyfill 或换 `XMLHttpRequest`；`@supports` 同理用于 CSS。
- 优雅降级分层：核心功能必须可用（服务端渲染/静态兜底页）→ 增强能力按检测渐进开启；实在不兼容时给出明确的升级引导页，而不是白屏。

### 8. Vue / React 框架是否已经帮你抹平了一部分兼容性？

**参考答案：**

- 是的，框架解决了**运行时 API 层面**的大部分兼容：虚拟 DOM 抽象了 DOM 操作差异，事件系统（React 合成事件）统一了事件模型，模板/JSX 编译产物由框架保证在支持范围内运行。
- 框架自带的边界：Vue2 官方支持到 IE9+，Vue3 因响应式基于 `Proxy`（不可 polyfill）直接放弃 IE11 以下——框架版本选择本身就是兼容决策。
- React 类似：React 18 的并发特性依赖现代浏览器能力，旧内核下需额外 polyfill 且部分特性降级运行。
- **框架管不到的部分**：① 你自己写的 ES6+ 业务代码仍需 Babel 编译；② 第三方库的新语法/API 需自己补 polyfill；③ CSS 兼容（前缀、布局降级）完全与框架无关；④ 浏览器原生 API（fetch、IntersectionObserver 等）框架不兜底。
- 构建链才是真正抹平兼容的主体：`browserslist` + Babel + PostCSS + core-js，Vue CLI / Create React App 只是把这些默认配好。
- 结论：框架抹平了"框架内部代码"的兼容，业务代码、依赖、CSS、原生 API 的兼容仍是工程师自己的责任，不能因为有框架就不做降级验证。
