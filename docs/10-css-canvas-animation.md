# 10 CSS、Canvas 与动画

### 1. CSS3 你常用哪些特性？渐变、旋转、缩放、动画了解吗？

**参考答案：**

- **布局类**：Flexbox、Grid、`position: sticky`、媒体查询/`clamp()` 响应式、`aspect-ratio`，日常布局基本离不开。
- **视觉类**：`linear-gradient`/`radial-gradient`/`conic-gradient` 渐变、`box-shadow`、`border-radius`、`filter`/`backdrop-filter` 毛玻璃、CSS 变量（自定义属性）做主题切换。
- **变换类**：`transform` 的 `rotate()`、`scale()`、`translate()`、`skew()` 以及 3D 变换 `rotateX/rotateY` + `perspective`；配合 `transform-origin` 控制变换基准点。
- **过渡与动画**：`transition`（指定属性、时长、缓动 `cubic-bezier`）做简单状态过渡；`@keyframes` + `animation`（duration、delay、iteration-count、direction、fill-mode）做复杂多帧动画。
- **性能要点**：动画优先只改 `transform` 和 `opacity`，它们不触发重排重绘，可走 GPU 合成层；配合 `will-change` 提示浏览器提升合成层。
- 进阶特性：`scroll-snap` 滚动吸附、容器查询（container query）、`:has()` 选择器、CSS Houdini。
- 面试答法：按「布局—视觉—变换—动画—性能」五条线串起来讲，每个特性带一个真实使用场景，比单纯罗列属性名更有说服力。

### 2. 做动画时 CSS 和 JS 分别怎么做？CSS 动画和 JS 动画有什么区别？

**参考答案：**

- **CSS 方式**：`transition`（悬停、显隐等状态切换）与 `@keyframes` + `animation`（循环、多关键帧），声明式写在样式表里。
- **JS 方式**：`requestAnimationFrame` 每帧手动更新样式；`element.animate()`（Web Animations API）以 JS 驱动类 CSS 动画；或引入 GSAP、anime.js 等库做时间轴编排。
- **声明式 vs 命令式**：CSS 动画是声明式的，定义好关键帧浏览器自动执行，难以中途精细控制；JS 动画可编程，能根据交互、数据实时计算每帧状态。
- **控制粒度**：CSS 只支持预设的缓动函数，播放/暂停控制弱；JS 可任意插值、做物理弹簧、链式时间轴、跟手拖拽进度绑定。
- **性能**：只改 `transform`/`opacity` 的 CSS 动画通常跑在合成线程，即使主线程被 JS 占满也不掉帧；JS 动画默认跑在主线程，但 Web Animations API 也能享受合成线程优化。
- **选择原则**：UI 状态过渡、loading、循环效果用 CSS；拖拽跟随、物理动效、滚动驱动（scroll-driven）、需要中途取消/反向/动态参数的用 JS。

### 3. Canvas 用过吗？做过什么场景？

**参考答案：**

- Canvas 是 HTML5 提供的位图绘图 API，通过 `canvas.getContext('2d')` 逐像素绘制，区别于 DOM 的声明式 UI，适合大量动态图形的场景。
- **数据可视化**：ECharts、AntV 底层大量使用 Canvas；大量数据点（几万散点）用 DOM 会卡死，Canvas 一次性光栅化性能好。
- **图片处理**：裁剪、加水印、压缩上传（`canvas.toBlob`/`toDataURL`）、滤镜调色、二维码生成与识别。
- **游戏与特效**：粒子系统（雪花、烟花、彩带）、物理小动画、刮刮卡、像素画板。
- **图形编辑器**：白板、流程图、海报编辑器（fabric.js、Konva 等封装库）、截图标注。
- **大屏与动画**：H5 营销活动页的开屏动效、进度环、3D 场景（Canvas + WebGL/Three.js）。
- 面试表达技巧：讲 1~2 个真实项目场景，点出为什么不用 DOM/SVG（节点数量级、逐像素操作需求），并提 `requestAnimationFrame` 驱动帧循环、`devicePixelRatio` 高清屏适配。

### 4. 红包/福袋类动画是怎么做的？打开动作是 Canvas 画出来的还是直接展示 UI 图？

**参考答案：**

- 实践中常见三种方案，按复杂度递进：**序列帧图片**、**Lottie/SVGA 动画**、**Canvas/JS 实时绘制**。
- **序列帧方案**：设计导出 PNG 序列帧，用 CSS 逐帧切换背景图或 JS 按 `requestAnimationFrame` 控制帧率播放；成本低、效果完全还原，但包体大，需雪碧图 + 压缩优化。
- **Lottie/SVGA/PAG**：AE 设计动画导出 JSON/二进制，运行时渲染，体积小、可控性强，是营销动画主流方案。
- **Canvas 绘制**：金币飞散、福袋抖动裂开等粒子类效果适合 Canvas 实时画——每帧更新粒子位置/透明度再 `clearRect` 重绘，可随机化、可交互。
- 打开动作一般不纯用 Canvas 重画复杂 UI：按钮、金额卡片仍是 DOM/图片，保证可点击、可访问、文案可改；Canvas 只负责「特效层」（粒子、光效、红包翻开瞬间）。
- 工程要点：红包图用雪碧图减少请求；粒子对象池复用避免每帧 new 对象产生 GC 抖动；低端机降级（减少粒子数或改用 GIF/静态图）。

### 5. Canvas 无限画布是怎么实现的？

**参考答案：**

- 核心思想：画布 DOM 尺寸固定（等于视口），维护一个**视图变换矩阵**（缩放 scale + 平移 offsetX/offsetY），每帧用 `ctx.setTransform(scale, 0, 0, scale, offsetX, offsetY)` 把「世界坐标」映射到屏幕坐标。
- **缩放**：监听 `wheel` 事件更新 scale，关键是以鼠标位置为锚点缩放——先记录缩放前鼠标的世界坐标，缩放后反算 offset 使该点仍在鼠标下：`offset = mouse - worldPos * newScale`。
- **平移**：`pointerdown/move` 拖拽时累加 offsetX/offsetY，再触发重绘。
- **内容坐标系不变**：所有图形（便签、连线、图形节点）始终存世界坐标，绘制时交给变换矩阵处理，数据与视图解耦。
- **性能优化**：视口裁剪——只绘制与当前视口相交的元素；层级细节（LOD）——缩小到一定程度隐藏细节；离屏 Canvas 缓存静态层。
- **存储与命中**：元素查询用四叉树/R-tree 空间索引加速；点击拾取时用逆矩阵把屏幕坐标转回世界坐标再做命中检测。
- 成熟参考：tldraw、Excalidraw、Miro 均为此架构，fabric.js/Konva 也内置 viewport transform。

### 6. WebAssembly 了解吗？它适合什么场景？

**参考答案：**

- WebAssembly（WASM）是一种低级的二进制指令格式，可把 C/C++/Rust/Go 等语言编译后在浏览器中以接近原生的速度运行，与 JS 互补而非替代。
- **优势**：编译期确定类型、可 AOT 优化，执行速度远超 JS 解释执行；内存连续可控（线性内存 TypedArray 视图），适合计算密集型任务。
- **适用场景**：音视频编解码（ffmpeg.wasm）、图像处理（滤镜、OpenCV.js）、3D/游戏引擎（Unity/Unreal 导出 Web）、CAD/建模、加密与编解码算法、科学计算与本地推理（如 onnxruntime-web 跑小模型）。
- **与 JS 的关系**：DOM 操作、UI 逻辑仍由 JS 负责，WASM 作为「计算内核」通过导出函数被调用；JS↔WASM 边界调用有开销，应批量传数据（共享 ArrayBuffer）而非频繁小调用。
- **工程实践**：Emscripten（C/C++）或 wasm-pack（Rust）编译出 `.wasm` + JS glue 代码；`WebAssembly.instantiateStreaming` 流式编译加载。
- **局限**：不能直接操作 DOM、调试体验一般、包体需要优化（wasm-opt、按需加载）；计算量小的业务逻辑用 JS 反而更省。
- 面试可延伸：WASI 让 WASM 走出浏览器；`SharedArrayBuffer` + 多线程需 COOP/COEP 头。

### 7. 网页版 PS（在线图像编辑器）的实现方案是什么？

**参考答案：**

- **渲染层**：多图层合成用 Canvas 2D——每个图层一个离屏 Canvas（`document.createElement('canvas')` 或 `OffscreenCanvas`），主画布按顺序 `drawImage` 叠加，配合 `globalCompositeOperation` 实现正片叠底等混合模式。
- **滤镜与像素运算**：基础滤镜可用 CSS `filter`/`ctx.filter`；自定义卷积、调色用 `getImageData/putImageData` 逐像素处理，大数据量放 Web Worker + `OffscreenCanvas` 避免阻塞主线程。
- **性能关键**：`OffscreenCanvas` 在 Worker 里渲染；编辑时低分辨率预览、松手后高清重绘；局部脏矩形重绘而非全图重画。
- **高性能路线**：WebGL/WebGPU 做 GPU 加速的图像处理（shader 实现滤镜），或把核心图像算法编译为 WebAssembly（如 OpenCV、自研 C++ 引擎），适合专业级产品（Photopea 即大量自研优化）。
- **功能模块**：图层面板与图层树数据结构；选区（魔术棒= flood fill 算法）；变换（自由变换矩阵作用于图层 Canvas）；撤销/重做用命令模式 + 快照/增量 diff。
- **工程细节**：大文件用分块与虚拟画布；导出用 `canvas.toBlob('image/png')` 或多图层合并后编码；PSD 解析可引入 ag-psd 等库。
- 架构总结：DOM 负责工具栏/面板 UI，Canvas/WebGL 负责画布渲染，WASM/Worker 负责重计算，三者分层解耦。
