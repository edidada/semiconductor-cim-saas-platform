# semiconductor-cim-saas-platform

半导体 CIM/MES 的 Java + 微服务 + SaaS 骨架工程，按 `README.txt` 的架构规划落地。当前阶段只包含 `platform/` 与 `manufacturing/` 两个 Maven 聚合模块下的 20 个可运行 Spring Boot 服务，其余目录为占位。

## 技术栈

| 项目 | 版本 |
| --- | --- |
| Java | 17（`README.txt` 推荐 21，本机仅有 JDK 17，`maven.compiler.release` 统一为 17，升级时改根 pom 一处即可） |
| Spring Boot | 3.3.4（`spring-boot-dependencies` BOM 统一管理） |
| Spring Cloud | 2023.0.5（`spring-cloud-dependencies` BOM，仅 gateway / config 使用；2023.0.0 会因 Boot 3.3 版本校验失败） |
| 日志 | Log4j2，Spring Boot 侧排除 `spring-boot-starter-logging` |
| 构建 | Maven 3.9+，根 pom 为聚合 + `dependencyManagement`，不使用 `spring-boot-starter-parent`；本地仓库复用 `~/.m2/settings.xml` 中的 `D:\develops\maven\mavenrepository` |

## 模块与端口

| 模块 | 端口 | 说明 |
| --- | --- | --- |
| `platform/api-gateway` | 8080 | Spring Cloud Gateway，按 `/api/<domain>/**` 静态路由到各服务（本机 8080 被 Apache httpd 占用时用 `SERVER_PORT=8090` 覆盖） |
| `platform/tenant-service` | 8101 | 租户、工厂、租户级配置 |
| `platform/iam-service` | 8102 | 身份认证与权限 |
| `platform/config-service` | 8103 | Spring Cloud Config Server（native profile） |
| `platform/workflow-service` | 8104 | Flowable 工作流承载 |
| `platform/audit-service` | 8105 | 审计日志 |
| `manufacturing/mes-service` | 8201 | 生产执行主流程 |
| `manufacturing/lot-service` | 8202 | Lot 生命周期 |
| `manufacturing/wafer-service` | 8203 | Wafer 管理 |
| `manufacturing/route-service` | 8204 | 工艺路线 |
| `manufacturing/dispatch-service` | 8205 | 实时派工（RTD） |
| `manufacturing/equipment-service` | 8206 | 设备主数据与状态 |
| `manufacturing/genealogy-service` | 8207 | 生产履历与谱系 |
| `manufacturing/rms-service` | 8208 | Recipe 管理 |
| `manufacturing/spc-service` | 8209 | 统计过程控制 |
| `manufacturing/fdc-service` | 8210 | 故障检测与分类 |
| `manufacturing/aps-service` | 8211 | 高级排程 |
| `manufacturing/wms-service` | 8212 | 仓储管理 |
| `manufacturing/qms-service` | 8213 | 质量管理 |
| `manufacturing/yms-service` | 8214 | 良率管理 |

每个服务都带 `spring-boot-starter-actuator` 与 `micrometer-registry-prometheus`，默认暴露 `health,info,metrics,prometheus`。

## 构建与运行

```powershell
# 全量构建（安装到本地仓库）
mvn -B -ntp install

# 只构建某个域
mvn -B -ntp -pl manufacturing/lot-service -am install

# 启动单个服务
mvn -B -ntp -pl manufacturing/lot-service spring-boot:run
# 或
java -jar manufacturing/lot-service/target/lot-service-1.0.0-SNAPSHOT.jar
```

健康检查：`http://localhost:<port>/actuator/health`

## 配置约定

- 所有可调参数走 `application.yml` 占位符，支持环境变量覆盖，例如 `SERVER_PORT`、`SPRING_PROFILES_ACTIVE`、`TENANT_SERVICE_URI`、`CONFIG_REPO_LOCATION`。
- 配置中心地址以 `platform/config-service` 的 `CONFIG_REPO_LOCATION` 指定，默认 `optional:file:./config-repo/`，缺失时不影响启动。
- 网关路由全部写在 `application.yml` 的 `spring.cloud.gateway.routes` 中，URI 支持按环境覆盖，不在代码中硬编码地址。

## 日志约定

每个服务使用 `src/main/resources/log4j2-spring.xml`：

- 控制台 + 按“日期 + 序号”滚动的 `logs/<service>-yyyy-MM-dd-i.log.gz`；
- 触发策略：每天滚动一次（`modulate`）+ 单文件 100 MB；
- 保留策略：最多 30 个归档，并删除 30 天前的归档；
- 日志目录、级别可通过 `-DLOG_PATH`、`-DLOG_LEVEL` 覆盖，pattern 中预留 `tenantId`、`traceId` 两个 MDC 字段。

## 目录占位

以下目录按 `README.txt` 规划预留，暂未实现，各自带 `README.md` 与空目录占位：

`edge/`、`data-platform/`、`legacy-migration/`、`frontend/`、`deployment/`、`tests/`、`docs/`

## 待办

- 引入 Nacos / Keycloak / PostgreSQL / Redis / Kafka 等依赖前，先在 `docs/adr/` 记录选型决策。
- 多租户隔离（Tenant ID + Schema）目前只有占位约定，尚未实现上下文传递与数据隔离。