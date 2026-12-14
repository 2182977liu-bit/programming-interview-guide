# Go 面试题精讲 · 高频核心 10 题

> 每题结构：**场景还原 → 三句话版本 → 展开讲 → 高频追问**，按面试节奏组织，可直接当答题脚本用。
> 本篇为「语言扩展包」：考点筛选与知识组织参考了 interview-go、golangFamily 等开源项目（来源见文末），正文与示例为本仓库原创重写。

## 本篇目录

1. goroutine 与线程、GPM 调度模型
2. CSP 与 channel：通过通信共享内存
3. 对已关闭 channel 读写会怎样
4. select 的三条原则与随机性
5. defer 执行顺序与参数求值时机
6. 内存逃逸分析
7. range 循环变量与闭包陷阱（Go 1.22 分水岭）
8. map 并发安全与 sync.Map
9. slice、array 与 append 扩容
10. Go 的"继承"：组合与方法接收者

---

### 1. goroutine 与线程、GPM 调度模型

**场景还原**：Go 面试的开场必考。"goroutine 为什么轻量"答"栈小"只拿一半分，面试官要你把 **G、P、M 三个角色和调度链路**讲出来——这是 Go 高并发的发动机舱。

#### 三句话版本

- goroutine 是**用户态执行体**：初始栈约 2KB 且可增长（线程栈通常 1～8MB 固定），切换在用户态完成、不进内核，成本比线程切换低一个数量级。
- GPM：**G** = goroutine（保存栈与调度现场的结构体 g）；**P** = 逻辑处理器（数量默认 = GOMAXPROCS = 核数，持有本地待运行队列，容量 256）；**M** = 内核线程（真正执行代码的实体，必须绑定 P 才能跑 G）。
- 调度链路：新 G 优先入某个 P 的本地队列，满了进全局队列；M 先取本地、再取全局、最后**去别的 P 偷一半**（work stealing）；实在没活，M 与 P 解绑休眠。

#### 展开讲

**为什么需要 P 这个中间层？** 早期 Go 只有 G-M 两层，全局队列一把大锁，扩展性差。插入 P 后：每个 P 自带本地队列（多数操作免锁）、M 只有绑定 P 才能执行 G——P 的数量就限制了"同时执行 Go 代码"的并行度，M 的数量则可以超过 P（阻塞在系统调用里的 M 不占 P）。

**两个关键场景**（面试官最爱的追问点）：

1. **系统调用**：G 陷入 syscall 时 M 陪着一起阻塞，此时 P 会**与该 M 解绑（hand off）**，找一个空闲 M（或新建）继续跑队列里其他 G——一个 G 阻塞绝不拖累整个 P。syscall 返回后，原 G 要重新找 P：有空闲 P 就绑定继续跑，没有就进全局队列排队。
2. **channel 阻塞**：G 在 channel 上等数据时，只是 G 被挂起（gopark），M 转身去跑别的 G——**用户态挂起，线程不阻塞**。这是"百万 goroutine"可行的根基。

**抢占**：Go 1.14 起支持**异步抢占**——监控线程 sysmon（不需要 P 的独立 M）发现某个 G 连续跑超过约 10ms，就向对应 M 发信号强制让出，纯计算死循环不再饿死其他 G。

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
)

func main() {
    runtime.GOMAXPROCS(4)          // P 的数量设为 4（默认等于 CPU 核数）
    var wg sync.WaitGroup          // 等待组：等所有 goroutine 干完活
    for i := 0; i < 10; i++ {
        wg.Add(1)                  // 计数器 +1，必须在 go 之前调用
        go func(i int) {           // 传参拷贝，避免闭包共享循环变量（见第 7 题）
            defer wg.Done()        // 干完活计数器 -1
            fmt.Println("worker", i)
        }(i)
    }
    wg.Wait()                      // 阻塞到计数器归零
}
```

对照 C++：std::thread 是 1:1 内核线程（[3.5 多线程编程](../../docs/03-cpp-advanced/multithreading/README.md)），开一万个就有一万个内核调度实体；Go 是 M:N 模型，一万个 G 可能只压在几个 M 上。

#### 高频追问

**Q：GOMAXPROCS 设得越大越好吗？**
不是。它决定并行执行 Go 代码的上限，超过核数只会增加调度与缓存竞争；容器里还要注意默认读的是宿主机核数（新版本已逐步感知 cgroup 配额）。

**Q：goroutine 泄漏怎么发生、怎么排查？**
最常见：向无人接收的 channel 发送 / 从无人的 channel 接收，G 永远挂着；或忘了退出信号的死循环。用 `runtime.NumGoroutine()` 监控数量、pprof 的 goroutine profile 看阻塞栈。

**Q：为什么拿不到 goroutine id？**
官方刻意把 goid 设为私有，防止开发者按 id 做线程局部存储（goroutine-local storage），逼你用 context 显式传值——这是设计哲学不是技术限制。

---

### 2. CSP 与 channel：通过通信共享内存

**场景还原**："Go 并发和其他语言有什么本质不同？"标准答案是那句口号，但面试官接着问："无缓冲和有缓冲 channel 区别？什么时候用锁什么时候用 channel？"

#### 三句话版本

- Go 遵循 **CSP 模型**（Communicating Sequential Processes）：并发实体不直接摸共享内存，而是通过 **channel 传递消息**——"不要通过共享内存来通信，要通过通信来共享内存"。
- **无缓冲 channel 是同步点**：发送方阻塞到有接收方拿走（收发双方形成 happens-before）；**有缓冲 channel 是异步队列**：缓冲未满发送不阻塞，未空接收不阻塞。
- 经验法则：**传递数据所有权用 channel，保护共享状态用 sync.Mutex**——channel 不是万能替代品，计数器/缓存这类场景锁更简单高效。

#### 展开讲

```go
package main

import "fmt"

func main() {
    done := make(chan struct{})        // 无缓冲：常用于信号通知，struct{} 零内存
    data := make(chan int, 3)          // 有缓冲：最多囤 3 个元素

    go func() {
        defer close(done)              // 关闭表示"不会再发"，接收方立刻解除阻塞
        for i := 1; i <= 3; i++ {
            data <- i                  // 缓冲未满，不阻塞
        }
        close(data)                    // 只由发送方关闭！
    }()

    for v := range data {              // range 持续接收，直到 channel 关闭且取空
        fmt.Println("收到", v)
    }
    <-done                             // 等结束信号
}
```

**无缓冲的同步语义**是重点：`ch <- v` 完成，意味着接收方**已经拿到** v——这不只是传值，还建立了内存可见性保证（发送前的写对接收后的读可见）。有缓冲则只保证"入队成功"，不保证对方已处理。

**channel 底层**（runtime.hchan）：环形缓冲 buf + 发送等待队列 sendq + 接收等待队列 recvq + 一把互斥锁。所以 channel 本身是加锁实现的通信原语——"channel 无锁"是常见误区；它的价值在语义（所有权转移、同步点），不在免锁。

#### 高频追问

**Q：channel 和 Mutex 性能谁好？**
高频短临界区（计数、map 读写）Mutex 更快；跨 goroutine 流水线、扇入扇出、超时控制（配 select + time.After）channel 表达力碾压。先选语义正确的，再谈性能。

**Q：怎么优雅地广播"全部退出"？**
close(done)：关闭会让**所有**接收者同时解除阻塞（收到零值），一对多广播的标准姿势；更完整的方案是 context.WithCancel。

**Q：向 channel 发送指针要注意什么？**
所有权要真的交出去：发送后原 goroutine 不要再读写该对象，否则 CSP 退化成共享内存，数据竞争照旧（go run -race 能查出来）。

---

### 3. 对已关闭 channel 读写会怎样

**场景还原**：一行八股："写已关闭的 channel 会怎样？读呢？"背结论容易，面试官会让你**用输出证明**，再补一刀"nil channel 呢？"——三连问过滤掉一半人。

#### 三句话版本

- **写已关闭的 channel：直接 panic**（send on closed channel），runtime 在 chansend 里检查 closed 标志后主动抛。
- **读已关闭的 channel：永不阻塞**。缓冲里还有存货 → 正常读出且 ok=true；取空之后 → 立刻返回**元素类型零值**且 ok=false。
- nil channel：读、写都**永久阻塞**；close(nil) 和重复 close 都 panic。

#### 展开讲

```go
package main

import "fmt"

func main() {
    ci := make(chan int, 3)
    ci <- 1
    close(ci)                      // 关闭时缓冲里还剩一个 1

    v, ok := <-ci
    fmt.Println(v, ok)             // 1 true  —— 存货正常读出
    v, ok = <-ci
    fmt.Println(v, ok)             // 0 false —— 取空后返回 int 零值，ok=false
    v, ok = <-ci
    fmt.Println(v, ok)             // 0 false —— 之后每次都这样，永不阻塞

    // ci <- 2                     // 放开这行：panic: send on closed channel
}
```

**为什么这么设计**：读端需要区分"channel 关了"和"来了个零值"，所以有 ok 第二返回值（`v, ok := <-ch`）；写端无法安全判断"是否已关闭再写"（判断和写之间可能被别人 close，天然竞态），干脆 panic 快速失败。**关闭原则：只由发送方关闭、且只关一次**；多发送方场景用额外的 stop channel 或 sync.Once 协调，不要抢着 close 数据 channel。

**nil channel 的妙用**：select 里把某个 case 的 channel 置 nil，等于**动态禁用该分支**（永久阻塞的 case 永远不会被选中）——合并两个流时，谁先取空就把谁置 nil，是进阶笔试的经典解法。

#### 高频追问

**Q：怎么安全地判断 channel 是否关闭？**
没有可靠的"先检查再操作"API，v, ok 里的 ok 是唯一正道；任何 IsClosed() 式的封装都有竞态窗口。

**Q：close 之后 range 会退出吗？**
会。range ch 等价于持续接收直到 ok=false，所以"发送方 close + 接收方 range"是最常见的收尾协议。

---

### 4. select 的三条原则与随机性

**场景还原**：给一段两个 case 都就绪的 select，问输出——答案是"不确定"。敢答"确定"的人基本没写过并发 Go。这题考 select 语义 + 用它实现超时/非阻塞。

#### 三句话版本

- select 同时等多个 channel 操作：**任一 case 就绪立即执行；多个就绪伪随机挑一个；都不就绪走 default；没有 default 就阻塞**。
- 随机是**故意的**：防止按书写顺序造成饥饿，保证各分支公平。
- 三大惯用法：`case <-time.After(d)` 超时控制；`default` 非阻塞尝试；`case <-ctx.Done()` 取消传播。

#### 展开讲

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    a := make(chan int, 1)
    b := make(chan string, 1)
    a <- 1
    b <- "hello"

    select {                       // 两个 case 都就绪：伪随机选一个
    case v := <-a:
        fmt.Println("int:", v)
    case v := <-b:
        fmt.Println("str:", v)     // 多跑几次，两个分支都会出现
    }

    // 超时控制：任务 200ms 才回，100ms 就放弃
    slow := make(chan int)
    go func() { time.Sleep(200 * time.Millisecond); slow <- 42 }()
    select {
    case v := <-slow:
        fmt.Println("拿到", v)
    case <-time.After(100 * time.Millisecond):
        fmt.Println("超时")        // 必然走这里
    }

    // 非阻塞尝试：default 让 select 永不等待
    select {
    case v := <-slow:
        fmt.Println(v)
    default:
        fmt.Println("暂时没数据，先干别的")
    }
}
```

**细节**：select 的每个 case 必须是 channel 收发操作；空 `select{}` 永久阻塞（main 里会报 deadlock）。time.After 每次调用新建 timer，高频循环里应复用 time.NewTimer 并 Stop，避免 timer 堆积（老版本的著名内存坑）。

#### 高频追问

**Q：select 怎么实现"优先级"？**
原生不支持优先级；惯用两层 select：先单独 select 高优 channel + default，default 里再 select 全部——高优有货必先处理。

**Q：for-select 里怎么退出？**
`for { select { case <-ctx.Done(): return; case v := <-ch: ... } }`，用 context 或 stop channel 通知；注意 break 只跳出 select 不跳出 for，要 return 或带标签 break。

---

### 5. defer 执行顺序与参数求值时机

**场景还原**：defer 三连问："执行顺序？""参数什么时候求值？""panic 了还执行吗？"最后甩一道 defer + 自增 + 返回值的组合笔试题，全对的人不多。

#### 三句话版本

- defer **后进先出**（栈式）；注册时机是执行到 defer 语句那一刻，执行时机是**函数 return 之后、真正返回调用方之前**。
- **参数在注册时立即求值**（值拷贝定死）；闭包方式 `defer func(){...}()` 则在执行时读取变量当前值。
- panic 时 defer 照常按 LIFO 跑完才向上传播；recover 只在 defer 里有效。

#### 展开讲

```go
package main

import "fmt"

func demo() {
    defer fmt.Println("A")         // 第 1 个注册，最后执行
    defer fmt.Println("B")         // 第 2 个注册
    defer fmt.Println("C")         // 第 3 个注册，最先执行
    panic("boom")                  // panic 也要先把 C B A 跑完再传播
}

func main() {
    defer func() {
        if r := recover(); r != nil {   // recover 必须写在 defer 里
            fmt.Println("捕获:", r)
        }
    }()
    demo()
}
// 输出：C B A 捕获: boom
```

**参数求值时机**的坑：

```go
func trap() {
    i := 0
    defer fmt.Println("值拷贝:", i)     // 注册时 i=0 已被拷贝，输出 0
    defer func() {
        fmt.Println("闭包:", i)         // 执行时才读 i，输出 1
    }()
    i++
}
```

**defer 改返回值**：返回值若是**命名返回值**，defer 能改它（return 先把结果写进命名变量，再跑 defer，最后才真正返回）；匿名返回值改不了。`func f() (r int) { defer func(){ r++ }(); return 1 }` 返回 2——这是笔试压轴常客。

**性能**：现代 Go 的 defer 已大幅优化（开放编码 open-coded defer，常见路径开销接近普通调用），"defer 很慢所以热点别用"是老黄历，但**循环里堆 defer** 仍要避免——它们要等函数结束才执行，循环内应显式调用或用匿名函数包一层。

#### 高频追问

**Q：defer、return、recover 的执行顺序？**
return 的表达式先求值并写入返回变量 → 按 LIFO 执行 defer（其中可 recover 中止 panic）→ 函数真正返回。

**Q：os.Exit 会跑 defer 吗？**
不会。os.Exit 直接终止进程，defer 全部跳过；log.Fatal 内部就是 os.Exit，同样不跑——main 里用 log.Fatal 前想着资源清理的人要注意。

---

### 6. 内存逃逸分析

**场景还原**："Go 局部变量分配在栈还是堆？"答"栈"就掉坑了——正确答案是"编译器说了算"。面试官要你讲**什么是逃逸、哪些情况必逃、怎么验证**。

#### 三句话版本

- 逃逸分析是**编译期**优化：编译器证明变量生命周期不出函数 → 栈上分配（函数返回即回收，零 GC 成本）；证明不了 → **逃逸到堆**，交给 GC。
- 典型必逃：返回局部变量指针、发送指针进 channel、赋值给 interface 后动态调用（如 fmt.Println）、append 导致底层数组运行时扩容、闭包捕获变量。
- 验证命令：`go build -gcflags=-m`，输出里的 `escapes to heap` / `does not escape` 一目了然。

#### 展开讲

```go
package main

import "fmt"

type A struct{ s string }

func foo(s string) *A {
    a := new(A)        // 局部对象……
    a.s = s
    return a           // ……指针被返回：生命周期超出函数，必须逃逸到堆
}                      // C 语言这么写是野指针，Go 靠逃逸分析把它安全地放堆上

func main() {
    a := foo("hello")
    b := a.s + " world"    // 只在函数内用：does not escape，栈上
    fmt.Println(b)         // 传进 interface{} 参数：b escapes to heap
}
```

验证（逐条注释）：

```bash
# -gcflags=-m：让编译器输出优化决策（内联、逃逸）；可叠加 -m -m 看更详细原因
go build -gcflags=-m main.go
# 输出示例：
# ./main.go:8:10: new(A) escapes to heap        ← 返回指针，逃逸
# ./main.go:15:9: b + " world" does not escape  ← 未逃逸，栈分配
```

**为什么 fmt.Println 必逃**：参数类型是 `...interface{}`，装箱成接口后方法动态派发，编译器无法静态证明数据流向，保守起见放堆。**性能启示**：热点路径少用 interface 装箱、预设 slice 容量避免 append 扩容逃逸、返回大结构体考虑传指针进去填充而不是返回新对象——Go 的"栈便宜堆贵"和 C++ 的堆栈观（[1.3 内存管理](../../docs/01-c-basics/memory/README.md)）一脉相承，只是决策者从程序员换成了编译器。

#### 高频追问

**Q：逃逸一定坏事吗？**
不是。需要跨函数存活的数据本来就该在堆上；逃逸分析的价值是"能栈则栈"，把**不必要的**堆分配消掉。盲目"消除逃逸"反而可能写出错误代码。

**Q：new 和 make 分配在哪？**
都不保证！new(T) 返回 *T、make 只用于 slice/map/channel，两者都可能栈可能堆，由逃逸分析决定——"new 在堆、局部变量在栈"是错误八股。

**Q：和 Java 的逃逸分析什么关系？**
思想同源。HotSpot JIT 在运行期做逃逸分析后可标量替换/栈上分配（Java 篇第 10 题）；Go 在编译期静态做。一个动态一个静态，目标一致：少上堆、少 GC。

---

### 7. range 循环变量与闭包陷阱（Go 1.22 分水岭）

**场景还原**：经典输出题：循环里 `go func(){ fmt.Println(i) }()` 打印什么？老八股说"全是最终值"，但 **Go 1.22 起答案变了**——面试官现在拿这题区分"背旧题的"和"真在写 Go 的"。

#### 三句话版本

- Go 1.21 及以前：range/for 的循环变量**整个循环共用一个**，闭包捕获的是同一个变量，goroutine 真正跑起来时循环多半已结束 → 全打最终值。
- Go 1.22 起：**每轮迭代新建一个循环变量**，闭包各捕获各的，输出 0～n-1（顺序仍随机）——语义级修复，旧坑在新版本自动消失。
- 跨版本安全的写法不变：**通过参数传值** `go func(i int){...}(i)`，或循环内 `i := i` 显式影子变量。

#### 展开讲

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var wg sync.WaitGroup
    wg.Add(10)
    for i := 0; i < 5; i++ {
        go func() {                  // Go ≤1.21：捕获共享 i，多半全打 5
            defer wg.Done()          // Go ≥1.22：每轮独立 i，打 0~4（乱序）
            fmt.Print("A:", i, " ")
        }()
    }
    for i := 0; i < 5; i++ {
        go func(i int) {             // 参数传值：任何版本都是 0~4（乱序）
            defer wg.Done()
            fmt.Print("B:", i, " ")
        }(i)
    }
    wg.Wait()
}
```

**同款坑：循环里取地址**。`for _, stu := range stus { m[stu.Name] = &stu }`——Go ≤1.21 里 stu 是复用的副本，所有 map 值指向同一地址，最终全是最后一个元素；1.22+ 每轮新变量则天然安全。老代码库迁移时这两类写法要重点排查（go.mod 的 go 指令版本决定采用新旧语义）。

**为什么 goroutine 输出顺序随机**：go 语句只是把 G 塞进队列，何时被哪个 M 执行由调度器决定；main 不等待的话 goroutine 可能根本没跑（main 退出进程即结束）——所以必须 WaitGroup/channel 同步。

#### 高频追问

**Q：怎么确认项目用的是哪套语义？**
看 go.mod 的 `go 1.xx` 指令：≥1.22 的文件按新语义编译，与工具链版本无关（同一工具链可混编两种语义的包）。

**Q：range 遍历 map 为什么顺序随机？**
runtime 刻意随机化起始桶与偏移，防止开发者依赖遍历顺序（顺序是实现细节不是契约）；要有序就取 key 排序后再遍历。

---

### 8. map 并发安全与 sync.Map

**场景还原**：给一段"写方法加了锁、读方法没加锁"的代码问有没有问题。答"读不用加锁"的人直接暴露——Go 的 map **读写并发直接 fatal**，这题考的就是这个反直觉点。

#### 三句话版本

- 原生 map **不是并发安全**的：并发读写触发 runtime 检测，直接 `fatal error: concurrent map read and map write`——这是 **throw 不是 panic，recover 救不了**，进程直接挂。
- 常规解法：**所有读写路径都加同一把锁**（读多写少用 sync.RWMutex，读锁共享）；只加写锁不加读锁等于没加。
- sync.Map 适合**读多写少、key 集合基本稳定**的场景（read/dirty 双 map，读命中 read 免锁）；频繁写新 key 反而不如 Mutex+map。

#### 展开讲

```go
package main

import "sync"

type UserAges struct {
    ages map[string]int
    mu   sync.RWMutex              // 读写锁：读共享、写独占
}

func (u *UserAges) Add(name string, age int) {
    u.mu.Lock()                    // 写锁
    defer u.mu.Unlock()
    u.ages[name] = age
}

func (u *UserAges) Get(name string) int {
    u.mu.RLock()                   // 读也必须加（读）锁！否则与写并发就是 fatal
    defer u.mu.RUnlock()
    if age, ok := u.ages[name]; ok {
        return age
    }
    return -1
}
```

**为什么设计成直接 fatal**：map 扩容搬迁时并发写会破坏内部结构，产生不可预测的内存错误；runtime 在读写入口检查并发标志，宁可立刻炸掉也不留隐患。检测是**尽力而为**的——没炸不代表安全，`go run -race` 才是权威裁判。

**sync.Map 的双 map 机制**：read（atomic 读，免锁）+ dirty（加锁访问）。读命中 read 零锁开销；未命中才加锁查 dirty 并把 miss 计数升级，达到阈值 dirty 整体晋升 read。代价：写新 key 要维护两份、内存翻倍，LoadOrStore/Range 语义也更绕。**选型口诀：key 稳定读多 → sync.Map；读写均衡或常写新 key → RWMutex + map；要分片降锁粒度 → 按 hash 分桶的 sharded map**。

#### 高频追问

**Q：并发只读 map 安全吗？**
安全，纯读没有任何问题；坑在"我以为没人写"。

**Q：map 的 value 是 struct 能直接改字段吗？**
不能，`m[k].Field = v` 编译报错——map 元素不可寻址（扩容会搬家，地址不稳定）。要么整体赋值回写，要么 value 用指针。

**Q：fatal error 和 panic 的区别？**
panic 可被 defer+recover 捕获；fatal error 是 runtime throw（并发 map、死锁检测、栈溢出等），不可恢复，直接退出。面试说"recover 兜住并发 map"是硬伤。

---

### 9. slice、array 与 append 扩容

**场景还原**：`make([]int, 5)` 和 `make([]int, 0, 5)` append 三个数后各是什么？再追问"slice 传参是值传递吗？append 之后为什么外面看不见？"——len/cap/底层数组三件套一次考全。

#### 三句话版本

- array 是**定长值类型**（长度属于类型，赋值整体拷贝）；slice 是**三元组视图**：指针 + len + cap，本身按值传递，但指针指向共享的底层数组。
- `make([]int, 5)` 造出 **[0 0 0 0 0]**（len=5 已填零值），append 后是 [0 0 0 0 0 1 2 3]；`make([]int, 0, 5)` 是空 slice，append 后才是 [1 2 3]。
- append 容量够 → 原地写共享数组（外面可见）；不够 → **扩容换新数组**，返回新 slice 头，原 slice 看不到新元素——所以 append 必须接返回值。

#### 展开讲

```go
package main

import "fmt"

func main() {
    a := make([]int, 5)            // len=5 cap=5，内容 [0 0 0 0 0]
    a = append(a, 1, 2, 3)         // 容量不够，扩容搬家
    fmt.Println(a)                 // [0 0 0 0 0 1 2 3]

    b := make([]int, 0, 5)         // len=0 cap=5，空 slice 但预留了容量
    b = append(b, 1, 2, 3)
    fmt.Println(b)                 // [1 2 3]

    // 共享底层数组的"惊喜"
    s := []int{1, 2, 3, 4, 5}
    t := s[1:3]                    // t = [2 3]，len=2 cap=4，与 s 共享数组
    t[0] = 99
    fmt.Println(s)                 // [1 99 3 4 5] —— s 被改了！

    t = append(t, 100)             // cap 够：写进共享数组的第 4 格
    fmt.Println(s)                 // [1 99 3 100 5] —— 又改了！
    t = append(t, 200, 300)        // cap 不够：t 扩容搬家，从此与 s 分家
    t[0] = -1
    fmt.Println(s)                 // [1 99 3 100 5] —— s 不再跟着变
}
```

**扩容策略**：老版本"容量 < 1024 翻倍，之后约 1.25 倍"；Go 1.18 起阈值调为 256 且平滑过渡，最后还要按内存规格对齐——**别背精确倍数**，记住"小切片近似翻倍、大切片渐进增长、以实测为准"，思路与 vector 均摊扩容（[3.1 STL](../../docs/03-cpp-advanced/stl/README.md)）一致。

**函数传参**：slice 头（指针/len/cap）按值拷贝——函数内改元素外面可见（共享数组）；函数内 append 若改了 len/cap 或换了数组，外面一概不知。要函数内追加对外生效，传 `*[]T` 或返回新 slice。

#### 高频追问

**Q：nil slice 和空 slice 区别？**
`var s []int` 是 nil（指针 nil），`[]int{}` 非 nil 但 len=0；两者 append/len/range 行为一致，JSON 序列化不同（null vs []）。判空用 len(s)==0，别判 nil。

**Q：怎么避免切片共享带来的误改？**
要独立副本就显式 copy 或 `append([]T(nil), s...)`；三索引切片 `s[1:3:3]` 限死 cap，逼 append 立刻分家。

**Q：大 slice 切一小段持有会内存泄漏吗？**
会。小段引用着整个大数组，GC 无法回收其余部分；长期持有前 copy 出独立小切片。

---

### 10. Go 的"继承"：组合与方法接收者

**场景还原**：C++/Java 转 Go 的必考题。Teacher 内嵌 People，Teacher 重写了 ShowB，问 `t.ShowA()`（ShowA 内部调 ShowB）输出哪个 ShowB？拿虚函数思维答"Teacher 的"就错了。

#### 三句话版本

- Go **没有继承**，只有**组合**：struct 内嵌匿名字段，字段的方法被"提升"为外层方法，但这只是语法糖式的转发。
- 提升方法的**接收者仍是内层类型**：People.ShowA 里的 p 永远是 People，它不知道自己被谁嵌了——**没有虚表、没有动态派发**，调的是 People.ShowB。
- 要多态用 **interface**：接口方法的动态派发才是 Go 的"运行期多态"，对应 C++ 虚函数的生态位（[2.3 多态与虚函数](../../docs/02-cpp-oop/polymorphism/README.md)）。

#### 展开讲

```go
package main

import "fmt"

type People struct{}

func (p *People) ShowA() {
    fmt.Println("showA")
    p.ShowB()                  // p 是 *People：静态绑定到 People.ShowB
}
func (p *People) ShowB() { fmt.Println("showB") }

type Teacher struct {
    People                     // 匿名嵌入：方法提升，不是继承
}
func (t *Teacher) ShowB() { fmt.Println("teacher showB") }

func main() {
    t := Teacher{}
    t.ShowA()                  // showA → showB（不是 teacher showB！）
    t.ShowB()                  // teacher showB：外层自己的方法优先
}
```

**为什么没有"重写生效"**：`t.ShowA()` 实际是 `t.People.ShowA()`，接收者是内层 People 值——方法调用在编译期就绑死了。C++ 里同样的代码若 ShowB 是 virtual，会经 vptr→vtable 派发到 Teacher 版本；Go 的方法调用默认就是 C++ **非虚函数**的行为。

**Go 的正统多态**：

```go
type Shower interface{ ShowB() }      // 接口：行为契约

func DoShow(s Shower) { s.ShowB() }   // 接口方法动态派发：传谁调谁
// DoShow(&Teacher{}) → teacher showB
// DoShow(&People{})  → showB
```

接口底层是 (类型指针, 数据指针) 二元组（iface），方法查 itab——生态位相当于虚表，但**侵入性为零**：类型不用声明"我实现了接口"，方法齐了自动满足（鸭子类型的静态版）。

#### 高频追问

**Q：值接收者和指针接收者怎么选？**
要修改接收者、结构体大、含锁等不可拷贝字段 → 指针接收者；小只读类型可值接收者。**同一类型别混用**；指针接收者的方法，值类型变量调不动接口（方法集规则：T 的方法集只含值接收者方法，*T 全含）。

**Q：嵌入两个类型有同名方法怎么办？**
提升冲突时外层不获得该方法，直接 t.M() 编译报错，需显式 t.A.M() 消歧；外层自己定义同名方法则覆盖提升（遮蔽而非重写）。

**Q：Go 怎么做"模板方法模式"？**
不能靠嵌入重写钩子（接收者不变）；正统做法是接口注入：骨架结构体持有接口字段，把可变步骤定义为接口方法，由外部实现注入——组合优于继承的彻底版。

---

## 来源与致谢

本篇考点范围与知识组织参考了以下开源项目/公开资料，正文与代码为本仓库原创重写：

- [interview-go（lifei6671）](https://github.com/lifei6671/interview-go)：[GPM 调度器](https://github.com/lifei6671/interview-go/blob/master/base/go-gpm.md)（原文作者：平也，掘金）、[关闭 channel 读写](https://github.com/lifei6671/interview-go/blob/master/question/q018.md)、[内存逃逸](https://github.com/lifei6671/interview-go/blob/master/question/q019.md)、[基础语法题集](https://github.com/lifei6671/interview-go/blob/master/question/q023.md)（defer/select/组合/map 并发）
- [golangFamily（xiaobaiTech）](https://github.com/xiaobaiTech/golangFamily)：golang 面试题合集与知识图谱
- [Go-Interview（honlu）](https://github.com/honlu/Go-Interview)：地鼠文档（topgoer.com）等资料的整合题库
- [Go 官方文档与博客](https://go.dev/doc/)：Go 1.22 循环变量语义变更、sync 包语义核对
- 《Go 语言设计与实现》（draveness）：hchan、sync.Map、调度器实现细节参考