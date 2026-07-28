# DDD Frame Archetype Lite

面向 Spring Boot 的轻量 DDD（领域驱动设计）项目骨架。它提供清晰的模块边界和最小化的基础设施示例，适合从单体服务开始实践领域建模。

## 适用场景

- 需要按领域、接口适配和基础设施职责拆分 Spring Boot 服务。
- 希望从可编译的最小骨架逐步接入数据库、缓存和消息能力。
- 需要通过 Maven Archetype 快速生成一致的工程结构。

## 模块说明

| 模块 | 职责 |
| --- | --- |
| `ddd-frame-archetype-lite-app` | Spring Boot 启动、配置与应用装配。 |
| `ddd-frame-archetype-lite-domain` | 聚合、实体、值对象、领域服务与仓储接口。 |
| `ddd-frame-archetype-lite-trigger` | HTTP、任务、消息等入站适配器。 |
| `ddd-frame-archetype-lite-infrastructure` | 持久化、缓存、外部系统等出站实现。 |
| `ddd-frame-archetype-lite-types` | 跨模块共享的异常、枚举和基础类型。 |
| `ddd-frame-archetype-lite-api` | 对外服务契约和传输对象。 |
| `scaffold-lite` | 生成同类项目的 Maven Archetype 模板。 |

## 快速开始

需要 JDK 8+ 与 Maven 3.8+。

```bash
mvn clean verify
mvn -pl ddd-frame-archetype-lite-app -am spring-boot:run
```

默认配置位于 `ddd-frame-archetype-lite-app/src/main/resources`。运行前请按实际环境调整数据库、缓存和消息中间件连接参数。

## 使用原则

领域层不依赖 Web、数据库或消息客户端；入站请求在 `trigger` 层转换为应用/领域调用；外部技术细节收敛在 `infrastructure` 层。这样可在不影响核心业务模型的前提下替换基础设施实现。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
