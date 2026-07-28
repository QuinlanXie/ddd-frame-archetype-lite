# DDD 轻量版项目骨架

基于 DDD 分层的 Spring Boot 项目骨架，由 `ddd-scaffold-lite` Maven Archetype 生成。

## 环境要求

- JDK 8
- Maven

## 构建与启动

在项目根目录执行：

```shell
mvn clean package
java -jar your-project-app/target/your-project-app.jar
```

将上述 `your-project` 替换为生成项目时填写的 `artifactId`。默认启用 `dev` 配置，应用端口为 `8091`。启动其他环境时传入 Spring profile：

```shell
java -jar your-project-app/target/your-project-app.jar --spring.profiles.active=test
java -jar your-project-app/target/your-project-app.jar --spring.profiles.active=prod
```

启动前请根据目标环境修改 `your-project-app/src/main/resources/application-*.yml` 中的连接信息。

## 模块说明

- `your-project-api`：对外服务接口与模型定义。
- `your-project-app`：Spring Boot 启动模块及应用配置。
- `your-project-domain`：领域模型、领域服务和仓储抽象。
- `your-project-trigger`：HTTP、RPC、定时任务和消息监听等入口适配。
- `your-project-infrastructure`：持久化、缓存及外部系统访问实现。
- `your-project-types`：通用常量、异常和响应模型。

## 配套资源

`docs/dev-ops` 提供本地运行所需的 Docker Compose、Redis、RocketMQ、Nacos、XXL-Job 及示例数据库脚本。标准版默认配置了 MyBatis、Redis、Dubbo/Nacos、ShardingSphere、XXL-Job 和 RocketMQ；按实际部署情况启用并配置相应服务。
