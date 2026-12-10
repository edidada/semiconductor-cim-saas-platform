# README
传统使用 **C#/.NET 开发的 MES、CIM 系统，向 Java + 微服务 + SaaS + 云边协同架构迁移**，是制造业工业软件现代化的一条技术路线，尤其适用于半导体、光伏、锂电池、汽车制造和电子制造行业。

不过，需要区分三类工业界案例：

- **完全重构**：将原有 C#/.NET MES 业务代码迁移至 Java 技术体系。
- **渐进式改造**：保留 C# 设备通信、工厂执行模块，将生产管理、调度、质量管理等业务迁移至 Java 微服务。
- **平台替换**：使用新一代云原生 MES/MOM 平台替代传统 MES，实现集团级、多工厂、多租户管理。

第三类公开案例相对较多，而第一类涉及企业内部源代码和技术选型，公开披露相对较少，不能简单将所有云 MES 项目都认定为 C# 转 Java 的成功案例。

# **一、工业界真实成功案例**

| 企业                 | 原有系统        | 改造方向                        | 与需求匹配度 |
| ------------------ | ----------- | --------------------------- | ------ |
| Howdens Joinery    | 自研 .NET MES | SAP 云 MES                   | 很高     |
| MasterControl      | 传统单体 MES    | Java + React + 云原生微服务       | 很高     |
| Siemens Gamesa     | 传统 MES      | 云原生 MES，全球16家工厂             | 高      |
| Siemens Energy     | 多工厂异构 MES   | 集团统一云 MES                   | 高      |
| Schneider Electric | 传统 MES/MOM  | 多工厂逐步云化                     | 高      |
| SeAH Group         | 15年历史的 MES  | Web 化、低代码平台                 | 中      |
| 美国某汽车一级供应商         | 传统 MES      | DDD + 微服务 + AWS EKS，保留 .NET | 中      |

## **1. Howdens Joinery：传统 .NET MES 向云 MES 迁移**

[Why Howdens | Buying From Us | Help & Advice | Howdens](https://images.openai.com/static-rsc-4/KHu80pWVMQbBYobB1uzd2vVsG_RdyqRGY4elw4DzLFUbm4VRtg03lWAKIxjiUo3le4NuolbeP3MzYkmhiT0nCm0PcjL5p-S-Yh6o6CW5TZChzrsbqg1P8MhnnWBvAI0baDRbtk7zEdp3jGLG8qGWDfkhR4-DYGE4QFqvzD77jsk?purpose=inline)

**Howdens Joinery**

英国 · 家居制造业

原有自研 .NET MES 被云端制造执行系统替换。

**改造前：**

- 使用超过十年的自研 .NET MES。
- 传统库存式生产模式（Make-to-Stock）。
- 无法很好地支持按订单生产（Make-to-Order）。
- 系统集成能力不足。
- 业务涉及5家工厂及800多个经营网点。

**改造后：**

- 引入 SAP Digital Manufacturing Cloud。
- 实现 MES 与 SAP ERP 集成。
- 实现实时产品追溯。
- 实现生产设备联网。
- 支持按订单进行生产。
- 通过 PoC 验证后逐步推广。

这是与传统 C#/.NET MES 云化改造需求非常接近的真实案例，但没有公开证明新系统全部采用 Java 编写。

[image](https://www.google.com/s2/favicons?domain=https://indx.com\&sz=32)

indx.com



案例来源：[Howdens MES Modernization](https://indx.com/sap-me-mii-to-sap-dm?utm_source=chatgpt.com)

## **2. MasterControl：传统 MES 重构为 Java 云原生平台**

[MasterControl | SeerPharma](https://images.openai.com/static-rsc-4/67AOQurPYWYWLB1I8t_dwDhuoAuktZk_EX7D1VumoyEy4Dzi6LwV-o4CZwsnNbk8W84FOIv9H4wtRdEQDs-LyEEFxdQ1uS7tfZI5wb0sOQQhY_aLt1I-jsQBSqm1p2jGeDvshqT0-hdU0MeyCEs-WEHxB0zrUuYJskIGOzTPIY0?purpose=inline)

**MasterControl**

美国 · 制药、医疗器械工业软件

与 Java SaaS MES 技术路线最接近的案例。

| 技术维度 | 改造前      | 改造后      |
| ---- | -------- | -------- |
| 软件架构 | 高耦合单体    | 分布式微服务   |
| 后端   | 传统 MES   | Java     |
| 前端   | 老旧 UI    | React    |
| 数据模型 | 传统数据模型   | 重新设计     |
| 部署架构 | 遗留平台     | 云原生平台    |
| 历史数据 | CMX 系统   | 迁移至新平台   |
| 合规性  | 原有监管合规体系 | 保留并适配新架构 |

实施内容包括核心 MES 模块重写、数据库模型重构、历史生产数据迁移、性能优化以及监管合规验证。

公开资料明确披露了 Java 和 React 技术选型，但未明确披露旧系统是否为 C#，以及具体的多租户隔离实现。

[image](https://www.google.com/s2/favicons?domain=https://www.vendry.io\&sz=32)

Vendry



案例来源：[MasterControl Legacy MES Transformation](https://www.vendry.io/case-study/transforming-mastercontrols-legacy-mes-into-a-cloud-native-manufacturing-platform-306528?utm_source=chatgpt.com)

## **3. Siemens Gamesa：全球16家工厂 MES 云化**

[Krachtigste windturbine van Europa kan wedijveren met reuzen uit China - Change Inc.](https://images.openai.com/static-rsc-4/Ha5VOJk8gEnOU6iEY90Ue2rjSu6fL_knVesOzZcyTJkOYIX3M2O0WZ_zGlNiI68YOv1juNApGN8O1tjVM_xqE28p4-4J0CvLVemu64AchkXmZI2JbTQE9lV7ee5WZPs0ZAUsCPy0YjLjM3LoYXOWgQp6ikNZI7YloCekM15LwI0?purpose=inline)

**Siemens Gamesa**

风力发电设备制造

集团级 MES 标准化及全球工厂推广案例。

全球推广工厂

# **16 家**

目标架构

# **Cloud MES**

通过统一制造业务模板，替换遗留 MES，实现 ERP 集成、生产流程同步、制造过程追溯及全球工厂推广。

[image](https://www.google.com/s2/favicons?domain=https://www.sap.com\&sz=32)

SAP



案例来源：[SAP 官方成功案例](https://www.sap.com/videos/siemens-gamesas-success-story-1237430?utm_source=chatgpt.com)

## **4. Siemens Energy：集团 ONE-MES 项目**

[”Sverige behöver fler gasturbiner i elsystemet”](https://images.openai.com/static-rsc-4/h1egVlqdTxCND--5xtrE8v2O2Ud8tIhdRTfxb8wlrUNOTMQGdWiQPyCzBD4OrLd_h9Nb_AB2blqD4stn_zNmd9IP7QXOZ1skXUiSJilu560Pf_06FLlICe-waE3HYXq1vWyskUnu9R8p2FG3ICwyzCDyrOFmiNVrrS_VIT3m528?purpose=inline)

**Siemens Energy**

能源装备制造

集团级异构 MES 整合项目。

集团面临80多家生产工厂的信息系统标准化问题，启动 ONE-MES 项目。

其技术路线为统一云 MES、建立可配置的全球业务模板、适配不同工厂业务需求，并在墨西哥 Querétaro 旗舰工厂成功实施。

注意，80多家是集团面临标准化的工厂规模，并非已经全部完成迁移的数量。

[image](https://www.google.com/s2/favicons?domain=https://us.io-group.com\&sz=32)

io



案例来源：[Siemens Energy ONE-MES](https://us.io-group.com/who-trusts-in-us/our-clients/siemens-energy?utm_source=chatgpt.com)

## **5. Schneider Electric：MES/MOM 渐进式云化**

[World Economic Forum recognizes Schneider Electric](https://images.openai.com/static-rsc-4/mEQy4ZzTxOAfuhUdeGYH23ThMUXcIluGQCaBCUmpP9WKcbD0ZjQSR63-y_B5_-aVKU4d2pGOk6NGs-ciNvN21iP7JtvHyXt66tTiv8EQGqwuX19k_k1jXgRcAkHQ7XWj6YuCbhfguhxfvIbFwRvYSXcOpWyEn8s_hxpf3Qn6zdI?purpose=inline)

**Schneider Electric**

法国 · 电气设备制造

已有成熟 MES 不推倒重来，逐步向云端迁移。

自2010年起使用 iTAC MES/MOM，涉及生产追溯、质量控制、生产防错等业务。

公开案例涉及10个生产环境、14家工厂，分布于欧洲、北美及亚洲，逐步实施云端迁移，其中印度尼西亚 Batam 工厂于2024年5月完成相关迁移。

[image](https://www.google.com/s2/favicons?domain=https://www.itacsoftware.com\&sz=32)

itacsoftware.com



案例来源：[Schneider Electric MES/MOM 云化案例 PDF](https://www.itacsoftware.com/fileadmin/itac.de/06_Media/MES_Know-how/01_Case_Studies/Schneider_Electric/itac-case-study-schneider-electric-en.pdf?utm_source=chatgpt.com)

# **二、传统 C# CIM 与 Java SaaS CIM 架构对比**

以下是面向半导体制造场景的参考设计，并非上述某一家企业的内部架构。

### **第一代：传统 C# CIM 架构**

### **第二代：Java SaaS + 云边协同 CIM**

集团统一管理，工厂本地执行；避免云端网络故障直接导致生产线停产。

# **三、半导体 CIM 系统哪些应该用 Java 重构？**

| 系统   | 主要功能           | 改造建议              |
| ---- | -------------- | ----------------- |
| MES  | Lot、Wafer、生产执行 | Java + 工厂本地执行     |
| EAP  | 设备自动化控制        | 保留 C#，部署于工厂       |
| RMS  | Recipe 配方管理    | Java + 本地配方缓存     |
| SPC  | 统计过程控制         | Java + 本地实时判定     |
| FDC  | 故障检测与分类        | Java/Flink + 边缘计算 |
| RTD  | 实时生产派工         | Java，优先工厂本地部署     |
| APS  | 高级计划与排程        | Java + 优化求解引擎     |
| AMHS | 自动物料搬运         | 保留本地控制系统          |
| WMS  | 仓储管理           | Java 微服务          |
| QMS  | 质量管理           | Java SaaS         |
| EMS  | 设备维护管理         | Java SaaS         |
| YMS  | 良率管理           | Java + OLAP       |
| MDM  | 主数据管理          | Java SaaS         |
| BI   | 生产经营报表         | Java + OLAP       |
| IAM  | 身份及权限管理        | 集团 SaaS 平台        |
| BPM  | 业务流程管理         | Java 工作流引擎        |

**不建议把所有 C# 代码都重写成 Java。** 已经稳定运行的设备驱动、SECS/GEM 通信、PLC 控制、设备厂商 SDK 等模块，保留原有技术体系通常更稳妥。

# **四、工业级 Java SaaS CIM 技术选型**

| 技术层       | 推荐技术                             |
| --------- | -------------------------------- |
| Java 运行环境 | Java 21 LTS                      |
| 微服务框架     | Spring Boot、Spring Cloud         |
| 前端        | Vue 3 / React + TypeScript       |
| API 网关    | Spring Cloud Gateway / APISIX    |
| 服务治理      | Kubernetes、Nacos                 |
| 多租户       | Tenant ID + Schema/Database 隔离   |
| 身份认证      | Keycloak、OAuth 2.0、OIDC          |
| 事务数据库     | PostgreSQL / Oracle              |
| 缓存        | Redis                            |
| 消息中间件     | Kafka                            |
| 数据同步      | Debezium / Flink CDC             |
| 实时计算      | Flink                            |
| 分析数据库     | StarRocks / ClickHouse           |
| 工作流       | Flowable                         |
| 规则引擎      | Drools                           |
| 分布式事务     | 本地事务 + Outbox + Saga             |
| 设备接入      | C# Worker Service / Java Adapter |
| 设备协议      | SECS-II、HSMS、GEM、OPC UA          |
| 容器编排      | Kubernetes / K3s                 |
| 可观测性      | OpenTelemetry、Prometheus、Grafana |

# **五、C# MES 向 Java SaaS 的迁移路线**

AWS 在2021年专门发布过一篇传统 MES 向事件驱动微服务迁移的技术文章，推荐按照业务能力逐步拆分，采用绞杀者模式（Strangler Fig Pattern），而不是一次性替换整个生产系统。

[image](https://www.google.com/s2/favicons?domain=https://aws.amazon.com\&sz=32)

AWS for Industries



参考：[Refactor Legacy Manufacturing Execution Systems into Event-Driven Microservices](https://aws.amazon.com/blogs/industries/refactor-legacy-manufacturing-execution-systems-into-event-driven-microservices/?utm_source=chatgpt.com)

**01**

**遗留系统梳理**

1–3个月

分析 C# 源码、数据库、存储过程、设备 DLL、业务状态机。

**02**

**建立 Java SaaS 基础平台**

2–4个月

租户、工厂、权限、配置中心、网关、日志、审计。

**03**

**外围业务迁移**

3–6个月

优先迁移报表、主数据、质量、仓储及设备维护。

**04**

**核心 MES 重构**

6–12个月

Lot、Wafer、Track-In、Track-Out、Hold、Release、Split、Merge。

**05**

**新旧系统并行验证**

3–6个月

CDC 同步、影子计算、生产履历比对、状态一致性校验。

**06**

**单产线试点与多工厂推广**

6–12个月

分批切换、故障演练、回滚验证、集团模板推广。

以上周期为参考估算，各阶段可以并行，并非公开案例的实际交付周期。

# **六、Java SaaS CIM 工业级 GitHub 项目规划**

结合你之前规划的半导体 Mini-CIM 项目，可以将它进一步升级为完整的工业软件现代化项目。

**Repository：**`semiconductor-cim-saas-platform`

```
semiconductor-cim-saas-platform/
├── platform/
│   ├── tenant-service/
│   ├── iam-service/
│   ├── api-gateway/
│   ├── config-service/
│   ├── workflow-service/
│   └── audit-service/
│
├── manufacturing/
│   ├── mes-service/
│   ├── lot-service/
│   ├── wafer-service/
│   ├── route-service/
│   ├── dispatch-service/
│   ├── equipment-service/
│   ├── genealogy-service/
│   ├── rms-service/
│   ├── spc-service/
│   ├── fdc-service/
│   ├── aps-service/
│   ├── wms-service/
│   ├── qms-service/
│   └── yms-service/
│
├── edge/
│   ├── eap-dotnet/
│   ├── secs-gem-adapter/
│   ├── opcua-adapter/
│   ├── local-mes-runtime/
│   ├── equipment-simulator/
│   └── offline-sync-agent/
│
├── data-platform/
│   ├── cdc-pipeline/
│   ├── flink-jobs/
│   ├── event-schema/
│   ├── data-reconciliation/
│   └── olap-reporting/
│
├── legacy-migration/
│   ├── legacy-dotnet-mes/
│   ├── legacy-api-adapter/
│   ├── anti-corruption-layer/
│   ├── database-migration/
│   ├── shadow-execution/
│   ├── consistency-checker/
│   └── rollback-tools/
│
├── frontend/
│   ├── saas-admin/
│   ├── factory-console/
│   ├── operator-terminal/
│   └── production-dashboard/
│
├── deployment/
│   ├── docker-compose/
│   ├── kubernetes/
│   ├── helm/
│   └── edge-k3s/
│
├── tests/
│   ├── integration-test/
│   ├── performance-test/
│   ├── tenant-isolation-test/
│   ├── disaster-recovery-test/
│   └── migration-test/
│
└── docs/
    ├── architecture/
    ├── domain-design/
    ├── database-design/
    ├── api-design/
    ├── migration-design/
    ├── consistency-design/
    ├── multi-tenancy/
    ├── disaster-recovery/
    └── adr/
```

# **七、工业级改造验收指标**

以下为建议设计目标，而非上述企业已实现的实测数据。

| 指标            | 建议目标           |
| ------------- | -------------- |
| 核心 MES 可用性    | 99.99%         |
| 核心生产事务 P99    | ≤100ms，本地执行    |
| 生产履历完整性       | 100%           |
| 已确认核心生产事务 RPO | 0，限定设计故障范围     |
| 核心服务 RTO      | ≤5分钟           |
| 重复消息          | 幂等处理，不产生重复业务结果 |
| 租户数据泄漏        | 0              |
| 云端断网          | 工厂核心生产业务可继续执行  |
| 新旧系统迁移        | 支持数据对账、分批切换及回滚 |
| 工厂部署          | 标准化模板、自动化部署    |
| 版本升级          | 支持滚动升级及灰度发布    |

# **八、值得重点研究的工业软件厂商**

| 厂商                     | 产品                         | 研究方向              |
| ---------------------- | -------------------------- | ----------------- |
| IBM                    | SiView                     | 半导体晶圆制造 MES       |
| Applied Materials      | FAB300                     | 晶圆厂 CIM、MES       |
| Siemens                | Opcenter                   | 半导体及离散制造 MOM      |
| Critical Manufacturing | Critical Manufacturing MES | 新一代 MES、半导体制造     |
| SAP                    | Digital Manufacturing      | 云 MES、ERP 集成      |
| iTAC                   | iTAC.MOM.Suite             | 多工厂 MES/MOM 云化    |
| Rockwell Automation    | Plex                       | SaaS MES          |
| MasterControl          | Manufacturing Excellence   | Java 云原生 MES 改造参考 |

**综合来看，最值得研究的是三个案例的组合：**

- Howdens：研究如何淘汰传统 .NET MES。
- MasterControl：研究如何使用 Java 重构传统 MES。
- Schneider Electric：研究如何将成熟的工业软件逐步迁移至云端。

目前查到的公开资料中，尚没有一个案例能够同时完整证实 **半导体 CIM + 原 C# 源码 + Java 全量重构 + 多租户 SaaS + 正式生产上线** 这五项条件。

对于半导体工业软件架构师而言，真正具有技术含量的并不是单纯的 C# 转 Java，而是在不停产的约束下，完成业务领域重构、数据一致性保障、多工厂标准化、云边协同以及遗留系统的平滑迁移。