# ts-toolkit 零改动接入指南（`1.0.0-SNAPSHOT`）

> 适用范围：任意 **Java 8+** 项目，以及 **Spring Boot 2.1 ~ 2.7 / 3.x** 项目。  
> 核心原则：**工具包本身代码零修改**，项目差异通过配置项、可选依赖和 SPI Bean 注入完成。

---

## 一、接入边界说明

| 接入场景 | 是否需改 `ts-toolkit` 源码 | 宿主项目需要做什么 |
|---|---|---|
| 纯 JDK 工具调用（存储过程 / `DB2DB` / SQL 监控 / CSV 导出 / 文件检查与入库 / HTTP+Token / 本地脚本） | 否 | 引入单模块 JAR 或 `ts-toolkit-all` 直接调用 |
| Spring Boot 内嵌默认调度引擎（单机锁 + 周末工作日历 + 无告警） | 否 | 引入 `ts-spring-boot-starter` + 在 `application.yml` 配 `ts.toolkit.*` |
| 接入外部数据库（Oracle / MySQL / SQL Server / PostgreSQL） | 否 | 宿主项目按需引入对应 JDBC 驱动与连接池（如 HikariCP） |
| 接入集群锁 / 告警通道 / 统一认证 / 节假日表 / MQ / KV 钩子 | 否 | 宿主项目新增 `@Bean` 实现对应 SPI 接口即可自动覆盖默认实现 |

---

## 二、分发包结构

```text
ts-toolkit-release/
├─ jars/
│  ├─ ts-core-1.0.0-SNAPSHOT.jar           # 纯核心引擎（零外部依赖）
│  ├─ ts-conn-jdbc-1.0.0-SNAPSHOT.jar      # 存储过程 / DB2DB / SQL 监控 / CSV 导出
│  ├─ ts-conn-file-1.0.0-SNAPSHOT.jar      # 文件监控 / RFC4180 入库 / 归档
│  ├─ ts-conn-http-1.0.0-SNAPSHOT.jar      # HTTP 与单次 Token 接口调用
│  ├─ ts-conn-script-1.0.0-SNAPSHOT.jar    # 本地脚本超时执行与 SSH SPI
│  ├─ ts-hooks-1.0.0-SNAPSHOT.jar          # 前置/后置钩子链与内置钩子
│  └─ ts-toolkit-all-1.0.0-SNAPSHOT.jar    # 上述 6 模块合并单包（不含 Starter）
├─ sql/
│  ├─ schema-mysql.sql                     # MySQL 8.0+ 精简 7 表 DDL
│  └─ schema-oracle.sql                    # Oracle 12c+/19c 精简 7 表 DDL
├─ ts-toolkit-source-1.0.0-SNAPSHOT.zip    # 完整独立源码包（含全部 7 个模块、POM、测试、LICENSE、.gitignore）
├─ INTEGRATION_GUIDE.md                    # 本文档
└─ SHA256SUMS.txt                          # 产物 SHA256 校验清单
```

> **构建说明**：`jars/` 内 6 个纯 JDK 模块 JAR 与 `ts-toolkit-all` 由 `javac --release 8` + `jar` 构建并验证；`ts-spring-boot-starter`（兼容 Boot 2.x `spring.factories` 与 Boot 3.x `AutoConfiguration.imports`）已包含在源码包中，请在 Maven 构建机执行 `mvn clean install -DskipTests` 生成并安装全部 7 个模块。

---

## 三、3 种接入方式

### 方式 1：安装到 Maven 本地仓 / 私服（推荐）

解压 `ts-toolkit-source-1.0.0-SNAPSHOT.zip`，执行：

```bash
# 安装全部 7 个模块到本地仓库（配置 distributionManagement 后可用 mvn deploy 发布到私服）
mvn clean install -DskipTests
```

若仅需先引入纯 JDK 合并包：

```bash
mvn install:install-file \
  -Dfile=jars/ts-toolkit-all-1.0.0-SNAPSHOT.jar \
  -DgroupId=io.github.ts-toolkit \
  -DartifactId=ts-toolkit-all \
  -Dversion=1.0.0-SNAPSHOT \
  -Dpackaging=jar
```

### 方式 2：Spring Boot 一键接入（零 Java 代码改动）

1. 在宿主项目 `pom.xml` 引入 Starter 与所需驱动：

```xml
<dependency>
    <groupId>io.github.ts-toolkit</groupId>
    <artifactId>ts-spring-boot-starter</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
<!-- 按需引入连接池与数据库驱动 -->
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>3.4.5</version>
</dependency>
```

2. 在 `application.yml` 中配置（可选，均有默认值）：

```yaml
ts:
  toolkit:
    enabled: true           # 一键开关自动装配
    scheduler-threads: 4    # 调度线程池大小
    precheck-threads: 2     # 前置检查有界线程池大小
```

3. 自动装配默认注册的 Bean（均支持 `@ConditionalOnMissingBean` 覆盖）：
   - `TaskLock` → `LocalTaskLock`
   - `AlertNotifier` → `AlertNotifier.noop()`
   - `TaskCallback` → `TaskCallback.noop()`
   - `WorkCalendar` → `WorkCalendar.weekdaysOnly()`
   - `AuthProvider` → `AuthProvider.system()`
   - `TaskSchedulerEngine` / `DataSourceRegistry`（应用关闭自动 `close()`）
   - `HttpClientExecutor` / `ApiTaskExecutor` / `LocalScriptExecutor`

### 方式 3：非 Spring / 离线项目直挂 JAR

将 `jars/ts-toolkit-all-1.0.0-SNAPSHOT.jar` 放入项目 `lib/` 或 classpath 即可调用：

```java
// 1. 安全调用存储过程
PackageExecutor pack = new PackageExecutor(dataSource);
TaskResult<Map<String, Object>> r = pack.execute(
        "APP_SCHEMA.DEMO_PKG.PROC_MAIN",
        Arrays.asList(
                PackageParam.in("P_DATE", "2026-12-21"),
                PackageParam.out("P_O_SUCCEED", Types.VARCHAR)),
        "P_O_SUCCEED", "0");

// 2. 跨库批量同步（默认 batchSize=5000，单事务提交/异常回滚）
new Db2DbExecutor(srcDs, tgtDs, 5000).sync(selectSql, insertSql, preDeleteSql);

// 3. 文件监控（拦截空文件 + 日期占位符）
new FileExistExecutor().check(dir, "DATA_${yyyyMMdd}.csv", LocalDate.now(), true, ComparisonOperator.EQUAL, 1);

// 4. 带 Token 的 HTTP 调度（单次获取 Token）
new ApiTaskExecutor().invokeWithBasicAuthToken(tokenUrl, user, pass, "X-Auth-Token", null, "GET", dataUrl, null, query, null);

// 5. 本地脚本执行（超时强杀 + 并发读取 stdout/stderr）
new LocalScriptExecutor().execute(Arrays.asList("sh", "/opt/job.sh"), null, 60_000L, StandardCharsets.UTF_8);
```

---

## 四、按需覆盖 SPI（不改工具包源码）

```java
@Configuration
public class CustomTsConfig {

    // 集群环境替换为分布式锁（原子 tryLock，切勿先 isLocked 再 lock）
    @Bean
    public TaskLock clusterTaskLock(RedissonClient redisson) {
        return new TaskLock() {
            @Override
            public boolean tryLock(String key, long waitMillis) throws InterruptedException {
                return redisson.getLock("ts:lock:" + key).tryLock(waitMillis, TimeUnit.MILLISECONDS);
            }
            @Override
            public void unlock(String key) {
                RLock lock = redisson.getLock("ts:lock:" + key);
                if (lock.isHeldByCurrentThread()) lock.unlock();
            }
        };
    }

    // 接入邮件 / 短信 / IM 告警
    @Bean
    public AlertNotifier customAlertNotifier(MailSender mail) {
        return (ctx, err) -> mail.send(ctx.getAlertMetadata().get("owner"), ctx.getJobName() + " 失败", err.getMessage());
    }

    // 生产环境注入 HikariCP 连接池工厂
    @Bean(destroyMethod = "close")
    public DataSourceRegistry pooledRegistry() {
        return new DataSourceRegistry(spec -> {
            HikariConfig cfg = new HikariConfig();
            cfg.setPoolName(spec.getId());
            cfg.setJdbcUrl(spec.getJdbcUrl());
            cfg.setUsername(spec.getUsername());
            cfg.setPassword(spec.getPassword());
            cfg.setDriverClassName(spec.getDriverClassName());
            cfg.setMaximumPoolSize(20);
            return new HikariDataSource(cfg);
        });
    }
}
```

---

## 五、持久化调度表（可选）

纯工具调用无需建表；若需持久化任务定义、参数快照、执行明细与钩子关系，按数据库类型执行对应脚本：
- MySQL 8.0+：[schema-mysql.sql](./sql/schema-mysql.sql)
- Oracle 12c+/19c：[schema-oracle.sql](./sql/schema-oracle.sql)

> **安全提醒**：`PASSWORD_ENC` 字段须配合宿主项目加密组件存储，禁止明文入库。

---

## 六、校验与发布建议

- 校验完整性：`SHA256SUMS.txt`（Windows PowerShell：`Get-FileHash <文件> -Algorithm SHA256`）。
- 正式发布前建议：替换 `pom.xml` 中 `groupId`（`io.github.ts-toolkit`）及 `LICENSE` 中的版权归属占位符，并将 `1.0.0-SNAPSHOT` 升级为稳定版本（如 `1.0.0`）。
- Git 仓库勿直接提交 `jars/` 与 `.zip` 大文件，建议走 Release 或制品库分发。
