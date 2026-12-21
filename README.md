# ts-toolkit

轻量、可扩展、**Java 8+ 兼容**的任务调度与数据集成工具包。核心模块零强制外部依赖，可通过 SPI 扩展并支持 **Spring Boot 2.x / 3.x** 自动装配。

## 模块结构（7 个模块）

| 模块 | 核心内容 | 依赖特性 |
|---|---|---|
| `ts-core` | 6 大 SPI（`AlertNotifier`/`WorkCalendar`/`TaskLock`/`TaskCallback`/`AuthProvider`/`TaskExecutor`）、数据模型、`LocalTaskLock`、`TaskRunner`、`TaskSchedulerEngine` | 零强制外部依赖 |
| `ts-conn-jdbc` | `DataSourceSpec`/`DataSourceRegistry`、`PackageExecutor`、`Db2DbExecutor`、`SqlMonitorExecutor` + `ComparisonOperator`、`JdbcExportExecutor` | 驱动 / HikariCP 全 `optional` |
| `ts-conn-file` | `FileExistExecutor`（日期占位符/通配符/空文件拦截）、`DelimitedFile2DbExecutor`（RFC4180 + 分批事务入库）、`FileArchiveExecutor` | POI / DBF / 7z 全 `optional` |
| `ts-conn-http` | `HttpRequestSpec`、`HttpClientExecutor`（JDK `HttpURLConnection`）、`ApiTaskExecutor`（单次获取 Token） | 零强制外部依赖 |
| `ts-conn-script` | `SshCommandRunner` SPI、`LocalScriptExecutor`（超时强杀 + 并发读取 stdout/stderr） | 零强制外部依赖 |
| `ts-hooks` | `PrecheckHook`/`PostHook`/`HookChain`（仅重试未通过项）、`BuiltinHooks`（HTTP 探针/Webhook + KV/消息发布 SPI） | 仅依赖 `ts-core` + `ts-conn-http` |
| `ts-spring-boot-starter` | `TsToolkitProperties`、`TsToolkitAutoConfiguration`、Boot 2.x `spring.factories` + Boot 3.x `AutoConfiguration.imports`、MySQL/Oracle DDL | Boot starter `optional` |

## 核心可靠性设计

1. **告警隔离**：每个任务按自身 `TaskContext` 独立调用 `AlertNotifier`，绝不共享可变错误处理器。
2. **原子任务锁**：通过 `TaskLock.tryLock(key, waitMillis)` 阻止并发重入，释放前校验线程持有权。
3. **有界前置检查与统一回调**：前置检查运行在有界线程池并支持超时取消；抢锁失败、超时、异常均统一触发 `TaskCallback`。
4. **安全调用**：存储过程名白名单正则校验；回调参数安全合并；数据源配置 `toString()` 自动脱敏密码。
5. **零重依赖核心**：无强制 JSON/HTTP/Excel/缓存/MQ 绑定，按需插件化接入。

## 快速构建

```bash
mvn clean install -DskipTests
```

详细接入方式（零代码配置、JAR 直连、SPI 覆盖、双库建表）请参见 [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md)。

## 双库初始化脚本

- MySQL 8.0+：[schema-mysql.sql](./ts-spring-boot-starter/src/main/resources/sql/schema-mysql.sql)
- Oracle 12c+/19c：[schema-oracle.sql](./ts-spring-boot-starter/src/main/resources/sql/schema-oracle.sql)

## 许可证

Apache License 2.0，见 [LICENSE](./LICENSE)。发布前请将 `LICENSE` 中的版权归属占位符替换为实际所有者，并按需修改 `pom.xml` 的 `groupId`。
