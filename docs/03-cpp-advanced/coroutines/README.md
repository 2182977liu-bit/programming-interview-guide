# 3.6 C++20 协程

> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

协程是 C++20 最重要的语言特性之一，也是近几年 C++ 后端、基础架构岗位面试的新宠。它难学的原因很现实：标准只给了"机制"（三个关键字 + 两套接口），没给"成品"（标准库到 C++23 才有 std::generator），所以你看到的每个协程例子都带着一堆 promise_type、awaiter 样板代码。这一章我们把这些样板拆开揉碎：先讲清楚协程到底是什么，再手写三个能跑的组件——最小 Task、生成器、协程调度器，最后把对称转移、协程帧分配、悬空引用这些高频追问一次讲透。

**本章代码需要 C++20**：`g++ -std=c++20 -Wall -o demo demo.cpp && ./demo`（GCC 11+；GCC 10 需额外加 `-fcoroutines`）。前面章节通用的 C++17 命令在这里不适用，记得切换标准。

## 目录

- [1. 协程是什么：能暂停的函数](#1-协程是什么能暂停的函数)
- [2. 协程 vs 线程 vs 进程](#2-协程-vs-线程-vs-进程)
- [3. 有栈协程 vs 无栈协程](#3-有栈协程-vs-无栈协程)
- [4. 三个关键字与协程的限制](#4-三个关键字与协程的限制)
- [5. 编译环境与第一个协程](#5-编译环境与第一个协程)
- [6. 协程帧：状态存在哪里](#6-协程帧状态存在哪里)
- [7. 协程的完整生命周期](#7-协程的完整生命周期)
- [8. promise_type：协程的遥控器](#8-promise_type协程的遥控器)
- [9. initial_suspend：惰性还是急切](#9-initial_suspend惰性还是急切)
- [10. final_suspend：为什么推荐挂起](#10-final_suspend为什么推荐挂起)
- [11. Awaiter：co_await 的三个问题](#11-awaiterco_await-的三个问题)
- [12. coroutine_handle：非 RAII 的裸指针](#12-coroutine_handle非-raii-的裸指针)
- [13. 实战一：手写最小 Task](#13-实战一手写最小-task)
- [14. co_yield 与生成器](#14-co_yield-与生成器)
- [15. 实战二：手写最小协程调度器](#15-实战二手写最小协程调度器)
- [16. 对称转移：为什么不会栈溢出](#16-对称转移为什么不会栈溢出)
- [17. 协程帧的分配与省略](#17-协程帧的分配与省略)
- [18. 参数复制与悬空引用](#18-参数复制与悬空引用)
- [19. 异常与协程](#19-异常与协程)
- [20. 踩坑清单](#20-踩坑清单)
- [21. 性能、生态与选型](#21-性能生态与选型)
- [22. 面试真题](#22-面试真题)
- [23. 参考资料](#23-参考资料)

## 1. 协程是什么：能暂停的函数

普通函数是"一次性"的：调用它，它从头跑到尾，返回，栈帧销毁，局部变量全部消失。下次再调用，一切从零开始。

协程（coroutine）是**可以暂停执行、之后再从暂停点恢复的函数**。暂停时局部变量不丢，恢复时接着上次的进度继续跑。打个比方：普通函数像一口气读完一篇文章，读完就忘；协程像夹了书签的书，读到哪夹到哪，下次翻开书签接着读，之前读到的内容（局部变量）都还记得。

"书签"就是挂起点（suspend point）。C++20 用三个关键字标记挂起/结束：

```cpp
co_await 表达式;   // 挂起，等别人恢复我；表达式的值是"等待的结果"
co_yield 表达式;   // 挂起，并顺手交出一个值（生成器专用）
co_return 表达式;  // 结束协程，交出最终结果（或不带值直接结束）
```

一个最小的心智模型：**协程 = 函数 + 堆上保存的状态 + 一个可以多次按的"继续"按钮**。按钮就是后面要讲的 `coroutine_handle::resume()`。

两个必须先纠正的直觉：

- **协程不是线程**。协程在哪个线程上被 resume，就在哪个线程上跑；它自己不会创建线程，也不会被操作系统抢占式调度。挂起时它只是"返回到调用者"，把 CPU 让出去，仅此而已。
- **co_await 不等于阻塞**。co_await 挂起的是协程自己，当前线程立刻拿回控制权去干别的；线程没有睡，睡的是协程。这正是"用同步的写法做异步的事"的关键。

## 2. 协程 vs 线程 vs 进程

面试最爱问"协程和线程的区别"，一张表说清：

| 维度 | 进程 | 线程 | 协程（C++20 无栈） |
|---|---|---|---|
| 调度者 | 操作系统内核 | 操作系统内核 | 用户代码（谁拿句柄谁 resume） |
| 调度方式 | 抢占式 | 抢占式 | 协作式：只在挂起点让出 |
| 切换成本 | 最高（页表、地址空间） | 较高（内核态往返、寄存器、TLB 影响） | 极低（本质是一次函数返回 + 一次函数调用） |
| 独立栈 | 有（独立地址空间） | 有（默认 MB 级） | 无（状态在堆上的协程帧里） |
| 数量级 | 数百 | 数千 | 数十万甚至更多（只受内存限制） |
| 并行能力 | 可多核并行 | 可多核并行 | 单协程不并行；多协程可分放到多线程 |
| 数据竞争 | 进程间天然隔离 | 共享内存需加锁 | 同一线程内顺序执行，挂起点之间无竞争 |

三个高频追问的标准口径：

1. **协程能利用多核吗？** 单个协程不能；把不同协程调度到不同线程上可以。协程解决的是"一个线程内如何高效组织大量并发任务"，不是"如何并行计算"。
2. **协程切换为什么快？** 不进内核、不切页表、不保存整套寄存器上下文；无栈协程的"切换"就是保存少量状态到协程帧然后 return，恢复就是再 call 进去，成本接近普通函数调用。
3. **协作式调度有什么风险？** 一个协程如果不主动挂起（比如里面跑了个死循环或长计算），同线程的其他协程全部饿死。线程没这个问题，因为内核会抢占。

## 3. 有栈协程 vs 无栈协程

"无栈"是 C++20 协程最容易被误解的词。它不是说协程不用栈，而是说**协程没有自己独立的调用栈**：

| 维度 | 有栈协程（stackful） | 无栈协程（stackless，C++20） |
|---|---|---|
| 独立栈 | 有，每个协程一块（几十 KB～MB） | 无，跨挂起点的状态放堆上的协程帧 |
| 挂起位置 | 任意嵌套调用深处都能挂起 | 只能在协程函数体自己的挂起点挂起 |
| 典型实现 | libco、boost.context、ucontext、Go goroutine | C++20、Rust async、Python async/await |
| 内存开销 | 每协程一块栈，十万协程就是几十 GB | 每协程一个帧，只存真正需要的变量 |
| 切换成本 | 保存/恢复整套寄存器与栈指针 | 接近函数调用 |
| 与编译器关系 | 库实现，编译器无感知 | 编译器把函数体改写成状态机 |

关键限制要记牢：**C++20 协程不能在嵌套的普通函数调用里挂起**。比如协程 f 调用普通函数 g，g 里面不能 co_await——挂起点必须写在协程自己的函数体里。原因很直白：g 的局部变量在 g 的栈帧上，f 挂起时 g 的栈帧就没了，状态没地方存。有栈协程因为整条调用栈都保留，所以没这个限制。

这也解释了为什么 C++20 协程"传染性"强：底层函数想挂起，它自己必须是协程，调用它的上层也必须是协程，一路 co_await 上去。Rust 的 async 同理。

## 4. 三个关键字与协程的限制

**判定规则**：函数体里只要出现 `co_await`、`co_yield`、`co_return` 三者之一，这个函数就是协程，编译器就把它改写成状态机。返回类型长什么样不影响判定——没有协程关键字的函数即使返回类型带 promise_type 也不是协程。

三个关键字的分工：

| 关键字 | 语义 | 等价展开 | 典型用途 |
|---|---|---|---|
| `co_await expr` | 挂起直到被恢复，表达式的值是等待结果 | 走 awaiter 三方法（见第 11 节） | 异步 IO、任务编排 |
| `co_yield expr` | 挂起并产出一个值 | `co_await promise.yield_value(expr)` | 生成器、惰性序列 |
| `co_return expr` | 结束协程 | `promise.return_value(expr)`；无值时 `promise.return_void()` | 返回最终结果 |

**不能是协程的函数**（标准明文限制）：

- `main` 函数；
- `constexpr` / `consteval` 函数；
- 构造函数、析构函数；
- 返回类型是占位符的函数（`auto` 或 Concept 推导返回类型）；
- 带可变参数（variadic，`...`）的函数。

另外两条硬规则：

- 协程里**不能用普通 `return`**，只能 `co_return`（混用直接编译报错）。
- 协程执行到函数体末尾等价于 `co_return;`。此时若 promise 没有 `return_void()`，早期标准按未定义行为处理，缺陷报告 CWG2556 已把它改为"程序非良构"。实践口径：**永远给 promise 提供 return_void 或 return_value，别赌编译器**。

`co_await` 还有位置限制：不能出现在 catch 处理块里、声明语句的声明部分（初始化器里可以）、if/for/switch 的 init-statement 的声明部分（初始化器里可以）、默认参数里、静态或 thread_local 块作用域变量的初始化器里。面试不常考这么细，但写代码撞上编译错误时要知道是这条规则。

## 5. 编译环境与第一个协程

编译器支持情况（截至本章写作时的主流版本）：

| 编译器 | 协程支持 | 编译选项 |
|---|---|---|
| GCC 10 | 支持 | `-std=c++20 -fcoroutines` |
| GCC 11+ | 支持 | `-std=c++20` |
| Clang 14+（配 libc++） | 支持 | `-std=c++20 -stdlib=libc++` |
| MSVC VS2019 16.8+ | 支持 | `/std:c++20` |

头文件是 `<coroutine>`（注意不是早期 TS 的 `<experimental/coroutine>`）。可用特性测试宏 `__cpp_impl_coroutine`（编译器）与 `__cpp_lib_coroutine`（库），C++20 对应值均为 `201902L`。

下面写第一个能跑的协程。目标：一个分三段执行的函数，每段之间把控制权还给 main，main 想什么时候让它继续就什么时候继续。

```cpp
// demo1.cpp —— 第一个协程：暂停三次、恢复三次
// 编译：g++ -std=c++20 -Wall -o demo1 demo1.cpp && ./demo1
#include <coroutine>
#include <exception>
#include <iostream>

// Job 是协程的"返回对象"：它替我们保管协程句柄，析构时释放协程帧
struct Job {
    // promise_type 是编译器要求的"遥控器"，名字一个字都不能改
    struct promise_type {
        // 第一步：构造返回对象。from_promise 从 promise 反推出协程句柄
        Job get_return_object() {
            return Job{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        // 初始挂起点：suspend_always = 惰性启动，调用时不执行函数体
        std::suspend_always initial_suspend() noexcept { return {}; }
        // 最终挂起点：suspend_always = 结束后帧不自动销毁，等我们 destroy
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() {}                    // co_return; 或跑完函数体时调用
        void unhandled_exception() { std::terminate(); }  // 本例不处理异常，直接终止
    };

    std::coroutine_handle<promise_type> h_;      // 非拥有句柄，类似裸指针
    explicit Job(std::coroutine_handle<promise_type> h) : h_(h) {}
    Job(const Job&) = delete;                    // 禁止拷贝，避免双重 destroy
    ~Job() { if (h_) h_.destroy(); }             // RAII：析构时释放协程帧
};

// 函数体里有 co_await → 编译器把它当协程处理
Job three_steps() {
    std::cout << "第 1 段：开始\n";
    co_await std::suspend_always{};              // 挂起，控制权回 main
    std::cout << "第 2 段：恢复了一次\n";
    co_await std::suspend_always{};              // 再挂起
    std::cout << "第 3 段：又恢复了一次\n";
    // 函数体结束等价于 co_return; → 停在 final_suspend
}

int main() {
    Job job = three_steps();   // 惰性启动：此刻函数体一行都没执行！
    std::cout << "main：协程已创建，还没开始跑\n";
    job.h_.resume();           // 跑到第一个 co_await 挂起
    std::cout << "main：拿回控制权\n";
    job.h_.resume();           // 从第一个挂起点继续，到第二个挂起
    std::cout << "main：再拿回控制权\n";
    job.h_.resume();           // 跑完函数体，停在 final_suspend
    std::cout << "main：done = " << std::boolalpha << job.h_.done() << "\n";
    return 0;                  // Job 析构 → destroy() 释放协程帧
}
```

运行输出（顺序完全确定）：

```text
main：协程已创建，还没开始跑
第 1 段：开始
main：拿回控制权
第 2 段：恢复了一次
main：再拿回控制权
第 3 段：又恢复了一次
main：done = true
```

这个五十来行的例子已经包含了协程的全部骨架：返回对象、promise_type、初始/最终挂起点、句柄、resume/destroy。后面所有章节都是在这副骨架上加肉。先记住两个"为什么"：

- **为什么 initial_suspend 返回 suspend_always？** 这样 `three_steps()` 调用只创建协程帧、不执行函数体，什么时候跑由 main 决定。这叫惰性（lazy）启动。
- **为什么 final_suspend 也返回 suspend_always？** 协程跑完后帧还活着，main 才能安全地读 `done()`、之后由 Job 析构统一 destroy。如果这里返回 suspend_never，帧会在协程结束时自动销毁，job.h_ 立刻变野指针（第 10 节细讲）。

## 6. 协程帧：状态存在哪里

普通函数的局部变量在栈上，函数返回就没了。协程要跨挂起点保住状态，靠的是**协程帧（coroutine frame）**——一块通常在堆上分配的存储，编译器自动生成布局。里面放四样东西：

```text
协程帧（堆上，operator new 分配，可能被优化掉）
+--------------------------------------------------+
| promise 对象        ← 协程的"遥控器"，结果/异常放这 |
| 函数参数的副本      ← 按值参数被移动/复制进来        |
| 挂起点编号          ← 恢复时知道从哪继续             |
| 跨挂起点的局部变量  ← 生命周期跨过 co_await 的变量   |
| （还有跨挂起点的临时对象，比如 awaiter 本身）        |
+--------------------------------------------------+
```

三个要点：

1. **只有跨挂起点的变量才进帧**。生命周期不跨挂起点的局部变量仍可以放栈上，编译器会做这个区分，所以帧不是"所有局部变量的大杂烩"。
2. **参数全部按值复制进帧**（按值参数移动或复制；引用参数复制的是引用本身——这是悬空引用事故的根源，见第 18 节）。
3. **帧的销毁时机由你控制**：`handle.destroy()` 或 final_suspend 不挂起时自动销毁。销毁顺序：promise 析构 → 参数副本析构 → operator delete 释放内存。

awaiter 对象本身也是帧的一部分（它是跨挂起点的临时对象），在 co_await 表达式结束前销毁。这个细节在跨线程场景会咬人：把句柄发布给别的线程后，别的线程可能立刻 resume 并销毁 awaiter，所以 `await_suspend` 里发布句柄之后不能再访问 `*this`（第 20 节）。

## 7. 协程的完整生命周期

把编译器对协程的改写画成一张流程图（这是全章最重要的一张图）：

```text
调用协程函数
    │
    ├─ 1. operator new 分配协程帧（可被省略）
    ├─ 2. 把函数参数复制进帧
    ├─ 3. 构造 promise 对象（若有接收参数的构造函数则用之）
    ├─ 4. 调 promise.get_return_object()，结果存好
    │      （此前抛出的异常直接传给调用者，不进 promise）
    ├─ 5. co_await promise.initial_suspend()
    │      ├─ 挂起 → 把第 4 步的返回对象交给调用者，调用返回
    │      └─ 不挂起 → 继续往下
    ├─ 6. 执行用户函数体（try 块内）
    │      ├─ co_await：挂起/恢复若干次
    │      ├─ co_yield：等价 co_await promise.yield_value(v)
    │      ├─ co_return v：调 promise.return_value(v)
    │      │  （co_return; 或跑完末尾：调 promise.return_void()）
    │      └─ 抛出未捕获异常：catch(...) 里调 promise.unhandled_exception()
    ├─ 7. 按构造逆序销毁函数体局部变量
    └─ 8. co_await promise.final_suspend()
           ├─ 挂起 → 帧保留，等外部 destroy()（推荐）
           └─ 不挂起 → 帧自动销毁
```

对应的伪代码（标准定义的改写形状，帮助记忆）：

```cpp
{
    promise_type promise;                 // 步骤 3
    co_await promise.initial_suspend();   // 步骤 5，注意在 try 之外
    try {
        // 你写的函数体
    } catch (...) {
        promise.unhandled_exception();
    }
    co_await promise.final_suspend();     // 步骤 8
}
// 帧销毁：promise 析构 → 参数副本析构 → operator delete
```

两条容易忽略的边界：

- **initial_suspend 在 try 块之外**：它抛出的异常直接传回调用者，不会进 unhandled_exception。所以 initial_suspend 应当 noexcept，否则返回对象的 RAII 析构可能与帧释放打架，造成双重释放。
- **停在 final_suspend 的协程只能 destroy，不能 resume**：对最终挂起点 resume 是未定义行为。`done()` 返回 true 正是指"停在最终挂起点"。

## 8. promise_type：协程的遥控器

promise 对象是**协程内部的行为控制器**：协程在每个关键节点都会回调 promise 的对应方法。库作者通过实现这些方法，定制"启动时干什么、结束时干什么、结果放哪、异常怎么办"。

先澄清一个命名陷阱：**协程的 promise 与 std::promise/std::future 没有任何关系**，std::promise 不能直接当协程 promise 用。把协程 promise 理解成"协程状态控制器"更准确。

编译器如何找到 promise 类型？通过 `std::coroutine_traits<R, Args...>::promise_type`，默认实现就是取返回类型 R 的嵌套类型 `R::promise_type`。所以返回类型里必须有个叫 promise_type 的嵌套类型（名字固定）。成员协程函数会把所属类类型也传进 traits（const 成员传 `const C&`，右值限定成员传 `C&&`）；对不受你控制的返回类型，可以特化 coroutine_traits 来指定 promise。

promise 接口一览（★ 为必需，其余按需）：

| 方法 | 调用时机 | 作用 |
|---|---|---|
| ★ `get_return_object()` | 启动早期 | 造出返回给调用者的对象（通常内含句柄） |
| ★ `initial_suspend()` | 函数体执行前 | 返回 awaitable，决定惰性/急切启动 |
| ★ `final_suspend() noexcept` | 函数体结束后 | 返回 awaitable，决定帧自动销毁还是保留 |
| ★ `return_void()` 或 `return_value(v)` | co_return / 跑完末尾 | 接收最终结果；二选一，不能同时提供 |
| ★ `unhandled_exception()` | 函数体抛出未捕获异常 | 通常存 std::current_exception() 供外面重抛 |
| `yield_value(v)` | co_yield | 接收产出的值，返回 awaitable（通常 suspend_always） |
| `await_transform(expr)` | 每个 co_await | 拦截/改写 co_await 的操作数 |
| `operator new` / `operator delete` | 帧分配/释放 | 自定义帧分配器（见第 17 节） |
| `get_return_object_on_allocation_failure()` | 帧分配失败 | 定义后改用 nothrow new，失败时返回该对象 |

注意 `return_void` 与 `return_value` **互斥**：同时声明两者是编译错误。void 协程提供 return_void，带值协程提供 return_value。

`await_transform` 是个强大的钩子：定义了它，函数体里每个 `co_await expr` 都变成 `co_await promise.await_transform(expr)`。用途包括：让本来不可等待的类型变得可等待、禁止某些类型被 co_await（把对应重载 delete 掉）、给每个等待注入超时/取消逻辑。`co_yield` 则相反，是"选择加入"：promise 不定义 yield_value，函数体里就不能用 co_yield。

## 9. initial_suspend：惰性还是急切

initial_suspend 返回的 awaitable 决定协程的启动方式：

| 选择 | 行为 | 适用 |
|---|---|---|
| `std::suspend_always` | 调用只建帧，函数体不跑，等第一次 resume | 惰性任务（Task）、生成器 |
| `std::suspend_never` | 调用立刻执行函数体，跑到第一个挂起点才返回 | 急切任务（fire-and-forget）、部分异步 IO 封装 |

**为什么教程和主流库都偏爱惰性启动？** 两个实际理由：

1. **异常安全**。急切启动时，函数体在"返回对象还没交到调用者手里"的阶段就可能抛异常；如果调用者用 vector 收集一批协程句柄，第二个协程构造时抛异常，第一个协程的帧就没人销毁了。惰性启动把"执行"推迟到调用者完全掌控之后，这类泄漏窗口直接消失。
2. **不做无用功**。生成器的第一个值可能很贵；如果创建后根本没人消费（比如流程提前出错返回），惰性启动一分钱计算都没花。

标准库的两个现成 awaiter 要记住：`std::suspend_always` 的 await_ready 恒为 false（必挂起），`std::suspend_never` 恒为 true（必不挂起），其余方法都是空操作。它们是写 promise 时最常用的两个"零件"。

## 10. final_suspend：为什么推荐挂起

协程跑完（co_return 或异常）后来到最终挂起点，这里的选择决定帧的归宿：

| 选择 | 帧的归宿 | 后果 |
|---|---|---|
| `std::suspend_always`（推荐） | 保留，停在最终挂起点 | 外部可安全读 done()/结果，之后必须有人 destroy |
| `std::suspend_never` | 立即自动销毁 | 句柄立刻失效；之后 done()/resume()/destroy() 全是 UB |

**推荐 suspend_always 的三条理由**（Lewis Baker 的原话口径，面试可直接用）：

1. **结果可读**。协程结束后你往往还要从 promise 里取结果或异常；帧自动销毁了还取什么？
2. **所有权清晰**。挂起意味着"必须由外部 destroy"，把 destroy 放进返回对象的析构函数，就是标准 RAII，生命周期一目了然。
3. **利于分配省略**。帧的生命周期严格嵌套在调用者作用域内时，编译器才可能把帧分配优化到调用者栈上（第 17 节）。final_suspend 挂起 + RAII 析构恰好构成这种嵌套形状。

反面教材（**反例，不要运行**）：把 demo1 的 final_suspend 改成 suspend_never，main 里第三次 resume 后帧已自动销毁，接着读 `job.h_.done()` 就是访问已释放内存，读数不可信；main 返回时 Job 析构还会对这个野句柄再调一次 destroy()，构成双重释放——轻则读数乱答，重则段错误。这类 bug 在调试器里看起来像"随机崩溃"，根因却是生命周期设计错误。

再强调一遍第 7 节的边界：**对停在最终挂起点的协程 resume 是 UB**，只能 destroy。`done()` 的语义就是"是否停在最终挂起点"。

## 11. Awaiter：co_await 的三个问题

co_await 是协程与外部世界的接口。`co_await expr` 的完整展开分两步：先找到 awaiter，再问三个问题。

**第一步：找 awaiter。**

- 若 expr 来自 initial/final/yield 这三个内部挂起点，awaiter 就是 expr 本身；
- 否则若 promise 定义了 `await_transform`，先过一遍 `promise.await_transform(expr)`；
- 然后找 `operator co_await`（成员或非成员重载），找到就用它的结果；找不到就把 awaitable 本身当 awaiter。

**第二步：三个问题，顺序固定。**

| 方法 | 问什么 | 返回 |
|---|---|---|
| `await_ready()` | 结果已经就绪了吗？ | bool：true 跳过挂起（省开销的捷径） |
| `await_suspend(handle)` | 挂起后，谁来恢复我？ | void / bool / coroutine_handle（见下） |
| `await_resume()` | 等待的结果是什么？ | 整个 co_await 表达式的值 |

`await_suspend` 的三种返回类型是高频考点：

| 返回类型 | 语义 |
|---|---|
| `void` | 无条件挂起，控制权返回给调用者/恢复者 |
| `bool` | true 挂起返回；false 不挂起，立即继续执行本协程 |
| `coroutine_handle<>` | 挂起自己，**尾调用**恢复返回的那个协程（对称转移，第 16 节） |

补充两条规则：await_suspend 抛异常时，协程会被恢复并立即重抛该异常；await_ready 返回 true 时不调 await_suspend，但 **await_resume 仍然会被调用**——所以"不挂起"不等于"没有结果"。

展开伪代码（示意）：

```cpp
// co_await expr 的展开形状
auto&& awaitable = promise.await_transform(expr);  // 若定义了 await_transform
auto&& awaiter   = get_awaiter(awaitable);         // operator co_await 或本身
if (!awaiter.await_ready()) {
    // <保存状态，协程完全挂起>
    auto r = awaiter.await_suspend(当前协程句柄);
    // r 是 void：返回调用者；r 是 bool：按真假决定；r 是句柄：尾调用恢复它
    // <恢复点>
}
auto result = awaiter.await_resume();  // 无论是否挂起过都会执行
```

一个重要的线程安全细节：**协程在进入 await_suspend 之前就已完全挂起**。也就是说，await_suspend 里把句柄交给另一个线程后，那个线程可能在你还没返回时就 resume 甚至销毁了协程（连同 awaiter）。所以发布句柄之后，await_suspend 里不能再碰 `*this` 的任何成员——这是标准明说的陷阱，跨线程调度器实现必须遵守。

手写一个自定义 awaiter 练手（沿用 demo1 的 Job 类型）：

```cpp
// demo2.cpp —— 自定义 awaiter：把"恢复我"的按钮交给 main
// 编译：g++ -std=c++20 -Wall -o demo2 demo2.cpp && ./demo2
#include <coroutine>
#include <exception>
#include <iostream>

struct Job {
    struct promise_type {
        Job get_return_object() {
            return Job{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() noexcept { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
    std::coroutine_handle<promise_type> h_;
    explicit Job(std::coroutine_handle<promise_type> h) : h_(h) {}
    Job(const Job&) = delete;
    ~Job() { if (h_) h_.destroy(); }
};

// 这个 awaiter 的作用：挂起时把协程句柄存到外面的指针里
struct HandOff {
    std::coroutine_handle<>* out_;          // 指向 main 里的一个句柄变量
    bool await_ready() const noexcept { return false; }        // 必须挂起
    void await_suspend(std::coroutine_handle<> h) const {
        *out_ = h;                          // 把"继续按钮"交出去
    }                                       // 返回 void：控制权回 main
    void await_resume() const noexcept {}   // 没有结果值
};

Job worker(std::coroutine_handle<>* out) {
    std::cout << "worker：干活到一半，把按钮交给 main\n";
    co_await HandOff{out};                  // 挂起，句柄写进 *out
    std::cout << "worker：main 按了按钮，我继续\n";
}

int main() {
    std::coroutine_handle<> button;         // 将来存放恢复按钮
    Job job = worker(&button);
    job.h_.resume();                        // 跑到 HandOff 挂起
    std::cout << "main：拿到按钮，先干点别的\n";
    button.resume();                        // 等价于 job.h_.resume()
    std::cout << "main：done = " << std::boolalpha << job.h_.done() << "\n";
}
```

输出：

```text
worker：干活到一半，把按钮交给 main
main：拿到按钮，先干点别的
worker：main 按了按钮，我继续
main：done = true
```

这个例子揭示了 await_suspend 的本质：**它是"挂起后事"的调度钩子**——把句柄存起来、丢进就绪队列、注册到 IO 完成回调，都是在这里做的。协程的"异步"能力全部来自这个钩子里的安排。

## 12. coroutine_handle：非 RAII 的裸指针

`std::coroutine_handle<>` 是操作协程帧的句柄，行为像 C 指针：可随意拷贝、拷贝不管理生命周期、**没有析构函数帮你释放帧**。

| 成员 | 作用 | 注意 |
|---|---|---|
| `resume()` / `operator()()` | 恢复协程 | 对 done 的协程调用是 UB |
| `destroy()` | 销毁协程帧 | 只能对挂起中的协程调用 |
| `done()` | 是否停在最终挂起点 | 帧必须还活着 |
| `operator bool()` | 句柄是否非空 | **非空 ≠ 没跑完**，别拿它当循环条件 |
| `promise()` | 取 promise 引用 | 仅 `coroutine_handle<P>` 版本有 |
| `from_promise(p)` | 从 promise 反推句柄 | promise 里造返回对象时用 |
| `from_address(addr)` | 从地址构造 | 与序列化/自定义帧布局配合 |

`coroutine_handle<P>` 可以隐式转成 `coroutine_handle<>`（丢掉 promise 类型信息），反过来不行。需要访问 promise 时保留带类型的版本。

还有一个特殊句柄 `std::noop_coroutine()`：它的 resume 是空操作（一条 ret 指令）。用途是在对称转移里表示"谁也不恢复，直接返回到 resume 的调用者"（第 16 节）。

**为什么不做成 RAII？** 性能。RAII 意味着引用计数或独占所有权语义，会给每次句柄拷贝加开销；标准选择把所有权策略交给上层类型（Task、Generator 这些返回对象），句柄本身保持零开销。所以实践规则是：**裸句柄只在底层流转，用户代码永远通过 RAII 返回对象管理生命周期**。

## 13. 实战一：手写最小 Task

现在把前面的零件组装成面试最常要求手写的组件：一个惰性启动、支持嵌套 co_await、能取回结果的 `Task<T>`。设计决策先列清楚：

- initial_suspend = suspend_always：惰性；
- final_suspend = 挂起 + 对称转移回等待者：帧保留，取完结果由 Task 析构销毁；
- promise 存结果值与异常指针；
- 支持 `co_await 另一个Task`：awaiter 记录"谁在等我"（continuation），被等待者结束时对称转移回去；
- 提供同步 `get()` 方便单文件演示（真实异步场景应 co_await 而不是 get）。

```cpp
// demo3.cpp —— 最小 Task<T>：惰性启动 + 嵌套 co_await + 对称转移
// 编译：g++ -std=c++20 -Wall -o demo3 demo3.cpp && ./demo3
#include <coroutine>
#include <exception>
#include <iostream>
#include <utility>

template<typename T>
struct Task {
    struct promise_type {
        T value_{};                                  // 结果存放处（要求 T 可默认构造）
        std::exception_ptr exception_;               // 异常存放处
        std::coroutine_handle<> continuation_{};     // 谁在 co_await 我

        Task get_return_object() {
            return Task{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() noexcept { return {}; }  // 惰性

        // 最终挂起点的 awaiter：结束时对称转移回等待者
        struct FinalAwaiter {
            bool await_ready() noexcept { return false; }
            std::coroutine_handle<> await_suspend(
                std::coroutine_handle<promise_type> h) noexcept {
                auto c = h.promise().continuation_;
                if (c) return c;                 // 有等待者：尾调用恢复它
                return std::noop_coroutine();    // 没有：返回到 resume 调用者
            }
            void await_resume() noexcept {}
        };
        FinalAwaiter final_suspend() noexcept { return {}; }

        void return_value(T v) { value_ = std::move(v); }
        void unhandled_exception() { exception_ = std::current_exception(); }
    };

    using handle_t = std::coroutine_handle<promise_type>;
    handle_t h_;

    explicit Task(handle_t h) : h_(h) {}
    Task(Task&& o) noexcept : h_(std::exchange(o.h_, {})) {}  // 移动即转移所有权
    Task(const Task&) = delete;
    Task& operator=(const Task&) = delete;
    ~Task() { if (h_) h_.destroy(); }              // RAII 释放协程帧

    // 让 Task 可以被 co_await：co_await some_task 时调用
    auto operator co_await() {
        struct Awaiter {
            handle_t coro_;
            bool await_ready() { return coro_.done(); }
            // 挂起等待者，对称转移去执行被等待的协程
            std::coroutine_handle<> await_suspend(std::coroutine_handle<> waiter) {
                coro_.promise().continuation_ = waiter;  // 记住"谁在等我"
                return coro_;                            // 尾调用启动/继续它
            }
            T await_resume() {
                if (coro_.promise().exception_)
                    std::rethrow_exception(coro_.promise().exception_);
                return std::move(coro_.promise().value_);
            }
        };
        return Awaiter{h_};
    }

    // 同步取结果：仅供演示。真实异步代码应 co_await 本 Task
    T get() {
        while (!h_.done()) h_.resume();
        if (h_.promise().exception_)
            std::rethrow_exception(h_.promise().exception_);
        return std::move(h_.promise().value_);
    }
};

Task<int> add(int a, int b) {
    co_return a + b;                    // 子任务：算完就结束
}

Task<int> compute() {
    int x = co_await add(2, 3);         // 嵌套等待：x = 5
    int y = co_await add(x, 10);        // y = 15
    co_return x + y;                    // 20
}

int main() {
    Task<int> t = compute();            // 惰性：还没跑
    std::cout << "结果 = " << t.get() << "\n";
}
```

输出：

```text
结果 = 20
```

执行轨迹值得在脑子里过一遍（面试画图题）：

1. `compute()` 建帧，停在初始挂起点，返回 Task；
2. `get()` 里 resume：compute 执行到 `co_await add(2,3)`，add 建帧停在初始挂起点；
3. Awaiter::await_suspend 记下 continuation=compute，返回 add 的句柄 → **尾调用**进入 add；
4. add 执行 `co_return 5` → return_value 存 5 → 最终挂起点 → FinalAwaiter 返回 compute 句柄 → 尾调用回到 compute；
5. compute 的 co_await 表达式求值 await_resume 得到 5，临时 Task 析构销毁 add 的帧；
6. 第二个 co_await 同理得到 15；compute co_return 20，停在最终挂起点；
7. get() 的循环看到 done()=true，取出 20；main 结束，t 析构销毁 compute 帧。

注意整条链上**栈深度不随嵌套层数增长**——这就是第 16 节要讲的对称转移在起作用。把本例的 await_suspend 改成 void 版本（内部直接 coro_.resume()），嵌套一万层就会栈溢出。

## 14. co_yield 与生成器

`co_yield expr` 完全等价于 `co_await promise.yield_value(expr)`。生成器的套路因此非常固定：yield_value 把值存进 promise，返回 suspend_always 挂起；外部每次 resume 取一个值。

```cpp
// demo4.cpp —— 最小生成器：惰性斐波那契数列
// 编译：g++ -std=c++20 -Wall -o demo4 demo4.cpp && ./demo4
#include <coroutine>
#include <exception>
#include <iostream>
#include <utility>

template<typename T>
struct Generator {
    struct promise_type {
        T value_{};
        std::exception_ptr exception_;
        Generator get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() noexcept { return {}; }  // 惰性
        std::suspend_always final_suspend() noexcept { return {}; }
        // co_yield v 等价于 co_await promise.yield_value(v)
        std::suspend_always yield_value(T v) {
            value_ = std::move(v);      // 存值，然后挂起，控制权回调用者
            return {};
        }
        void return_void() {}
        void unhandled_exception() { exception_ = std::current_exception(); }
    };

    std::coroutine_handle<promise_type> h_;
    explicit Generator(std::coroutine_handle<promise_type> h) : h_(h) {}
    Generator(const Generator&) = delete;
    ~Generator() { if (h_) h_.destroy(); }

    // 前进一步：返回 false 表示序列已耗尽
    bool advance() {
        h_.resume();
        if (h_.promise().exception_)
            std::rethrow_exception(h_.promise().exception_);  // 异常在消费侧重抛
        return !h_.done();
    }
    T value() const { return h_.promise().value_; }
};

Generator<int> fibonacci(int n) {
    int a = 0, b = 1;
    for (int i = 0; i < n; ++i) {
        co_yield a;                     // 产出一个值并挂起
        int next = a + b;
        a = b;
        b = next;
    }
}   // 跑完等价 co_return; → 最终挂起，done() 变 true

int main() {
    auto gen = fibonacci(8);            // 一个数都还没算
    while (gen.advance()) {
        std::cout << gen.value() << " ";
    }
    std::cout << "\n";
}
```

输出：

```text
0 1 1 2 3 5 8 13
```

生成器与 Task 的接口差异就两点：promise 多了 `yield_value`、用 `return_void` 而不是 return_value。C++23 已把 `std::generator` 收进标准（特性宏 `__cpp_lib_generator` = 202207L），它是个 range，标准生成器可以直接用范围 for 遍历；C++20 阶段手写上面这个最小版本是面试标准答案。

顺带一个设计细节：yield_value 存值还是存指针？存值（如上）最安全；存指针省一次拷贝，但要求被 yield 的对象活到下次 resume——Lewis Baker 的 generator_promise 示例用的就是存地址方案（T* valuePtr）。面试追问"yield 一个局部变量安全吗"时，答案取决于 promise 怎么存、对象住在哪：存值永远安全；存地址时，协程自己的局部变量也安全（它们在帧里，destroy 前一直有效），但引用参数指向的帧外对象就要看对方寿命够不够长。

## 15. 实战二：手写最小协程调度器

路线图承诺的"手写最小任务调度"来了。目标：一个单线程轮转（round-robin）调度器，三个协程交替执行，直观展示"协作式多任务"。

设计：

- 全局调度器持有一个就绪队列（`std::deque<coroutine_handle<>>`）；
- 协程初挂起，spawn 时把句柄入队；
- 自定义 awaiter `Yield`：await_suspend 把当前句柄重新入队，返回 void → 控制权回到调度循环；
- 调度循环不断取队首 resume；协程跑完时 final_suspend 返回 suspend_never，帧**自动销毁**（本例不需要在结束后读结果，正好演示另一种生命周期策略）。

```cpp
// demo5.cpp —— 最小协程调度器：单线程轮转三个任务
// 编译：g++ -std=c++20 -Wall -o demo5 demo5.cpp && ./demo5
#include <coroutine>
#include <deque>
#include <exception>
#include <iostream>
#include <string>

struct Scheduler {
    std::deque<std::coroutine_handle<>> ready_;   // 就绪队列
    void spawn(std::coroutine_handle<> h) { ready_.push_back(h); }
    void run() {
        while (!ready_.empty()) {
            auto h = ready_.front();
            ready_.pop_front();
            h.resume();          // 跑到协程下一次挂起或结束
        }
    }
};
Scheduler g_sched;               // 演示用全局调度器

// 主动让出：把自己排到队尾，控制权回调度循环
struct Yield {
    bool await_ready() const noexcept { return false; }
    void await_suspend(std::coroutine_handle<> h) const {
        g_sched.ready_.push_back(h);   // 重新入队 = 下一轮再跑
    }                                  // 返回 void：回到 run() 的循环
    void await_resume() const noexcept {}
};

struct Job {
    struct promise_type {
        Job get_return_object() {
            return Job{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() noexcept { return {}; }
        // 本例不需要结束后读结果：跑完自动销毁帧
        std::suspend_never final_suspend() noexcept { return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
    std::coroutine_handle<promise_type> h_;
    explicit Job(std::coroutine_handle<promise_type> h) : h_(h) {}
    Job(const Job&) = delete;
    // 注意：本例 Job 不拥有帧（帧由"跑完自动销毁"管理），析构什么都不做
};

// name 按值传参 → 复制进协程帧，跨挂起点安全（第 18 节）
Job worker(std::string name, int steps) {
    for (int i = 0; i < steps; ++i) {
        std::cout << name << " 第 " << i << " 步\n";
        co_await Yield{};            // 让出，排到队尾
    }
    std::cout << name << " 完成\n";
}   // 结束 → final_suspend 不挂起 → 帧自动销毁

int main() {
    g_sched.spawn(worker("A", 3).h_);   // 三个协程都停在初始挂起点
    g_sched.spawn(worker("B", 3).h_);
    g_sched.spawn(worker("C", 3).h_);
    g_sched.run();                      // 单线程轮转，直到全部跑完
}
```

输出（完全确定的轮转顺序）：

```text
A 第 0 步
B 第 0 步
C 第 0 步
A 第 1 步
B 第 1 步
C 第 1 步
A 第 2 步
B 第 2 步
C 第 2 步
A 完成
B 完成
C 完成
```

这六十来行就是一个可用的协作式调度内核。真实调度器在它之上加的东西：优先级队列、定时器（await 一个到期时间）、IO 完成事件入队（epoll/io_uring 回调里 spawn）、跨线程投递与加锁。但骨架不变：**挂起 = 把句柄交给某个"未来会 resume 它"的机构**。交给就绪队列就是轮转调度，交给 epoll 回调就是异步 IO，交给定时器就是 sleep。

对照第 10 节体会两种 final_suspend 策略的分工：Task 要取结果 → 挂起 + RAII destroy；调度器的 fire-and-forget 任务不要结果 → 不挂起 + 自动销毁。两种都对，关键是**所有权策略必须自洽**。

## 16. 对称转移：为什么不会栈溢出

这是 C++20 协程面试的压轴题。先看问题：如果 await_suspend 用 void 版本、内部直接 `coro_.resume()`，会发生什么？

```text
co_await 链：A 等 B，B 等 C，C 等 D……（每层都同步完成）

栈（每次 resume 都压一层，协程挂起也不弹）：
+----------------------+
| D 的 resume 栈帧      |
| C 的 resume 栈帧      |
| B 的 resume 栈帧      |
| A 的 resume 栈帧      |
| main                 |
+----------------------+
嵌套一万层 → 栈溢出崩溃
```

关键洞察：**协程挂起时并不退出任何作用域**，它是"带着状态返回"，所以 resume 的调用栈帧一直留着。void 版 await_suspend 里再 resume 下一个协程，就是普通函数调用套娃，栈随嵌套深度线性增长。早期 Coroutines TS 就有这个坑，一百万次同步完成的循环 co_await 直接崩。

2018 年的 P0913 提案加入了**对称转移（symmetric transfer）**：允许 await_suspend 返回 `coroutine_handle<>`，编译器保证对这个句柄的恢复是**尾调用**——先弹出当前栈帧，再 jmp 到目标协程，而不是 call。于是：

```text
对称转移版：A 挂起 → 尾调用 B → B 挂起 → 尾调用 C……
栈深度恒定：
+----------------------+
| 当前协程的 resume 帧  |   ← 永远只有一层
| main                 |
+----------------------+
```

为什么编译器**敢保证**尾调用（即使 -O0）？因为协程的形状恰好满足尾调用全部条件：

1. 协程体由编译器生成，调用约定统一且支持尾调用（用户指定的调用约定只影响负责分配帧的 ramp 部分）；
2. 双方 resume 返回类型都是 void；
3. 跨挂起点的对象都在帧里不在栈上，挂起时栈上没有待析构对象；
4. 实现把尾调用安排在隐式 try/catch 之外执行。

配套零件 `std::noop_coroutine()`：返回一个 resume 为空操作的句柄。await_suspend 返回它，表示"我挂起了，但谁也不转移，直接返回到 resume 的调用者"。demo3 的 FinalAwaiter 在没有等待者时就返回它。

**面试三句话版本**：对称转移是 await_suspend 返回 coroutine_handle 的形式，编译器保证以尾调用恢复目标协程，栈空间不随协程嵌套/互调深度增长；它解决了 void 版 await_suspend 层层 resume 导致的栈溢出；noop_coroutine 用于终止转移链、返回到最初的 resume 调用者。

## 17. 协程帧的分配与省略

帧默认用全局 `operator new` 分配。三条定制路径：

1. **promise 里定义类级 operator new/delete**：优先于全局版本，可以把帧分配到内存池（与 8.5 章内存池直接呼应）。
2. **前置分配器约定（leading-allocator）**：promise 的 operator new 若接受额外参数且与协程实参匹配（首参为 size_t），协程实参会传进去——支持 `std::allocator_arg` 风格的分配器注入。
3. **分配失败处理**：默认抛 std::bad_alloc；若 promise 定义了 `get_return_object_on_allocation_failure()`，则改用 nothrow 版 new，失败时立即返回该静态方法造出的对象（嵌入式/无异常环境的标配）。

**分配省略（elision）** 是性能关键：满足两个条件时，编译器可以把帧直接嵌进调用者的栈帧（或调用者的协程帧），完全省掉堆分配——

- 协程帧的生命周期**严格嵌套**在调用者生命周期内；
- 调用点能知道帧的大小。

这就是第 10 节"final_suspend 挂起 + RAII 返回对象"的深层收益：它让生命周期嵌套关系对编译器可见。注意省略是"允许"不是"保证"，且即使自定义了分配器也可能被省略。

用自定义 operator new 实测帧大小（沿用 demo1 思路，加几个跨挂起点的局部变量）：

```cpp
// demo6.cpp —— 观察协程帧分配与大小
// 编译：g++ -std=c++20 -Wall -O0 -o demo6 demo6.cpp && ./demo6
#include <coroutine>
#include <cstddef>
#include <exception>
#include <iostream>

struct SizedJob {
    struct promise_type {
        // 类级 operator new：优先于全局版本被调用
        static void* operator new(std::size_t n) {
            std::cout << "协程帧大小 = " << n << " 字节\n";
            return ::operator new(n);   // 演示：转交全局 new
        }
        SizedJob get_return_object() {
            return SizedJob{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() noexcept { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
    std::coroutine_handle<promise_type> h_;
    explicit SizedJob(std::coroutine_handle<promise_type> h) : h_(h) {}
    SizedJob(const SizedJob&) = delete;
    ~SizedJob() { if (h_) h_.destroy(); }
};

SizedJob with_locals(int seed) {
    int a = seed;              // 跨挂起点 → 进帧
    double b = seed * 2.5;     // 跨挂起点 → 进帧
    char buf[64];              // 跨挂起点 → 进帧
    buf[0] = static_cast<char>(seed);
    co_await std::suspend_always{};
    // 恢复后局部变量原样还在——它们根本不在栈上
    std::cout << "恢复后：a=" << a << " b=" << b
              << " buf[0]=" << static_cast<int>(buf[0]) << "\n";
}

int main() {
    SizedJob j = with_locals(7);
    j.h_.resume();
    j.h_.resume();
}
```

`-O0` 下输出（帧大小的具体数值随编译器/标准库版本不同，不要背数字）：

```text
协程帧大小 = <某个正整数> 字节
恢复后：a=7 b=17.5 buf[0]=7
```

把 `-O0` 换成 `-O2` 再跑：本例帧生命周期严格嵌套在 main 里、大小编译期可知，编译器**可能把分配整个省略**，第一行就不打印了——这不是 bug，正是分配省略生效的现场证据。面试被问"协程一定堆分配吗"，标准答案就是"默认是，但满足嵌套+大小可知两个条件时可被省略到调用者帧里"。

## 18. 参数复制与悬空引用

协程参数处理规则（标准原文口径）：

- **按值参数**：移动或复制进协程帧 → 跨挂起点安全；
- **引用参数**：复制进帧的仍是引用 → 绑定对象若先死，恢复时就是悬空引用。

三类经典事故（**反例，都不要运行**，全部是 UB）：

```cpp
struct S {
    int i;
    Job f() { std::cout << i; co_return; }   // 成员协程：this 指针进帧
};

// 反例 1：临时对象调用成员协程
// Job h = S{0}.f();   // S{0} 在这条语句结束就销毁
// h.h_.resume();      // 协程恢复时读 i → 访问已销毁对象

// 反例 2：返回局部对象的成员协程
// Job bad() { S s{0}; return s.f(); }  // s 在 bad 返回时销毁，帧里的 this 悬空

// 反例 3：立即调用的带捕获 lambda 协程
// Job h = [i = 0]() -> Job { std::cout << i; co_return; }();
// lambda 对象在语句结束销毁，捕获的 i 随之消失，恢复时读 i 是 UB
```

对应的安全写法：

```cpp
// 修法 1/2：把需要的数据按值传进协程（参数会复制进帧）
Job good(int i) { std::cout << i << "\n"; co_return; }
// Job h = good(0);  h.h_.resume();  // 安全：i 的副本在帧里

// 修法 3：lambda 用按值参数代替捕获
// Job h = [](int i) -> Job { std::cout << i; co_return; }(0);  // 安全
```

记忆口诀：**"帧里存的是参数的副本，不是参数指向的世界"**。引用、指针、this、lambda 捕获，本质上都是"指向外部世界的引用"，外部世界的生死协程管不着。demo5 的 worker 用 `std::string name` 按值传参，就是这个规则的正确示范。

这条规则还解释了一个反直觉现象：协程局部变量的地址可以安全地存起来跨挂起点使用（它们在帧里，destroy 前一直有效）；但协程**引用参数**指向的对象不行。同样是"地址"，一个在帧内一个在帧外，命运完全不同。

## 19. 异常与协程

协程的异常处理由第 7 节的改写形状决定，分四个阶段：

1. **首次挂起前**（帧分配、参数复制、promise 构造、get_return_object）：异常直接抛给调用者，帧在栈展开中释放。此时调用者还没拿到返回对象，这是急切启动的泄漏窗口来源。
2. **函数体执行中**：未捕获异常被隐式 `catch(...)` 接住，在 catch 块里调 `promise.unhandled_exception()`。标准做法是 `exception_ = std::current_exception();` 存起来，由消费侧（get()/await_resume()/advance()）`std::rethrow_exception` 重抛——demo3/demo4 都是这个模式。
3. **initial_suspend / final_suspend / unhandled_exception 自身抛异常**：语义复杂且历史上各编译器不一致，实践铁律是**这三处保持 noexcept，别在这里抛**。
4. **重抛时机**：异常存进 promise 后，协程照常走到 final_suspend；消费侧取结果时先查异常指针再取值。

两条位置规则再强调：co_await 不能写在 catch 块里（想在异常处理中异步重试，得把 catch 逻辑挪到协程体正常流程中）；unhandled_exception 里直接 `throw;` 重抛虽然可行，但会让帧立即销毁、异常穿透 resume 调用点，破坏"resume 不抛"的假设，除非你完全掌控所有 resume 调用者，否则别这么干。

## 20. 踩坑清单

| # | 坑 | 症状 | 正确姿势 |
|---|---|---|---|
| 1 | 对 done 的协程 resume | UB，随机崩溃 | resume 前查 done()；最终挂起点只能 destroy |
| 2 | 忘记 destroy（final 挂起时） | 内存泄漏 | 返回对象 RAII 析构里 destroy |
| 3 | final_suspend 用 suspend_never 后还碰句柄 | 野指针、done() 乱答 | 要读结果就用 suspend_always |
| 4 | 拿 `operator bool()` 当"没跑完"判断 | 死循环/提前退出 | 判完成用 done()，bool 只判空 |
| 5 | 引用参数/临时对象 this/lambda 捕获 | 恢复时读已销毁对象 | 按值传参，数据复制进帧 |
| 6 | await_suspend 发布句柄后还访问 *this | 跨线程 use-after-free | 发布后立刻返回，不碰成员 |
| 7 | void 版 await_suspend 层层 resume | 深嵌套栈溢出 | 返回句柄，用对称转移 |
| 8 | 协程里写普通 return | 编译错误 | 一律 co_return |
| 9 | promise 缺 return_void 还跑完末尾 | 旧标准 UB（CWG2556 后非良构） | return_void/return_value 必居其一 |
| 10 | 多线程同时 resume 同一协程 | 数据竞争 | 同一时刻只允许一个线程执行该协程 |
| 11 | 在 catch 块/静态变量初始化器里 co_await | 编译错误 | 挪到协程体正常语句位置 |
| 12 | 立即调用的 lambda 协程带捕获 | 捕获随 lambda 销毁 | 改用按值参数 |

第 10 条展开一句：协程本身**不提供任何线程安全保证**。resume/destroy 不是原子操作，两个线程同时 resume 同一协程就是数据竞争。跨线程调度必须保证"任一时刻至多一个线程持有执行权"，句柄跨线程传递要配 release/acquire 语义（标准明确提示了这一点）。

## 21. 性能、生态与选型

**开销账本**（面试被问"协程比回调快吗"的答法）：

| 成本项 | 说明 |
|---|---|
| 帧分配 | 默认一次堆分配；可省略（第 17 节）、可换内存池 |
| 挂起/恢复 | 状态保存 + 间接跳转，接近函数调用；对称转移保证常数栈 |
| 状态机分支 | 恢复时按挂起点编号跳转，分支预测友好 |
| 对比回调 | 省掉 std::function 类型擦除与多次堆分配；代码还是同步形状 |
| 对比线程 | 无内核切换、无独立栈；十万并发连接内存占用低几个量级 |

**什么时候用协程**：IO 密集的高并发服务（连接多、每个连接逻辑是"读-算-写"的顺序流程）、惰性序列/流式处理、需要把回调地狱改回同步写法的异步代码。

**什么时候别用**：CPU 密集并行计算（用线程池）；团队没有能力维护 promise/awaiter 基础设施时（C++20 标准库没有现成 Task，直接用裸协程等于自研框架）；调用链里混着大量无法改成协程的阻塞库函数（一处阻塞，全线程协程陪葬）。

**生态现状**：asio 的 awaitable、cppcoro（Lewis Baker）、folly::coro 提供生产级 Task/Generator；io_uring + 协程是 Linux 高性能 IO 的新组合；C++23 的 std::generator 补齐了标准生成器；std::execution（P2300，sender/receiver）正在进入 C++26，与协程的互操作是后续重点。面试聊到生态，点到 asio/cppcoro/folly + C++23 generator 即可，不必展开。

## 22. 面试真题

**Q1：什么是协程？和线程的本质区别？**
三句话：协程是可以暂停和恢复的函数，暂停时局部变量保存在协程帧里不丢失。线程由内核抢占式调度、有独立栈、切换要进内核；协程由用户代码协作式调度、无独立栈、切换本质是函数返回加调用。协程不是并发执行的单位而是组织并发逻辑的单位，单线程内就能跑成千上万个协程。

**Q2：C++20 协程为什么叫无栈协程？有什么限制？**
三句话：无栈指没有独立调用栈，跨挂起点的状态存在堆上的协程帧里，而不是保留整条栈。因此它只能在协程函数体自己的挂起点挂起，不能在嵌套的普通函数调用深处挂起。这带来"传染性"：底层要挂起就得是协程，上层必须 co_await 它，一路向上传染。

**Q3：怎么判断一个函数是不是协程？哪些函数不能是协程？**
三句话：函数体出现 co_await、co_yield、co_return 任意一个就是协程，与返回类型无关。main、constexpr/consteval 函数、构造/析构函数、auto 推导返回类型的函数、可变参数函数不能是协程。协程里不能用普通 return，跑完函数体等价 co_return;。

**Q4：协程帧里存什么？一定在堆上吗？**
三句话：帧里存 promise 对象、按值复制的函数参数、挂起点编号、生命周期跨挂起点的局部变量和临时对象。默认用 operator new 堆分配，promise 可自定义分配器。当帧生命周期严格嵌套在调用者内且调用点已知帧大小时，编译器可把分配省略进调用者栈帧，所以"一定堆分配"是错的。

**Q5：promise_type 是干什么的？必需接口有哪些？**
三句话：promise 是协程的行为控制器，编译器在启动、返回、异常、挂起等关键节点回调它的方法，库作者借此定制协程语义。必需接口是 get_return_object、initial_suspend、final_suspend、return_void 或 return_value 二选一、unhandled_exception。可选接口有 yield_value（支持 co_yield）、await_transform（拦截 co_await）、自定义 operator new 等；它与 std::promise 毫无关系。

**Q6：initial_suspend 和 final_suspend 返回 suspend_always/suspend_never 各是什么效果？**
三句话：initial 返回 always 是惰性启动（调用只建帧不执行），返回 never 是急切启动（立即执行到第一个挂起点）；惰性更利于异常安全和省掉无用计算。final 返回 always 则结束后帧保留、可安全读结果、由外部 destroy；返回 never 则帧自动销毁、句柄立刻失效。主流 Task 类型推荐 final 挂起，配合 RAII 析构 destroy，还利于编译器做分配省略。

**Q7：co_await 一个对象时发生了什么？**
三句话：先经 promise.await_transform（若有）和 operator co_await（若有）找到 awaiter，然后依次问 await_ready、await_suspend、await_resume。await_ready 为 true 则跳过挂起直接取结果；为 false 则协程完全挂起后调 await_suspend(handle)，由它安排谁来恢复。await_suspend 返回 void 表示挂起返回调用者，返回 bool 按真假决定是否立即恢复，返回句柄则对称转移尾调用恢复该句柄；最后 await_resume 的返回值就是整个 co_await 表达式的值。

**Q8：什么是对称转移？解决什么问题？**
三句话：对称转移是 await_suspend 返回 coroutine_handle 的形式，编译器保证以尾调用恢复目标协程，先弹当前栈帧再跳转。它解决了 void 版 await_suspend 内部直接 resume 导致栈随协程嵌套深度线性增长、最终栈溢出的问题。配套的 noop_coroutine 表示不转移给任何协程、直接返回到 resume 的调用者，用于终止转移链。

**Q9：co_yield 等价于什么？手写生成器的要点？**
三句话：co_yield expr 完全等价 co_await promise.yield_value(expr)。生成器的 promise 在 yield_value 里存值并返回 suspend_always，initial/final 都挂起，用 return_void 收尾。外部包装成 RAII 类型：resume 一次取一个值，done() 判耗尽，析构 destroy；C++23 已有标准 std::generator。

**Q10：协程的引用参数为什么危险？怎么避免？**
三句话：按值参数会被复制进协程帧，跨挂起点安全；引用参数复制进帧的仍是引用，绑定对象先销毁就成悬空引用。典型事故是临时对象调成员协程（this 悬空）、返回局部对象的成员协程、立即调用的带捕获 lambda 协程。修法统一：把数据按值传参，让副本进帧；lambda 用按值参数代替捕获。

**Q11：协程里抛异常会怎样？**
三句话：函数体的未捕获异常被编译器生成的 catch(...) 接住，回调 promise.unhandled_exception()，标准做法是存 std::current_exception()。协程照常走到 final_suspend，消费侧取结果时先查异常指针并 rethrow_exception，把异常传回消费上下文。首次挂起前的异常直接抛给调用者；initial/final_suspend 和 unhandled_exception 自身应保持 noexcept。

**Q12：coroutine_handle 是 RAII 的吗？done() 和 operator bool 有什么区别？**
三句话：不是，它像裸指针，可随意拷贝但不管理帧生命周期，必须有人显式 destroy（或 final 不挂起时自动销毁）。done() 判断协程是否停在最终挂起点（跑完了），operator bool 只判断句柄是否非空。拿 operator bool 当"没跑完"用是经典 bug；对 done 的协程 resume、对运行中的协程 destroy 都是 UB。

## 23. 参考资料

本章知识点覆盖对照以下公开资料，正文与全部示例代码为原创重写，未整段复制任何来源：

1. cppreference 中文镜像：协程（C++20）语言规则、执行流程、动态分配、Promise、co_await/co_yield 展开与限制 —— https://cppreference.cn/w/cpp/language/coroutines
2. David Mazières（Stanford），My tutorial and take on C++20 coroutines：从零手写 counter/生成器的教程式推导、final_suspend 选择与段错误演示 —— https://www.scs.stanford.edu/~dm/blog/c++-coroutines.pdf
3. Lewis Baker，C++ Coroutines: Understanding Symmetric Transfer：栈溢出问题、P0913 对称转移、尾调用条件、noop_coroutine —— https://lewissbaker.github.io/2020/05/11/understanding_symmetric_transfer
4. Lewis Baker，C++ Coroutines: Understanding the promise type：promise 全接口、生命周期各阶段、coroutine_traits、await_transform/yield_value —— https://lewissbaker.github.io/2018/09/05/understanding-the-promise-type

## 上一节 | 下一节

- 上一节：[3.5 多线程编程](../multithreading/README.md) —— 线程是抢占式并行，协程是协作式并发，两章对照着读效果最好
- 下一节：[4.1 Linux 基础与排障命令](../../04-linux/01-basics/README.md) —— 进入 Linux 开发部分

> 我是青松与桑叶。协程这章的样板代码多，但骨架就一副：返回对象管生命周期，promise 管行为，awaiter 管挂起后的安排。把 demo1 到 demo5 亲手敲一遍，面试手写 Task 和调度器就不慌了。有错误欢迎提 Issue，觉得有用请给仓库点个 Star。
