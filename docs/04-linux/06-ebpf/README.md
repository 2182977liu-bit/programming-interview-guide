# 4.6 eBPF 与可观测性

> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

前面 4.1 学了排障命令，8.3 学了 gdb/perf/火焰图。这一章把视角再往下压一层：**直接在内核里编程观测**。eBPF 是近十年 Linux 最重要的技术之一——Cilium 用它重写 Kubernetes 网络，Falco/Tetragon 用它做运行时安全，Netflix 用它做性能分析。面试里它常以「你了解 eBPF 吗」「strace 为什么慢」「线上延迟毛刺怎么查」的形式出现。本章从虚拟机和验证器讲起，再到 bpftrace/BCC/libbpf 三条工具链实战，全部示例可在普通 Linux 机器上复现。

## 目录

- [1. 为什么需要 eBPF](#1-为什么需要-ebpf)
- [2. 从 cBPF 到 eBPF 的进化史](#2-从-cbpf-到-ebpf-的进化史)
- [3. 整体架构与第一个可运行示例](#3-整体架构与第一个可运行示例)
- [4. BPF 虚拟机长什么样](#4-bpf-虚拟机长什么样)
- [5. 验证器的两道关卡](#5-验证器的两道关卡)
- [6. 寄存器类型追踪与剪枝](#6-寄存器类型追踪与剪枝)
- [7. JIT 编译与安全加固](#7-jit-编译与安全加固)
- [8. Maps：内核与用户态的共享黑板](#8-maps内核与用户态的共享黑板)
- [9. Helper 函数与 pid 陷阱](#9-helper-函数与-pid-陷阱)
- [10. Hook 全景：探针类型与稳定性](#10-hook-全景探针类型与稳定性)
- [11. 尾调用与子函数](#11-尾调用与子函数)
- [12. bpftrace 实战](#12-bpftrace-实战)
- [13. BCC 实战](#13-bcc-实战)
- [14. libbpf 与 CO-RE](#14-libbpf-与-co-re)
- [15. 为什么 eBPF 开销低](#15-为什么-ebpf-开销低)
- [16. 不止追踪](#16-不止追踪)
- [17. 权限与生产纪律](#17-权限与生产纪律)
- [18. 踩坑合集](#18-踩坑合集)
- [19. 面试真题](#19-面试真题)
- [20. 参考资料](#20-参考资料)
- [上一节 | 下一节](#上一节--下一节)

## 1. 为什么需要 eBPF

先想一个真实场景：线上服务偶发卡顿，你想知道「每次 `read()` 到底花了多久」「哪个进程在疯狂打开文件」「磁盘 IO 延迟分布长什么样」。传统办法有三条路，每条都难受：

1. **改内核源码**：提补丁、等评审、等发行版合入，周期以年计。
2. **写内核模块**：能立刻加载，但模块和内核之间没有安全边界，一个野指针就 panic；而且内核一升级，模块就得跟着改。
3. **用户态工具**：`strace` 靠 ptrace 让目标进程每个系统调用停两次，开销大到不敢在生产用；`tcpdump` 只能看包，看不到内核函数内部。

eBPF 给出了第四条路：**把一段受限的小程序安全地加载进内核，挂在指定事件上执行**。内核先用「验证器」静态证明这段程序不会崩溃、不会死循环、不会越界，再用 JIT 把它编译成本地机器码。于是你既拿到了内核视角的数据，又不用承担内核模块的风险。

官方文档里有个很妙的类比：二十年前的网页是静态 HTML，想加新功能只能等浏览器发新版；JavaScript 出现后，网页变成了可编程的应用。eBPF 之于内核，就像 JavaScript 之于浏览器——**安全沙箱 + 随时交付 + JIT 性能**，三件事它都做到了。

| 方案 | 生效速度 | 安全性 | 升级成本 | 典型代表 |
|------|----------|--------|----------|----------|
| 改内核源码 | 年级别 | 高（社区评审） | 无 | 上游补丁 |
| 内核模块 | 立即 | 低（无边界，可 panic） | 每次内核升级都要适配 | 各种 out-of-tree 驱动 |
| 用户态追踪 | 立即 | 高 | 无 | strace、tcpdump |
| eBPF | 立即 | 高（验证器兜底） | 低（CO-RE 一次编译到处运行） | bpftrace、BCC、Cilium |

一句话记住定位：**eBPF 是内核里的可编程沙箱，观测、网络、安全三大场景通吃**。

## 2. 从 cBPF 到 eBPF 的进化史

BPF 最早是 1992–1993 年为 `tcpdump` 设计的包过滤器（classic BPF，简称 cBPF）：你把 `tcpdump 'tcp port 80'` 这样的表达式编译成一小段字节码，内核里一个极简虚拟机执行它，决定每个包要不要送给用户态。这样不匹配的包在内核就丢掉，省掉大量拷贝。

2013–2014 年 Alexei Starovoitov 把它彻底重做：寄存器从 2 个扩到 11 个、字长从 32 位扩到 64 位、能调用内核提供的 helper 函数、能用 maps 存状态、能挂在网络以外的各种事件上。这就是 extended BPF。如今「BPF」这个词本身已经不再展开成 Berkeley Packet Filter——它就是一个独立术语，内核源码和工具里 BPF/eBPF 混用，旧版才特意叫 cBPF。

关键版本节点（面试说出三四个就够用）：

| 内核版本 | 年份 | 里程碑 |
|----------|------|--------|
| 3.15 | 2014 | eBPF 虚拟机进入内核 |
| 3.18 | 2014 | `bpf()` 系统调用 + maps，用户态可加载程序 |
| 4.1 | 2015 | 可挂 kprobe，内核动态追踪 |
| 4.3 | 2015 | 可挂 uprobe，用户态动态追踪 |
| 4.4 | 2016 | perf 事件输出、直方图统计，BCC 工具链的起点 |
| 4.7 | 2016 | 可挂 tracepoint，稳定静态追踪 |
| 4.8 | 2016 | XDP，驱动层高速包处理 |
| 4.18 | 2018 | BTF 类型信息，CO-RE 的基石 |
| 5.2 | 2019 | 程序指令上限从 4096 提到 100 万（特权程序） |
| 5.3 | 2019 | 验证器支持有界循环 |
| 5.8 | 2020 | ring buffer、CAP_BPF 细粒度权限 |

面试常问「为什么 CentOS 7（3.10 内核）上 bpftrace 跑不起来」——答案就在这张表里：3.10 连 eBPF 虚拟机都没有，至少 4.4 才有像样的追踪能力，生产上一般建议 4.14+，想用 CO-RE 和 ring buffer 则要 5.x。

## 3. 整体架构与第一个可运行示例

一个 eBPF 程序的完整生命周期是七步：

```
用户态                                内核态
──────                                ──────
1. 写 C/脚本
2. 编译成 BPF 字节码
   (clang -target bpf / bpftrace / BCC)
3. bpf(BPF_PROG_LOAD) ──────────────▶ 4. 验证器逐路径检查
                                         │ 通过
                                         ▼
                                      5. JIT 编译成本地机器码
                                         │
                                         ▼
                                      6. 挂到 hook（kprobe/tracepoint/
                                         XDP/socket…），事件触发即执行
                                         │
        ◀──── maps / ring buffer ────────┘
7. 用户态读 maps 拿统计，或收逐事件明细
```

三个要点：

- **事件驱动**：程序平时不跑，内核执行到挂载点（一次系统调用、一次函数进入、一个包到达）才触发。
- **两条回传通道**：逐事件明细走 perf buffer / ring buffer；聚合统计走 maps（用户态用 `bpf()` 系统调用随时读）。
- **生命周期**：默认加载进程退出程序就卸载；想常驻可以 pin 到 `/sys/fs/bpf/`，或被 tc 等子系统持有引用。

### demo1：不用任何框架，裸写 bpf() 系统调用

下面这个 C 程序不依赖 BCC/libbpf，只用内核头文件，完整走一遍「建 map → 加载字节码 → 挂到 socket → 读 map」。功能：给一个 UDP socket 挂上 eBPF 过滤器，每收到一个包就把 map 里的计数器加一。

```c
/* demo1.c —— 裸 bpf() 系统调用：socket 过滤器 + 数组 map 计数
 * 编译：gcc -Wall -o demo1 demo1.c
 * 运行：sudo ./demo1        （加载 eBPF 需要特权，见第 17 节）
 * 环境：任意现代 Linux（4.x+，CONFIG_BPF_SYSCALL=y，发行版默认开启）
 */
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <sys/syscall.h>
#include <sys/socket.h>
#include <arpa/inet.h>
#include <linux/bpf.h>

/* bpf() 的薄封装：glibc 没有提供包装函数，直接走 syscall */
static int sys_bpf(enum bpf_cmd cmd, union bpf_attr *attr, unsigned size)
{
    return syscall(__NR_bpf, cmd, attr, size);
}

/* 下面这些宏与内核 samples/bpf/bpf_insn.h 同构，
 * 为了让文件自包含，这里自己定义（uapi 头文件只给了 opcode 常量） */
#define INSN(CODE, DST, SRC, OFF, IMM) \
    ((struct bpf_insn){ .code = (CODE), .dst_reg = (DST), \
                        .src_reg = (SRC), .off = (OFF), .imm = (IMM) })
/* 64 位立即数运算：DST = DST op IMM */
#define ALU64_IMM(OP, DST, IMM)  INSN(BPF_ALU64 | (OP) | BPF_K, DST, 0, 0, IMM)
#define MOV64_IMM(DST, IMM)      ALU64_IMM(BPF_MOV, DST, IMM)
/* 寄存器拷贝：DST = SRC */
#define MOV64_REG(DST, SRC)      INSN(BPF_ALU64 | BPF_MOV | BPF_X, DST, SRC, 0, 0)
/* 往栈上写立即数：*(SIZE *)(DST + OFF) = IMM */
#define ST_MEM(SIZE, DST, OFF, IMM) INSN(BPF_ST | BPF_MEM | (SIZE), DST, 0, OFF, IMM)
/* 原子加：lock *(SIZE *)(DST + OFF) += SRC */
#define STX_XADD(SIZE, DST, SRC, OFF) INSN(BPF_STX | BPF_XADD | (SIZE), DST, SRC, OFF, 0)
/* 条件跳转：if (DST op IMM) goto pc + OFF */
#define JMP_IMM(OP, DST, IMM, OFF) INSN(BPF_JMP | (OP) | BPF_K, DST, 0, OFF, IMM)
/* 调用 helper：call FUNC */
#define EMIT_CALL(FUNC)          INSN(BPF_JMP | BPF_CALL, 0, 0, 0, FUNC)
#define EXIT_INSN()              INSN(BPF_JMP | BPF_EXIT, 0, 0, 0, 0)

static char log_buf[65536];   /* 验证器日志缓冲区，加载失败时靠它定位原因 */

int main(void)
{
    union bpf_attr attr;
    int map_fd, prog_fd, rx, tx, key = 0;
    long long value = 0;
    struct sockaddr_in addr;
    socklen_t len = sizeof(addr);
    char buf[16];

    /* 第 1 步：创建数组 map，1 个元素，key 4 字节，value 8 字节 */
    memset(&attr, 0, sizeof(attr));
    attr.map_type    = BPF_MAP_TYPE_ARRAY;
    attr.key_size    = sizeof(int);
    attr.value_size  = sizeof(long long);
    attr.max_entries = 1;
    map_fd = sys_bpf(BPF_MAP_CREATE, &attr, sizeof(attr));
    if (map_fd < 0) { perror("BPF_MAP_CREATE（需要 root？）"); return 1; }

    /* 第 2 步：手写字节码。逻辑等价于：
     *   u32 key = 0;
     *   long long *cnt = bpf_map_lookup_elem(&map, &key);
     *   if (cnt) __sync_fetch_and_add(cnt, 1);
     *   return -1;   // socket 过滤器返回值=保留字节数，-1 表示全收
     */
    struct bpf_insn prog[] = {
        ST_MEM(BPF_W, BPF_REG_10, -4, 0),          /* *(u32 *)(r10-4) = 0   key=0 放栈上 */
        MOV64_REG(BPF_REG_2, BPF_REG_10),          /* r2 = r10              */
        ALU64_IMM(BPF_ADD, BPF_REG_2, -4),         /* r2 = &key（第 2 个参数）*/
        /* ld_imm64 是 16 字节伪指令，占两个槽位：
         * r1 = map_fd（第 1 个参数），内核加载时会把它重定位成 map 地址 */
        INSN(BPF_LD | BPF_DW | BPF_IMM, BPF_REG_1, BPF_PSEUDO_MAP_FD, 0, map_fd),
        INSN(0, 0, 0, 0, 0),                       /* 伪指令的第二个槽位，全零 */
        EMIT_CALL(BPF_FUNC_map_lookup_elem),       /* call map_lookup_elem  */
        JMP_IMM(BPF_JEQ, BPF_REG_0, 0, 2),         /* if (r0 == NULL) 跳过下面两条 */
        MOV64_IMM(BPF_REG_1, 1),                   /* r1 = 1                */
        STX_XADD(BPF_DW, BPF_REG_0, BPF_REG_1, 0), /* lock *cnt += 1（原子加）*/
        MOV64_IMM(BPF_REG_0, -1),                  /* 返回 -1：整个包都保留 */
        EXIT_INSN(),                               /* 退出                  */
    };

    /* 第 3 步：BPF_PROG_LOAD —— 验证器 + JIT 都在这一步里发生 */
    memset(&attr, 0, sizeof(attr));
    attr.prog_type = BPF_PROG_TYPE_SOCKET_FILTER;
    attr.insn_cnt  = sizeof(prog) / sizeof(prog[0]);
    attr.insns     = (unsigned long)prog;
    attr.license   = (unsigned long)"GPL";
    attr.log_buf   = (unsigned long)log_buf;
    attr.log_size  = sizeof(log_buf);
    attr.log_level = 1;                            /* 打开验证器日志 */
    prog_fd = sys_bpf(BPF_PROG_LOAD, &attr, sizeof(attr));
    if (prog_fd < 0) {
        fprintf(stderr, "BPF_PROG_LOAD: %s\n验证器日志：\n%s\n",
                strerror(errno), log_buf);
        return 1;
    }

    /* 第 4 步：准备一对 UDP socket，把过滤器挂到接收端 */
    rx = socket(AF_INET, SOCK_DGRAM, 0);
    tx = socket(AF_INET, SOCK_DGRAM, 0);
    memset(&addr, 0, sizeof(addr));
    addr.sin_family      = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port        = 0;                      /* 让内核随便挑个端口 */
    if (bind(rx, (struct sockaddr *)&addr, sizeof(addr)) < 0) { perror("bind"); return 1; }
    getsockname(rx, (struct sockaddr *)&addr, &len);

    if (setsockopt(rx, SOL_SOCKET, SO_ATTACH_BPF, &prog_fd, sizeof(prog_fd)) < 0) {
        perror("SO_ATTACH_BPF"); return 1;
    }

    /* 第 5 步：发 3 个包并收下来，每个包都会触发一次 eBPF 程序 */
    for (int i = 0; i < 3; i++)
        sendto(tx, "ping", 4, 0, (struct sockaddr *)&addr, sizeof(addr));
    for (int i = 0; i < 3; i++)
        recv(rx, buf, sizeof(buf), 0);

    /* 第 6 步：用户态读 map，验证计数 */
    memset(&attr, 0, sizeof(attr));
    attr.map_fd = map_fd;
    attr.key    = (unsigned long)&key;
    attr.value  = (unsigned long)&value;
    if (sys_bpf(BPF_MAP_LOOKUP_ELEM, &attr, sizeof(attr)) < 0) {
        perror("BPF_MAP_LOOKUP_ELEM"); return 1;
    }
    printf("map[0] = %lld（发了 3 个包，eBPF 计数应为 3）\n", value);

    close(rx); close(tx); close(prog_fd); close(map_fd);
    return 0;
}
```

运行结果：

```
$ sudo ./demo1
map[0] = 3（发了 3 个包，eBPF 计数应为 3）
```

这一百来行代码把 eBPF 的骨架全摸了一遍：map 是共享数据、字节码是程序本体、`BPF_PROG_LOAD` 触发验证与 JIT、`SO_ATTACH_BPF` 完成挂载、事件（收包）驱动执行。后面所有框架都只是在这套骨架上包了糖衣。

## 4. BPF 虚拟机长什么样

eBPF 虚拟机是寄存器机，不是栈机，规格刻意做得很小：

| 部件 | 规格 | 说明 |
|------|------|------|
| 通用寄存器 | R0–R9，64 位（各带 32 位子寄存器） | R0 放返回值；R1–R5 传参；R6–R9 被调用者保存 |
| 帧指针 | R10，只读 | 指向栈顶，不可写 |
| 栈 | 512 字节 | 比一个普通线程栈小得多，逼你把大对象放 map |
| 指令 | 定长 8 字节（`struct bpf_insn`） | `ld_imm64` 伪指令占 16 字节 |
| 程序计数器 | 1 个 | 跳转用相对偏移 |

调用约定和 x86-64 神似但更严格：

- 程序入口 **R1 = 上下文指针**（ctx）。挂 socket 就是 `__sk_buff`，挂 tracepoint 就是该追踪点的参数结构，挂 kprobe 就是 `pt_regs`。
- 调 helper 前把参数依次放进 R1–R5；调用后 **R1–R5 全部作废**（验证器把它们标记为不可读），R0 是返回值。
- 想跨调用保住一个值，必须放 **R6–R9**（callee-saved）或溢出到栈上。

回看 demo1：`r2 = r10; r2 += -4` 是在栈上取 key 的地址当第二个参数，`r1` 放 map，调用后立刻检查 `r0`——每一步都踩在调用约定上。验证器对这套约定的执行是铁面无私的：内核文档里的例子，`R6=1; call foo; R0=R6` 合法，把 R6 换成 R1 就直接拒绝，因为 R1 在调用后已不可读。

**为什么设计得这么小？** 因为要在内核里跑任意用户提交的代码，虚拟机越简单，静态验证越容易做全。512 字节栈、有限寄存器、定长指令，都是给验证器「减负」的刻意取舍。

## 5. 验证器的两道关卡

验证器（verifier）是 eBPF 安全模型的核心，加载时静态分析，分两步：

**第一关：控制流图检查（DAG check）。** 把程序看成有向图，早期直接禁止回边（也就是禁止一切循环），同时拒绝不可达指令。比如两条连续的 `exit`，第二条永远执行不到，日志报 `unreachable insn 1`。5.3 之后放宽为**有界循环**：验证器必须能证明循环一定会退出（比如 `for (i = 0; i < 100; i++)`），证明不了照样拒。

**第二关：逐路径模拟执行。** 从第一条指令出发，深度优先走所有可能的分支，模拟每条指令对寄存器和栈的影响，检查：

- 寄存器先写后读（没初始化就用 → `R2 !read_ok`）；
- 退出前 R0 必须有值（socket 过滤器要靠它决定收多少字节）；
- 内存访问只允许通过合法指针类型，且做边界与对齐检查（栈只有 `[-512, 0)`，`*(r10+8)` 直接报 `invalid stack off=8 size=8`）；
- helper 调用的参数类型、个数必须匹配原型；
- 引用计数的对象（如 socket lookup 返回的指针）必须在退出前释放，否则报 `Unreleased reference`。

规模限制也是关卡的一部分：

| 限制 | 数值 | 目的 |
|------|------|------|
| 指令数 | 早期 4096 条；5.2 起特权程序 100 万条 | 程序不能无限大 |
| 验证复杂度 | 累计处理的指令/状态数有上限（百万级） | 验证本身不能在加载时耗死 CPU |
| 栈深 | 512 字节 | 内核栈宝贵 |
| 尾调用嵌套 | 32 层 | 防无限跳转（见第 11 节） |

加载失败时 `errno` 通常是 `EACCES`（程序被判不安全）或 `EINVAL`（参数/指令非法）。**排错第一动作：把 `log_level` 开到 1 以上读 `log_buf`**——demo1 已经留好了这个缓冲区。日志会精确到第几条指令、当时每个寄存器是什么状态，比猜快得多。另外日志缓冲区太小会报 `ENOSPC`，给 64KB 起步比较稳。

面试高频追问「验证器怎么保证不死循环」：早期靠 DAG 禁回边一刀切；现在靠有界循环证明 + 指令/复杂度上限兜底，任何一条路径都必须在有限步内到达 exit。

## 6. 寄存器类型追踪与剪枝

第二关里最精彩的部分是**给每个寄存器记类型和取值范围**，而不是只看数值。内核用 `struct bpf_reg_state` 统一描述：

| 类型 | 含义 | 关键约束 |
|------|------|----------|
| NOT_INIT | 从没写过 | 不可读 |
| SCALAR_VALUE | 普通数值 | 不能当指针解引用 |
| PTR_TO_CTX | 上下文指针 | 只能按程序类型白名单访问特定字段 |
| PTR_TO_MAP_VALUE_OR_NULL | map lookup 的原始返回 | **判空之前不能解引用** |
| PTR_TO_MAP_VALUE | 判空后的 map 值指针 | 访问不得超出 value_size |
| PTR_TO_STACK | 栈帧指针 | 边界 [-512,0)、先写后读、对齐 |
| PTR_TO_PACKET / PTR_TO_PACKET_END | 包数据/包尾 | 直接包访问必须先做边界比较 |

几条规则直接解释了日常写 eBPF C 代码的「怪癖」：

1. **为什么 `bpf_map_lookup_elem()` 之后必须 `if (!p) return 0;`？** 因为返回类型是 `MAP_VALUE_OR_NULL`，不判空就解引用，验证器报 `R0 invalid mem access 'map_value_or_null'`。判空之后类型收窄成 `MAP_VALUE`，才放行。
2. **两个指针相加为什么被拒？** `PTR + PTR` 没有意义，结果降级为 SCALAR，再解引用就非法；`PTR + SCALAR` 才保留指针类型并记录偏移。
3. **取值范围怎么追？** 每个 SCALAR 记录有符号/无符号的 min/max，外加一个 tnum（mask/value 两个 u64）逐位标记「哪些位已知」。比如从内存读一个字节，高 56 位已知为 0、低 8 位未知；`if (x > 8)` 的真分支里 umin 变成 9，假分支 umax 变成 8——后面用 x 做包偏移时，验证器就靠这些范围证明不越界。
4. **分支会不会爆炸？** 会，所以有**剪枝（pruning）**：走到某条指令时，如果当前状态是之前某个已验证状态的「子集」（寄存器类型不更宽、范围不更大、栈不更危险），这条分支直接跳过。这就是为什么复杂程序验证耗时和分支结构强相关，也是复杂度上限存在的原因。

直接包访问（XDP/tc 程序）是这套机制的集中展示：`data + sizeof(eth) + sizeof(iph) > data_end` 判断之后，验证器给 data 指针记上「至少这么多字节可安全访问」，后面的 C 代码就能像普通指针一样读包头，既好写又快。

## 7. JIT 编译与安全加固

验证通过后，JIT 把字节码翻译成当前 CPU 的机器码（x86-64、arm64 都有实现），执行速度接近原生编译的内核代码。早期内核用解释器逐条解释字节码，现在主流发行版都走 JIT——既为性能，也为安全（解释器路径更容易成为攻击面）。

JIT 之后还有一层**加固（hardening）**，面试聊到 eBPF 安全性时能说出来很加分：

- **镜像只读**：程序所在内核内存设为只读，谁想改它（包括内核 bug）直接触发崩溃，而不是执行被篡改的代码。
- **常量致盲（constant blinding）**：把指令里的立即数打散成等价运算，防止攻击者把 shellcode 编码成常量、再借别的漏洞跳进来执行（JIT spraying）。
- **Spectre 缓解**：对推测执行路径做掩码、必要时插入 retpoline，堵住侧信道。

要分清两件事：**验证器是 safety 工具，不是 security 工具**。它保证「程序不会把内核搞坏」，但不审查「程序在干什么」——一个合法的 eBPF 程序照样能读到全系统的敏感事件。所以加载权限的管控（第 17 节）才是安全边界。

## 8. Maps：内核与用户态的共享黑板

eBPF 程序不能随便定义全局变量跨事件保存状态（早期完全不行，现在的全局变量本质也是 map），**maps 是唯一的正统状态容器**：内核里的键值存储，eBPF 程序之间、内核与用户态之间都能读写。用户态通过 `bpf()` 的 `MAP_LOOKUP/UPDATE/DELETE/GET_NEXT_KEY` 操作，eBPF 侧通过 helper 操作。

创建时四要素：类型、key 大小、value 大小、最大元素数。key/value 对内核来说就是不透明字节块，结构由双方约定。

常用类型一览：

| 类型 | 结构 | 典型用途 |
|------|------|----------|
| HASH | 哈希表 | 按 pid/连接五元组存状态 |
| ARRAY | 数组 | 全局计数器、固定桶直方图 |
| PERCPU_HASH / PERCPU_ARRAY | 每 CPU 一份的上面两种 | 高频计数，避免核间缓存行弹跳 |
| LRU_HASH | 带淘汰的哈希 | 连接跟踪，满了自动淘汰最久未用 |
| RINGBUF（5.8+） | 环形缓冲区 | 逐事件明细回传用户态 |
| PERF_EVENT_ARRAY | perf 环形缓冲数组 | 老式逐事件输出（bpftrace/BCC 默认） |
| STACK_TRACE | 栈 ID → 栈帧 | 火焰图采样 |
| LPM_TRIE | 最长前缀匹配 | IP 路由/网段策略 |
| PROG_ARRAY | 存程序 fd 的数组 | 尾调用跳转表（第 11 节） |

**ARRAY vs HASH 是高频对比题**，man 手册写得很清楚：

| 维度 | ARRAY | HASH |
|------|-------|------|
| 分配 | 创建时全部预分配并清零 | 插入时内核动态分配 |
| key | 必须是 4 字节数组下标 | 任意大小 |
| 删除 | 不允许（`EINVAL`） | 允许 |
| 更新原子性 | 非原子整体替换 | 原子替换整个元素 |
| 原子计数 | 支持 `__sync_fetch_and_add` 原子加 | 同样支持 |
| 满了之后 | 不存在「满」（下标越界即失败） | 插入新元素失败（`E2BIG`） |
| 查找速度 | 最快（常数下标，可被 JIT 内联） | 快（哈希） |

demo1 用 ARRAY 当计数器、用 XADD 原子加，正是「聚合统计用数组 + 原子操作」的标准姿势。

**per-CPU 变体为什么快？** 多核同时往同一个 map 元素做原子加，缓存行会在核间弹跳；per-CPU 版本每个核写自己那份，零竞争，代价是用户态读出来要自己把各 CPU 的值求和。高频计数（每秒百万级事件）几乎必选 per-CPU。

**ringbuf vs perfbuf**：perfbuf 每 CPU 一个环形缓冲，跨 CPU 事件到达用户态可能乱序，且每次输出都要拷贝；ringbuf（5.8）是所有 CPU 共享一个缓冲，保序、支持 reserve/submit 原地构造（少一次拷贝）、有内存占用上限控制。新代码优先 ringbuf。

## 9. Helper 函数与 pid 陷阱

eBPF 程序**不能随便调用内核函数**——那样会把程序绑死在特定内核版本上，也没法保证安全。内核暴露的是一组编号固定、接口稳定的 **helper 函数**（`bpf_map_lookup_elem`、`bpf_ktime_get_ns`……），按程序类型给不同的白名单：socket 过滤器能调的集合和 tracing 程序不一样。验证器按每个 helper 的原型检查参数。声明 GPL-only 的 helper 还要求程序 license 字符串 GPL 兼容（demo1 里写 `"GPL"` 就是这个原因）。

常用 helper 速查：

| helper | 作用 |
|--------|------|
| `bpf_map_lookup/update/delete_elem` | map 三件套 |
| `bpf_ktime_get_ns` | 单调时钟纳秒，测耗时标配 |
| `bpf_get_current_pid_tgid` | 当前进程/线程 ID（见下面的陷阱） |
| `bpf_get_current_comm` | 当前进程名（16 字节） |
| `bpf_probe_read_user/kernel(_str)` | 安全读取用户态/内核态内存（可能失败，返回错误码） |
| `bpf_perf_event_output` / ringbuf 系列 | 逐事件回传 |
| `bpf_get_stackid` | 抓内核/用户态栈，存 STACK_TRACE map |
| `bpf_tail_call` | 尾调用（第 11 节） |

**著名的 pid 陷阱**：`bpf_get_current_pid_tgid()` 返回一个 u64，**高 32 位是 tgid，低 32 位是内核 pid**。而内核术语和用户态正好错位：

- 内核的 tgid = 用户态说的「进程 PID」；
- 内核的 pid = 用户态说的「线程 TID」。

所以：

```c
u64 id  = bpf_get_current_pid_tgid();
u32 pid = id >> 32;   /* 用户态视角的进程 PID，过滤进程用这个 */
u32 tid = (u32)id;    /* 用户态视角的线程 TID，配对进出事件用这个 */
```

bpftrace 的内置变量 `pid`/`tid` 已经帮你换算成用户态视角；裸写 C 时把低 32 位当进程 PID 用，多线程程序立刻统计错乱——这是面试和实战都爱考的点。

## 10. Hook 全景：探针类型与稳定性

eBPF 程序是事件驱动的，「事件在哪」就是 hook。追踪场景的四大事件源加网络场景，构成这张表：

| 探针类型 | 挂在哪 | 稳定性 | 说明 |
|----------|--------|--------|------|
| kprobe / kretprobe | 任意内核函数入口/返回 | **不稳定**：函数改名、内联、参数变化都会失效 | 动态追踪，覆盖面最广 |
| tracepoint | 内核预埋的静态追踪点 | **稳定 ABI**，跨版本基本不变 | 首选，如 `syscalls:sys_enter_openat`、`sched:sched_switch` |
| uprobe / uretprobe | 用户态函数（含库函数） | 取决于目标二进制 | 追 libc、追自家服务函数 |
| USDT | 应用预埋的静态探针 | 稳定 | 如 MySQL/Python 运行时内置探针 |
| perf_events | 定时采样 / PMU 硬件事件 | 稳定 | `profile:hz:99` 火焰图采样 |
| fentry / fexit（5.5+） | 基于 BTF 的函数入口/出口 | 比 kprobe 稳、开销更低 | 能直接拿类型化参数，新代码优先 |
| XDP / tc | 网卡收包最早期 / 流量控制层 | 稳定 | 包处理、DDoS 早丢、负载均衡 |
| LSM | 安全钩子 | 稳定 | 运行时安全策略 |

两条实践原则：

1. **有 tracepoint 就别用 kprobe**。bpftrace 教程原话的精神是：tracepoint 是稳定 API，kprobe 追的是裸内核，函数名、参数、语义随时可能变。比如追文件打开，用 `tracepoint:syscalls:sys_enter_openat` 而不是 kprobe 某个 `do_sys_open*`（后者在不同版本改过名）。顺带一个冷知识：glibc ≥ 2.26 后 `open()` 包装实际走 `openat` 系统调用，所以追 open 要挂 openat。
2. **注意上下文**。`comm`/`pid`/`kstack` 说的是「探针触发时正在 CPU 上跑的那个线程」，不一定是你关心的目标。比如 `block:block_rq_issue` 可能在预读的内核上下文里触发，这时 comm 不是发起 IO 的应用；`sched_switch` 的栈属于「正要离开 CPU 的线程」。分析 off-CPU 问题时这恰恰是你要的，但张冠李戴就会得出错误结论。

## 11. 尾调用与子函数

单个 eBPF 程序有指令上限，复杂逻辑怎么办？两种组合机制：

**子函数（bpf2bpf call）**：普通函数调用，把公共逻辑抽成函数，验证器逐个验证。这是代码组织手段。

**尾调用（tail call）**：`bpf_tail_call(ctx, &prog_array, index)` 跳进**另一个已加载的 eBPF 程序**，语义像 `execve`——**复用当前栈帧，一去不回**。跳转表就是 `BPF_MAP_TYPE_PROG_ARRAY`（key/value 都是 4 字节，value 存程序 fd）。三个关键性质：

- 嵌套上限 **32 层**，防止无限跳转；
- 目标槽位为空、下标越界、或超过 32 层时，**尾调用静默失败，继续执行当前程序的下一条指令**——可以当 default 分支用，但也意味着你要自己意识到它可能没跳成；
- 用户态可以运行时替换槽位里的程序 fd，实现「热更新子逻辑」，比如按协议号分发到不同处理程序、策略变化时原子换掉某个子程序。

面试一句话：**子函数是调用，尾调用是跳转；尾调用复用栈、不返回、限 32 层，既绕开单程序指令上限，又支持运行时重组逻辑**。

## 12. bpftrace 实战

bpftrace 是 eBPF 界的 awk：语法受 awk/C/DTrace 启发，LLVM 做后端把脚本编译成字节码，适合一行命令和短脚本。安装：

```bash
sudo apt install bpftrace        # Debian/Ubuntu
sudo yum install bpftrace        # RHEL 系
bpftrace --version               # 0.19+ 用 args.xxx 访问参数；更老版本用 args->xxx
```

下面每条都可直接粘贴运行（需要 root；输出为示意，数值因机器而异）。

**① 列出探针 / Hello World**

```bash
# 列出所有系统调用入口追踪点（支持 * 通配）
bpftrace -l 'tracepoint:syscalls:sys_enter_*'

# BEGIN 是启动时触发的特殊探针，类似 awk 的 BEGIN
sudo bpftrace -e 'BEGIN { printf("hello eBPF\n"); exit(); }'
```

**② 谁在打开什么文件（opensnoop 一行版）**

```bash
# comm 是内置进程名；str() 把指针读成字符串；args 是自动生成的参数结构
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args.filename)); }'
# 示意输出：
# sshd /etc/passwd
# nginx /var/log/nginx/access.log
```

不知道 args 里有什么字段？`bpftrace -vl tracepoint:syscalls:sys_enter_openat` 直接打印结构定义。

**③ 按进程统计系统调用次数**

```bash
# @ 是 map；[comm] 是 key；count() 是聚合函数；Ctrl-C 结束时自动打印所有 map
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'
# 示意输出：
# @[systemd]: 24
# @[sshd]: 125
# @[nginx]: 8901
```

**④ read 返回值分布（直方图）**

```bash
# /.../ 是过滤器（谓词）；hist() 按 2 的幂分桶；args.ret 是系统调用返回值
sudo bpftrace -e 'tracepoint:syscalls:sys_exit_read /pid == 1234/ { @bytes = hist(args.ret); }'
```

`hist()` 输出形如 `[128, 256)  19 |@@@@|`，一眼看出分布是否双峰——平均值会骗人，直方图不会。同类聚合函数还有 `lhist()`（线性桶）、`count/sum/avg/min/max`。

**⑤ 测 vfs_read 耗时（进出配对模式，最值得背下来的一段）**

```bash
sudo bpftrace -e '
kprobe:vfs_read { @start[tid] = nsecs; }                    /* 进入：按线程记起始时间 */
kretprobe:vfs_read /@start[tid]/ {                          /* 返回：只处理记过起始的 */
    @ns[comm] = hist(nsecs - @start[tid]);                  /* 耗时直方图，按进程名 */
    delete(@start, tid);                                    /* 用完即删，防 map 泄漏 */
}'
```

三个细节都是考点：用 **tid** 做 key（一个线程同一时刻只会在一个系统调用里，天然唯一）；`/@start[tid]/` 过滤器防止「脚本启动时某次 read 已经在半路」导致 `now - 0` 的假耗时；`delete` 防止 map 无限膨胀。

**⑥ 99Hz 采样内核栈（火焰图原料）**

```bash
# 为什么是 99 不是 100？避开与 100Hz 定时任务锁步，防止采样偏差
sudo bpftrace -e 'profile:hz:99 { @[kstack] = count(); }' > stacks.txt
# kstack 换 ustack 采用户态栈；输出可直接喂火焰图脚本
```

**⑦ 定时退出 + 调度事件统计**

```bash
# interval:s:5 每 5 秒触发一次（只在一个 CPU 上），exit() 结束并打印 map
sudo bpftrace -e 'tracepoint:sched:sched* { @[probe] = count(); } interval:s:5 { exit(); }'
```

**⑧ 块 IO 大小分布**

```bash
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @ = hist(args.bytes); }'
```

学习路径建议：先把这八条跑通，再去读 bpftrace 自带的 tools 目录（biosnoop.bt、tcpconnect.bt 等），最后查 man page 写自己的脚本。

## 13. BCC 实战

BCC（BPF Compiler Collection）= 一百多个现成工具 + Python/C 开发框架。适合做常驻监控和复杂输出。安装：

```bash
sudo apt install bpfcc-tools     # Ubuntu/Debian
# 注意：该包的工具名带 -bpfcc 后缀，如 execsnoop-bpfcc、opensnoop-bpfcc
sudo dnf install bcc-tools       # Fedora/RHEL 系，工具在 /usr/share/bcc/tools
```

### 现成工具排障清单

不知道从哪下手时，按 Brendan Gregg 的清单顺序过一遍（都是只读观测，生产可用）：

| 顺序 | 工具 | 回答的问题 |
|------|------|------------|
| 1 | execsnoop | 有没有短命进程在捣乱（cron、健康检查脚本）？ |
| 2 | opensnoop | 谁在打开什么文件？配置文件加载失败？ |
| 3 | ext4slower 1 | 有没有超过 1ms 的文件系统操作？（xfs/btrfs 有对应版本） |
| 4 | biolatency | 磁盘 IO 延迟分布，有没有长尾？ |
| 5 | biosnoop | 逐条 IO：哪个进程、哪块盘、多大、多久？ |
| 6 | cachestat | 页缓存命中率如何？ |
| 7 | tcpconnect / tcpaccept | 谁在主动/被动建连？ |
| 8 | tcpretrans | 有没有 TCP 重传？对端是谁？ |
| 9 | gethostlatency | DNS 解析慢不慢？ |
| 10 | runqlat | 调度队列等待多久？CPU 是不是抢不到？ |
| 11 | profile | 49Hz 采样栈，出火焰图 |

多功能工具四件套：`funccount`（数函数调用次数）、`trace`（追函数参数/返回值）、`argdist`（参数分布直方图）、`stackcount`（按栈计数）。例如 `funccount -i 1 'tcp_send*'` 每秒打印一次 tcp_send 系列函数的调用频率。

### demo2：手写一个 BCC 版「read 耗时直方图」

```python
#!/usr/bin/env python3
# demo2.py —— BCC：统计 vfs_read 耗时（微秒）直方图
# 依赖：sudo apt install bpfcc-tools python3-bpfcc
# 运行：sudo python3 demo2.py   ，Ctrl-C 输出直方图
from bcc import BPF
from time import sleep

# 内嵌的 C 代码会被 BCC 在运行时用 LLVM 编译成 BPF 字节码
prog = r"""
#include <uapi/linux/ptrace.h>

BPF_HASH(start, u32, u64);      /* key=线程tid, value=进入时刻(ns) */
BPF_HISTOGRAM(dist);            /* 2 的幂直方图 map */

int trace_entry(struct pt_regs *ctx)
{
    u64 ts = bpf_ktime_get_ns();
    u32 tid = (u32)bpf_get_current_pid_tgid();   /* 低32位=内核pid=用户态TID */
    start.update(&tid, &ts);
    return 0;
}

int trace_return(struct pt_regs *ctx)
{
    u32 tid = (u32)bpf_get_current_pid_tgid();
    u64 *tsp = start.lookup(&tid);
    if (tsp == 0)                /* 没记过起始就跳过（脚本半路启动的那次） */
        return 0;
    u64 delta_us = (bpf_ktime_get_ns() - *tsp) / 1000;
    dist.increment(bpf_log2l(delta_us));         /* 落进 log2 桶 */
    start.delete(&tid);                          /* 配对完成即清理 */
    return 0;
}
"""

b = BPF(text=prog)
b.attach_kprobe(event="vfs_read", fn_name="trace_entry")
b.attach_kretprobe(event="vfs_read", fn_name="trace_return")

print("统计 vfs_read 耗时中... Ctrl-C 输出直方图")
try:
    while True:
        sleep(1)
except KeyboardInterrupt:
    pass
b["dist"].print_log2_hist("usecs")   # 用户态读 map 并画 ASCII 直方图
```

示意输出：

```
     usecs               : count     distribution
         0 -> 1          : 312      |****************************************|
         2 -> 3          : 45       |*****                                   |
         4 -> 7          : 12       |*                                       |
       512 -> 1023       : 3        |                                        |
```

注意聚合全在内核完成：几万次 read 只占一个几十桶的 map，用户态每秒读一次或退出时读一次，这就是低开销的来源（第 15 节展开）。

一个时代注脚：BCC 的 Python 接口自 2020 年起被官方标记为「推荐迁移」状态，生产部署更推荐 bcc 仓库里的 libbpf-tools（C 重写、CO-RE、无运行时编译依赖）。学习和快速原型用 Python 版依然顺手。

## 14. libbpf 与 CO-RE

BCC 的痛点：每台目标机器都要装 LLVM/clang 和内核头文件，启动时现场编译，又重又慢，容器里更麻烦。**CO-RE（Compile Once – Run Everywhere）** 解决的就是这个问题，三块基石：

1. **BTF（BPF Type Format，4.18+）**：内核自带自己的类型信息（`/sys/kernel/btf/vmlinux`，需 `CONFIG_DEBUG_INFO_BTF=y`），不再依赖目标机器的内核头文件。
2. **clang 重定位记录**：编译时把「访问某结构某字段」记成可重定位的抽象描述，而不是写死偏移。
3. **libbpf 加载时重定位**：按目标内核的 BTF 把字段偏移修正到位——结构体在不同版本里增删字段也能对上。

开发流程固定四步：`vmlinux.h`（从 BTF 生成的全量内核类型头）→ 写 `.bpf.c` → clang 编译 → bpftool 生成 skeleton 头文件给加载器用。

### demo3：最小 CO-RE 程序（tracepoint 追 openat）

内核侧 `trace_open.bpf.c`：

```c
/* trace_open.bpf.c —— CO-RE 版 openat 追踪
 * 依赖：clang、libbpf-dev、bpftool（linux-tools）、libelf-dev、zlib1g-dev
 */
#include "vmlinux.h"                  /* 由 bpftool 从内核 BTF 生成，见下面构建命令 */
#include <bpf/bpf_helpers.h>

char LICENSE[] SEC("license") = "GPL";   /* license 段，GPL-only helper 需要 */

SEC("tracepoint/syscalls/sys_enter_openat")   /* SEC 宏声明挂载点 */
int handle_openat(struct trace_event_raw_sys_enter *ctx)
{
    /* openat(dfd, filename, flags, mode)：args[1] 是用户态文件名指针 */
    const char *fname = (const char *)ctx->args[1];
    char buf[128];                    /* 512B 栈限制内的小缓冲 */

    /* 用户态内存必须用 probe_read 系列安全读取，不能直接解引用 */
    bpf_probe_read_user_str(buf, sizeof(buf), fname);
    /* bpf_printk 写到 trace_pipe，调试利器（生产高频事件慎用） */
    bpf_printk("openat: pid=%d file=%s\n", bpf_get_current_pid_tgid() >> 32, buf);
    return 0;
}
```

用户态加载器 `trace_open.c`：

```c
/* trace_open.c —— skeleton 加载器：open → load → attach 三板斧 */
#include <stdio.h>
#include <unistd.h>
#include <signal.h>
#include "trace_open.skel.h"          /* bpftool 生成，名字随 .o 文件名 */

static volatile sig_atomic_t stop;
static void on_sig(int sig) { (void)sig; stop = 1; }

int main(void)
{
    struct trace_open_bpf *skel = trace_open_bpf__open();   /* 解析 ELF */
    if (!skel) { fprintf(stderr, "open 失败\n"); return 1; }
    if (trace_open_bpf__load(skel)) {                       /* 验证+JIT+建map */
        fprintf(stderr, "load 失败（看 libbpf 日志）\n"); return 1;
    }
    if (trace_open_bpf__attach(skel)) {                     /* 按 SEC 自动挂载 */
        fprintf(stderr, "attach 失败\n"); return 1;
    }
    signal(SIGINT, on_sig);
    printf("追踪中... 另开终端: sudo cat /sys/kernel/debug/tracing/trace_pipe\n");
    while (!stop)
        sleep(1);
    trace_open_bpf__destroy(skel);                          /* 卸载并清理 */
    return 0;
}
```

构建与运行（x86-64；arm64 把 `__TARGET_ARCH_x86` 换成 `__TARGET_ARCH_arm64`）：

```bash
# 1. 从运行中内核的 BTF 生成全量类型头
bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h
# 2. 编译 BPF 字节码（-g 保留 BTF，CO-RE 必需；-O2 必须，验证器喜欢优化后的代码）
clang -g -O2 -target bpf -D__TARGET_ARCH_x86 -c trace_open.bpf.c -o trace_open.bpf.o
# 3. 生成 skeleton 头文件
bpftool gen skeleton trace_open.bpf.o > trace_open.skel.h
# 4. 编译加载器
gcc -g -O2 -Wall trace_open.c -lbpf -lelf -lz -o trace_open
# 5. 运行 + 看输出
sudo ./trace_open &
sudo cat /sys/kernel/debug/tracing/trace_pipe
```

这个 `.o` 拷到另一台开了 BTF 的不同版本内核机器上，加载器重编译后直接能跑——这就是 CO-RE 的价值。检查环境是否支持：`ls /sys/kernel/btf/vmlinux` 存在即有 BTF。

三条工具链怎么选：

| 工具链 | 上手难度 | 适合场景 | 部署负担 |
|--------|----------|----------|----------|
| bpftrace | 最低 | 一行命令、临时排查、短脚本 | 装个包就行 |
| BCC（Python） | 中 | 快速原型、复杂输出、教学 | 目标机要 LLVM+头文件 |
| libbpf + CO-RE | 较高 | 生产常驻、随产品分发 | 一次编译，目标机只要 BTF |

经验法则（也是 Gregg 的建议）：**找现成工具先 BCC 后 bpftrace；自己写先 bpftrace，不够用再 BCC/libbpf；要上生产直接 libbpf CO-RE**。

## 15. 为什么 eBPF 开销低

同样是「看系统调用」，strace 和 eBPF 的开销能差两个数量级，原因在机制：

| 维度 | strace（ptrace） | perf 采样 | eBPF 追踪 |
|------|------------------|-----------|-----------|
| 原理 | 每个系统调用进出各停一次目标进程，控制权交给 tracer | 定时中断采栈 | 事件触发，在内核原地执行小程序 |
| 目标进程 | 被反复暂停/恢复，上下文切换爆炸 | 几乎无感 | 不暂停，只在事件点加几十~几百纳秒 |
| 数据量 | 逐事件全量拷到用户态 | 采样，天然稀疏 | **内核内过滤+聚合**，只回传结果 |
| 生产可用性 | 高危，可能拖垮服务 | 可用 | 可用（注意探针频率） |

eBPF 低开销的四根支柱：

1. **JIT 原生速度**：程序本身就是机器码，没有解释执行。
2. **内核内聚合**：demo2 里几万次 read 只在 map 里加桶，用户态零逐事件拷贝。「把计算搬到数据旁边」是核心思想。
3. **内核内过滤**：谓词（如 `/pid == 1234/`）在内核判断，不匹配的事件根本不产生输出。
4. **per-CPU 无锁计数**：高频路径避开原子操作和缓存行竞争。

方法论上，eBPF 工具正好补齐 USE 方法（对每种资源看利用率 Utilization、饱和度 Saturation、错误 Errors）的观测盲区：

| 问题 | 首选工具 | 看什么 |
|------|----------|--------|
| CPU 高 | profile + 火焰图 | on-CPU 时间花在哪 |
| CPU 不高但慢 | offcputime、runqlat | 阻塞在锁/IO？还是排队等 CPU？ |
| 磁盘慢 | biolatency、biosnoop | 延迟长尾、谁在打盘 |
| 网络抖 | tcpretrans、tcplife、tcpconnect | 重传、连接寿命、建连风暴 |
| 内存涨 | memleak、oomkill | 未释放分配栈、OOM 现场 |
| 系统调用异常 | syscount、trace、opensnoop | 频率、参数、失败原因 |

「延迟毛刺」类问题的标准答案套路：**先 runqlat 排除调度排队，再 offcputime 看阻塞栈，配合 biolatency/tcpretrans 定位是 IO 还是网络**——这一句在面试里非常好用。

## 16. 不止追踪

观测只是 eBPF 三大版图之一，面试聊到生态时能报出这张表就够：

| 版图 | 机制 | 代表项目 |
|------|------|----------|
| 网络 | XDP 在驱动收包最早期执行（skb 还没分配），可 DROP/PASS/TX/REDIRECT；tc 层做出向控制；sockmap/sk_msg 做 socket 级加速 | Cilium（K8s CNI，可替代 kube-proxy）、Katran（L4 负载均衡）、Calico eBPF 模式 |
| 安全 | LSM 钩子 + 系统调用/进程事件观测，运行时检测与阻断 | Falco、Tetragon、Tracee |
| 观测 | 本章主线 | bpftrace、BCC、Pixie、Parca（持续 profiling） |

XDP 为什么快：包刚进驱动就能处理，**跳过 skb 分配和整个协议栈**，DDoS 攻击包在最早期被丢弃，单核就能处理千万级 pps。这是「eBPF 不只是追踪」的最有力例子。

## 17. 权限与生产纪律

- **加载权限**：历史上要 root（CAP_SYS_ADMIN）；5.8 起细分出 `CAP_BPF`（加载/操作 map），追踪类还要 `CAP_PERFMON`，网络类还要 `CAP_NET_ADMIN`。多数发行版默认关闭非特权 eBPF（`kernel.unprivileged_bpf_disabled`），所以本章示例都要 sudo。
- **容器里跑**：需要相应 capability 和 `/sys/kernel/debug`（trace_pipe）、`/sys/kernel/btf`（CO-RE）的可见性；很多生产环境用特权 DaemonSet 部署观测 agent，而不是给业务容器开权限。
- **验证器兜底 ≠ 零成本**：程序不会搞坏内核，但高频探针本身有开销。生产纪律四条：
  1. 优先 tracepoint/fentry，kprobe 上线前在目标内核版本验证过；
  2. 高频事件（调度、收包）只做聚合，别逐事件 printk/输出；
  3. 先在预发跑，观察 CPU 增量（通常 <1%，但要实测）；
  4. 观测程序也要有退出机制和 map 容量上限，别让它自己变成内存泄漏源。

## 18. 踩坑合集

1. **pid/tid 拿反**：`bpf_get_current_pid_tgid()` 高 32 位才是用户态 PID。多线程服务按低 32 位过滤「进程」，数据立刻错乱（第 9 节）。
2. **map lookup 不判空**：验证器直接拒载，日志 `invalid mem access 'map_value_or_null'`。判空不是防御式编程的可选项，是过验证的必选项。
3. **512 字节栈放不下大结构**：加载时验证器报栈访问越界（BCC/libbpf 会附带 stack limit 提示）。解法：把大缓冲放进 PERCPU_ARRAY map 当临时空间，用完即弃。
4. **HASH map 满了静默丢事件**：`max_entries` 到顶后 update 失败（E2BIG），事件悄悄消失。容量按峰值估，或换 LRU_HASH。
5. **进出配对忘记 delete**：`@start[tid]` 只增不减，map 膨胀、旧时间戳还会污染后续统计。配对成功立刻 delete。
6. **kprobe 挂的函数不存在**：内核版本改名/内联掉了。先 `bpftrace -l 'kprobe:vfs_*'` 或查 `/proc/kallsyms` 确认；长期脚本换 tracepoint/fentry。
7. **comm/pid 张冠李戴**：软中断、预读上下文里触发的探针，comm 不是目标应用（第 10 节）。分析前先问「这个探针在谁的上下文里触发」。
8. **bpftrace 版本语法差**：0.19 起 `args.xxx`，老版本 `args->xxx`；脚本报语法错先看版本。
9. **BCC 缺内核头文件 / CO-RE 缺 BTF**：BCC 报找不到 kernel headers；CO-RE 机器没有 `/sys/kernel/btf/vmlinux` 就跑不了。前者装 headers，后者换支持 BTF 的内核或退回 BCC。
10. **trace_pipe 看不到输出**：debugfs 没挂载。`sudo mount -t debugfs none /sys/kernel/debug`，或直接读 `/sys/kernel/tracing/trace_pipe`。
11. **验证器日志被截断**：log_buf 太小报 ENOSPC，给 64KB 起步；还看不明白就把 log_level 提到 2。
12. **把 bpf_printk 带上生产高频路径**：trace_pipe 是全局共享缓冲，高频 printk 既慢又淹没别人的调试输出。调试完删掉，正式输出走 ringbuf。

## 19. 面试真题

**Q1：什么是 eBPF？和内核模块有什么本质区别？**
eBPF 是把受限小程序安全加载进内核、挂在事件上执行的机制，观测/网络/安全通吃。与内核模块的本质区别是安全边界：eBPF 先过验证器静态证明不会崩溃、死循环、越界，再 JIT 执行，而模块和内核共享地址空间没有任何隔离。代价是 eBPF 能力受限（栈 512B、只能调 helper 白名单），模块则无所不能但风险自负。

**Q2：验证器检查什么？为什么 eBPF 不会把内核搞挂？**
两道关卡：先做控制流图检查（早期禁一切循环、拒不可达指令），再逐路径模拟执行，跟踪每个寄存器的类型和取值范围。它保证先写后读、指针类型合法、内存不越界、helper 参数匹配、程序必然终止。任何一条路径证明不了安全就拒绝加载，所以进内核的程序都是被证明过安全的。

**Q3：早期为什么禁止循环？现在呢？**
因为验证器必须保证程序在有限步内结束，而判断任意循环是否停机是不可判定问题，早期干脆用 DAG 禁回边一刀切。5.3 起支持有界循环：验证器能证明循环一定退出（如固定次数 for）就放行。配合指令数和验证复杂度上限，任何程序都不可能无限执行。

**Q4：JIT 的作用是什么？**
把验证通过的字节码翻译成当前 CPU 的机器码，执行速度接近原生内核代码，这是 eBPF 敢挂高频事件的性能基础。同时配合加固：程序镜像只读、常量致盲防 JIT spraying、Spectre 缓解。解释器路径现在基本只作兜底。

**Q5：maps 是什么？ARRAY 和 HASH 怎么选？**
maps 是内核里的键值存储，是 eBPF 程序之间、内核与用户态之间共享状态的唯一正统通道。ARRAY 创建时预分配清零、key 必须 4 字节下标、不能删元素、更新非原子但支持原子加，适合计数器和固定桶直方图。HASH 动态分配、key 任意、可删、更新原子替换，适合按 pid/连接存状态；高频计数再叠加 per-CPU 变体避免缓存行竞争。

**Q6：为什么 map lookup 之后必须判空？**
因为返回类型是 PTR_TO_MAP_VALUE_OR_NULL，验证器不允许对可能为 NULL 的指针解引用，不判空直接拒载。判空后类型收窄为 MAP_VALUE 才能访问，且访问范围被限制在 value_size 内。这是「验证器用类型系统保证内存安全」的最典型例子。

**Q7：kprobe、tracepoint、uprobe 的区别？生产优先用哪个？**
kprobe 动态挂任意内核函数，覆盖最广但函数改名/内联就失效；tracepoint 是内核预埋的静态点，ABI 稳定；uprobe 挂用户态函数，USDT 是用户态的静态预埋点。生产长期观测优先 tracepoint（或 5.5+ 的 fentry/fexit），kprobe 用于没有静态点的临时深挖。另外注意探针上下文：comm/pid 是触发时正在跑的线程，不一定是目标对象。

**Q8：strace 为什么慢？eBPF 为什么快？**
strace 基于 ptrace，目标进程每个系统调用进出各被暂停一次、控制权交给 tracer，上下文切换和数据拷贝都是逐事件全量的。eBPF 在事件点原地执行 JIT 后的小程序，过滤和聚合都在内核完成，用户态只拿结果。一个是「把数据搬到计算旁边」，一个是「把计算搬到数据旁边」，开销差两个数量级。

**Q9：bpf_get_current_pid_tgid 返回什么？**
u64：高 32 位是 tgid，低 32 位是内核 pid。内核 tgid 对应用户态的进程 PID，内核 pid 对应用户态的线程 TID，术语正好错位。所以过滤进程用 `id >> 32`，进出事件配对用低 32 位；bpftrace 的内置 pid/tid 已换算成用户态视角。

**Q10：尾调用是什么？为什么限制 32 层？**
`bpf_tail_call` 通过 PROG_ARRAY 跳转表跳进另一个 eBPF 程序，复用当前栈、一去不回，语义像 execve。它既绕开单程序指令上限，又支持运行时替换子程序实现热更新。32 层嵌套上限是为了防止程序之间互相尾调用构成无限跳转；跳转失败会静默继续执行当前程序，可以当 default 分支。

**Q11：BTF 和 CO-RE 解决什么问题？**
BCC 时代每台机器都要内核头文件+LLVM 现场编译，部署重、启动慢。BTF 让内核自带类型信息，clang 把字段访问编译成可重定位记录，libbpf 加载时按目标内核 BTF 修正偏移。于是 BPF 程序一次编译、跨内核版本运行，这就是 CO-RE，生产分发的事实标准。

**Q12：线上服务偶发延迟毛刺，用 eBPF 怎么查？**
先 runqlat 看调度队列等待，排除 CPU 抢不到；再 offcputime 抓阻塞栈和阻塞时长，分清是锁、IO 还是网络。磁盘方向用 biolatency 看延迟长尾、biosnoop 定位进程，网络方向用 tcpretrans/tcplife 看重传和连接寿命。全程内核内聚合，生产低开销，这是相对 strace 类工具的决定性优势。

**Q13：ring buffer 和 perf buffer 的区别？**
perf buffer 每 CPU 一个环形缓冲，跨 CPU 事件可能乱序，输出要逐事件拷贝。ring buffer（5.8+）全 CPU 共享一个缓冲，保序，支持 reserve/submit 原地构造减少拷贝，内存占用可控。新代码优先 ring buffer，老内核才退回 perf buffer。

## 20. 参考资料

本章知识点覆盖对照了以下公开资料，正文与全部示例代码为作者原创重写，未复制原文段落：

1. Linux man-pages：bpf(2) 系统调用手册 —— https://man7.org/linux/man-pages/man2/bpf.2.html
2. Linux 内核文档：eBPF verifier（v6.2）—— https://www.kernel.org/doc/html/v6.2/bpf/verifier.html
3. eBPF 官方社区：What is eBPF? —— https://ebpf.io/what-is-ebpf/
4. Brendan Gregg：Linux Extended BPF (eBPF) Tracing Tools —— https://www.brendangregg.com/ebpf.html
5. bpftrace 官方教程：The bpftrace One-Liner Tutorial —— https://github.com/bpftrace/bpftrace/blob/master/docs/tutorial_one_liners.md

延伸阅读：Brendan Gregg《BPF Performance Tools》、Liz Rice《Learning eBPF》、bcc 仓库的 reference_guide 与 libbpf-tools 目录。

## 上一节 | 下一节

- 上一节：[4.5 Shell 与自动化](../05-shell/README.md)
- 下一节：[5.1 虚拟内存与页表](../../05-os/01-virtual-memory/README.md)

> 我是青松与桑叶。eBPF 的门槛不在语法，而在「内核视角」——想清楚探针挂在哪个事件、在谁的上下文触发、数据怎么聚合回传，工具就只是顺手的事。如果这一章帮你把验证器和 maps 讲明白了，欢迎给仓库点个 Star，也欢迎提 Issue 交流。我们下一节见。
