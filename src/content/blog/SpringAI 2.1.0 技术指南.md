---
title: "Spring AI 2.1.0 技术指南"
description: "系统讲解 Spring AI 2.1.0，从大模型调用、智能体构建到会话记忆、护栏与评测等工程化能力。"
published: 2026-12-08
tags: ["spring-ai", "java", "ai", "agent"]
accent: cyan
author: "Zhou"
authorInitials: "Z"
authorRole: "developer · writer"
---

# Spring AI 2.1.0 技术指南

> 适用版本：Spring AI **2.1.0** ｜ 基线：Spring Boot 4.2 / Spring Framework 7.1 / JDK 17+
>
> 本文面向想系统掌握 Spring AI 的开发者，覆盖「调用大模型 → 构建智能体 → 搭建工程支架（Harness）」完整链路。文中代码均为说明用法的独立示例，可直接搬到自己的工程中改造使用。

---

## 1. Spring AI 是什么，解决什么问题

Spring AI 是 Spring 官方的 AI 应用开发框架，目标是把 Spring 生态成熟的**模板化、自动装配、可移植抽象**带到大模型应用开发：

- **厂商可移植**：同一套 `ChatClient` API，换一个 starter / 改一行配置即可在 OpenAI、DeepSeek、通义千问、Kimi、Ollama 之间切换；
- **高层 API 收敛复杂度**：提示词模板、结构化输出、工具调用、Advisor 拦截链、流式输出都有统一入口，不直接面对各家零散的 HTTP 协议；
- **工程化支架**：2.1 版本把会话记忆、上下文压缩、护栏、人工确认、评测等"模型之外的脏活"做成了可装配的 building blocks。

2.1.0 的版本基线需要特别注意：它构建在 **Spring Boot 4.2** 之上，要求 JDK 17+，且部分包结构相对 1.0 有调整（例如工具确认相关类移到了 `org.springframework.ai.model.tool`）。

---

## 2. 工程骨架与依赖

一个最小可用的 Maven 工程只需要三块坐标。

```xml
<!-- 1. 父 POM 提供依赖版本管理与编译插件 -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>
</parent>

<!-- 2. Spring AI BOM：所有 spring-ai 构件版本统一管理 -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.ai</groupId>
      <artifactId>spring-ai-bom</artifactId>
      <version>2.1.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<!-- 3. 实际依赖：OpenAI 兼容协议模型 starter + 2.1 会话能力 -->
<dependencies>
  <dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-session-advisor</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-autoconfigure-model-session</artifactId>
  </dependency>
</dependencies>
```

### 2.1 一套配置对接所有 OpenAI 兼容端点

配置全部走环境变量占位，默认指向 DeepSeek，换供应商只改值不改代码：

```yaml
spring:
  ai:
    openai:
      base-url: ${OPENAI_BASE_URL:https://api.deepseek.com}
      api-key:  ${OPENAI_API_KEY:demo-key}
      chat:
        options:
          model: ${OPENAI_MODEL:deepseek-chat}
          temperature: 0.7
```

常见兼容端点切换表：

| 供应商 | `OPENAI_BASE_URL` | `OPENAI_MODEL` 示例 |
|---|---|---|
| DeepSeek（默认） | `https://api.deepseek.com` | `deepseek-chat` |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode` | `qwen-plus` |
| Kimi | `https://api.moonshot.cn/apis` | `moonshot-v1-8k` |
| 本地 Ollama | `http://localhost:11434` | 按本地拉取的模型名填写 |

只需要三个环境变量：`OPENAI_API_KEY`、`OPENAI_BASE_URL`、`OPENAI_MODEL`。没有 Key 时应用仍可正常启动，但实际调用模型的环节会在请求阶段失败。

### 2.2 快速验证

打包后用标准 Spring Boot 方式启动即可；控制台工程可通过启动参数分发不同演示入口，Web 工程则直接注入 `ChatClient` 写 Controller：

```bash
mvn package -DskipTests
java -jar your-app.jar            # 标准启动
java -jar your-app.jar --demo=hello-chat   # 控制台演示分发（示例参数，按需自定义）
```

---

## 3. 模块结构与架构：框架对外提供什么、如何接入

在写代码之前，先建立两张全景图。以下图中的构件名均依据 Spring AI 官方仓库 `spring-projects/spring-ai` 的 v2.1.0 标签整理。

### 3.1 工程结构图（Maven 模块树）

![Spring AI 2.1.0 工程结构图](diagrams/spring-ai-module-structure.png)

读图要点：

- **一个 BOM 管版本**：所有构件版本由 `spring-ai-bom` 统一锁定，业务工程不写死版本号；
- **五类模块分工**：核心编程模型（`spring-ai-model` / `spring-ai-client-chat` 等）、顾问扩展（advisors 目录）、18 个模型供应商实现（models 目录）、记忆/RAG/存储、Boot 装配与测试；
- **两层交付物**：底层是普通 Maven 构件，上层是数十个 `spring-ai-starter-*`——业务工程 99% 的情况只接触 BOM + Starter，框架按 classpath 自动装配，无需感知底层模块拆分。

### 3.2 模块架构图（能力门面 + Harness 支架 + 两组 SPI 接入点）

![Spring AI 2.1.0 模块架构图](diagrams/spring-ai-module-architecture.png)

读图要点：

- **对外只有一个编程门面**：应用只面向 `ChatClient` 编程，同步调用、流式、结构化输出、工具挂载全在这一个 fluent API 上；
- **2.1 的 Harness 工程支架在图中显式成区**：它以 Advisor 链为编排核心，输入护栏 `SafeGuardAdvisor`（敏感词拦截、短路且不调用模型）与记忆 / RAG 顾问作为链上一环织入，业务代码无感知；同区还有离线评测支架（数据集 + 硬断言 + Judge 评分），以虚线表示它复用同一套顾问链在 CI 中做回归，而不是运行时调用链的一部分；
- **会话能力有独立 API 与持久化出口**：`SessionService` 承接记忆顾问的读写，向下经 SPI 对接 JDBC / Redis 等会话仓储；
- **两组 SPI 决定接入方式**：模型 SPI（Chat / Embedding / Image / Audio / Decision）对接各模型供应商，存储 SPI（VectorStore / SessionRepository）对接向量库与会话仓储——切换实现不改上层代码；
- **Starter 是装配入口**：`AutoConfiguration` 按 classpath 条件注册 Bean，虚线表示装配关系而非运行时调用。

---

## 4. 核心概念地图

| 抽象 | 职责 | 类比 |
|---|---|---|
| `ChatModel` | 最底层的模型客户端，封装一次完整聊天补全请求 | JDBC `Connection` |
| `ChatClient` | 流畅式 API 入口，组合提示词、工具、Advisor、输出转换 | `RestClient` / `WebClient` |
| `Prompt` / `Message` | 请求与消息（System/User/Assistant/Tool 四种角色） | HTTP 请求/消息体 |
| `Advisor` | 围绕一次模型调用的拦截链，可改写请求、短路响应 | Servlet Filter |
| `ToolCallback` | 暴露给模型的工具描述 + 执行入口 | 可被模型调用的 Bean 方法 |
| `SessionService` | 2.1 会话记忆：事件日志、视图压缩、关键词召回 | 有状态会话存储 |

`ChatClient.Builder` 由 starter 自动装配、原型作用域，每个 Bean 都可以注入后独立 `build()` 出自己的客户端。

---

## 5. 调用大模型的四种姿势

### 5.1 同步调用：system + user，call 返回文本

```java
String answer = chatClient.prompt()
        .system("你是一名资深 Java 架构师，回答简洁，控制在三句话以内。")
        .user("Spring AI 是什么？它解决了什么问题？")
        .call()
        .content();        // 直接拿字符串；chatResponse() 可拿含元数据的完整对象
```

### 5.2 提示词模板：占位符 + param，杜绝手拼字符串

```java
chatClient.prompt()
        .system("你是一名编程教练，擅长用最小可运行示例讲解概念。")
        .user(u -> u.text("""
                        请用 {language} 写一个关于「{topic}」的最小示例代码，
                        然后逐行解释它为什么这样写。
                        """)
                .param("language", "Java 21")
                .param("topic", "虚拟线程"))
        .call()
        .content();
```

### 5.3 流式输出：Flux 逐字推送，首字延迟更低

把 `call()` 换成 `stream()`，返回 Reactor `Flux<String>`：

```java
Flux<String> chunks = chatClient.prompt()
        .system("你是一位科幻作家，文风冷静克制。")
        .user("用五句话讲一个微型故事。")
        .stream()
        .content();

chunks.doOnNext(System.out::print).blockLast();   // 控制台演示；Web 场景可直接写 SSE
```

### 5.4 结构化输出：entity 映射 POJO，还能自我修复

目标类型就是一个普通 record，Spring AI 据其结构生成 JSON Schema 约束模型输出，并自动反序列化：

```java
public record ActorFilmReport(String actor, List<Movie> movies) {
    public record Movie(String name, Integer year) {}
}

ActorFilmReport films = chatClient.prompt()
        .user("随机挑选一位知名演员，给出他/她最具代表性的三部电影（含上映年份）。")
        .call()
        .entity(ActorFilmReport.class, spec -> spec.validateSchema());
```

`validateSchema()` 开启校验闭环：模型输出不合规时，框架把校验错误**回灌模型要求修正**，最多重试 3 次，显著提高结构化结果的一次成功率。

---

## 6. 构建智能体：工具调用与人工确认

智能体与普通聊天的本质区别：模型不再只"说"，而是能**决定调用工具并依据工具结果继续推理**。

### 6.1 用 @Tool 暴露能力

下面是一个模拟电商后台的工具集示例：

```java
@Component
public class OrderTools {

    @Tool(description = "根据订单号查询订单状态和物流信息，属于只读操作")
    public String queryOrder(@ToolParam(description = "订单号，例如 SO-1001") String orderNo) {
        // 真实系统调用订单中心
        return "订单 " + orderNo + " 当前状态：已发货，预计明日送达。";
    }

    @Tool(description = "对指定订单发起退款，属于资金类高风险操作，执行前必须经过人工确认",
            requiresConfirmation = true)                       // 2.1 关键标记
    public String refundOrder(String orderNo) {
        // 真实系统调用支付网关
        return "订单 " + orderNo + " 的退款已受理，1-3 个工作日原路退回。";
    }
}
```

注解里的 `description` 会原样进入发给模型的工具 Schema——**描述写得越精确，模型选工具的准确率越高**。

### 6.2 自动工具循环

把工具对象交给 `.tools(...)` 后，框架自动跑完整循环：

```java
ChatResponse response = chatClient.prompt()
        .tools(orderTools)
        .user("帮我查一下订单 SO-1001 的物流状态，然后用一句话总结给我。")
        .call()
        .chatResponse();
```

循环过程：模型返回 toolCall 请求 → `ToolCallingManager` 执行对应方法 → 工具结果作为 Tool 消息回灌 → 模型继续推理，直到不再请求工具、输出最终答案。**业务代码只写了一次 call，循环完全在框架内闭环。**

### 6.3 人工确认（Human-in-the-Loop）：无状态暂停/恢复

标记了 `requiresConfirmation = true` 的工具被调用时，循环不会执行它，而是把待确认调用随一次**普通响应**返回。完整四步模式如下：

```java
// 1. 正常发起：模型想调 refundOrder 时循环暂停
ChatResponse pausedReply = chatClient.prompt().tools(orderTools)
        .user("我订单 SO-1002 收到的商品破损了，请立即帮我发起退款。")
        .call().chatResponse();

// 2. 取出待确认调用（key / 工具名 / 参数）渲染给审批人
List<String> keys = ToolCallDecisions.toolCallKeys(pausedReply.getResult().getOutput());

// 3. 做出决策：allow 放行；deny(key, 原因) 会把拒绝理由作为工具结果回给模型
ToolCallDecision[] decisions = keys.stream()
        .map(ToolCallDecision::allow).toArray(ToolCallDecision[]::new);

// 4. 恢复执行（注意 Prompt 必须重新携带工具定义）
ToolCallingChatOptions options = ToolCallingChatOptions.builder()
        .toolCallbacks(ToolCallbacks.from(orderTools)).build();
ToolExecutionResult result = toolCallingManager.executeToolCalls(
        new Prompt(List.of(), options), pausedReply, ToolCallDecisions.of(decisions));

// 工具结果进入对话历史，再发回模型生成最终答复
String answer = chatClient.prompt().messages(result.conversationHistory())
        .call().content();
```

设计精髓在于：**暂停只是一次普通响应，框架不保留任何运行态**。应用只要把对话持久化，哪怕服务重启、换实例，审批后照样能恢复——这让人工确认可以天然接入工单、审批流等异步业务。

> 包名避坑：2.1 中这些类位于 `org.springframework.ai.model.tool`（`ToolCallDecision`、`ToolCallingManager` 等），工具回调数组工具在 `org.springframework.ai.support.ToolCallbacks`，与早期版本不同。

---

## 7. Harness 之一：运行时支架

"Harness（马具/支架）"指模型之外让智能体**可控、可记忆、可治理**的一切工程设施。典型装配方式是一个配置类，把护栏、会话顾问组合进专用 ChatClient。

### 7.1 输入护栏：敏感词拦截 + 拒绝标记识别

```java
SafeGuardAdvisor.builder()
        .sensitiveWords(List.of("密码", "信用卡", "password", "credit card"))
        .failureResponse("请求命中敏感词护栏，已被拦截，请调整提问内容。")
        .build()
```

命中护栏的请求**根本不会发给模型**，直接返回带标记的响应，业务侧用静态方法区分它与模型回答：

```java
// true = 护栏拦截，false = 模型真实回答
GuardrailRefusal.isRefusal(response);
// 进一步看结束原因
response.getResult().getMetadata().getFinishReason();
```

### 7.2 Session 会话记忆：事件日志、turn 级压缩、关键词召回

2.1 用 Session API 替代了已废弃的 `ChatMemory`。底层是 **append-only 事件日志**，模型看到的只是日志上的一个"视图"：

```java
List<Advisor> sessionAdvisors = SessionAdvisors.builder(sessionService)
        // 视图超 20 个 turn 触发压缩，只保留最近 10 个完整 turn
        .compaction(new TurnCountTrigger(20),
                WindowCompactionStrategy.builder().lastTurns(10).build())
        .build();

ChatClient harnessClient = ChatClient.builder(chatModel)
        .defaultAdvisors(sessionAdvisors)
        .build();
```

三个关键性质：

1. **自动记忆**：挂了 SessionAdvisors 后，每次调用显式传入 session id（`SessionAdvisors.session(id)`），多轮事实自动跨轮回忆；
2. **压缩不丢数据**：压缩只改变模型可见视图，切割点永远落在 turn 边界，模型绝不会看到"没有结果的工具调用"；完整事件日志原样保留；
3. **可召回**：用 `sessionService.searchEvents(id, EventQuery.keyword("关键词"))` 能检索到已被压缩覆盖的历史事件。

仓储默认用内存版 `InMemorySessionRepository`（重启即丢），生产环境替换为 JDBC 等持久化实现即可，上层代码不变。

---

## 8. Harness 之二：评测支架

没有评测，提示词和模型的迭代就是玄学。一套可进 CI 的最小评测闭环包含四个角色：

```
评测数据集（输入 / 必含关键词 / 参考答案）
        │
        ▼
被测 ChatClient（与生产同一套护栏、会话支架）
        │
        ├──► 硬断言：关键词 mustContain 全部命中（确定性、可复现）
        │
        └──► Judge 软评分（1-5 分 + 理由）──► 通过率报告：x/N 通过 + 失败用例清单
```

- **数据集**：每条用例四段式——`id / input / mustContain / reference`，可由 JSON 文件加载；
- **裁判抽象与流程解耦**，常见两种实现，靠配置开关切换：
  - **Chat 裁判**：普通 ChatClient + `entity(ScoreResult.class)` 完成 LLM-as-a-Judge，任何 OpenAI 兼容端点都能跑，通用性最好；
  - **Decision 裁判**：用 2.1 新增的 `DecisionModel` + `ScoreQuestion` 输出类型化评分等级，更省 Token、更稳定，但需要供应商支持 Decisions API（如 OpenAI 官方、Ollama），DeepSeek 等普通兼容端点不支持；
- **判定规则**：硬断言与软评分同时通过才算 PASS，最后汇总通过率并打印失败清单，作为提示词/模型变更的回归门禁。

---

## 9. 实践要点与常见坑

1. **Session id 必传**：挂了 SessionAdvisors 的 ChatClient，每次调用都要 `.advisors(SessionAdvisors.session(id))`，否则会话无法归属。
2. **恢复执行必须带工具定义**：`ToolCallingManager.executeToolCalls` 不会按工具名回退解析，恢复时的 Prompt 要重新挂 `ToolCallbacks`。
3. **拒绝也是一种工具结果**：`ToolCallDecision.deny(key, reason)` 把理由回灌模型，比直接抛异常更利于模型给出自洽的最终答复。
4. **DecisionModel 看供应商**：普通 OpenAI 兼容端点只保证聊天补全接口，使用 decision 裁判前先确认端点支持 Decisions API，否则保持默认 chat 裁判。
5. **描述即 Prompt**：`@Tool` / `@ToolParam` 的 description 是模型选工具的唯一依据，写清"做什么、什么场景用、参数含义"。
6. **结构化输出优先 record**：不可变、语义清晰，JSON Schema 生成结果也最稳定；需要容错就开 `validateSchema()`。
7. **控制台中文乱码**：Windows 下 `java -jar` 加 `-Dstdout.encoding=UTF-8`，IDEA 中运行无需此参数。

**建议的学习路径**：先跑通同步调用与模板（5.1、5.2）→ 玩流式与结构化输出（5.3、5.4）→ 挂载 @Tool 观察工具循环（6.1、6.2）→ 接入人工确认理解无状态暂停（6.3）→ 最后组装护栏、Session 与评测闭环（7、8 节）。

---

## 10. FAQ：框架原理与使用深度追问

**Q1：ChatModel 和 ChatClient 到底什么关系？能只注入 ChatModel 直接用吗？**

可以，但不推荐作为业务层常态。`ChatModel` 是 SPI 层接口，语义是"一次 Prompt 进、一次 ChatResponse 出"，无状态、厂商中立，框架内部所有高层能力最终都落到它上面。`ChatClient` 是构建在它之上的 fluent 门面，负责组装 Advisor 链、工具回调、提示词模板、输出转换和默认参数。直接用 `ChatModel` 会绕过整个顾问链，护栏、记忆、RAG 都无法织入——它适合写框架扩展或底层探针，业务代码应始终面向 `ChatClient`。

**Q2：Advisor 链的工作原理是什么？执行顺序怎么控制？**

Advisor 是围绕 `ChatModel` 调用的责任链，结构上与 Servlet Filter 同构。同步场景的接口是 `CallAdvisor`（流式对应 `StreamAdvisor`），核心只有一个方法 `adviseCall(ChatClientRequest, CallAdvisorChain)`：在方法体内调用 `chain.nextCall(request)` 即放行给下一环并拿到 `ChatClientResponse`，不调用而直接返回响应就是短路。为了少写样板代码，框架还提供 `BaseAdvisor`（同时适配 Call 与 Stream 两条链），把一次环绕拆成 `before`（改写 `ChatClientRequest`、补充上下文，也可在此短路）和 `after`（加工 `ChatClientResponse`、落库、打观测点）两个切面，默认实现自动按 before → `nextCall` → after 串联。链本身由 `CallAdvisorChain` / `StreamAdvisorChain` 承载（共同基类 `BaseAdvisorChain`，可通过 `getCallAdvisors()` 查看链上成员、`copy(advisor)` 派生新链）。顺序由 `Advisor` 继承的 Spring `Ordered` 接口控制，`getOrder()` 值越小越靠外。典型编排是：护栏类 Advisor 放最外层（非法请求尽早短路，省 Token），记忆类放中间（负责注入历史和持久化新消息），RAG 类在其内侧（检索结果拼进最终 Prompt）。

**Q3：工具调用的完整链路是怎么运转的？模型怎么"知道"有哪些工具？**

分三个阶段。**注册阶段**：`ToolCallbacks.from(bean)` 反射扫描 `@Tool` 方法，用方法签名和 description 生成 JSON Schema 工具清单。**请求阶段**：工具清单随消息体一起发给模型，模型并不执行任何代码，只返回结构化的 toolCall（工具名 + 参数 JSON）。**执行阶段**：`ToolCallingManager` 按名称找到 `ToolCallback`、反序列化参数、反射调用真实方法，把返回值包成 Tool 角色消息追加进对话历史，再次请求模型；如此循环直到模型不再发起 toolCall。`requiresConfirmation` 做的事就是在执行阶段前插入一个持久化暂停点。

**Q4：结构化输出 entity 的实现原理是什么？模型不支持 JSON mode 怎么办？**

框架根据目标类型（record / POJO）通过内置的 JSON Schema 生成器产出结构约束，优先以模型支持的 responseFormat（json_schema / json_object）或工具调用约束下发；响应回来后用 `ObjectMapper` 反序列化，失败则走 `validateSchema()` 的错误回灌重试。如果模型既不支持 JSON mode 也不支持工具约束，框架会退化为"在系统提示词中强约束 + 尽力解析 + 失败重试"，此时嵌套越深、动态字段越多，成功率越低——对策是扁平化 DTO、用枚举收窄取值、保留重试上限。

**Q5：2.1 的 Session API 和旧版 ChatMemory 有什么本质区别？压缩策略怎么选？**

旧 `ChatMemory` 是一段可直接增删的消息列表，记忆与展示耦合，审计和回溯困难。新 Session API 把**存储**与**视图**分离：底层是 append-only 事件日志（不可变、可审计、支持关键词召回），模型每次看到的只是日志上按策略算出的视图。压缩由"触发器 + 策略"两部分决定，例如 `new TurnCountTrigger(20)` 配 `WindowCompactionStrategy.builder().lastTurns(10).build()`：超过 20 个 turn 就裁剪到最近 10 个。选型依据是模型上下文窗口与会话长度的关系：窗口紧张选窗口策略（简单可靠、信息损失可预期），超长会话选摘要式压缩（省 Token，但摘要本身有信息损失和额外调用成本）。

**Q6：切换模型供应商到底要改多少代码？抽象的边界在哪里？**

只要使用的是可移植抽象，切换成本就是"换 starter 依赖 + 改 base-url/model/api-key 配置"，业务代码零改动。边界在于**供应商专有能力**：各家的特殊参数、多模态格式、Decisions API、厂商独有的推理特性不在统一 SPI 内，通常通过 ChatOptions 的透传字段或自定义 Advisor 使用，这部分切换时需要适配。工程上的纪律是：主链路只用可移植 API，把厂商差异隔离在基础设施层的少量配置类里。

**Q7：流式调用如何处理背压、异常和客户端提前断开？**

`stream().content()` 返回的是标准 Reactor `Flux<String>`，因此天然具备背压（下游 `request(n)` 控制拉取速率）和取消传播（`Disposable.dispose()` 会级联取消上游 HTTP 请求，避免白烧 Token）。异常通过 `onErrorResume` / `doOnError` 兜底；在 SSE 场景下，浏览器断连会触发 Flux cancel，框架随之关闭到模型的连接。需要特别注意工具调用与流式的交互：包含 toolCall 的轮次通常需要先聚合完整响应再执行工具，不要假设每个分片都是可直接展示的文本。

**Q8：Starter 的自动装配到底注册了哪些 Bean？如何自定义或替换？**

以 OpenAI starter 为例，条件装配会注册 `OpenAiChatModel`（以及 Embedding/Image 等模型客户端）、原型作用域的 `ChatClient.Builder`、`ToolCallingManager`、重试模板、Micrometer Observation 处理器等；引入 session 自动配置后还会注册 `SessionService` 及其仓储。所有装配都带 `@ConditionalOnMissingBean` 语义：你自己声明同类型 Bean 即可覆盖默认实现；配置项统一在 `spring.ai.*` 前缀下。排查装配结果可用 Actuator 的 beans / conditions 端点，或启动时开 `--debug` 看自动配置报告。

**Q9：RAG 在 Spring AI 2.1 里由哪些组件构成？数据怎么流？**

四条环节一条链：**读取**（DocumentReader，对接 PDF、Markdown、网页等）→ **加工**（DocumentTransformer，典型如 `TokenTextSplitter` 按 Token 切块、清洗）→ **向量化入库**（`EmbeddingModel` 生成向量，写入 `VectorStore`）→ **检索增强**（RAG Advisor 在每次提问时做相似度检索，把命中的文档片段拼进 Prompt 再发给模型）。向量库本身是 SPI，PgVector、Redis、Milvus、Chroma 等都有对应 starter，切换实现只换依赖和配置。

**Q10：超时、重试、Token 成本和可观测性如何治理？**

四个抓手：① **超时**：底层 RestClient/WebClient 的 `ClientHttpConnector` 统一设置连接与读取超时；② **重试**：`spring-ai-retry` 模块基于 Spring Retry 提供可配置的重试次数与退避策略，应对 429 和瞬时网络抖动；③ **成本**：每次响应的 `ChatResponse.getMetadata().getUsage()` 含 prompt/completion/total Token，自行落库即可做按租户、按模型的成本账单；④ **可观测性**：框架内置 Micrometer Observation 埋点，ChatClient 调用、工具执行都有标准 span/指标，接入 Prometheus + Tempo 就能拿到延迟、错误率和调用链。配合第 8 节的评测支架，形成"线上观测 + 离线回归"的完整治理闭环。

---

## 11. 小结

Spring AI 2.1.0 把大模型应用拆成了三层清晰的工作：

- **调用层**：一个 `ChatClient` 覆盖同步、模板、流式、结构化四种调用范式；
- **智能体层**：`@Tool` + 工具调用循环让模型具备行动力，`requiresConfirmation` 用无状态暂停/恢复把人放进环里；
- **Harness 层**：护栏守入口、Session 管记忆、评测保回归——它们都以 Advisor / 可替换组件的形式存在，业务代码始终只面对一个普通 ChatClient。

配套的工程结构图与模块架构图见第 3 节。
