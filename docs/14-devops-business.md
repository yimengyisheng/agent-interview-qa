# 14 运维部署与业务开发

### 1. Docker 和 K8s 是什么关系？

**参考答案：**

- Docker 是**容器化技术**：把应用及其依赖打包成镜像，以容器形式在单机运行，解决"环境一致性"问题。
- K8s（Kubernetes）是**容器编排平台**：管理跨多台机器的大规模容器集群，解决"容器多了怎么管"的问题。
- 关系类比：Docker 是"集装箱"，K8s 是"港口调度系统"——Docker 负责造箱子，K8s 负责把成千上万的箱子调度到合适的船（Node）上。
- 分层看：K8s 早期通过 Docker 运行容器，1.24 后改用 containerd 作为容器运行时（CRI 接口），但镜像仍由 Docker 生态构建，二者不冲突。
- 实际工作流：`docker build -t app:v1 .` 构建镜像 → 推到镜像仓库 → K8s 用 Deployment YAML 引用该镜像部署。
- K8s 提供 Docker 不具备的能力：自动扩缩容（HPA）、滚动更新与回滚、服务发现、故障自愈（Pod 挂了自动重建）。
- 一句话回答：Docker 解决单个应用的打包运行，K8s 解决容器集群的编排调度，二者是互补而非替代关系。

### 2. Docker 中容器和镜像的关系是什么？数据挂载怎么做？

**参考答案：**

- 镜像（Image）是**只读模板**：包含代码、依赖、环境变量的分层文件系统快照；容器（Container）是镜像的**运行实例**，在镜像层之上加一个可写层。
- 类比：镜像像"类"，容器像"对象"——一个镜像可以启动多个相互隔离的容器。
- 容器内数据随容器删除而丢失，所以持久化和共享数据要做**数据挂载**，常用三种方式：
- **Bind Mount（目录挂载）**：`docker run -v /宿主机路径:/容器路径 app`，直接把宿主机目录映射进容器，开发环境挂代码热更新常用。
- **Volume（数据卷）**：`docker run -v mydata:/var/lib/mysql app`，由 Docker 管理（`/var/lib/docker/volumes/`），与宿主机路径解耦，生产推荐。
- **tmpfs**：挂载到内存，适合敏感临时数据，容器停即消失。
- 只读挂载可加 `:ro` 后缀（`-v $(pwd)/conf:/etc/app:ro`），防止容器篡改配置。
- 排查挂载问题：`docker inspect <容器>` 查看 `Mounts` 字段确认挂载源与目标是否生效。

### 3. K8s 中多个服务之间怎么通信？

**参考答案：**

- 核心机制是 **Service**：K8s 为每组 Pod 提供固定虚拟 IP 和 DNS 名称，Pod 重建 IP 会变，但 Service 名不变，服务间通过 Service 名互调。
- **同集群同命名空间**：直接用 Service 名访问，如 `http://user-service:8080`；跨命名空间用完整域名 `http://user-service.other-ns.svc.cluster.local`。
- Service 类型：**ClusterIP**（默认，仅集群内访问）；**NodePort**（暴露到节点端口，供集群外访问）；**LoadBalancer**（接云厂商负载均衡器）。
- **Ingress**：七层入口，按域名/路径把外部 HTTP 流量路由到不同 Service（如 `/api` → api-service），配合 Nginx Ingress Controller 使用。
- **Headless Service**（`clusterIP: None`）：不做负载均衡，直接返回 Pod IP 列表，用于有状态服务（如 Kafka、Elasticsearch 节点互发现）。
- DNS 由集群内 CoreDNS 提供，排查通信问题可进 Pod 执行 `nslookup user-service` 验证解析。
- 网络层面：同集群 Pod 间默认全互通（由 CNI 插件如 Calico/Flannel 保证），可用 NetworkPolicy 限制命名空间间的访问。
- 排障命令：`kubectl get svc`、`kubectl describe svc xxx` 看 Endpoints 是否为空、`kubectl exec -it pod -- curl http://xxx`。

### 4. 多租户场景下 K8s 怎么部署？是一个租户一个 Pod 吗？

**参考答案：**

- **不是一个租户一个 Pod**——Pod 是应用副本单位，按租户建 Pod 会造成资源碎片化和运维爆炸。租户隔离的正确粒度是 **Namespace（命名空间）**。
- 主流方案一：**共享集群 + Namespace 隔离**。每个租户一个 Namespace，通过 ResourceQuota 限制 CPU/内存用量、LimitRange 设默认值、NetworkPolicy 禁止跨租户网络访问、RBAC 限制租户只能操作自己的 Namespace。
- 主流方案二：**独立集群**。每个大客户一个独立 K8s 集群，隔离性最强（故障域、数据面完全分离），适合金融/政企等强合规场景，但成本高、集群数量难管理。
- 权衡：Namespace 方案资源利用率高、成本低，但共享 API Server 和内核，存在"吵闹邻居"与逃逸风险；独立集群安全合规但边际成本高。常见折中是小租户共享集群、大租户独立集群的分层策略。
- 应用层面配合：Gateway/Ingress 按域名或 Header 识别租户 → 路由到对应 Namespace 的服务；数据层按租户分库或行级 `tenant_id` 隔离。
- 部署工具：用 Helm/Kustomize 做租户模板，新租户入驻就是 `helm install tenant-x -n tenant-x` 一套参数化渲染。
- 进阶方案：虚拟集群（vCluster）在共享集群上给每租户一个"逻辑 K8s"，兼顾隔离与成本。

### 5. Linux 熟悉吗？给一条查询日志异常的命令，你会怎么查？

**参考答案：**

- 基础排查套路：**先看实时日志，再按关键字过滤，最后定位上下文**。
- 实时跟踪：`tail -f app.log` 持续看滚动日志；查最近 500 行用 `tail -n 500 app.log`。
- 按异常关键字过滤：`grep -i "error\|exception" app.log`，加 `-C 5` 看前后 5 行上下文、`grep -c "ERROR" app.log` 统计次数。
- 结合时间窗口与统计：`awk '/2026-08-04 14:/' app.log | grep ERROR | wc -l`，或 `grep ERROR app.log | awk '{print $1}' | sort | uniq -c | sort -rn` 找出错最集中的时间点。
- 多文件/压缩日志：`zgrep "OutOfMemory" app.log.*.gz`；目录下递归找 `grep -rn "NullPointer" /var/log/`。
- 大日志文件不要 `cat`（会刷屏卡死），用 `less app.log` 进入后 `/error` 搜索、`G` 跳文件尾。
- 系统级排查：`journalctl -u myservice --since "1 hour ago"` 看 systemd 服务日志；`dmesg | grep -i oom` 查进程是否被 OOM Killer 杀掉。
- 面试话术：先 `tail -f` 复现问题抓现场 → `grep` 关键字定位 → `awk` 统计分布找规律 → 结合 `top`/`df -h` 确认是否资源问题。

### 6. 企业微信 H5 登录流程是怎么做的？

**参考答案：**

- 企业微信 H5（第三方/自建应用的网页）登录基于 **OAuth2 授权码流程**，目标是拿到当前访问者的企业微信身份。
- 流程分六步：① 前端引导用户访问企微授权链接 `https://open.weixin.qq.com/connect/oauth2/authorize?appid=CORPID&redirect_uri=回调地址&response_type=code&scope=snsapi_privateinfo&agentid=AGENTID&state=xxx#wechat_redirect`。
- ② 用户在企业微信客户端内打开（必须在企微环境），静默或显式授权后，企微重定向回 `redirect_uri` 并携带 `code`。
- ③ 后端用 `code` 换身份：先 `GET https://qyapi.weixin.qq.com/cgi-bin/gettoken?corpid=..&corpsecret=..` 拿 `access_token`。
- ④ 再调 `GET .../cgi-bin/auth/getuserinfo?access_token=..&code=..` 得到 `userid`（成员）或 `openid`（外部联系人）。
- ⑤ 后端用 `userid` 查询/创建本地用户，签发自己的会话凭证（JWT/Session），重定向回前端目标页面完成登录。
- 工程要点：`code` 有效期 5 分钟且只能用一次；`access_token` 要后端缓存（有效期 7200 秒），不能每次现取；`state` 参数防 CSRF 并携带跳转目标。
- 常见坑：必须在企业微信客户端内打开才能授权；`redirect_uri` 域名必须与应用的**可信域名**一致，否则报"redirect_uri 参数错误"。

### 7. 企业微信只能绑定两个可信域名，多个业务域名怎么处理？

**参考答案：**

- 问题本质：企微 OAuth 的 `redirect_uri` 必须落在应用配置的可信域名下，而可信域名数量有限（通常 2 个），但业务方可能有 marketing.a.com、app.b.com 等多个域名。
- 标准解法：**中间页（统一授权跳转页）方案**。把所有业务的授权回调统一收敛到一个可信域名，如 `auth.corp.com/wechat/callback`。
- 流程：任意业务域名发起登录时，先把目标地址编码进 `state` 参数（或存 Redis 换短 key），引导用户跳企微授权链接，`redirect_uri` 固定填中间页。
- 企微回调中间页后，中间页后端用 `code` 完成换 userid、建会话，再从 `state` 还原目标地址，**302 跳转回真实业务域名**，并以 URL token 或 Set-Cookie（跨域时走一次性 ticket 换取）方式把登录态带过去。
- 安全性：ticket 一次性、短时效（如 60 秒）、绑定目标域名白名单，防止被重放或跳转到钓鱼站（开放重定向漏洞）。
- 变体方案：可信域名下部署统一网关/Nginx，按路径反向代理到各业务系统（`auth.corp.com/app1/` → app1 服务），把多域名收敛成单域名多路径。
- 注意：涉及企微 JS-SDK 调用的页面也要求域名为可信域名，中间页方案下业务页面用 JSSDK 需另想辙（如统一走可信域名承载），OAuth 登录则中间页完全够用。

### 8. H5 用户打标签怎么做？用户进入页面后怎么获取唯一 ID？企微回调里的 ID 同步怎么做？

**参考答案：**

- **获取唯一 ID**：H5 页面在企业微信内打开时，走 OAuth 授权拿到 `userid`（企业内部成员，全局唯一且稳定）；外部客户场景拿到的是 `external_userid`/`openid`。这就是用户的唯一 ID 来源，落库作为用户主键或映射到内部 uid。
- **打标签流程**：用户在 H5 上产生行为（报名、浏览某栏目）→ 前端上报或后端在业务事件中记录 → 后端调企微标签 API：`POST /cgi-bin/tag/addtagusers`（`access_token` + `tagid` + `userlist`）给成员打企微侧标签；同时本地用户画像库也记一份，双写保证可查询。
- 企微侧标签需先创建（`/cgi-bin/tag/create` 拿 `tagid`），建议建标签映射表维护"业务语义 ↔ tagid"。
- **回调 ID 同步**：在企微管理后台配置回调 URL（接收服务器），企业微信会把成员变更、标签变更、外部联系人添加等事件加密推送到该 URL。
- 回调处理：用企业微信提供的加解密库（WXBizMsgCrypt）对推送消息验签解密 → 解析出事件类型与变更的 `userid` 列表 → 异步同步到本地用户表/标签表，保证本地数据与企微通讯录一致。
- 同步策略：回调做**增量实时同步**，再加一个定时任务调 `/cgi-bin/user/list` 全量拉取做**对账兜底**，防止回调丢失造成数据漂移。
- 幂等与性能：回调消息可能重复推送，按事件 ID 去重；打标签接口有频率限制，批量用户合并到一次 `userlist` 调用（单次上限 1000 人）。

### 9. 有没有做过埋点？怎么做的？采集哪些数据？

**参考答案：**

- 埋点三类：**代码埋点**（在关键行为处手动调用 SDK 上报，精准但开发量大）、**全埋点/无埋点**（SDK 自动拦截所有点击、页面切换，事后圈选，采集全但数据噪声大）、**可视化埋点**（运营在页面上圈元素配事件，折中方案）。
- 前端实现：封装统一 `track(event, properties)` SDK，内部维护事件队列，批量 + 定时（或 `sendBeacon`，防页面关闭丢数据）上报到采集接口。
- 采集数据分四层：① **事件属性**：事件名（如 `page_view`/`button_click`/`form_submit`）、时间戳、页面 URL/路径、元素标识。
- ② **用户属性**：uid/userid（登录后）、匿名设备 ID（未登录，存 localStorage）、渠道来源（UTM 参数）、新老用户标记。
- ③ **设备与环境**：UA、屏幕分辨率、网络类型、App/WebView 版本、地理位置（粗粒度）。
- ④ **业务属性**：按场景自定义，如课程 ID、停留时长（`beforeunload` 时上报 `Date.now() - enterTime`）、滚动深度、表单完成率。
- 数据链路：前端 SDK → 采集网关（Nginx/单独接收服务）→ Kafka 缓冲 → 实时（Flink）或离线（Hive/数仓）处理 → BI 报表/漏斗分析。
- 质量保障：埋点方案先写"埋点文档"（事件名、触发时机、参数表）评审；上线后用实时日志核对事件是否到达、参数是否完整。
- 合规：涉及个人信息要脱敏，iOS/小程序注意隐私协议，敏感字段（手机号）禁止明文上报。

### 10. 原生小程序如何做状态管理？setData 的作用是什么、存在什么性能问题？

**参考答案：**

- **setData 的作用**：小程序逻辑层（JS）与视图层（WXML）分离，`this.setData({key: value})` 是把数据从逻辑层同步到视图层并触发页面重新渲染的**唯一途径**，直接改 `this.data` 不会更新视图。
- 原生状态管理方案：页面内用 `data` + `setData`；跨页面共享用**全局状态** `getApp().globalData`（适合用户信息等少量数据）；稍复杂的引入第三方轻量方案如 mobx-miniprogram + 官方 `mobx-miniprogram-bindings`，或用 behavior 封装共享逻辑。
- 页面间通信：`EventChannel`（`wx.navigateTo` 的 events 参数）、事件总线、或返回上一页时用 `getCurrentPages()` 拿上一页实例调其方法。
- **setData 性能问题一：通信开销大**。逻辑层与视图层是两个线程（WebView 与 JsCore 分离），每次 setData 都要序列化后跨线程传输，数据量越大越卡——官方建议单次不超过 256KB，只传变化字段（`setData({'list[2].done': true})` 路径更新而非整个 list）。
- **性能问题二：频繁调用**。滚动、输入框等高频场景连续 setData 会造成渲染抖动，应节流/合并多次修改为一次调用。
- **性能问题三：无关字段触发重渲染**。data 里放了视图不用的数据也会被序列化传输，纯逻辑数据应挂在 `this` 上而非 `this.data`。
- 长列表优化：分页加载 + 只 setData 新增页数据；图片用懒加载；必要时用 IntersectionObserver 控制渲染范围。
