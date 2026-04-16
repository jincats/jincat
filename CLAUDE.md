# 项目规范

## 项目概述

Jincat 是一个基于 Netty 实现的嵌入式 HTTP 服务器，遵循 Servlet 规范，旨在让 Spring Boot 应用能够无缝切换到自研内核。

## 通用规范

遵循 ~/.dotfiles/claude/CODE_CONVENTION.md 中的通用 Java 代码规范

## 项目特定

### 编译和运行

- 你不能运行 maven/gradle 等编译工具。
- 你可以使用 java 命令。

### 架构设计

详细设计见 [docs/architecture.md](docs/architecture.md)

核心模块：
- **网络层**：JincatBootstrap 启动入口，HttpPipelineInitializer 配置 Netty Pipeline，JincatChannelHandler 处理请求
- **Servlet 容器**：采用 Tomcat 风格的层级容器 (Engine → Host → Context → Wrapper)
- **Servlet API**：实现 HttpServletRequest、HttpServletResponse、ServletContext、HttpSession
- **请求处理**：ServletMapper URL 映射，FilterChain 责任链模式
- **Spring Boot 集成**：JincatServletWebServerFactory 自动配置
