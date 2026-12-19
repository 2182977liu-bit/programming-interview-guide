# 编程面试八股文完全指南（C/C++ · Java · Python · Go）

> 作者：青松与桑叶 | 每个知识点都有示例代码，跟着敲就能会

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![更新方式](https://img.shields.io/badge/更新-每日自动扩写-green.svg)]()

---

## 写在前面

大家好，我是青松与桑叶。写这个项目的初衷很简单——当年我自己准备 C/C++ 面试的时候，翻遍了网上的各种资料，发现一个很头疼的问题：市面上的八股文要么只有题目没有讲解，看完之后还是云里雾里；要么只有理论没有代码，看完之后根本不知道怎么用。更别提那些直接甩一堆标准答案让你背的，背完转头就忘。

所以我想做一个不一样的教程。我的教学理念很简单：**每个知识点 = 通俗讲解 + 示例代码 + 面试真题 + 踩坑提醒**。我不会上来就甩一堆专业术语吓你，而是先用大白话把概念讲清楚，再给你一段可以编译运行的代码，让你自己动手敲一遍。最后再告诉你面试官一般怎么考这个知识点，怎么回答才能拿高分。这样学下来，你不仅记住了，而且真正理解了。

和其他项目相比，本教程最大的特点就是"保姆级"——不会跳过任何中间步骤，不会假设你已经懂了什么前置知识。每一个概念都是从零开始讲起，代码里的每一行都有中文注释。如果你是零基础或者基础薄弱，跟着这个教程一步步学下来，面试的时候一定能自信地回答出来。

从 2026 年 12 月起，这个项目不再只服务 C/C++ 岗位：配套题库新增了 **Java、Python、Go** 三个「语言扩展包」，考点从 JavaGuide、interview_python、interview-go 等社区公认的开源题库中筛选，再按本仓库的风格用自己的话重写——同样是大白话讲解、可运行示例、答题脚本四段式。项目也因此更名为「编程面试八股文完全指南」。

## 你将收获

- 📖 系统掌握 C/C++ 面试高频知识点
- 💻 每个知识点都有可编译运行的示例代码
- 🎯 知道面试官在考什么、怎么答才能拿高分
- 🧠 理解底层原理，不只是死记硬背
- ⚡ STL、模板、智能指针等现代C++核心知识
- 🐧 Linux 常用命令、系统编程与线上排障
- 🔧 多线程、网络编程、IO 多路复用等实战技能
- 📝 真实面试真题 + 标准答案
- 🚀 从八股文到工程实战的完整知识体系
- ☕ Java 高频考点：集合、并发、JVM 一条链路讲透
- 🐍 Python 语言特性：GIL、GC、装饰器、拷贝语义
- 🐹 Go 并发内核：GPM 调度、channel、逃逸分析

## 适合谁读

- 准备 C/C++ 岗位面试的求职者
- 想系统复习 C/C++ 基础的开发者
- 准备 Linux 后端 / 嵌入式 / 系统开发岗位的同学
- 在校学生，想为秋招/春招做准备
- 从其他语言转 C++ 或转 Linux 开发的工程师
- 准备 Java / Python / Go 后端岗位面试的同学（见题库 08～10 模块）

## 学习路线图

```
C语言基础 → C++面向对象 → C++进阶 ─┐
                                    ├→ Linux 开发 → 操作系统 → 网络 → 数据库 → 工程与系统设计
                                    ┘
```

前三个部分打语言底子，后五个部分是岗位方向：Linux 开发、后端、嵌入式、系统软件都绕不开。Java / Python / Go 三个语言扩展包不占这条路线，直接看下方配套题库的 08～10 模块，按目标岗位取用。

### 第一部分：C语言基础

| 章节 | 标题 | 核心内容 | 状态 |
|------|------|----------|------|
| 1.1 | [指针与引用](docs/01-c-basics/pointer/README.md) | 指针本质、多级指针、函数指针、指针与引用区别 | ✅ |
| 1.2 | [数组与字符串](docs/01-c-basics/array/README.md) | 数组内存布局、字符串操作、越界问题 | ✅ |
| 1.3 | [内存管理](docs/01-c-basics/memory/README.md) | malloc/free、内存泄漏、堆栈区别、内存对齐 | ✅ |
| 1.4 | [struct与union](docs/01-c-basics/struct/README.md) | 结构体内存对齐、位域、大小端 | ✅ |
| 1.5 | [预处理与编译链接](docs/01-c-basics/string/README.md) | 宏定义、条件编译、编译链接过程 | ✅ |

### 第二部分：C++面向对象

| 章节 | 标题 | 核心内容 | 状态 |
|------|------|----------|------|
| 2.1 | [类与对象](docs/02-cpp-oop/class/README.md) | 构造/析构函数、拷贝控制、this指针 | ✅ |
| 2.2 | [继承与组合](docs/02-cpp-oop/inheritance/README.md) | 单继承/多继承、虚继承、菱形问题 | ✅ |
| 2.3 | [多态与虚函数](docs/02-cpp-oop/polymorphism/README.md) | 虚函数表、纯虚函数、动态绑定原理 | ✅ |
| 2.4 | [智能指针](docs/02-cpp-oop/smart-pointer/README.md) | unique_ptr/shared_ptr/weak_ptr、循环引用 | ✅ |
| 2.5 | [虚函数深度剖析](docs/02-cpp-oop/virtual/README.md) | 虚函数表内存布局、多重继承下的vtable | ✅ |

### 第三部分：C++进阶

| 章节 | 标题 | 核心内容 | 状态 |
|------|------|----------|------|
| 3.1 | [STL容器与算法](docs/03-cpp-advanced/stl/README.md) | vector 扩容与均摊复杂度、deque 分段结构、map/unordered_map 底层、allocator、迭代器失效、emplace_back | ✅ |
| 3.2 | [模板编程](docs/03-cpp-advanced/template/README.md) | 函数/类/变参模板、全特化与偏特化、SFINAE 与 enable_if、if constexpr、C++20 Concepts、两阶段查找、代码膨胀 | ✅ |
| 3.3 | [右值引用与移动语义](docs/03-cpp-advanced/move-semantics/README.md) | 左值/纯右值/将亡值、移动构造与移动赋值、std::move、万能引用与 std::forward、RVO/NRVO、noexcept | ✅ |
| 3.4 | [Lambda 与函数对象](docs/03-cpp-advanced/lambda/README.md) | 捕获列表、mutable、初始化捕获、this 生命周期、泛型 Lambda、std::function 类型擦除与开销 | ✅ |
| 3.5 | [多线程编程](docs/03-cpp-advanced/multithreading/README.md) | std::thread、数据竞争、mutex 与 RAII 锁、死锁、条件变量、std::atomic、内存序与性能实践 | ✅ |
| 3.6 | [C++20 协程](docs/03-cpp-advanced/coroutines/README.md) | 协程帧与挂起恢复、co_await/co_return、Promise 与 Awaiter、手写最小任务调度 | ✅ |

### 第四部分：Linux 开发（新增）

| 章节 | 标题 | 核心内容 | 状态 |
|------|------|----------|------|
| 4.1 | [Linux 基础与排障命令](docs/04-linux/01-basics/README.md) | inode、权限位、软硬链接、进程与信号、CPU/内存/磁盘/网络排查、管道重定向 | ✅ |
| 4.2 | [文件 IO 与系统调用](docs/04-linux/02-file-io/README.md) | open/read/write、缓冲区、fsync、mmap、零拷贝 | ✅ |
| 4.3 | [进程与线程（Linux 视角）](docs/04-linux/03-process-thread/README.md) | fork/exec/wait、僵尸与孤儿、线程模型、CPU 亲和性 | ✅ |
| 4.4 | [进程间通信](docs/04-linux/04-ipc/README.md) | 管道、消息队列、共享内存、信号量、Unix Socket | ✅ |
| 4.5 | [Shell 与自动化](docs/04-linux/05-shell/README.md) | 常用脚本、cron、systemd/openrc、日志切割 | ✅ |
| 4.6 | [eBPF 与可观测性](docs/04-linux/06-ebpf/README.md) | BPF 虚拟机与验证器、bpftrace/BCC 实战、内核观测原理 | ✅ |

### 第五部分：操作系统

| 章节 | 标题 | 核心内容 | 状态 |
|------|------|----------|------|
| 5.1 | [虚拟内存与页表](docs/05-os/01-virtual-memory/README.md) | 分页、缺页中断、TLB、多级页表 | ✅ |
| 5.2 | [进程调度](docs/05-os/02-scheduling/README.md) | 上下文切换、CFS、优先级、实时调度 | ✅ |
| 5.3 | [内存管理与 OOM](docs/05-os/03-memory-oom/README.md) | 伙伴系统、slab、swap、OOM killer | ✅ |
| 5.4 | [死锁与并发控制](docs/05-os/04-deadlock/README.md) | 四个必要条件、银行家算法、锁的实现 | ✅ |

### 第六部分：网络

| 章节 | 标题 | 核心内容 | 状态 |
|------|------|----------|------|
| 6.1 | [TCP/IP 基础](docs/06-network/01-tcp-ip/README.md) | 三次握手四次挥手、状态机、TIME_WAIT、粘包 | ✅ |
| 6.2 | [Socket 编程](docs/06-network/02-socket/README.md) | 阻塞/非阻塞、Reactor/Proactor、epoll 原理 | ✅ |
| 6.3 | [HTTP 与 HTTPS](docs/06-network/03-http/README.md) | 报文结构、缓存、长连接、TLS 握手 | ✅ |
| 6.4 | [网络排障](docs/06-network/04-troubleshooting/README.md) | tcpdump、ss、抓包分析、常见超时定位 | ✅ |

### 第七部分：数据库

| 章节 | 标题 | 核心内容 | 状态 |
|------|------|----------|------|
| 7.1 | [MySQL 索引与事务](docs/07-database/01-index-transaction/README.md) | B+ 树、聚簇索引、MVCC、隔离级别 | ✅ |
| 7.2 | [Redis](docs/07-database/02-redis/README.md) | 数据结构、持久化、缓存穿透/击穿/雪崩 | ✅ |
| 7.3 | [SQL 优化](docs/07-database/03-sql-optimization/README.md) | 执行计划、慢查询、分库分表 | ✅ |

### 第八部分：工程与系统设计

| 章节 | 标题 | 核心内容 | 状态 |
|------|------|----------|------|
| 8.1 | [设计模式](docs/08-engineering/01-design-patterns/README.md) | 单例、工厂、观察者、RAII 惯用法 | ✅ |
| 8.2 | [高并发系统](docs/08-engineering/02-high-concurrency/README.md) | 限流、降级、幂等、一致性哈希 | ✅ |
| 8.3 | [调试与性能分析](docs/08-engineering/03-debugging-profiling/README.md) | gdb、perf、valgrind、火焰图 | ✅ |
| 8.4 | [CMake 与构建体系](docs/08-engineering/04-cmake-build/README.md) | 现代 CMake 目标思维、依赖管理、交叉编译、工程组织 | ✅ |
| 8.5 | [内存池与高性能组件设计](docs/08-engineering/05-memory-pool/README.md) | 定长/变长内存池、对象池、无锁队列 | ✅ |

> ✅ = 已完成 | 🚧 = 编写中 | ⏳ = 计划中

## 更新机制

这个仓库不只靠手工更新：项目里有一个每日定时任务，自动读取上面的路线图，找到**第一个 🚧 章节**，去公开资料里搜集该主题的高频考点，再用自己的话重写成一篇教程，补到对应路径并把状态改成 ✅。

- 一次只写一章，不覆盖已经完成的 ✅ 章节；
- 每篇末尾列出参考来源，正文与示例为原创；
- 代码遵循现有风格：可直接编译运行、逐行中文注释；
- 想先看哪一章，开 Issue 点单即可，会优先排期。

## 配套题库：面试题全解手册（10 模块 · 88 题）

教程负责把原理讲透，手册负责在面试桌上怎么说。两套内容互为补充：

| 模块 | 题量 | 覆盖要点 | 入口 |
|---|---|---|---|
| 01 基础与语法 | 13 | 三大特性、指针/引用、struct/class/union、static/const、extern C、volatile、inline 与宏、auto/decltype、sizeof/strlen、浮点比较、变量作用域、四种 cast | [阅读](handbook/01-basics/README.md) |
| 02 面向对象 | 11 | 构造函数、虚析构、重载/重写、多态、虚函数与纯虚函数、虚表、多重继承与菱形继承、final、深浅拷贝、this、单例 | [阅读](handbook/02-oop/README.md) |
| 03 内存管理 | 7 | 堆与栈、new/malloc、free/delete、placement new、泄漏/野指针/越界、碎片与溢出 | [阅读](handbook/03-memory/README.md) |
| 04 智能指针 | 3 | 三种指针选型、控制块与引用计数、线程安全性 | [阅读](handbook/04-smart-pointer/README.md) |
| 05 C++11 与现代 C++ | 11 | 新特性全景、多线程库、左右值引用、移动语义、完美转发、move/forward、Lambda、仿函数性能、RAII、异常、协程 | [阅读](handbook/05-modern-cpp/README.md) |
| 06 STL 与容器 | 8 | 容器分类选型、allocator、迭代器失效、map/unordered_map、底层实现、rehash、vector 扩容、emplace_back | [阅读](handbook/06-stl/README.md) |
| 07 并发与 I/O | 2 | 互斥锁与自旋锁、select/poll/epoll | [阅读](handbook/07-concurrency-io/README.md) |
| 08 Java 高频核心 | 12 | ==/equals 与 hashCode 契约、Integer 缓存、String 不可变、接口/抽象类、ArrayList/LinkedList、HashMap 与 ConcurrentHashMap、volatile/synchronized、线程池、JVM 内存区域、分代与晋升、双亲委派 | [阅读](handbook/08-java/README.md) |
| 09 Python 高频核心 | 11 | 传参语义、is/==、深浅拷贝、迭代器/生成器、闭包/装饰器、类变量、三种方法、GIL、GC 三件套、LEGB、下划线命名 | [阅读](handbook/09-python/README.md) |
| 10 Go 高频核心 | 10 | GPM 调度、CSP/channel、关闭 channel 读写、select、defer、内存逃逸、range 闭包（Go 1.22 分水岭）、map 并发、slice 扩容、组合与接收者 | [阅读](handbook/10-go/README.md) |

每题统一四段结构：**场景还原 → 三句话版本 → 展开讲 → 高频追问**。手册是"答题脚本"，凡是与教程正文重合的知识点（比如 STL 与 [第 3 章 3.1](docs/03-cpp-advanced/stl/README.md)），以教程的展开与推导为准。

08～10 为**语言扩展包**：考点筛选参考 JavaGuide、interview_python、interview-go 等开源项目，正文与示例为本仓库原创重写，每篇文末附来源。跨语言的同构知识点（逃逸分析、分代 GC、装箱缓存陷阱、弱引用破循环）会互相引用对照，多语言读者可以串起来记。

## 每个知识点包含什么

- **通俗讲解**：用大白话解释概念，配合内存图/流程图
- **示例代码**：可编译运行的 C/C++ 代码，附详细注释
- **面试真题**：真实面试中如何考这个知识点
- **标准答案**：面试官想听到的回答
- **踩坑提醒**：常见的错误和误区

## 快速开始

每个知识点的代码都可以直接编译运行：

**C语言代码：**

```bash
gcc -Wall -o demo demo.c && ./demo
```

**C++代码：**

```bash
g++ -std=c++17 -Wall -o demo demo.cpp && ./demo
```

**Java代码（题库 08 模块）：**

```bash
javac Demo.java   # 编译：生成 Demo.class 字节码（需要 JDK，只装 JRE 没有 javac）
java Demo         # 运行：JVM 加载字节码执行，类名不带 .class 后缀
```

**Python代码（题库 09 模块）：**

```bash
python3 demo.py   # 直接解释执行，无需编译；示例基于 Python 3
```

**Go代码（题库 10 模块）：**

```bash
go run demo.go                # 编译并运行一步完成，适合快速验证
go run -race demo.go          # 开启竞态检测：并发代码提交前务必跑一遍
go build -gcflags=-m demo.go  # 打印编译器逃逸分析/内联决策（Go 篇第 6 题用到）
```

**Linux 章节的命令**：在任意 Linux 环境（物理机、容器、WSL）里直接粘贴执行；涉及改系统状态的命令都标注了「只读」或「慎用」。

## 推荐学习资源

1. **《C Primer Plus》** — C语言入门经典，讲解非常详细，适合零基础
2. **《C++ Primer》** — C++入门圣经，内容全面，但比较厚，建议当工具书翻阅
3. **《Effective C++》** — C++进阶必读，55条具体建议，面试高频考点来源
4. **《STL源码剖析》** — 侯捷老师经典之作，深入理解STL底层实现
5. **《深入理解计算机系统》（CSAPP）** — 理解计算机底层原理，面试操作系统类问题的必备
6. **《Unix环境高级编程》（APUE）** — Linux/Unix编程圣经，网络编程和系统编程必读
7. **《Linux 内核设计与实现》** — 理解调度、内存、文件系统的入口
8. **man7.org / cppreference.com** — 最权威的在线参考，手册优先于博客
9. **LeetCode** — 算法题刷题平台，C/C++岗位面试必刷
10. **[JavaGuide](https://github.com/Snailclimb/JavaGuide)** — Java 面试开源题库标杆，覆盖集合/并发/JVM/Spring（Java 篇考点来源之一）
11. **[advanced-java](https://github.com/doocs/advanced-java)** — 高并发/分布式/中间件进阶题库，与本仓库数据库、工程章节互补
12. **[interview_python](https://github.com/taizilongxu/interview_python)** — 经典中文 Python 面试题库（Python 篇主要考点来源）
13. **[interview-go](https://github.com/lifei6671/interview-go) / [golangFamily](https://github.com/xiaobaiTech/golangFamily)** — Go 面试题集合与知识图谱（Go 篇考点来源）

## 常见问题

**Q：这个教程适合零基础吗？**

A：适合。本教程从最基础的概念讲起，不会跳过任何中间步骤。但如果你完全没有编程经验，建议先学一门简单的语言（比如Python）入门，再来学C/C++会轻松很多。

**Q：代码用什么编译器？**

A：教程中的代码使用 GCC/G++ 编译，C语言代码用 `gcc` 编译，C++代码用 `g++ -std=c++17` 编译。Linux 章节在任意常见发行版上都能复现，命令差异会单独标注。

**Q：需要按顺序学习吗？**

A：语言部分建议按顺序；Linux / 操作系统 / 网络 这几部分可以按岗位需求跳读，但面试前建议把 TCP、进程线程、内存这三块补齐。

**Q：面试只背这些够吗？**

A：八股文只是面试的一部分，除了基础知识，你还需要刷算法题（LeetCode）、准备项目经验介绍、了解目标公司的技术栈。本教程帮你打牢基础，让你在面试中不会因为基础问题丢分。

**Q：这个教程只适合 C/C++ 岗位吗？**

A：语言基础部分（第一~三部分）是 C/C++ 专属；Linux/操作系统/网络/数据库/工程部分对所有后端岗位通用；题库 08～10 模块分别覆盖 Java/Python/Go 高频考点，按目标岗位取用即可。

**Q：发现错误怎么办？**

A：欢迎提 Issue 或者 Pull Request，我会尽快修正。大家一起完善这个教程，帮助更多人。

## 贡献指南

欢迎各种形式的贡献：

1. **修正错误**：发现内容有误，直接提 Issue 或 PR
2. **补充内容**：添加新的知识点、面试题、代码示例
3. **点单章节**：想要哪个方向的内容，开 Issue 说一声
4. **改进表达**：让讲解更通俗易懂，代码注释更清晰

提交 PR 前，请确保：
- 代码可以编译运行
- 内容全部使用中文
- 没有拼写和语法错误
- 遵循现有的文档风格

## 致谢

感谢所有开源教程的作者们，是你们的无私分享让学习变得更容易。特别感谢侯捷老师、CSAPP的作者们，你们的著作是这个教程的重要参考。语言扩展包站在开源社区的肩膀上：感谢 JavaGuide（Snailclimb）、advanced-java（doocs）、CS-Notes（CyC2018）、interview_python（taizilongxu）、interview-go（lifei6671）、golangFamily（xiaobaiTech）等项目的作者与维护者。

## 许可证

本项目基于 [MIT 许可证](LICENSE) 开源，你可以自由使用、修改和分发。

## 关于作者

**青松与桑叶** — 一个热爱编程的普通开发者，相信好的教程应该像朋友手把手教你一样，而不是冷冰冰地甩一堆概念。希望这个教程能帮助你在编程学习与面试的路上少走弯路，顺利拿到心仪的 Offer。
