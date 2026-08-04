# 11 Node.js 后端框架

### 1. Express 的底层原理是什么？如果让你设计实现，你会怎么做？

**参考答案：**

- Express 本质是对 Node `http` 模块的封装：核心是**路由系统 + 中间件机制**，中间件按注册顺序组成**线性数组**（逻辑上呈"洋葱模型"：请求依次进入，响应逆序返回）。
- 内部维护一个 `router.stack`，每个中间件被包装成 Layer（含 path、method、handle 函数），请求进来后遍历匹配并执行。
- 通过 `next()` 把控制权传给下一个中间件；`next(err)` 则跳到错误处理中间件（4 个参数签名的函数）。
- 自己设计时的要点：用一个队列存中间件，实现递归的 `dispatch(index)` 驱动执行；路由层按 method + path 匹配（可用前缀树优化）；req/res 对象上挂载便捷方法（`res.json`、`req.query`）。
- 最小实现骨架：

```js
function createApp() {
  const stack = [];
  const app = (req, res) => {
    let i = 0;
    const next = (err) => {
      const layer = stack[i++];
      if (!layer) return;
      layer(req, res, next);
    };
    next();
  };
  app.use = (fn) => stack.push(fn);
  return app;
}
```

### 2. NestJS 的依赖注入中，Provider 默认是单例还是每次请求新建实例？

**参考答案：**

- **默认是单例**：Provider 默认 Scope 是 `Scope.DEFAULT`，实例在应用启动时创建一次，缓存在 IoC 容器中，整个应用生命周期内所有注入点共享同一实例。
- NestJS 支持三种注入作用域：
  - `Scope.DEFAULT`（单例）：大多数服务的默认选择，内存占用小、性能最好。
  - `Scope.REQUEST`（请求级）：每个请求新建一条 Provider 链（所有依赖它的 Provider 都会级联变成请求级），适合需要 per-request 上下文（如 traceId、多租户信息）的场景，但有明显的性能开销。
  - `Scope.TRANSIENT`（瞬态）：每次注入都新建实例，适合需要独立状态的临时对象。
- 用法示例：`@Injectable({ scope: Scope.REQUEST })`，请求级 Provider 可注入 `REQUEST` 对象拿到当前请求。
- 面试加分点：因为默认单例，**不要在单例 Service 里保存请求相关的实例属性**（如当前用户），会互相串数据，应用请求级作用域或 AsyncLocalStorage 传递上下文。

### 3. 讲讲单例模式的优点。

**参考答案：**

- **节省资源**：全局只有一个实例，避免重复创建/销毁对象带来的内存和 CPU 开销，尤其适合创建成本高的对象（数据库连接池、配置解析器）。
- **全局共享状态**：天然提供一个全局访问点，方便统一管理共享状态与配置，如日志器、缓存、Feature Flag。
- **避免重复初始化副作用**：如连接池只建立一次 TCP 连接，定时任务只注册一次，防止重复任务/重复连接。
- **便于统一控制**：对资源的访问收敛到一个入口，可以做集中限流、计数、审计。
- **与 DI 天然契合**：NestJS/Spring 的 IoC 容器默认用单例管理 Bean，声明式注入，不用手动维护全局变量。
- 反面提醒（体现辩证）：单例携带可变状态会带来并发安全问题和测试困难（状态泄漏），所以单例应设计为无状态或只读共享；可变上下文走请求级作用域。

### 4. 如何给几十上百个接口统一增加操作日志/接口监控？

**参考答案：**

- 核心思路：**在框架的横切层做，不在每个 Controller 里写**。NestJS 推荐用全局**拦截器（Interceptor）**，其次中间件/守卫；Express 用全局中间件。
- NestJS 拦截器日志示例：

```ts
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(ctx: ExecutionContext, next: CallHandler) {
    const req = ctx.switchToHttp().getRequest();
    const start = Date.now();
    return next.handle().pipe(
      tap(() => Logger.log(`${req.method} ${req.url} ${Date.now() - start}ms`)),
    );
  }
}
// 注册：app.useGlobalInterceptors(new LoggingInterceptor())
```

- 采集内容建议：method、path、状态码、耗时、用户 ID、traceId；慢请求阈值告警；错误单独上报告警通道。
- 操作日志（谁改了什么数据）属于业务语义，可用自定义装饰器（如 `@Audit('更新订单')`）+ 拦截器读取 Reflector 元数据落库，比纯 HTTP 日志更准确。
- 监控指标导出：接 Prometheus（`@willsoto/nestjs-prometheus`）+ Grafana，统计 QPS、P95/P99 延迟、错误率。
- 注意点：日志异步写入（MQ/批量落库）避免阻塞主流程；敏感字段（密码、token）脱敏；健康检查等接口加白名单降噪。

### 5. NestJS 管道（Pipe）的概念、作用和使用场景是什么？

**参考答案：**

- Pipe 是 NestJS 在**路由处理器的参数层**工作的组件，在 Controller 方法执行前对入参做两类处理：**转换（Transformation）** 和 **校验（Validation）**。
- 转换：把字符串参数转数字、转枚举、反序列化成 DTO 对象等。典型如内置的 `ParseIntPipe`、`ParseUUIDPipe`：

```ts
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) { ... }
```

- 校验：最常见的是全局开启 `ValidationPipe` 配合 `class-validator` / `class-transformer` 的 DTO：

```ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
// DTO 上用 @IsString()、@IsEmail() 等装饰器声明规则，不合法直接抛 400
```

- 使用粒度：参数级（`@Param('id', pipe)`）、方法级（`@UsePipes()`）、全局级（`app.useGlobalPipes`）。
- 自定义 Pipe：实现 `PipeTransform` 接口的 `transform(value, metadata)` 方法，返回处理后的值或抛 `BadRequestException`。
- 与拦截器区分：Pipe 只管"参数进方法之前"的校验转换；拦截器管"请求-响应"整个流程的横切逻辑（日志、缓存、响应包装），执行顺序上 Guard → Interceptor（前）→ **Pipe** → Controller。

### 6. TypeORM 和 Prisma 的优缺点对比？

**参考答案：**

- **TypeORM 优点**：TypeScript 老牌 ORM，装饰器风格贴近 Java 系（Hibernate）习惯；同时支持 Data Mapper 和 Active Record 两种模式；QueryBuilder 灵活，复杂 SQL 可控；生态成熟、文档多。
- **TypeORM 缺点**：类型安全较弱（`findOne` 返回类型常为 `Entity | undefined` 需手动断言），实体靠装饰器 + reflect-metadata，配置繁琐；迁移（migration）体验一般；项目维护节奏曾不稳定。
- **Prisma 优点**：以 Schema 文件（DSL）为单一事实源，生成强类型 Client，**类型安全和自动补全体验极好**；Prisma Migrate 迁移流程顺畅；对 SQL 不熟的人上手快；查询 API 直观（`prisma.user.findMany({ include: ... })`）。
- **Prisma 缺点**：生成的 Client 有原生引擎依赖（Rust 引擎），体积大、在某些 Serverless/边缘环境有兼容问题；复杂查询/原生 SQL 场景不如 QueryBuilder 自由；自定义行为（多数据源、读写分离）受限；调试生成的 SQL 不如 TypeORM 透明。
- **选型建议**：追求开发效率和类型安全、以 CRUD 为主的项目选 Prisma；需要复杂查询、深度定制、或团队有 Java/Hibernate 背景选 TypeORM。

### 7. TypeORM 有哪两种运行模式？

**参考答案：**

- TypeORM 支持两种实体操作模式：**Data Mapper** 和 **Active Record**。
- **Data Mapper（数据映射器）模式**：实体类是纯粹的领域对象（不含持久化逻辑），所有增删改查通过独立的 **Repository** 完成，这是 TypeORM 的默认/推荐方式：

```ts
const userRepo = dataSource.getRepository(User);
await userRepo.save(user);
await userRepo.findOneBy({ id: 1 });
```

- **Active Record（活动记录）模式**：实体类继承 `BaseEntity`，实体自身携带数据库操作方法，对象即记录：

```ts
class User extends BaseEntity { ... }
await user.save();
await User.findOneBy({ id: 1 });
```

- 区别与取舍：Data Mapper 关注点分离更好，实体可测试、可复用，适合复杂业务；Active Record 写法直观、代码量少，适合简单 CRUD，类似 Rails 的模型风格。
- 两种模式可以混用，功能上等价，只是 API 组织方式不同；NestJS 中通常用 Data Mapper（Repository 可通过 `@InjectRepository` 注入）。

### 8. TypeORM 查询缓慢时，如何抓取它生成的 SQL 做调优？

**参考答案：**

- **第一步：打开 SQL 日志**。在 DataSource 配置中开启 `logging`：

```ts
new DataSource({
  logging: true,                 // 打印所有 SQL
  // logging: ['query', 'error'], // 只打印查询和错误
  maxQueryExecutionTime: 200,    // 超过 200ms 的查询单独打慢查询日志
})
```

- 单条查询可用 `queryBuilder.getSql()` / `getQueryAndParameters()` 打印将要执行的 SQL 与参数，不真正执行。
- **第二步：用数据库工具分析**。把抓到的 SQL 拿到 MySQL/PostgreSQL 里跑 `EXPLAIN`（PG 用 `EXPLAIN ANALYZE`），看是否全表扫描、索引是否命中、扫描行数。
- **常见优化手段**：为 WHERE / JOIN / ORDER BY 字段加索引（注意联合索引最左前缀）；避免 `SELECT *`，用 `select()` 只取需要的列；N+1 问题用 `leftJoinAndSelect` 或 `relations` 一次性加载；分页深翻页改游标分页；必要时改原生 SQL。
- **第三步：持续观测**。生产环境不建议 `logging: true`（量大），改用 APM（如 Sentry tracing、OpenTelemetry 的 typeorm instrumentation）按 trace 采样 SQL 耗时。

### 9. Next.js 日常使用多吗？它解决了什么问题？

**参考答案：**

- 日常使用较多：作为 React 的官方推荐全栈框架，个人项目、内部工具和需要 SEO 的页面常直接用 Next.js，前后端一体交付效率高。
- 它解决的核心问题：
  - **SEO 与首屏性能**：纯客户端渲染（CSR）的 React 应用首屏白屏、爬虫抓不到内容；Next.js 提供 SSR/SSG/ISR，服务端直出 HTML，解决 SEO 和首屏慢。
  - **路由与工程约定**：文件系统路由（App Router / Pages Router），不用手动配 react-router；内置代码分割、图片优化（next/image）、字体优化。
  - **全栈能力**：API Routes / Route Handlers 直接写后端接口，Server Actions 免写 API 层，BFF 场景（聚合下游接口、鉴权）非常方便。
  - **数据获取范式统一**：服务端组件（RSC）在服务端取数，减少客户端瀑布请求和打包体积。
- 适用判断：需要 SEO、首屏快、前后端一体的项目（官网、文档站、中后台、内容站）非常合适；纯内部高交互 SPA 或已有独立后端时，Vite + CSR 更轻。
- 实践注意：RSC 与客户端组件边界（`'use client'`）、缓存策略（fetch 缓存/ISR revalidate）是学习曲线的主要部分。
