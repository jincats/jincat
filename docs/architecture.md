# Jincat 架构设计

## 概述

Jincat 是一个基于 Netty 实现的嵌入式 HTTP 服务器，遵循 Servlet 规范，旨在让 Spring Boot 应用能够无缝切换到自研内核。

## 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        JincatBootstrap                          │
│                      (启动入口，线程组配置)                       │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                     HttpPipelineInitializer                     │
│              (HttpServerCodec, HttpObjectAggregator)            │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Netty ChannelHandler                        │
│                   (请求接收 / 响应发送)                          │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Servlet Container                            │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐    │
│  │  Engine  │──▶│   Host   │──▶│ Context  │──▶│ Wrapper  │    │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Request Processing                         │
│  ┌────────────────┐   ┌────────────────┐   ┌────────────────┐  │
│  │ServletMapper   │──▶│ Filter Chain   │──▶│    Servlet     │  │
│  │(URL 映射)      │   │ (责任链模式)   │   │   (业务处理)   │  │
│  └────────────────┘   └────────────────┘   └────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## 模块详细设计

### 1. 网络层 (Netty Integration)

#### 1.1 JincatBootstrap
启动入口类，负责初始化 Netty 线程组和服务器绑定。

**职责：**
- 创建 Boss 和 Worker 线程组
- 配置 ServerBootstrap
- 绑定端口并启动服务

#### 1.2 HttpPipelineInitializer
Netty ChannelPipeline 配置器。

**职责：**
- 添加 HttpServerCodec (编解码)
- 添加 HttpObjectAggregator (聚合 HTTP 消息)
- 添加业务 Handler

#### 1.3 JincatChannelHandler
处理 HTTP 请求的入口 Handler。

**职责：**
- 读取 HttpRequest
- 创建 Request/Response 对象
- 转发给 Container 处理

### 2. Servlet 容器核心

采用层级容器设计，符合 Tomcat 的 Container 架构：

```
Engine
  └── Host (默认 localhost)
        └── Context (Web 应用)
              └── Wrapper (Servlet 实例)
```

#### 2.1 Container (容器接口)
定义容器的基础接口和生命周期方法。

**方法：**
- `start() / stop()` - 生命周期管理
- `addChild() / removeChild()` - 子容器管理
- `invoke()` - 处理请求

#### 2.2 Engine
最高层容器，代表整个引擎。

#### 2.3 Host
虚拟主机容器，承载多个 Web 应用。

#### 2.4 Context
Web 应用上下文，对应一个 WAR 包或目录。

**职责：**
- 管理 Web 应用的 Servlet、Filter
- 创建 WebAppClassLoader
- 管理 Session

#### 2.5 Wrapper
单个 Servlet 的容器包装。

**职责：**
- 加载 Servlet 类
- 管理 Servlet 实例
- 维护 Servlet 生命周期

### 3. Servlet API 实现

#### 3.1 JincatHttpServletRequest
实现 `javax.servlet.http.HttpServletRequest`

**核心功能：**
- 请求参数解析 (GET/POST/Path/Query)
- Header 访问
- Cookie 读取
- Session 获取
- InputStream 获取

#### 3.2 JincatHttpServletResponse
实现 `javax.servlet.http.HttpServletResponse`

**核心功能：**
- 设置状态码
- 设置响应 Header
- 设置 Cookie
- 获取 OutputStream / Writer

#### 3.3 JincatServletContext
实现 `javax.servlet.ServletContext`

**核心功能：**
- 获取上下文路径
- 获取真实路径
- 属性存取
- 获取 ClassLoader

#### 3.4 JincatHttpSession
实现 `javax.servlet.http.HttpSession`

**核心功能：**
- 属性存取
- Session ID 管理
- 失效处理

### 4. 请求处理

#### 4.1 ServletMapper
URL 到 Servlet/Filter 的映射管理。

**职责：**
- 解析 @WebServlet、@WebFilter 注解
- 解析 web.xml 配置
- 维护 URL 映射表

#### 4.2 FilterChainBuilder
构建 Filter 调用链。

**职责：**
- 按优先级排序 Filter
- 构建责任链
- 执行链式调用

#### 4.3 RequestDispatcher
请求转发和包含。

**职责：**
- `forward()` - 请求转发
- `include()` - 包含其他资源

### 5. 类加载

#### 5.1 WebAppClassLoader
Web 应用隔离的类加载器。

**职责：**
- 加载 WEB-INF/classes 和 WEB-INF/lib
- 优先加载本地类
- 支持热加载

#### 5.2 ClassLoaderFactory
创建 Context 专用的 ClassLoader。

### 6. Session 管理

#### 6.1 SessionManager
Session 存储管理。

**职责：**
- 创建/销毁 Session
- Session 持久化 (内存/Redis)
- Session 过期清理

#### 6.2 SessionIdGenerator
生成唯一的 Session ID。

### 7. Spring Boot 集成

#### 7.1 JincatServletWebServerFactory
Spring Boot 自动配置入口。

**职责：**
- 实现 ServletWebServerFactory
- 创建并启动 Jincat 实例

#### 7.2 DispatcherServletRegistration
自动注册 Spring 的 DispatcherServlet。

#### 7.3 SpringBootStarter
Maven 自动配置模块。

## 请求处理流程

```
1. Netty 接收 HTTP 请求
       │
       ▼
2. HttpPipelineInitializer 解码
       │
       ▼
3. JincatChannelHandler 创建 Request/Response
       │
       ▼
4. Container 层层传递 (Engine → Host → Context → Wrapper)
       │
       ▼
5. ServletMapper 根据 URL 找到目标 Servlet
       │
       ▼
6. Filter Chain 执行 (多个 Filter 依次处理)
       │
       ▼
7. Servlet.service() 执行业务逻辑
       │
       ▼
8. Response 写回 Netty Channel
       │
       ▼
9. Netty 发送响应给客户端
```

## 依赖关系

```
jincat-core (核心模块)
├── netty-all (网络层)
├── javax.servlet-api (Servlet 规范)
└── tomcat-servlet-api (参考实现)

jincat-spring-boot-starter (Spring Boot 集成)
├── jincat-core
└── spring-boot-autoconfigure
```

## 后续工作

1. 实现网络层基础框架
2. 实现 Servlet API 核心类
3. 实现 Container 层级
4. 实现请求映射和 Filter 链
5. 实现 Spring Boot Starter