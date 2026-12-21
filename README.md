# ts-toolkit

轻量、可扩展、**Java 8+ 兼容**的任务调度与数据集成工具包，收敛为 **2 个清爽模块**：

| 模块 | 内容 | 用途 |
|---|---|---|
| **`ts-toolkit-core`**（约 69 KB，零强制外部依赖） | 调度核心与 6 大 SPI、JDBC（存储过程 / `DB2DB` / SQL 监控 / CSV 导出）、文件监控与 RFC4180 入库/归档、HTTP 与单次 Token 调度、本地脚本超时强杀与 SSH SPI、前置/后置钩子链 | 非 Spring 项目直接挂这 **1 个 JAR** |
| **`ts-toolkit-starter`**（Spring Boot 2.x / 3.x 自动装配） | `TsToolkitProperties`、`TsToolkitAutoConfiguration`、`spring.factories` + `AutoConfiguration.imports`、MySQL/Oracle 双库精简 7 表 DDL | Spring Boot 项目在 `pom.xml` **只写这 1 个依赖**（自动传递带出 `ts-toolkit-core`） |

## 核心可靠性设计

1. **告警隔离**：每个任务按自身 `TaskContext` 独立调用 `AlertNotifier`，绝不共享可变错误处理器。
2. **原子任务锁**：`TaskLock.tryLock(key, waitMillis)` 阻止并发重入，释放前校验线程持有权。
3. **有界前置检查与统一回调**：前置检查运行在有界线程池并支持超时取消；抢锁失败、超时、异常统一回调 `TaskCallback`。
4. **安全调用**：存储过程名白名单正则校验；回调参数安全合并；数据源配置 `toString()` 自动脱敏密码。
5. **单次 Token 获取与零重依赖核心**：HTTP / JDBC / 文件 / 脚本 / 钩子全部基于 JDK 8 标准库实现，重依赖均为 `optional`。

## 快速开始

```bash
mvn clean install -DskipTests
```

详细接入指南见 [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md)。

## 双库初始化脚本（可选）

- MySQL 8.0+：[schema-mysql.sql](./ts-toolkit-starter/src/main/resources/sql/schema-mysql.sql)
- Oracle 12c+/19c：[schema-oracle.sql](./ts-toolkit-starter/src/main/resources/sql/schema-oracle.sql)

## 许可证

Apache License 2.0，见 [LICENSE](./LICENSE)。
