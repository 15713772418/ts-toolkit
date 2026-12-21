# ts-toolkit 零改动接入指南（`1.0.0-SNAPSHOT`）

> 适用范围：任意 **Java 8+** 项目，以及 **Spring Boot 2.1 ~ 2.7 / 3.x** 项目。  
> 结构已收敛为 **2 个模块**：`ts-toolkit-core`（全部功能本体，单包 ~69 KB） + `ts-toolkit-starter`（Spring Boot 自动装配薄壳）。

---

## 一、分发包结构

```text
ts-toolkit-release/
├─ jars/
│  └─ ts-toolkit-core-1.0.0-SNAPSHOT.jar     # 全功能单包（纯 JDK 8，零强制依赖）
├─ sql/
│  ├─ schema-mysql.sql                       # MySQL 8.0+ 精简 7 表 DDL
│  └─ schema-oracle.sql                      # Oracle 12c+/19c 精简 7 表 DDL
├─ ts-toolkit-source-1.0.0-SNAPSHOT.zip      # 完整 2 模块源码包（含 starter、测试、文档、LICENSE）
├─ INTEGRATION_GUIDE.md                      # 本文档
└─ SHA256SUMS.txt                            # 产物 SHA256 校验清单
```

> **构建说明**：`ts-toolkit-core-1.0.0-SNAPSHOT.jar` 已由 `javac --release 8` + `jar` 直接构建并通过全部 28 项冒烟测试；`ts-toolkit-starter` 源码同时支持 Boot 2.x `spring.factories` 与 Boot 3.x `AutoConfiguration.imports`，在有 Maven 的构建机解压源码包执行 `mvn clean install -DskipTests` 即可一键安装两个模块。

---

## 二、2 种极简接入方式（工具包本身零修改）

### 方式 1：Spring Boot 项目（`pom.xml` 只写 1 个依赖）

```xml
<dependency>
    <groupId>io.github.15713772418</groupId>
    <artifactId>ts-toolkit-starter</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
<!-- 按需引入连接池与数据库驱动 -->
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>3.4.5</version>
</dependency>
```

可选配置（`application.yml`，均有默认值）：

```yaml
ts:
  toolkit:
    enabled: true
    scheduler-threads: 4
    precheck-threads: 2
```

默认自动注册的 Bean（均支持宿主项目声明同类型 `@Bean` 无缝覆盖）：
`TaskLock`、`AlertNotifier`、`TaskCallback`、`WorkCalendar`、`AuthProvider`、`TaskSchedulerEngine`、`DataSourceRegistry`、`HttpClientExecutor`、`ApiTaskExecutor`、`LocalScriptExecutor`。

### 方式 2：普通 Java / 离线项目（直接挂 1 个 JAR）

将 `jars/ts-toolkit-core-1.0.0-SNAPSHOT.jar` 放入项目 `lib/` 或 classpath 即可使用：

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

// 3. 文件监控 / RFC4180 分批入库 / 归档
new FileExistExecutor().check(dir, "DATA_${yyyyMMdd}.csv", LocalDate.now(), true, ComparisonOperator.EQUAL, 1);

// 4. 带 Token 的 HTTP 调度（仅获取一次 Token）
new ApiTaskExecutor().invokeWithBasicAuthToken(tokenUrl, user, pass, "X-Auth-Token", null, "GET", dataUrl, null, query, null);

// 5. 本地脚本执行（超时强杀 + 并发读取 stdout/stderr）
new LocalScriptExecutor().execute(Arrays.asList("sh", "/opt/job.sh"), null, 60_000L, StandardCharsets.UTF_8);
```

---

## 三、按需扩展 SPI（不改工具包源码）

在宿主项目任意 `@Configuration` 中声明对应 `@Bean` 即可自动覆盖默认实现（集群 `TaskLock`、企业 `AlertNotifier`、自定义节假日 `WorkCalendar`、`HikariCP` 版 `DataSourceRegistry`）。

---

## 四、持久化表结构（可选）

- MySQL 8.0+：[schema-mysql.sql](./sql/schema-mysql.sql)
- Oracle 12c+/19c：[schema-oracle.sql](./sql/schema-oracle.sql)

> 安全提醒：`PASSWORD_ENC` 字段须配合加密组件存储，禁止明文入库。
