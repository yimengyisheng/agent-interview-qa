# 12 数据库：MySQL 与 PostgreSQL

### 1. 什么是数据库事务？结合项目举例必须使用事务的业务场景。

**参考答案：**

- 事务是一组不可分割的 SQL 操作单元，满足 ACID：**原子性**（要么全成功要么全回滚）、**一致性**（前后满足约束）、**隔离性**（并发事务互不干扰）、**持久性**（提交后落盘不丢）。
- 原子性靠 undo log 实现，持久性靠 redo log，隔离性靠 MVCC + 锁，MySQL InnoDB 默认隔离级别是可重复读（RR）。
- 典型场景一：**下单扣库存**。订单插入 + 库存扣减 + 优惠券核销必须同事务，否则可能出现"订单生成了但库存没扣"的超卖问题。
- 典型场景二：**转账**。A 扣款和 B 加款必须同生共死，任一失败全部回滚，否则金额凭空增减。
- 典型场景三：Agent 平台中"创建任务 + 初始化子任务列表 + 扣减用户额度"的批量写入，需包裹在一个事务里，配合 try/except 触发 `ROLLBACK`。
- 注意点：事务内不要调用外部 HTTP 接口（长事务持有行锁易死锁）；大事务要拆小；跨服务时用最终一致性方案（本地消息表/Saga）替代单机事务。

### 2. MySQL 大表优化怎么做？百万级数据后出现慢插入怎么办？

**参考答案：**

- **字段与索引瘦身**：删掉无用索引（每多一个二级索引，插入就多一次 B+ 树维护），能用前缀索引不用整列索引，大字段（TEXT/BLOB）拆到附表。
- **慢插入排查与优化**：关闭不必要的唯一性检查和外键校验；批量插入用 `INSERT INTO ... VALUES (...),(...)` 合并语句；合理调大 `innodb_buffer_pool_size` 和 `innodb_log_file_size`（redo 刷盘是写入瓶颈）。
- **主键用自增**：InnoDB 聚簇索引按主键组织，随机 UUID 主键会导致页分裂、插入变慢，改用自增 bigint 或雪花 ID。
- **分区/分表**：按时间范围分区（`PARTITION BY RANGE`），历史数据归档到冷表；千万级以上考虑水平分表或迁移到 TiDB 等分布式库。
- **写入削峰**：高峰写入先进 MQ/Redis 缓冲，后台批量落库，避免瞬时写入打爆磁盘 IO。
- **关闭自动提交批量写**：`SET autocommit=0` 包裹多行插入后统一 `COMMIT`，减少刷盘次数；或改用 `LOAD DATA INFILE` 导入大批量数据。

### 3. 日常做过哪些 MySQL 慢查询、索引、SQL 优化？

**参考答案：**

- **第一步抓慢 SQL**：开启慢日志 `slow_query_log=1`、`long_query_time=1`，用 `mysqldumpslow` 或 `pt-query-digest slow.log` 按执行次数和总耗时聚合出 TopN。
- **EXPLAIN 分析执行计划**：重点看 `type`（避免 ALL 全表扫描，至少到 range/ref）、`key`（实际走了哪个索引）、`rows`（扫描行数）、`Extra`（警惕 Using filesort、Using temporary）。
- **建联合索引覆盖高频查询**：按"等值在前、范围在后"设计联合索引，尽量做覆盖索引（`Extra: Using index`）避免回表。
- **消灭常见反模式**：`SELECT *` 改为只取需要的列；不在索引列上做函数/类型转换（如 `WHERE DATE(create_time)='...'` 改为范围查询）；`LIKE '%xx'` 前置通配符无法走索引；深分页 `LIMIT 100000,10` 改为按主键游标翻页。
- **统计信息与表维护**：大表定期 `ANALYZE TABLE` 更新统计信息，碎片严重的表 `OPTIMIZE TABLE` 重建。
- **实战案例话术**：某任务列表页按"用户+状态+创建时间"查询走全表扫描，建 `(user_id, status, create_time)` 联合索引后，P99 从 800ms 降到 15ms。

### 4. 数据库索引的最左匹配原则是什么？

**参考答案：**

- 定义：联合索引 `(a, b, c)` 按声明顺序组织 B+ 树，查询条件必须**从最左列 a 开始连续命中**，索引才能被利用；跳过 a 直接用 b/c，索引失效（走全表或索引下推/跳跃扫描）。
- 等价记忆：联合索引相当于建立了 `(a)`、`(a,b)`、`(a,b,c)` 三个"虚拟索引"，而 `(b)`、`(b,c)` 用不了。
- 示例：`INDEX(name, age, city)` 能命中 `WHERE name=?`、`WHERE name=? AND age=?`；但 `WHERE age=?` 不命中；`WHERE name=? AND city=?` 只用上 name 部分，city 靠回表过滤。
- 范围查询"截断"规则：`WHERE name=? AND age>20 AND city=?` 中，age 是范围条件，**其后的 city 无法再走索引**（范围之后停止匹配），所以联合索引要把范围列放最后。
- 排序也遵循：`ORDER BY a, b` 可利用联合索引避免 filesort，`ORDER BY b` 则不能。
- 例外补充：MySQL 8.0 有索引跳跃扫描（Skip Scan），低基数最左列缺失时也可能利用索引，但不应作为设计依据。

### 5. MySQL 5.6 和 8.0 有什么区别？

**参考答案：**

- **窗口函数与 CTE**：8.0 原生支持 `ROW_NUMBER() OVER(...)`、`RANK()` 等窗口函数和 `WITH ... AS` 公用表表达式（含递归 CTE），5.6 只能用变量模拟排名。
- **默认字符集**：8.0 默认 `utf8mb4`（真 UTF-8，支持 emoji），5.6 默认 latin1，建表常需手动指定字符集。
- **JSON 增强**：8.0 大幅强化 JSON——`JSON_TABLE()`、JSON 路径表达式、部分 JSON 更新；5.6 没有原生 JSON 类型（5.7 才引入）。
- **InnoDB 改进**：8.0 支持原子 DDL（崩溃不留中间态）、不可见索引（`INVISIBLE`，验证索引是否可删）、倒序索引、redo/undo 优化；5.6 的 DDL 非原子且大表 ALTER 锁表痛苦（在线 DDL 能力弱）。
- **安全与账号**：8.0 引入角色（ROLE）权限管理、默认 `caching_sha2_password` 认证插件；5.6 只有 `mysql_native_password`。
- **其他新特性**：8.0 有直方图统计、`EXPLAIN ANALYZE`（真实执行耗时）、CTE 递归层级控制、数据字典事务化（不再用 .frm 文件）。
- **面试话术**：升级收益主要是窗口函数省去复杂自连接、原子 DDL 降低变更风险、默认 utf8mb4 免去乱码坑；升级注意 SQL 模式更严格（ONLY_FULL_GROUP_BY 默认开）、保留字变化。

### 6. 有没有分库分表、读写分离、数据库深度调优的实战经验？

**参考答案：**

- **读写分离**：主库负责写、多个只读副本承担查询，通过 ProxySQL/中间件或应用层数据源路由实现；要注意主从延迟导致的"写完读不到"，关键读走主库或等待 GTID 追上。
- **分库分表**：垂直拆分按业务域分库（订单库、用户库）；水平拆分按分片键（如 user_id 取模或时间范围）分到多表，中间件可选 ShardingSphere/MyCat；难点在跨分片 JOIN、分布式 ID（雪花算法）和分页排序归并。
- **深度调优三板斧**：参数层——`innodb_buffer_pool_size` 给到物理内存 60%~70%、`innodb_flush_log_at_trx_commit` 与 `sync_binlog` 按安全等级权衡（双 1 最安全、性能场景可调 2/0）；结构层——索引与分表设计；SQL 层——慢查询治理闭环。
- **容量规划**：单表建议控制在千万级以内（经验值非硬性），提前评估数据增长率做归档和扩容预案。
- **如实回答策略**：没做过就说清楚在哪些层面有认知、做过哪些相邻优化（如慢查询治理、读写分离 demo），面试官更反感硬编经历被追问穿帮。

### 7. 定时任务三连表同步数据时 MySQL IO 爆红，怎么排查？

**参考答案：**

- **先确认现象**：`iostat -x 1` 看磁盘 `%util` 和 `await`；`iotop -o` 定位是 mysqld 进程在读还是写；`SHOW PROCESSLIST` / `SHOW ENGINE INNODB STATUS\G` 看当前在跑的 SQL 和 InnoDB 事务状态、脏页比例。
- **定位元凶 SQL**：慢日志 + `pt-query-digest` 找出同步任务的具体语句；三连表同步常见问题是**没走索引的全表 JOIN/全表扫描**，`EXPLAIN` 看 type 是否为 ALL、rows 是否几十万级。
- **典型病因一：批量写放大**。逐条 INSERT/UPDATE 每次都刷 redo 和 binlog，改成批量（500~1000 条一批）、`autocommit=0` 包事务提交。
- **典型病因二：大事务**。一次同步几十万行在一个事务里，undo 膨胀 + 刷盘风暴；拆成小事务分批提交，同步任务加限流（每批 sleep 几十毫秒）。
- **典型病因三：binlog/双一配置**。`sync_binlog=1` + `innodb_flush_log_at_trx_commit=1` 高频提交时 IO 压力大，确认业务安全等级后再评估调整。
- **止血与根治**：止血——把定时任务挪到业务低峰、降并发；根治——给 JOIN 条件补索引、同步改增量（按 update_time/binlog 消费而非全量扫表）、考虑读从库做数据源。

### 8. PostgreSQL 用过吗？了解 PG 物化视图吗？

**参考答案：**

- **PG 使用面**：语法与 MySQL 大同小异，但功能更强：原生 JSONB（可索引、可查询）、数组类型、CTE/窗口函数更早成熟、GIN/GiST/BRIN 多种索引类型、并行查询；Agent 项目里常用 PG + pgvector 做向量检索（`CREATE EXTENSION vector`，用 `<=>` 算余弦距离）。
- **与 MySQL 的体感差异**：PG 优化器更聪明（复杂 JOIN/子查询表现好）、事务 DDL（表结构变更可回滚）、MVCC 实现不同（PG 旧版本元组存表内靠 VACUUM 清理，MySQL 靠 undo）。
- **物化视图定义**：`CREATE MATERIALIZED VIEW mv AS SELECT ...`——把查询结果**物理存储**下来，普通视图只是保存 SQL 逻辑、每次查询重新执行，物化视图读的是预计算结果，查询快但数据有滞后。
- **刷新机制**：`REFRESH MATERIALIZED VIEW mv` 全量重算（默认锁读），`REFRESH MATERIALIZED VIEW CONCURRENTLY mv` 并发刷新不锁（要求视图上有唯一索引）；PG 原生不支持自动增量刷新，通常配合定时任务（pg_cron）或触发器。
- **适用场景**：报表/仪表盘的多表聚合（JOIN + GROUP BY 重计算）、跨库同步的只读快照、Agent 平台中统计类接口（如日活、token 消耗汇总），用秒级/分钟级刷新换查询 RT 从秒级降到毫秒级。
- **对比方案**：实时性要求高时用普通视图或汇总表 + 触发器；MySQL 没有物化视图，一般手工建汇总表 + 定时任务模拟。
