---
title: "虚拟线程（Virtual Thread）技术指南"
description: "深入理解 JDK 21 虚拟线程的运行机制、创建方式、适用场景与工程实践。"
published: 2026-12-08
tags: ["java", "jdk21", "virtual-thread", "concurrency"]
accent: indigo
author: "Zhou"
authorInitials: "Z"
authorRole: "developer · writer"
---

# 虚拟线程（Virtual Thread）技术指南

> 适用版本：JDK 21（LTS，虚拟线程正式发布）
>
> 阅读本文你将理解：虚拟线程解决什么问题、底层靠什么机制运行、在真实业务里怎么用，以及哪些场景**不适合**用。文中代码均为可独立运行的用法示例，不依赖任何特定工程。

---

## 1. 先看痛点：平台线程为什么不够用

JDK 21 之前，`java.lang.Thread` 的每一个实例都和操作系统内核线程 **1:1 绑定**，称为**平台线程（Platform Thread）**。它有三个绕不开的成本：

| 成本 | 具体表现 |
|---|---|
| 创建成本高 | 需要走系统调用分配内核线程，默认栈约 1 MB，创建/销毁都是重操作 |
| 数量上限低 | 内存先撑不住：1000 个线程仅栈就要约 1 GB，因此工程上只能用**线程池**复用 |
| 阻塞即占坑 | 线程在 `socket read`、`Thread.sleep`、拿锁等阻塞期间，底层内核线程被白白挂住，不能去干别的活 |

于是出现了经典矛盾：现代服务大量时间在**等下游**（等数据库、等 HTTP 响应、等消息队列），属于 IO 密集型。线程池开到 200 就到顶了，而下游服务其实还能承受更多并发请求——**瓶颈不是 CPU，也不是下游，而是我们自己的线程数**。

虚拟线程就是为解开这个矛盾而生的。

---

## 2. 虚拟线程是什么

虚拟线程（JEP 444，JDK 21 正式 GA；此前在 JDK 19/20 经历两轮预览）是由 **JVM 而不是操作系统**调度的轻量级线程：

- 创建成本极低，栈空间按需分配，可以轻松同时存在**几百万个**；
- 它依然是一个堂堂正正的 `java.lang.Thread`，`ThreadLocal`、`synchronized`、调试器、线程转储这些既有机制都认识它；
- 遇到阻塞操作时，JVM 会把它**从载体线程上卸载（unmount）**，载体线程立刻去跑别的虚拟线程，阻塞结束后再重新挂载继续执行。

一句话类比：**平台线程是"正式员工"，一个萝卜一个坑，睡着了坑也被占着；虚拟线程是"任务工单"，员工（载体线程）遇到工单等待就把它放下、拿起下一张，员工永远不闲着。**

> 注意：虚拟线程**不是**协程，也不替代线程池做 CPU 并行。它不改变 Java 的内存模型和并发语义，代码写起来还是同步阻塞风格。

---

## 3. 底层原理：Continuation 与挂载/卸载

理解虚拟线程的钥匙是 **Continuation（续体）**：一个可以"暂停—恢复"的执行单元。JVM 内部用 `jdk.internal.vm.Continuation` 实现虚拟线程的调度。下面用一个独立示例演示这个底层原语的行为：

```java
import jdk.internal.vm.Continuation;
import jdk.internal.vm.ContinuationScope;

ContinuationScope scope = new ContinuationScope("DemoScope");

Continuation continuation = new Continuation(scope, () -> {
    System.out.println(Thread.currentThread().getName() + " - 1");
    // 暂停，栈帧被完整保存
    Continuation.yield(scope);
    System.out.println(Thread.currentThread().getName() + " - 2");
    // 再次暂停
    Continuation.yield(scope);
    System.out.println(Thread.currentThread().getName() + " - 3");
});

// 打印 1，在第一个 yield 处返回
continuation.run();
// 从上次暂停处恢复，打印 2
continuation.run();
// 打印 3，续体结束
continuation.run();
```

每次 `yield` 时，当前执行现场（栈帧、局部变量、操作数栈）被拷贝到堆上保存；再次 `run` 时恢复。虚拟线程遇到阻塞点时，JVM 做的就是这件事，完整生命周期见下图：

![虚拟线程挂载与卸载流程](diagrams/virtual-thread-mount-unmount.png)

**调度器：虚拟线程专属的 ForkJoinPool（注意与公共池区分）。** 载体线程默认由一个**专门为虚拟线程创建的 `ForkJoinPool` 实例**管理，并行度默认为 `Runtime.availableProcessors()`（即 CPU 核数）。它和 `ForkJoinPool.commonPool()` 是**两个相互独立的池**：

- 公共池服务于并行流（`parallelStream()`）、`CompletableFuture` 默认执行器等 JDK 内置并行任务；虚拟线程的挂载/卸载调度不会进入公共池，公共池任务也不会占用载体线程，两者天然故障隔离；
- 专属池可以通过系统属性调优：`-Djdk.virtualThreadScheduler.parallelism=N` 设置载体线程数，`-Djdk.virtualThreadScheduler.minRunnable=M` 设置保持可运行状态的最小载体线程数（默认 1）；
- 也可以通过 `Thread.ofVirtual().scheduler(executor)` 为虚拟线程指定自定义调度器，但绝大多数场景使用默认池即可。

`Continuation` 位于 JDK 内部未导出包，普通业务代码不要直接使用——它只是帮助我们理解原理。若在自己的练习工程中编译上述示例，需要给 javac / java 加启动参数 `--add-exports java.base/jdk.internal.vm=ALL-UNNAMED`（IDE 中配置在 VM options 里）。

---

## 4. 三种创建方式

虚拟线程的 API 非常克制，全部挂在 `Thread` 和 `Executors` 的静态工厂上。

```java
// 方式一：直接 start，等价于 new Thread(r).start()，但拿到的是虚拟线程
Thread.startVirtualThread(() -> System.out.println("hello virtual thread"));

// 方式二：先建未启动的线程对象，需要自定义名称等属性时使用
Thread vt = Thread.ofVirtual().name("vt-1").unstarted(() -> {});
vt.start();

// 方式三：每个任务一个虚拟线程的 ExecutorService（try-with-resources 自动 close）
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> doWork());
}
```

判断一个线程是不是虚拟线程，用 `Thread.isVirtual()`，不要靠名字猜（虚拟线程默认名称就是空字符串，不具区分度）。

---

## 5. 吞吐实测：5000 个阻塞任务

下面用 5000 个"睡 100 ms 模拟下游调用"的任务，对比两种执行模型：

```java
static final int TASKS = 5_000;

// 对照组：200 个平台线程的固定线程池
ExecutorService platform = Executors.newFixedThreadPool(200);

// 实验组：每任务一个虚拟线程
try (ExecutorService virtual = Executors.newVirtualThreadPerTaskExecutor()) {
    run("virtual threads", virtual);
}

// 两组共用的任务提交逻辑
static void run(String label, ExecutorService executor) throws Exception {
    long start = System.currentTimeMillis();
    List<Future<?>> futures = new ArrayList<>();
    for (int i = 0; i < TASKS; i++) {
        futures.add(executor.submit(() -> {
            try { Thread.sleep(100); } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }));
    }
    for (Future<?> f : futures) f.get();
    System.out.println(label + " cost: " + (System.currentTimeMillis() - start) + " ms");
}
```

理论耗时（任务总工作量相同，差异只在并发度）：

| 执行模型 | 同时在途数 | 理论下限 | 说明 |
|---|---|---|---|
| 平台线程池 200 | 200 | 5000 / 200 × 100ms ≈ **2.5 s** | 4800 个任务排队等线程 |
| 虚拟线程 | 5000 | 约 **0.1 s** | 全部任务同时发出，等待期间载体线程零闲置 |

在真实机器上虚拟线程组的耗时会稳定贴近一次 IO 的时间，而平台线程组随池大小线性放大。**注意对照组里 200 个平台线程已经是不少服务的常见上限，而虚拟线程组甚至还没用到它能力的零头。**

---

## 6. 三个业务实战模式

### 6.1 并行取数：一个详情页三个下游

订单详情页要同时调用户、订单、库存三个服务，三者互不依赖。用 `FutureTask` 配合虚拟线程，总耗时从串行之和降为最慢的一个：

```java
FutureTask<String> user   = new FutureTask<>(() -> userService(id));
FutureTask<String> orders = new FutureTask<>(() -> orderService(id));
FutureTask<String> stock  = new FutureTask<>(() -> stockService(id));

for (FutureTask<String> task : List.of(user, orders, stock)) {
    // FutureTask 实现了 Runnable，结果和异常都由它保管
    Thread.ofVirtual().start(task);
}
for (FutureTask<String> task : List.of(user, orders, stock)) {
    // 异常在这里以 ExecutionException 统一抛出
    task.get();
}
```

串行需要 300+200+400=900 ms，并行后约等于最慢的 400 ms。虚拟线程让"一请求一线程"的同步写法重新变得经济，不必为了异步化把代码改成 `CompletableFuture` 链式回调。

### 6.2 限流 + 超时：保护脆弱下游

虚拟线程可以海量创建，但**下游系统的承受力是有限的**。用 `Semaphore` 把在途请求压到 3：

```java
// 同时最多 3 个在途请求
Semaphore limit = new Semaphore(3);

try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int id : ids) {
        executor.submit(() -> {
            // 拿不到许可就 park，虚拟线程自动卸载，不占载体线程
            limit.acquire();
            try {
                return fetch(id);
            } finally {
                limit.release();
            }
        });
    }
}
```

还有一个容易踩的坑：`future.get(2, SECONDS)` 超时只会让**调用方**放弃等待，任务本身仍在后台运行，必须显式 `cancel(true)`：

```java
try {
    System.out.println(f.get(2, TimeUnit.SECONDS));
} catch (TimeoutException e) {
    // 不取消，慢任务会继续占着下游配额
    f.cancel(true);
    System.out.println("timeout -> fallback");
}
```

### 6.3 批量协调：CountDownLatch 原样可用

1000 个并发任务完成后统一放行——JUC 同步工具不区分线程类型，`CountDownLatch`、`Semaphore`、`ReentrantLock` 在虚拟线程上语义完全不变，这也是迁移成本低的重要原因：

```java
int taskCount = 1_000;
CountDownLatch done = new CountDownLatch(taskCount);
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < taskCount; i++) {
        executor.submit(() -> {
            try {
                doWork();
            } finally {
                done.countDown();
            }
        });
    }
}
// 所有任务结束后放行
done.await();
```

---

## 7. 唯一的大坑：Pinning（钉住）

虚拟线程卸载的前提是阻塞点能被 JVM 接管。当它在 **`synchronized` 块/方法里**发生阻塞时，JVM 无法卸载，只能连带载体线程一起挂住，称为 **pinning**。此时虚拟线程退化成"占坑的平台线程"，池子大了照样卡死。

规则很简单：

- 虚拟线程里**避免用 `synchronized` 保护可能阻塞的操作**，改用 `java.util.concurrent.locks.ReentrantLock`（JDK 21 下 `ReentrantLock.lock()` 阻塞时可以正常卸载）；
- JDK 21 可通过 JVM 参数 `-Djdk.tracePinnedThreads=full`（或 `short`）在线上抓取 pinning 现场；
- 短生命周期、不包含阻塞调用的 `synchronized`（比如只做几条赋值）影响很小，不必草木皆兵。

---

## 8. 适用边界与配套机制

**适合：**

- IO 密集型服务：HTTP/RPC 调用、数据库访问、消息消费、网关聚合；
- "一请求一任务"的同步阻塞代码风格，想用线性代码获得高并发；
- 需要大量并发但逻辑分支复杂、异步链式写法难以维护的场景。

**不适合：**

- CPU 密集型计算：载体线程数等于核数，虚拟线程不会让 CPU 变多，该用并行流/`ForkJoinPool` 还是用；
- 追求极低延迟的锁无关计算，平台线程池 + 队列调优仍然足够；
- 依赖 `ThreadLocal` 做廉价鉴权上下文的老代码要先评估：百万级线程意味着百万份副本，考虑改用 `ScopedValue`（JDK 21 预览特性）。

**可观测性：** JDK 21 增强了线程转储，虚拟线程会以结构化方式分组展示，不再像平台线程那样刷屏：

```bash
# 推荐：JSON 格式，可被工具解析，只 dump 虚拟线程调度信息
jcmd <pid> Thread.dump_to_file -format=json threaddump.json
```

---

## 9. 落地迁移清单

1. **线程池替换**：把 `Executors.newFixedThreadPool(N)` 这类"按线程数限流"的池子，替换为 `newVirtualThreadPerTaskExecutor()`；并发上限改由 `Semaphore` 显式控制。
2. **排查 `synchronized`**：全局搜索保护阻塞调用的同步块，迁移到 `ReentrantLock`，灰度期开 `jdk.tracePinnedThreads` 验证。
3. **不要池化虚拟线程**：虚拟线程的设计哲学就是"每任务新建、用完即弃"，池化它等于重新引入平台线程的老问题。
4. **保留兜底**：CPU 密集任务仍提交给独立的平台线程池，两类 Executor 各司其职。
5. **监控先行**：更新线程转储、APM 探针的采集逻辑，确认监控工具能识别虚拟线程。

### 9.1 在 Spring Boot 中一键开启虚拟线程

从 Spring Boot 3.2 开始，框架原生支持把阻塞型执行设施切换到虚拟线程（Spring Boot 4.x 同样适用），只需一个配置项：

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

等价的 properties 写法是 `spring.threads.virtual.enabled=true`。开启后，自动配置会接管三处执行设施：

1. **Web 请求处理换模型**：内嵌 Tomcat / Jetty 等 Servlet 容器改为"每请求一个虚拟线程"，Controller 里的阻塞调用（JDBC、`RestClient`、同步 HTTP）在等待时自动卸载载体线程；
2. **`@Async` 换执行器**：自动配置的 `ApplicationTaskExecutor` 变为"每任务一个虚拟线程"的执行器，所有 `@Async` 方法都跑在虚拟线程上；
3. **`@Scheduled` 换调度线程**：任务仍按 cron / fixedRate 触发，但每次执行落在虚拟线程上，调度器本身不会被阻塞型任务占住。

使用时注意三点：

- 该开关只影响 Servlet 栈和上述自动配置的执行器；自己声明的 `ThreadPoolTaskExecutor` / `ThreadPoolTaskScheduler` Bean 不会被自动替换，需要手工调用 `setVirtualThreads(true)`；
- WebFlux 等响应式栈本身基于事件循环，线程模型不同，这个开关对它没有意义也无必要；
- 开关只换线程载体，不改变下游容量约束——第 6.2 节的信号量限流、第 7 节的 Pinning 排查在开启后依然适用。

---

## 10. FAQ：虚拟线程深度追问

**Q1：虚拟线程和响应式编程（Reactor / WebFlux）到底什么区别？会取代它吗？**

两者解决的是不同层面的问题。响应式是**编程模型**层面的异步：基于函数式数据流和事件循环，用少量线程承载高并发，代价是非线性的链式代码、陡峭的调试门槛，以及全链路必须非阻塞（一个阻塞 JDBC 调用就能拖垮事件循环）。虚拟线程是**运行时**层面的调度能力：代码保持同步阻塞写法，由 JVM 在阻塞点自动卸载/挂载。它不会取代响应式——已有响应式技术栈无需重写，响应式库本身也能跑在虚拟线程上；新系统若以 IO 密集为主、团队更熟悉同步风格，优先虚拟线程；若需要精细的流控、背压算子和非阻塞生态，响应式仍是合理选择。

**Q2：虚拟线程这么轻，为什么平台线程还被保留？CPU 密集任务为什么不适合？**

虚拟线程的"轻"只体现在等待态：真正执行字节码时，它必须挂载在载体线程上，而载体线程默认数量等于 CPU 核数。CPU 密集任务一旦运行就很少阻塞，会长期占住载体线程，虚拟线程既拿不到更多算力，还多了一层挂载调度开销。平台线程仍是 CPU 并行、长生命周期计算的正确工具；JVM 自身的 GC、JIT 编译、ForkJoinPool 公共池也都运行在平台线程上。两者是分工关系，不是替代关系。

**Q3：虚拟线程有数量上限吗？真创建 100 万个会发生什么？**

规范层面没有固定上限，实际受三类资源约束：一是**堆内存**，虚拟线程栈按需分配，空闲态通常只有几百字节到几 KB，百万级约占数百 MB；二是**操作系统句柄**，如果每个线程持有一个 socket，真正的瓶颈会变成文件描述符上限（需调 `ulimit -n`）和本地端口；三是**下游承载能力**，线程可以无限建，数据库连接池、第三方 QPS 不行。所以工程上的上限通常不是 JVM 给的，而是外围资源给的。

**Q4：Pinning 的根因是什么？后续 JDK 版本有改善吗？**

根因在于 `synchronized` 的监视器（monitor）与底层平台线程的绑定关系：进入同步块后，JVM 无法在持有监视器的状态下执行 continuation 的 yield，阻塞时只能连载体线程一起挂住。JDK 21 只保证 `java.util.concurrent.locks` 下的锁（如 `ReentrantLock`）阻塞时可卸载；**JDK 24 的 JEP 491 从 VM 层面改造了对象监视器，使 `synchronized` 块内阻塞也不再产生 pinning**。在 JDK 21 LTS 上，对策仍然是替换锁实现 + 用 `jdk.tracePinnedThreads` 排查。

**Q5：ThreadLocal 在虚拟线程下有什么坑？ScopedValue 解决了什么？**

`ThreadLocal` 的语义在虚拟线程上完全有效，但成本模型变了：平台线程池里只有几百个线程、几百份副本；虚拟线程百万级就意味着百万份副本，内存放大严重，而且线程不再复用，`remove()` 的生命周期管理也更容易遗漏。`ScopedValue`（JDK 21 首次预览，后续版本持续演进）提供**不可变、按词法作用域继承**的值传递：值在 `where(...).run(...)` 作用域内可见、自动随虚拟线程传播、退出作用域即回收，无需手动清理，也没有可变副本的内存膨胀，特别适合替代请求上下文、鉴权信息这类"只读继承"场景。

**Q6：虚拟线程是如何被调度的？有优先级吗？会不会饿死？**

默认调度器是一个并行度等于 `Runtime.availableProcessors()` 的 `ForkJoinPool`，采用 work-stealing：虚拟线程阻塞时 yield 让出载体，就绪后重新排队执行。虚拟线程**没有线程优先级语义**（设置优先级不生效），公平性是调度器 FIFO 排队意义上的公平，不是业务优先级。饥饿只会发生在一种情况：池子里混入了不阻塞的 CPU 密集型虚拟线程，它会长时间占住载体线程。对策就是第 9 节的隔离原则——CPU 密集任务交给独立的平台线程池。

**Q7：结构化并发（Structured Concurrency）和虚拟线程是什么关系？**

虚拟线程是轻量**执行单元**，结构化并发是管理这些单元**生命周期**的编程模型（JDK 21 中以 JEP 453 预览特性提供，后续版本持续迭代）。它把一组子任务限制在同一个作用域内 fork/join：任何子任务失败，其余任务自动取消；整体超时、异常传播、结果汇总都由 `StructuredTaskScope` 统一收口，从语言层面杜绝"线程泄漏"和"孤儿任务"。两者天然配合：scope 内 fork 出的任务默认就跑在虚拟线程上，可以理解为"虚拟线程提供并发能力，结构化并发提供并发纪律"。

**Q8：现有基于线程池的服务，迁移的最小可行路径是什么？**

按风险从低到高分四步：① 先在边缘的 IO 密集场景（异步通知、外部 API 聚合）把 `ExecutorService` 换成虚拟线程版，验证监控与追踪链路正常；② 全局排查 `synchronized` 阻塞块并替换为 `ReentrantLock`，灰度期开启 pinning 追踪；③ 把"靠线程数限流"改为显式 `Semaphore`，连接池、超时、熔断参数重新标定；④ 推广到主链路，Web 容器（如 Tomcat）可切换为虚拟线程请求处理模型，每请求一个虚拟线程。每一步都保持回退开关，用同一套压测脚本对比吞吐与 P99。

---

## 11. 小结

- 虚拟线程把"线程"从稀缺资源变成一次性耗材，用**同步阻塞的代码形态**拿到**异步非阻塞的并发吞吐**；
- 核心机制是 Continuation 的 yield/run，阻塞即卸载、就绪再挂载，载体线程保持高利用率；
- 工程上记住三件事：**不要池化、用信号量限下游、警惕 synchronized pinning**；
- 学习路径建议：先用第 4 节的三种工厂 API 建立手感，再跑通第 5 节的吞吐对比获得量化认知，最后按第 9 节清单在真实服务上灰度迁移。
