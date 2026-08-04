# 09 Vue 与 React 框架

### 1. Vue 和 React 的核心区别是什么？谁的性能上限更高？

**参考答案：**

- **编程范式不同**：Vue 是模板 + 响应式数据驱动，声明式且"自动挡"；React 是"UI = f(state)"，一切用 JS 表达（JSX），更接近函数式。
- **更新机制不同**：Vue 通过响应式依赖追踪精确知道哪个组件该更新（组件级 + Vue 3 的 Block Tree 到节点级）；React 默认从状态变更的组件开始向下整棵子树 re-render，靠 `memo`/`useMemo` 手动剪枝。
- **心智负担不同**：Vue 把优化做进框架（自动依赖收集），React 把控制权交给开发者，优化靠人。
- **生态与灵活性**：React 生态更大、跨端（React Native）更强；Vue 上手快、官方全家桶（Router/Pinia）体验统一。
- **性能上限**：两者上限都取决于用法。Vue 的细粒度更新在中大型应用里默认更快；React 配合编译器（React Compiler）和并发特性也能逼近。纯 diff 极限场景 Vue 略占优，但真实项目瓶颈极少在框架本身。

### 2. React 和 Vue 的最新版本分别在做什么？

**参考答案：**

- **React 19（2024 年底稳定）**：主打 Actions 与表单处理（`useActionState`、`useOptimistic`、`<form action>`）、`use()` API 读取 Promise/Context、Server Components 与 Server Actions 走向稳定。
- **React Compiler**：编译期自动做 memoization，目标是让开发者不再手写 `useMemo`/`useCallback`/`memo`，已在 Instagram 生产环境验证。
- **并发渲染持续深化**：Suspense 数据流、`startTransition` 配合异步操作，渲染可中断、可调度。
- **Vue 3.5（2024）**：响应式系统重构（内存占用大幅降低）、`useTemplateRef`、props 解构稳定、Hydration 策略优化（懒激活）。
- **Vapor Mode（进行中）**：无虚拟 DOM 的编译输出模式，直接生成操作真实 DOM 的代码，对标 Svelte/Solid，追求极致首屏与更新性能。
- **Vue 生态方向**：Vite rolldown 化（Rust 重写底层）、Pinia 取代 Vuex 成为标准状态库、Nuxt 4 演进。

### 3. Vue 2 和 Vue 3 的区别是什么？

**参考答案：**

- **响应式实现**：Vue 2 用 `Object.defineProperty`，Vue 3 用 `Proxy`，解决了新增属性不响应、数组索引/length 监听不到的问题。
- **API 风格**：Vue 3 引入 Composition API（`setup`、`ref`、`reactive`），逻辑可按功能聚合，替代 Vue 2 Options API 的选项割裂问题，配合 `composables` 复用逻辑优于 mixin。
- **性能**：Vue 3 重写虚拟 DOM + 编译时优化（PatchFlag、Block Tree、静态提升），打包体积更小（tree-shaking 友好），整体速度约为 Vue 2 的 1.2~2 倍，内存更省。
- **架构**：Vue 3 用 TypeScript 重写，类型推导完善；源码拆成 monorepo 包（`@vue/reactivity` 可独立使用）。
- **新特性**：Fragment（多根节点）、Teleport、Suspense、`emits` 选项、自定义渲染器 API。
- **破坏性变更**：全局 API 改为 `createApp` 实例方法、移除 `$on/$off` 事件总线、filter 被删除、`v-model` 语义调整。

### 4. Vue 2 的响应式原理是什么？Vue 3 的响应式原理是什么？

**参考答案：**

- **Vue 2：Object.defineProperty + 观察者模式**。初始化时递归遍历 data，用 `Object.defineProperty` 把每个属性转成 getter/setter。
- **依赖收集**：每个属性持有一个 `Dep`（依赖管理器），组件渲染触发 getter 时把当前 `Watcher`（渲染 watcher）收集进 Dep——"谁用我，我记谁"。
- **派发更新**：setter 触发时 `dep.notify()` 通知所有 Watcher，推入异步队列（nextTick 批量去重）后重新渲染。
- **局限**：无法监听新增/删除属性（需 `Vue.set/delete`）、数组索引和 length 修改、且递归劫持初始化开销大。
- **Vue 3：Proxy + Reflect**。`reactive` 返回 Proxy 代理对象，`get` 时 `track()` 收集依赖、`set` 时 `trigger()` 触发副作用，按需懒劫持（访问到才递归代理）。
- **依赖存储结构**：`targetMap: WeakMap<target, Map<key, Set<effect>>>`，effect 即 `ReactiveEffect`（组件渲染函数、computed、watch 都是 effect）。
- 优势：可监听增删属性、数组索引/length、`has`/`deleteProperty` 等 13 种操作，初始化快且更完备。

### 5. Object.defineProperty 和 Proxy 有什么区别？

**参考答案：**

- **拦截层级不同**：defineProperty 劫持的是**对象的某个属性**（getter/setter）；Proxy 代理的是**整个对象**，可拦截 get/set/has/deleteProperty/ownKeys 等 13 种操作。
- **新增/删除属性**：defineProperty 对已存在的属性生效，后加的属性没有 getter/setter 所以不响应；Proxy 在访问时拦截，天然支持动态增删。
- **数组监听**：defineProperty 无法监听 `arr[0] = x` 和 `arr.length = 0`，Vue 2 只能重写 7 个数组方法打补丁；Proxy 全都能监听。
- **劫持时机**：defineProperty 必须初始化时递归遍历全部属性（一次性成本）；Proxy 是懒代理，访问到嵌套对象才递归，大对象初始化更快。
- **兼容性**：Proxy 是 ES6 原生能力且**无法 polyfill**，这是 Vue 3 不支持 IE11 的根因；defineProperty 可到 IE9。
- **返回值**：defineProperty 直接改原对象；Proxy 返回新代理对象，原对象操作不会被拦截（Vue 3 中直接操作原始对象不触发更新）。

### 6. Vue 2 里数组/对象变更为什么可能不触发视图更新？

**参考答案：**

- **根因是 defineProperty 的拦截盲区**：它只能劫持初始化时已存在属性的读写，拦截不到"新增"和"删除"这类结构性变化。
- **对象场景**：`this.obj.newKey = 1` 新增属性没有 getter/setter，不会触发依赖通知；`delete obj.key` 同理。
- **数组场景一：索引赋值** `this.arr[0] = 新值`，defineProperty 未对数组每一项建索引劫持（性能考虑），所以不响应。
- **数组场景二：修改 length** `this.arr.length = 0`，length 变化同样拦截不到。
- **解决方案**：对象用 `this.$set(obj, key, val)` / `Vue.set`，删除用 `this.$delete`；数组用被重写过的 7 个变异方法（push/pop 等）或 `splice` 替换索引赋值。
- **为什么不给数组每项加劫持**：长数组递归建 getter/setter 成本太高，Vue 2 选择只拦截数组方法调用。
- 深层原因一句话：**响应式不是监听"值变了"，而是监听"赋值这个动作被拦截到了"**——动作绕过拦截器，视图自然不知道。

### 7. Vue 2 数组方法是如何重写拦截的？哪些数组操作无法被拦截、如何处理？

**参考答案：**

- **实现方式**：Vue 2 创建一个以 `Array.prototype` 为原型的"增强原型对象"（`arrayMethods`），在其上重写 7 个变异方法，再把响应式数组的 `__proto__` 指向它。
- **7 个被重写的方法**：`push`、`pop`、`shift`、`unshift`、`splice`、`sort`、`reverse`。
- **拦截逻辑**：以 push 为例，先调用原生方法拿到结果，再对**新插入的元素调用 `observe()` 使其响应式**，最后手动 `dep.notify()` 通知更新。

```js
const arrayProto = Array.prototype;
const arrayMethods = Object.create(arrayProto);
['push','pop','shift','unshift','splice','sort','reverse'].forEach(method => {
  arrayMethods[method] = function (...args) {
    const result = arrayProto[method].apply(this, args);
    // 对新增元素 observe，并 this.__ob__.dep.notify()
    return result;
  };
});
```

- **无法拦截的操作**：① 索引直接赋值 `arr[i] = x`；② 修改长度 `arr.length = 0`——两者不经过任何数组方法，拦截器感知不到。
- **处理办法**：索引用 `Vue.set(arr, i, x)` 或 `arr.splice(i, 1, x)` 替代；清空数组用 `arr.splice(0)` 代替 `length = 0`。

### 8. Vue 3 的 Proxy 相比 Vue 2 有什么优势？WeakMap / 弱引用的作用是什么？

**参考答案：**

- **监听能力完备**：Proxy 代理整个对象，能拦截新增/删除属性、数组索引赋值、`length` 修改、`in` 操作符等，Vue 2 需要 `$set` 和数组方法重写的补丁全部消失。
- **懒劫持**：defineProperty 初始化时递归遍历所有属性；Proxy 只有访问到嵌套对象时才递归代理（get 里 `reactive(res)`），大对象初始化更快。
- **拦截语义更多**：13 种 trap（get/set/has/deleteProperty/ownKeys…），连 `Object.keys` 遍历都能收集依赖，实现 `ITERATE_KEY` 级别的精确更新。
- **WeakMap 的作用**：依赖存储结构是 `targetMap = new WeakMap()`，key 是被代理的原始对象（target），value 是 `Map<key, Set<effect>>`——按"对象 → 属性 → 副作用集合"三级索引存依赖。
- **为什么用 WeakMap**：key 是对象，WeakMap 对 key 弱引用——当原始对象被业务代码丢弃、无其他引用时，GC 可回收它，其依赖记录随之自动清除，**防止内存泄漏**。
- **附带好处**：WeakMap 不可遍历，外部无法枚举响应式依赖，避免误操作内部状态。

### 9. Vue 3 在性能上做了哪些优化？

**参考答案：**

- **编译时优化 - PatchFlag**：模板编译时标记动态绑定的类型（文本/ class /props），diff 时只检查带标记的节点和对应类型，跳过静态内容比对。
- **Block Tree**：把模板切成"静态结构 + 动态节点数组"，diff 时遍历动态节点列表而非整棵树，更新复杂度与动态节点数相关而非模板大小。
- **静态提升（hoistStatic）**：不变的节点/属性提升到渲染函数外只创建一次，每次渲染直接复用，减少对象创建和 GC。
- **事件缓存（cacheHandler）**：`@click` 等内联函数缓存，避免每次渲染生成新函数导致子组件误判 props 变化。
- **响应式重写**：Proxy 懒代理 + 3.5 版本重构依赖存储，内存占用降低约 50%+。
- **SSR 优化**：服务端渲染时静态部分直接拼字符串输出，绕过虚拟 DOM。
- **Tree-shaking**：Composition API 按需引入（`import { ref }`），未用功能不打包，体积更小。

### 10. 数据变了但视图没更新，可能是什么原因？

**参考答案：**

- **Vue 2 经典盲区**：对象新增属性（用 `this.$set` 解决）、数组索引赋值或改 length（用 `splice`）。
- **改了非响应式数据**：数据在 `data()` 返回后动态挂到 `this` 上，或 props 直接修改，都不在响应式系统内。
- **异步时机问题**：DOM 更新是异步的（nextTick 批量），改完数据立刻读 DOM 会拿到旧值——需 `await nextTick()`，数据其实已更新。
- **引用未变**：Vue 3/React 中直接原地修改数组元素属性后用同一个引用 set，浅比较认为没变——应返回新数组/新对象。
- **key 使用不当**：列表用 index 作 key，复用了错误的组件实例，表现为"数据变了但显示的还是旧的"。
- **v-if/v-show 或缓存组件**：`keep-alive` 缓存的组件 deactivated 期间数据变化不刷新，需在 `activated` 钩子中处理。
- **响应式丢失**：Vue 3 中解构 `reactive` 对象（应用 `toRefs`）、把 ref 从 setup 传出时忘了 `.value`。

### 11. 上万条大数据量页面渲染怎么做优化？

**参考答案：**

- **首选虚拟滚动**：只渲染可视区域的几十行（vue-virtual-scroller / react-window），DOM 节点从上万降到常数级，是收益最大的手段。
- **分页/分片渲染**：前端分页，或用 `requestIdleCallback`/`requestAnimationFrame` 分片批量渲染（每帧渲染 N 条），避免一次性阻塞主线程。
- **减少响应式开销**：大数据不需要响应式时用 `Object.freeze` 冻结（Vue 跳过劫持）或 Vue 3 的 `shallowRef`/`markRaw`。
- **避免深度监听**：列表数据用稳定引用 + 浅比较，关闭不必要的 deep watch。
- **DOM 层面**：避免每行绑定大量事件，用事件委托；用 CSS `content-visibility: auto` 跳过屏外渲染。
- **计算优化**：筛选/排序等重计算放 Web Worker 或服务端，前端只渲染结果。
- **硬件加速**：长列表项动画用 transform/opacity，触发合成层，避免重排重绘。

### 12. 首页加载慢、图片体积大，从哪些方向做优化？

**参考答案：**

- **图片压缩与格式**：转 WebP/AVIF（比 JPEG 小 30~70%），构建期用 imagemin 压缩；按终端 DPR 出多倍图，`srcset`/`sizes` 让浏览器选合适尺寸。
- **懒加载与占位**：非首屏图片 `loading="lazy"` 或 IntersectionObserver 懒加载；用 LQIP（低质量占位图）或骨架屏消除白屏感。
- **响应式 + CDN**：图片走 CDN，利用边缘缓存与 HTTP/2/3；开启 Brotli/gzip。
- **雪碧图/图标字体/SVG**：小图标合并，减少请求数；或 SVG 矢量替代。
- **首屏关键资源**：首屏 JS/CSS 内联关键部分，路由级代码分割（动态 import），三方库按需引入；`<link rel="preload">` 关键资源、`preconnect` 预热 CDN 域名。
- **缓存策略**：静态资源长缓存 + 内容 hash 文件名，HTML 短缓存协商。
- **度量驱动**：用 Lighthouse / Web Vitals（LCP、CLS、INP）定位瓶颈——LCP 元素通常是首屏大图，优先优化它的发现时机与体积。
