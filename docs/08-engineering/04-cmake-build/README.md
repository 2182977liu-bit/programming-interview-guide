# 8.4 CMake 与构建体系

> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

1.5 讲过预处理、编译、链接的完整流程，8.3 讲了 gdb/perf 排障。这一章解决一个更日常的问题：**几百个源文件、十几个库、还要交叉编译到 ARM 板子上，怎么把「敲 gcc 命令」变成一套可维护的工程**。CMake 是 C/C++ 世界事实上的构建标准——LLVM、KDE、OpenCV、gRPC 都用它，嵌入式岗位更是几乎必问工具链文件。面试里它常以「PRIVATE/PUBLIC/INTERFACE 什么区别」「CMake 和 make 什么关系」「交叉编译怎么配」的形式出现。本章从第一个可运行项目讲起，到目标思维、依赖管理、install/export、交叉编译，全部示例可在普通 Linux 机器上复现。

## 目录

- [1. 为什么需要 CMake](#1-为什么需要-cmake)
- [2. 工作流与第一个可运行项目](#2-工作流与第一个可运行项目)
- [3. 目标思维：从全局变量到目标属性](#3-目标思维从全局变量到目标属性)
- [4. PRIVATE/PUBLIC/INTERFACE：面试最高频](#4-privatepublicinterface面试最高频)
- [5. 五种库类型怎么选](#5-五种库类型怎么选)
- [6. Header-only 库与 ALIAS 目标](#6-header-only-库与-alias-目标)
- [7. 生成器表达式：一个属性的两副面孔](#7-生成器表达式一个属性的两副面孔)
- [8. 构建类型与编译选项](#8-构建类型与编译选项)
- [9. 工程组织：标准多模块骨架](#9-工程组织标准多模块骨架)
- [10. find_package 与导入目标](#10-find_package-与导入目标)
- [11. FetchContent：源码级依赖管理](#11-fetchcontent源码级依赖管理)
- [12. install 与 export：让别人用上你的库](#12-install-与-export让别人用上你的库)
- [13. 交叉编译与工具链文件](#13-交叉编译与工具链文件)
- [14. 嵌入式裸机场景](#14-嵌入式裸机场景)
- [15. 底层原理：三个阶段各发生了什么](#15-底层原理三个阶段各发生了什么)
- [16. 测试与工程工具链](#16-测试与工程工具链)
- [17. 常见报错速查表](#17-常见报错速查表)
- [18. 踩坑合集](#18-踩坑合集)
- [19. 面试真题](#19-面试真题)
- [20. 参考资料](#20-参考资料)
- [上一节 | 下一节](#上一节--下一节)

## 1. 为什么需要 CMake

先想一个真实场景：你的项目有 3 个静态库、2 个可执行文件、依赖 OpenSSL 和线程库，还要在 x86 服务器和 ARM 开发板上各编一份。手写编译命令会是什么样：

```bash
# 手写命令的噩梦：顺序、路径、平台差异全靠人肉维护
g++ -std=c++17 -Iutil/include -Inet/include -c net/socket.cpp -o socket.o
g++ -std=c++17 -Iutil/include -c util/log.cpp -o log.o
ar rcs libutil.a log.o
ar rcs libnet.a socket.o
g++ main.o libnet.a libutil.a -lssl -lcrypto -pthread -o server   # 库顺序还不能乱
```

文件一多，这条路人人都走过、人人都走不下去。构建工具的进化路线：

| 方案 | 思路 | 痛点 |
|------|------|------|
| 手写 gcc/g++ 命令 | 人肉管理一切 | 不可维护，改一个头文件不知道重编谁 |
| Makefile | 写「目标 ← 依赖 + 命令」规则，make 做增量 | 规则要自己写全；头文件依赖、跨平台、找库全靠自己 |
| Autotools | configure 脚本探测平台再生成 Makefile | 工具链古老复杂，学习曲线陡 |
| **CMake** | 写高层「目标 + 属性 + 依赖」描述，**生成** Makefile/Ninja/VS 工程 | 语法有历史包袱，但生态最大 |
| Meson / Bazel | 新一代构建系统 | 生态与存量项目不如 CMake |

关键认知：**CMake 不是编译器，也不是 make 的替代品，而是「构建系统生成器」**。你写 `CMakeLists.txt` 描述「有哪些目标、各自什么属性、谁依赖谁」，CMake 把它翻译成具体平台的构建规则（Linux 上是 Makefile 或 Ninja，Windows 上是 Visual Studio 工程），再由 make/ninja/MSBuild 真正执行编译。这就是它跨平台的原因——描述只写一份，规则各平台各生成一套。

一句话记住定位：**CMake 管「描述和生成」，make/ninja 管「执行」，gcc/clang 管「编译」**。三层各司其职，面试被问「CMake 和 make 什么关系」就按这三层答。

## 2. 工作流与第一个可运行项目

CMake 项目的日常操作固定三步：**配置（configure）→ 构建（build）→（可选）安装（install）**，前两步分别对应 `cmake` 和 `cmake --build` 两条核心命令（内部机制在第 15 节拆成三个阶段细讲）。先看最小可运行项目。

**demo1：最小项目**（两个文件）

`main.cpp`：

```cpp
#include <cstdio>

int main() {
    std::printf("Hello, CMake!\n");
    return 0;
}
```

`CMakeLists.txt`（与 main.cpp 同目录）：

```cmake
cmake_minimum_required(VERSION 3.16)   # 最低版本要求：同时决定启用哪套行为策略（policy）
project(demo1 LANGUAGES CXX)           # 项目名；只启用 C++，跳过 C 编译器探测
add_executable(demo1 main.cpp)         # 定义一个可执行目标：demo1 ← main.cpp
target_compile_features(demo1 PRIVATE cxx_std_17)  # 要求至少 C++17，CMake 自动加 -std= 选项
```

三步走：

```bash
cmake -S . -B build        # 配置 + 生成：-S 指定源码目录，-B 指定构建目录（不存在会自动创建）
cmake --build build -j     # 构建：CMake 转发给底层 make/ninja，-j 并行
./build/demo1              # 运行：Hello, CMake!
```

几个从零讲起的点：

1. **构建目录与源码分离（out-of-source build）**：所有中间产物、缓存、生成的 Makefile 都进 `build/`，源码目录保持干净；不想要了 `rm -rf build` 即可，`git` 也不会被污染。反面教材是在源码目录直接 `cmake .`（in-source build），`CMakeCache.txt` 和 `CMakeFiles/` 会混进源码，后患无穷。
2. **`CMakeCache.txt` 是配置的「记忆」**：第一次配置时探测到的编译器路径、你 `-D` 传入的选项都缓存在这里，之后再跑 `cmake -B build` 直接复用。这解释了后面很多「为什么改了不生效」的坑（第 15、18 节）。
3. **`cmake --build` 是统一入口**：不用关心底层是 make 还是 ninja，跨平台脚本都写它。安装阶段同理：`cmake --install build`（3.15+）。
4. `cmake_minimum_required` 不只是版本检查：它声明「本项目按哪个版本的行为规范来」，CMake 用 policy 机制兼容新旧行为（第 17 节会见到老项目撞上 CMake 4.x 的报错）。

想看底层到底执行了什么命令：`cmake --build build --verbose`，每条 gcc 命令行原样打印——这是排查「头文件路径/宏到底传没传」的第一手段，下一节的实验就靠它。

## 3. 目标思维：从全局变量到目标属性

网上大量老教程长这样：

```cmake
# 老式写法（目录级全局命令）：能跑，但不推荐
include_directories(include)          # 给「本目录及子目录所有目标」加头文件路径
link_libraries(pthread)               # 给之后创建的所有目标都链接 pthread
add_definitions(-DFOO)                # 给所有目标加宏
add_executable(app main.cpp)
```

问题是**全局污染**：`include_directories` 影响范围内所有目标，库 A 需要的头文件路径会强加给毫不相干的库 B；依赖关系看不出谁用谁，项目一大就变成「谁也说不清为什么能编过」。

现代 CMake（3.x 以来的主流风格）的核心是**目标思维**：一切设置都挂在具体目标上，用 `target_*` 系列命令：

```cmake
# 现代写法：每个目标自己声明自己的需求
add_library(net STATIC socket.cpp)
target_include_directories(net PUBLIC include)      # 只有 net 和用 net 的人拿到这个路径
target_compile_definitions(net PRIVATE NET_IMPL)    # 只有编译 net 自己时定义这个宏

add_executable(app main.cpp)
target_link_libraries(app PRIVATE net)              # app 的依赖显式声明，一目了然
```

理解这套风格要分清三个概念（牛津 OxRSE 的 Modern CMake 课程讲得最透）：

| 概念 | 是什么 | 作用域 |
|------|--------|--------|
| 变量（variable） | 一个名字对应一个值，`set()` 设置 | 目录/函数作用域，和构建产物无必然联系 |
| 属性（property） | 挂在**某个目标**上的设置，如 `INCLUDE_DIRECTORIES` | 跟着目标走，目标被链接时属性可以传播 |
| 目标（target） | 一个可执行文件/库/自定义任务的逻辑实体 | 全工程唯一命名，依赖图的节点 |

`target_include_directories(net PUBLIC include)` 本质是给 net 这个目标设置属性，而不是改某个全局变量。**属性跟着目标走、随链接关系传播**——这就是「现代 CMake 目标思维」的全部秘密，也是下一节三个关键字的由来。

顺带记住命名空间惯例：`Foo::Foo` 这种带双冒号的名字专用于 ALIAS 目标和导入目标（第 6、10 节），普通目标名不允许带 `::`。

## 4. PRIVATE/PUBLIC/INTERFACE：面试最高频

这是 CMake 面试出现率最高的一题。先给结论表，再用实验证明。

每个目标有两套属性：**构建自己用的**（build specification，如 `INCLUDE_DIRECTORIES`）和**别人用我时需要的**（usage requirements，带 `INTERFACE_` 前缀，如 `INTERFACE_INCLUDE_DIRECTORIES`）。三个关键字决定设置写进哪一套：

| 关键字 | 写进「构建自己」 | 写进「使用接口」 | 一句话 |
|--------|------------------|------------------|--------|
| `PRIVATE` | ✅ | ❌ | 我自己用，不外传 |
| `PUBLIC` | ✅ | ✅ | 我自己用，也传给用我的人 |
| `INTERFACE` | ❌ | ✅ | 我不用，只传给用我的人 |

判断该用哪个，只看一个问题：**这个依赖出现在我的头文件里，还是只出现在我的 .cpp 里？**

- 只在 .cpp 里用（实现细节）→ `PRIVATE`
- 头文件里也暴露（比如函数参数是依赖库的类型）→ `PUBLIC`
- 自己没有源码要编（header-only 库），只有使用者需要 → `INTERFACE`

**demo2：三目标传播实验**（可运行，强烈建议亲手做一遍）

目录结构：

```
demo2/
├── CMakeLists.txt
├── math/
│   ├── CMakeLists.txt
│   ├── include/mathlib.h
│   └── mathlib.cpp
├── core/
│   ├── CMakeLists.txt
│   ├── include/core.h
│   └── core.cpp
└── app/
    ├── CMakeLists.txt
    └── main.cpp
```

`math/include/mathlib.h`：

```cpp
#pragma once
// mathlib 对外头文件：只暴露一个加法函数
int add(int a, int b);
```

`math/mathlib.cpp`：

```cpp
#include "mathlib.h"

int add(int a, int b) { return a + b; }
```

`core/include/core.h`：

```cpp
#pragma once
// 注意：core.h 故意不 include mathlib.h——
// mathlib 只在 core.cpp 内部使用，属于「实现细节」
int square_plus(int x);   // 返回 x*x + 1
```

`core/core.cpp`：

```cpp
#include "core.h"
#include "mathlib.h"   // 能 include 到：mathlib 的 PUBLIC 头文件路径沿链接关系传给了 core

int square_plus(int x) {
    return add(x * x, 1);   // 故意用 add 实现，制造对 mathlib 的真实依赖
}
```

`app/main.cpp`：

```cpp
#include <cstdio>
#include "core.h"      // 只 include core.h，对 mathlib 的存在一无所知

int main() {
    std::printf("square_plus(5) = %d\n", square_plus(5));   // 期望输出 26
    return 0;
}
```

顶层 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.16)
project(demo2 LANGUAGES CXX)
add_subdirectory(math)   # 进入子目录执行各自的 CMakeLists.txt
add_subdirectory(core)
add_subdirectory(app)
```

`math/CMakeLists.txt`：

```cmake
add_library(mathlib STATIC mathlib.cpp)
# PUBLIC：编译 mathlib 自己、以及任何链接 mathlib 的目标，都需要这个头文件路径
target_include_directories(mathlib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
```

`core/CMakeLists.txt`：

```cmake
add_library(core STATIC core.cpp)
target_include_directories(core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
# PRIVATE：mathlib 只在 core.cpp 里用，core.h 没暴露它，所以不外传
target_link_libraries(core PRIVATE mathlib)
```

`app/CMakeLists.txt`：

```cmake
add_executable(app main.cpp)
target_link_libraries(app PRIVATE core)
```

构建运行：

```bash
cmake -S . -B build && cmake --build build
./build/app/app        # square_plus(5) = 26
```

现在做两个观察，把三个关键字彻底吃透：

**观察一：PRIVATE 不传头文件路径。** 在 `app/main.cpp` 顶部加一行 `#include "mathlib.h"`，重新 `cmake --build build`——编译失败，`fatal error: mathlib.h: No such file or directory`。因为 core 对 mathlib 是 PRIVATE 依赖，mathlib 的头文件路径只进了 core 自己的编译命令，没有进 core 的使用接口，app 自然拿不到。把 `core/CMakeLists.txt` 里的 `PRIVATE` 改成 `PUBLIC` 再编——通过了。这就是「实现细节用 PRIVATE、接口暴露用 PUBLIC」的直观证据。

**观察二：PRIVATE 的静态库依赖仍会出现在最终链接行。** 把 main.cpp 里实验用的 `#include "mathlib.h"` 删掉、core 的依赖改回 PRIVATE，然后：

```bash
touch app/main.cpp                              # 强制重编 app
cmake --build build --verbose | grep mathlib    # 链接行里仍有 libmathlib.a
```

为什么？静态库只是 .o 的归档，core 里对 `add` 的符号引用要等**最终链接 app 时**才解决，所以 CMake 必须把 mathlib 补进 app 的链接行（内部用 `$<LINK_ONLY:...>` 包裹，只传链接、不传编译属性）。一句话总结这个易混点：**PRIVATE 挡的是「编译期使用接口」（头文件路径、宏），挡不住静态库「链接期传递」——后者是链接器解决符号的刚需**。

传播规则再补一条链式结论：A 的可传递属性（PUBLIC/INTERFACE 部分）沿 `target_link_libraries` 一级级往上走。B PRIVATE 链接 A，A 的接口属性变成 B 的私有设置；B PUBLIC 链接 A，则继续传给 B 的使用者。demo2 里 mathlib 的 include 路径传到 core 为止，就是这个机制。

## 5. 五种库类型怎么选

`add_library` 一共五种类型，面试常考 STATIC/SHARED 的区别，冷门一点的 MODULE/OBJECT 能答上来是加分项：

| 类型 | 产物 | 本质 | 典型场景 |
|------|------|------|----------|
| `STATIC` | `.a`（Windows `.lib`） | .o 的归档，**归档器 ar 打包，不经过链接器** | 项目内部模块；部署简单自包含 |
| `SHARED` | `.so`（macOS `.dylib`、Windows `.dll`） | 经过链接的共享对象，运行时由动态加载器找到 | 多进程共享一份；插件宿主；热替换修 bug |
| `MODULE` | `.so` | 专供 `dlopen` 的插件，**不能被别的目标链接** | 插件系统（写进 target_link_libraries 会报错） |
| `OBJECT` | 一堆 `.o` | 只编译不归档不链接的「目标文件集合」 | 同一批源码同时进静态库和动态库，避免编两遍 |
| `INTERFACE` | 无产物 | 只有使用接口（头文件路径、宏等） | header-only 库（第 6 节） |

几个高频追问点：

1. **不写类型时默认 STATIC**，但受 `BUILD_SHARED_LIBS` 变量控制：`-DBUILD_SHARED_LIBS=ON` 时所有未写类型的 `add_library` 变 SHARED。库项目的最佳实践就是**不写死类型**，把选择权交给构建者。
2. **静态库的依赖是「记账」不是「打包」**：`target_link_libraries(core PRIVATE mathlib)` 不会把 mathlib 的 .o 塞进 libcore.a，只是记录依赖关系，等最终链接可执行文件时一起补上（demo2 观察二）。这也是静态库链接顺序问题的根源——链接器从左到右解析符号，CMake 会根据依赖图自动排好顺序，手写 `-l` 才需要自己操心。
3. **SHARED 需要位置无关代码**：CMake 给 SHARED/MODULE 目标自动加 `-fPIC`；静态库如果将来要被链进动态库，需要手动 `set_target_properties(util PROPERTIES POSITION_INDEPENDENT_CODE ON)`，否则报 `relocation R_X86_64_32 ... can not be used when making a shared object`。
4. **OBJECT 库的用法**：`add_library(objs OBJECT a.cpp b.cpp)`，消费方用 `$<TARGET_OBJECTS:objs>` 把 .o 直接收进自己的源列表；3.12 起也可以直接 `target_link_libraries(foo PRIVATE objs)`。典型场景：同一批源码既要出 `.a` 又要出 `.so`，用 OBJECT 只编一遍。
5. **Windows 的符号导出**：SHARED 库在 Windows 上默认不导出任何符号，需要 `__declspec(dllexport)` 或 `generate_export_header()`/`CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS`。Linux 默认全导出，想收紧用 `-fvisibility=hidden`（对应属性 `<LANG>_VISIBILITY_PRESET`）。嵌入式/Linux 岗位说到这一层足够。

## 6. Header-only 库与 ALIAS 目标

header-only 库（如 Eigen、spdlog 的头文件模式、很多模板库）没有 .cpp 要编译，它需要的只是「告诉使用者头文件在哪、要开什么宏」。这正是 `INTERFACE` 库的用武之地：

```cmake
# 一个最小 header-only 库
add_library(myheader INTERFACE)                              # 无源码、无产物
target_include_directories(myheader INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}/include)                     # 只设置使用接口
target_compile_features(myheader INTERFACE cxx_std_17)       # 使用者至少要 C++17

# ALIAS：给目标起一个带命名空间的别名
add_library(myproj::myheader ALIAS myheader)

add_executable(app main.cpp)
target_link_libraries(app PRIVATE myproj::myheader)          # 用别名链接，风格与外部包统一
```

两个要点：

1. **INTERFACE 库上只能用 INTERFACE 关键字**：它没有「构建自己」这回事，写 `target_include_directories(myheader PUBLIC ...)` 会直接报错——这是新手常踩的坑，也反过来印证了三个关键字的语义。
2. **ALIAS 的价值是「统一命名 + 提前报错」**：`myproj::myheader` 与外部依赖 `fmt::fmt`、`Threads::Threads` 风格一致，将来这个库从源码内置改成 `find_package` 外部引入，消费方一行都不用改。而且 CMake 看到带 `::` 的名字就认定它必须是目标，**找不到在配置阶段立刻报错**；不带 `::` 的名字找不到会被当成 `-l名字` 甩给链接器，错误拖到链接期才爆出来还更难懂（第 17 节报错表有对照）。

ALIAS 还有一个实用场景：给长名字起短别名、或给 `find_package` 导入的目标补一个项目内统一的名字。注意 ALIAS 目标不能被 install（安装的是原目标）。

## 7. 生成器表达式：一个属性的两副面孔

想一个问题：库在**构建树里被使用**（同工程 add_subdirectory）和**安装后被使用**（find_package），头文件路径一样吗？前者是源码目录下的 `include/`，后者是安装前缀下的 `include/`。一个属性要按场景取不同值，靠的就是**生成器表达式**（generator expression，简称 genex），语法 `$<...>`：

```cmake
target_include_directories(mathlib PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>   # 构建树里使用时取这个
    $<INSTALL_INTERFACE:include>)                            # 安装后使用时取这个（相对安装前缀）
```

- `$<BUILD_INTERFACE:...>`：只在「构建树内消费」时生效，导出安装时会被剔除。
- `$<INSTALL_INTERFACE:...>`：只在「安装后消费」时生效，内容应是**相对安装前缀的路径**——写绝对路径会毁掉包的可重定位性（第 12、18 节）。
- `$<CONFIG:Debug>`：按构建配置取值，多配置生成器（VS/Xcode）下尤其有用：

```cmake
# 只有 Debug 配置才定义 APP_DEBUG 宏
target_compile_definitions(app PRIVATE $<$<CONFIG:Debug>:APP_DEBUG>)
```

底层要点（面试能说出来很加分）：**genex 在 generate 阶段求值，不在 configure 阶段**。所以 `if($<CONFIG:Debug>)` 是错的——configure 时它只是个字符串，if 判断不了；`message()` 打印出来也是原样字符串。它本质是「延迟到生成构建规则时才展开的占位符」，这也是它能感知「构建配置」「消费场景」这些 configure 阶段还不知道的信息的原因。

常用 genex 速查：`$<TARGET_OBJECTS:t>`（OBJECT 库的 .o 列表）、`$<TARGET_FILE:t>`（目标产物完整路径）、`$<COMPILE_LANGUAGE:CXX>`（按语言区分选项）、`$<LINK_ONLY:t>`（只传链接不传编译属性，PRIVATE 静态依赖的内部实现）。

## 8. 构建类型与编译选项

**构建类型（build type）决定优化和调试信息**，单配置生成器（Makefile/Ninja）用 `CMAKE_BUILD_TYPE` 指定：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

| 类型 | GCC/Clang 默认选项 | 用途 |
|------|--------------------|------|
| `Debug` | `-g` | 开发调试：无优化、带调试信息 |
| `Release` | `-O3 -DNDEBUG` | 发布：全优化、关 assert |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | 线上排障首选：有优化也有符号 |
| `MinSizeRel` | `-Os -DNDEBUG` | 嵌入式省 flash：按体积优化 |

三个必知点：

1. **`CMAKE_BUILD_TYPE` 默认为空**：不加任何 `-O` 也不加 `-g`。很多人「Release 性能测试」跑出来数据不对，一查根本没设构建类型。库项目可以在检测到为空时给个默认值并打提示。
2. **多配置生成器**（Visual Studio、Xcode、Ninja Multi-Config）不用 `CMAKE_BUILD_TYPE`，配置在构建时选：`cmake --build build --config Release`。`-DCMAKE_BUILD_TYPE` 对它们无效，这是跨平台脚本的常见坑。
3. **`NDEBUG` 会关掉 `assert`**：Release 下断言全部消失，依赖 assert 做运行时检查的代码要心里有数。

语言标准与警告的两种写法：

```cmake
# 写法一（推荐）：按目标声明「特性需求」，CMake 翻译成对应编译器选项
target_compile_features(app PRIVATE cxx_std_17)     # 至少 C++17，且随接口可传播
target_compile_options(app PRIVATE -Wall -Wextra)   # 警告只加给 app

# 写法二：全局变量，适合在顶层统一整个工程的默认值
set(CMAKE_CXX_STANDARD 17)          # 所有目标 C++17
set(CMAKE_CXX_STANDARD_REQUIRED ON) # 编译器不支持就报错，而不是悄悄降级
set(CMAKE_CXX_EXTENSIONS OFF)       # 用 -std=c++17 而非 -std=gnu++17
```

`target_compile_features` 的妙处是**需求可以传播**：header-only 库声明 `INTERFACE cxx_std_17`，所有使用者自动满足最低标准，不用每个目标重复设置。而 `target_compile_options` 加警告时注意别对 MSVC 写 `-Wall`（它认 `/W4`），跨平台项目用 `if(MSVC)` 分支或 genex 按编译器区分。

## 9. 工程组织：标准多模块骨架

一个中型 C++ 项目的推荐布局（也是面试「你怎么组织工程」的标准答案）：

```
myproj/
├── CMakeLists.txt          # 顶层：project()、全局选项、add_subdirectory
├── cmake/                  # 自定义 Find 模块、Config 模板、工具链文件
├── src/
│   ├── util/               # 每个模块一个目录、一个 CMakeLists、一个目标
│   │   ├── CMakeLists.txt
│   │   ├── include/util/log.h    # 对外头文件放模块自己的 include/ 下
│   │   └── log.cpp
│   └── net/
│       ├── CMakeLists.txt
│       ├── include/net/socket.h
│       └── socket.cpp
├── apps/                   # 可执行文件，一个文件一个目标
│   ├── CMakeLists.txt
│   └── server.cpp
├── tests/                  # 单元测试
└── third_party/            # 内置第三方（或用 FetchContent，见第 11 节）
```

顶层 `CMakeLists.txt` 骨架：

```cmake
cmake_minimum_required(VERSION 3.16)
project(myproj VERSION 1.0.0 LANGUAGES CXX)

# 全局默认值：标准、警告基线、导出编译数据库
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)     # 生成 compile_commands.json（第 16 节）

option(MYPROJ_BUILD_TESTS "构建单元测试" ON)   # 给用户一个开关，缓存进 CMakeCache

add_subdirectory(src/util)
add_subdirectory(src/net)
add_subdirectory(apps)
if(MYPROJ_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
```

模块级 `src/net/CMakeLists.txt`：

```cmake
add_library(net STATIC)                       # 先建目标，源文件用 target_sources 补充
target_sources(net PRIVATE socket.cpp)        # 3.1 起支持；路径相对本目录
target_include_directories(net PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>)
target_link_libraries(net
    PUBLIC  util          # net 的头文件暴露了 util 的类型 → PUBLIC
    PRIVATE Threads::Threads)   # 线程只在实现里用 → PRIVATE（先 find_package，见第 10 节）
add_library(myproj::net ALIAS net)            # 统一命名空间别名
```

组织原则四条（每条都有明确理由）：

1. **一个目录一个目标，目标名全工程唯一**：依赖图清晰，`add_subdirectory` 的顺序只影响变量可见性，不影响构建顺序（构建顺序由依赖图决定）。
2. **源文件显式列出，不用 `file(GLOB)`**：GLOB 在 configure 阶段展开，新增文件不会自动进构建（第 18 节坑 7）。
3. **头文件路径用 BUILD_INTERFACE/INSTALL_INTERFACE 双面写法**：为将来 install/export 铺路（第 7、12 节）。
4. **对外目标一律带 `myproj::` 别名**：内置源码和外部包两种消费方式无缝切换。

补充一个现代演进：3.23 起 `target_sources` 支持 `FILE_SET HEADERS`，把头文件作为结构化集合声明，自动处理 include 路径和安装，新项目可以关注；面试提到它说明你在跟进社区。

## 10. find_package 与导入目标

用别人装好的库，标准入口是 `find_package`。它有两种工作模式，面试常问区别：

| 模式 | 找什么文件 | 谁提供 | 特点 |
|------|-----------|--------|------|
| **Module 模式** | `Find<名>.cmake` | CMake 自带或项目自己写 | 「猜」头文件和库在哪，靠平台经验规则；老库/非 CMake 库常用 |
| **Config 模式** | `<名>Config.cmake` | **上游库安装时自带** | 库自己声明「我装在哪、有哪些导入目标」，信息最准确 |

基本签名 `find_package(<名>)` 先试 Module 模式，找不到再退到 Config 模式；加 `CONFIG` 关键字则只走 Config 模式（报错信息也更明确）。找到之后，现代库会给你**导入目标（IMPORTED target）**——一个带着完整使用接口（头文件路径、宏、链接项）的「现成目标」，直接链接即可。

**demo3：线程库**（可运行，体会导入目标的省心）

`main.cpp`：

```cpp
#include <cstdio>
#include <thread>

int main() {
    // 起一个工作线程打印，主线程 join 等它结束
    std::thread t([] { std::printf("hello from worker\n"); });
    t.join();
    std::printf("hello from main\n");
    return 0;
}
```

`CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.16)
project(demo3 LANGUAGES CXX)

find_package(Threads REQUIRED)                    # CMake 自带 FindThreads 模块（Module 模式）
add_executable(demo3 main.cpp)
target_link_libraries(demo3 PRIVATE Threads::Threads)   # 导入目标：自动带上平台所需的 -pthread 等
```

```bash
cmake -S . -B build && cmake --build build && ./build/demo3
```

为什么不手写 `-lpthread`？因为「线程」在不同平台的正确打开方式不同：多数 Linux 要 `-pthread`（编译和链接都要），有的平台是别的库甚至不需要额外选项。`Threads::Threads` 把这些差异封装掉了——**导入目标的价值就是「平台差异归库作者，使用方一行链接」**。顺带一个冷知识：glibc 2.34 起 pthread 并进了 libc，忘写 `-pthread` 在新系统上可能碰巧能跑，但可移植代码不能赌这个。

常用操作速查：

```cmake
find_package(OpenSSL 3.0 REQUIRED)                 # 带最低版本要求
find_package(Qt6 REQUIRED COMPONENTS Core Widgets) # 指定组件
target_link_libraries(app PRIVATE OpenSSL::SSL Qt6::Core Qt6::Widgets)
```

```bash
# 库装在非标准位置时，告诉 CMake 去哪找（Config 模式最常用）
cmake -S . -B build -DCMAKE_PREFIX_PATH=/opt/mylibs
# 或者直接指定某个包的 Config 目录
cmake -S . -B build -Dfmt_DIR=/opt/fmt/lib/cmake/fmt
```

再强调一次 `::` 的意义：`find_package` 忘了调或没找到，`target_link_libraries(app PRIVATE Foo::Foo)` 会在**配置阶段**报「target not found」，一眼定位；写成 `Foo` 则会被当成 `-lFoo` 拖到链接期才报 `cannot find -lFoo`。另外 `find_package` 成功≠自动链接，老式模块只给变量（如 `OPENSSL_LIBRARIES`）时还得自己 `target_link_libraries`——优先用导入目标，变量是历史包袱。实在只有 pkg-config 信息的库，用 CMake 自带的 `FindPkgConfig` 模块（`pkg_check_modules`）兜底。

## 11. FetchContent：源码级依赖管理

不是所有依赖都预先装在系统里。想把第三方源码直接拉进工程一起编，现代答案是 **FetchContent**（3.11 引入，3.14 起有 `MakeAvailable`）。它和老前辈 ExternalProject 的本质区别一句话：**FetchContent 在 configure 阶段下载并 add_subdirectory，目标当场可用；ExternalProject 在 build 阶段才下载编译，主工程看不到它的目标**。

| 方案 | 依赖何时就位 | 目标能否直接链接 | 适用 |
|------|--------------|------------------|------|
| 系统包 + find_package | 构建前已装好 | ✅（导入目标） | 发行版有的库 |
| git submodule | 手动 clone 后 | ✅（自己 add_subdirectory） | 想完全锁死源码 |
| **FetchContent** | configure 时自动下载 | ✅（当场 add_subdirectory） | 主流推荐 |
| ExternalProject | build 时才下载编译 | ❌（只能按路径引用产物） | 构建体系不同的独立项目 |
| vcpkg / Conan | 包管理器预装 | ✅（走 find_package） | 依赖多、要二进制缓存 |

**demo4：拉取 fmt 格式化库**（可运行，需要网络和 git）

`main.cpp`：

```cpp
#include <fmt/core.h>

int main() {
    // fmt 是 C++20 std::format 的前身与事实标准
    fmt::print("Hello, {}! {} + {} = {}\n", "CMake", 1, 2, 3);
    return 0;
}
```

`CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.16)
project(demo4 LANGUAGES CXX)

include(FetchContent)
FetchContent_Declare(fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG        11.0.2)        # 钉死版本；生产建议写完整 commit 哈希，防止标签被移动
FetchContent_MakeAvailable(fmt)   # configure 阶段：下载 → add_subdirectory，fmt::fmt 目标就绪

add_executable(demo4 main.cpp)
target_link_libraries(demo4 PRIVATE fmt::fmt)
```

```bash
cmake -S . -B build      # 这一步会联网克隆 fmt，首次较慢
cmake --build build && ./build/demo4
# 输出：Hello, CMake! 1 + 2 = 3
```

三个进阶要点（都是官方文档强调的最佳实践）：

1. **先 Declare 全部，再 MakeAvailable**：同名依赖「第一个声明的赢」（first to record, wins）。主工程先声明，就能覆盖子依赖内部对同一个库的声明，避免一个工程里拉出两个版本的同名库。
2. **`GIT_TAG` 用 commit 哈希最稳**：分支名会漂移、标签可能被覆盖，哈希才能保证「拉到的就是审计过的那份」——供应链安全的基本操作。
3. **3.24 起 `FIND_PACKAGE_ARGS` 打通两条路**：`FetchContent_Declare(fmt GIT_REPOSITORY ... GIT_TAG ... FIND_PACKAGE_ARGS)` 让 `MakeAvailable` 先试 `find_package(fmt)`，系统里有就直接用，没有才下载源码。发行版打包者和开发者各取所需。

vcpkg/Conan 值得一提：它们通过工具链文件或 provider 机制接入 `find_package`，你的 CMakeLists 一行不改就能换依赖来源——这正是「消费方只认导入目标」风格的回报。

## 12. install 与 export：让别人用上你的库

你的库写好了，怎么让别人 `find_package(math)` + `target_link_libraries(app PRIVATE myproj::mathlib)` 就能用？需要安装四样东西：**库产物、头文件、导入目标文件、Config/版本文件**。接着 demo2 的 mathlib 演示完整流程。

`math/CMakeLists.txt` 追加（头文件路径需已按第 7 节写成 BUILD_INTERFACE/INSTALL_INTERFACE 双面形式）：

```cmake
include(CMakePackageConfigHelpers)   # 提供版本文件生成函数

# 1) 安装库产物，并把 mathlib 登记进名为 mathTargets 的「导出集」
install(TARGETS mathlib EXPORT mathTargets
        ARCHIVE DESTINATION lib          # 静态库去 lib/
        LIBRARY DESTINATION lib          # 动态库去 lib/
        RUNTIME DESTINATION bin          # Windows DLL 去 bin/
        INCLUDES DESTINATION include)    # 给导入目标自动补上 <前缀>/include 头文件路径

# 2) 安装头文件
install(DIRECTORY include/ DESTINATION include)

# 3) 生成并安装「导入目标文件」：里面是 myproj::mathlib 的完整定义（可重定位）
install(EXPORT mathTargets
        FILE mathTargets.cmake
        NAMESPACE myproj::
        DESTINATION lib/cmake/math)

# 4) 生成版本文件 + 安装 Config 文件
write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/mathConfigVersion.cmake
    VERSION 1.0.0
    COMPATIBILITY SameMajorVersion)      # 同主版本视为兼容
install(FILES
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/mathConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/mathConfigVersion.cmake
    DESTINATION lib/cmake/math)
```

`math/cmake/mathConfig.cmake`（手写，可以只有两行）：

```cmake
include(CMakeFindDependencyMacro)
# 若 mathlib 有 PUBLIC 依赖，要在这里 find_dependency(xxx)，
# 否则下游链接时会缺符号——这是 Config 文件最常见的漏项
include("${CMAKE_CURRENT_LIST_DIR}/mathTargets.cmake")
```

安装与消费：

```bash
# 提供方：安装到临时前缀演示
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/tmp/stage
cmake --build build
cmake --install build

# 消费方：在自己的 CMakeLists 里 find_package(math REQUIRED CONFIG)，然后
cmake -S . -B build -DCMAKE_PREFIX_PATH=/tmp/stage
```

原理拆解：

1. `install(EXPORT)` 生成的 `mathTargets.cmake` 定义的是 **IMPORTED 目标**，所有路径都相对文件自身位置计算——**可重定位**，整个安装目录拷到别的机器、别的路径照样能用。前提是接口里没有绝对路径（所以第 7 节强调 `$<INSTALL_INTERFACE:include>` 写相对路径）。
2. `find_package(math CONFIG)` 的搜索逻辑：在若干前缀下找 `lib/cmake/math*/` 里的 `mathConfig.cmake`，找到即加载；旁边的 `mathConfigVersion.cmake` 负责回答「版本兼容吗」。`CMAKE_PREFIX_PATH` 就是往搜索前缀列表里加项。
3. `NAMESPACE myproj::` 让下游链接的名字带 `::`，享受「配置期报错」待遇（第 6 节）。
4. 版本兼容策略常用三种：`SameMajorVersion`（同主版本兼容）、`AnyNewerVersion`（更新即兼容）、`ExactVersion`（精确匹配）。

这套流程就是开源 C++ 库「装完即可 find_package」的全部秘密。面试被问「怎么让你的库被别人方便地使用」，按「四样东西 + 可重定位 + find_dependency」答就是满分结构。

## 13. 交叉编译与工具链文件

嵌入式岗位必考。交叉编译 = 在 A 平台（host，比如 x86 Ubuntu）上编出 B 平台（target，比如 ARM 板子）能跑的程序。CMake 的做法：**把「用什么编译器、目标是什么系统、去哪找库」集中写进一个工具链文件（toolchain file），首次配置时用 `-DCMAKE_TOOLCHAIN_FILE` 传入**。

**demo5：给 ARM Linux 交叉编译 demo1**

先装交叉工具链（Ubuntu/Debian）：

```bash
sudo apt install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
```

`arm-linux.cmake`（放哪都行，配置时给路径）：

```cmake
set(CMAKE_SYSTEM_NAME Linux)        # 目标系统：一旦设置，CMAKE_CROSSCOMPILING 自动为 TRUE
set(CMAKE_SYSTEM_PROCESSOR arm)     # 目标架构

set(CMAKE_C_COMPILER   arm-linux-gnueabihf-gcc)   # 交叉编译器（名字或全路径）
set(CMAKE_CXX_COMPILER arm-linux-gnueabihf-g++)

# find_* 命令的搜索策略：工具找 host 的，库/头文件/包只找 target 的
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)   # 构建期要运行的工具只能在 host 找
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)    # 链接的库必须是 target 版
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)    # 头文件必须是 target 版
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)    # find_package 同理
```

用 demo1 的源码验证：

```bash
cmake -S . -B build-arm -DCMAKE_TOOLCHAIN_FILE=$PWD/arm-linux.cmake   # 用绝对路径最稳：相对路径的解析基准有版本差异
cmake --build build-arm
file build-arm/demo1     # ELF 32-bit LSB ... ARM —— 确认编出来的是 ARM 程序
```

想在 x86 上试运行，可以装 `qemu-user` 后 `qemu-arm -L /usr/arm-linux-gnueabihf ./build-arm/demo1`（-L 指定 ARM 的动态库根）。

四个关键理解：

1. **`CMAKE_FIND_ROOT_PATH_MODE_*` 为什么这么设**：构建过程中既要「运行工具」（比如代码生成器，必须是 host 的 x86 程序），又要「链接库」（必须是 target 的 ARM 版）。四个开关把两类搜索分开——PROGRAM 设 NEVER（绝不搜 target 根），其余设 ONLY（绝不搜 host 根）。不设的话 `find_library` 可能摸到 host 的 x86 库，链接时报 `incompatible` 或运行时才炸，这是交叉编译最经典的坑。
2. **有 sysroot 时加两行**：`set(CMAKE_SYSROOT /path/to/rootfs)` 告诉编译器目标系统的完整根文件系统在哪（头文件+库都在里面）；`set(CMAKE_STAGING_PREFIX ...)` 指定「装到 host 的哪个目录暂存」，而 `CMAKE_INSTALL_PREFIX` 始终表示「将来在 target 上的运行路径」，两者分工不同。
3. **工具链文件只在首次配置生效**：编译器信息会进缓存，第二次配置再换工具链文件不会覆盖。换工具链 = 新开构建目录（第 18 节坑 8）。工具链文件里也别用 `CMAKE_SOURCE_DIR`（try_compile 时值会变），要用 `CMAKE_CURRENT_LIST_DIR`。
4. **Clang 天生是交叉编译器**：不用装一整套交叉 GCC，设 `CMAKE_C_COMPILER clang` + `CMAKE_C_COMPILER_TARGET arm-linux-gnueabihf`（目标三元组）即可，配合目标 sysroot 使用。Android NDK、iOS 等平台 CMake 有内置支持，本质都是官方帮你写好了工具链文件。

## 14. 嵌入式裸机场景

上一节是「ARM + Linux」，单片机岗位更常见的是**裸机/RTOS**：没有操作系统，用 `arm-none-eabi-gcc` 这类工具链。工具链文件多一个关键设置：

```cmake
set(CMAKE_SYSTEM_NAME Generic)      # 没有操作系统：Generic
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_C_COMPILER   arm-none-eabi-gcc)
set(CMAKE_CXX_COMPILER arm-none-eabi-g++)

# 关键一行：编译器探测时只编静态库，不尝试链接可执行文件
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
```

为什么必须这行？CMake 配置阶段会写一个最小测试程序**编译并链接成可执行文件**来验证编译器可用（第 15 节）。裸机环境没有启动文件（crt0）、没有系统调用实现，链接可执行文件必然失败，CMake 会误判「编译器坏了」直接终止。把探测目标改成静态库就绕开了链接环节——**这是嵌入式 CMake 面试的招牌考点**，能讲出「try_compile 探测机制」这一层原理的候选人非常少。

配套常识：裸机项目的 CPU 选项（`-mcpu=cortex-m4 -mthumb` 等）通过 `target_compile_options`/`target_link_options` 或 `add_compile_options` 加；链接脚本用 `-T` 传入（`target_link_options(app PRIVATE -T${CMAKE_SOURCE_DIR}/link.ld)`）；产物常用 `objcopy` 转成 `.bin`/`.hex` 烧录（用 `add_custom_command(TARGET ... POST_BUILD ...)` 挂在构建后自动执行）。这些命令照抄即可在你自己的工程里用。

## 15. 底层原理：三个阶段各发生了什么

把「configure → generate → build」拆开看，很多玄学问题就有了答案：

```
CMakeLists.txt ──configure──▶ CMakeCache.txt + 内存中的目标/属性模型
                ──generate──▶ build.ninja 或 Makefile（真正的构建规则）
                ──build─────▶ ninja/make 执行规则 ──▶ .o / .a / .so / 可执行文件
```

1. **configure 阶段**：CMake 解释执行你的 CMakeLists.txt（它是一门脚本语言），期间做编译器探测——写一个最小测试工程调 `try_compile` 真编一次，确定编译器 ID、版本、默认选项，结果全部写进 `CMakeCache.txt`。`find_package`、`option`、`FetchContent` 下载也都发生在这个阶段。
2. **generate 阶段**：把目标模型翻译成具体构建系统的规则文件，**生成器表达式在这里求值**。产物是 `build/` 下的 Makefile 或 build.ninja。
3. **build 阶段**：make/ninja 只认规则文件，做时间戳/依赖比对后执行编译命令，**完全不知道 CMake 的存在**。增量构建的快慢由这一层决定——Ninja 的依赖解析比 Make 快得多，大项目建议 `-G Ninja`。

由此推出四个实用结论：

- **改了 CMakeLists.txt 直接 `cmake --build` 也行**：生成的构建系统里内置一条「CMakeLists 变了就重跑 cmake」的规则，会自动重新配置。但改工具链、改编译器不在此列（缓存已固化）。
- **`-D` 设置的缓存变量会一直粘着**：`CMakeCache.txt` 不删，值就在。想彻底重来：删构建目录。想看当前值：`cmake -B build -LA` 列出全部缓存变量。
- **`target_link_libraries` 同时决定构建顺序和链接顺序**：它是依赖图的边，ninja 据此先编库再链可执行文件，链接行上的库顺序也由图推出（静态库符号从左到右解析，顺序错了会 undefined reference）。
- **configure 阶段的探测有成本**：`try_compile`、`find_package`、FetchContent 都不便宜，这也是「配置一次、增量构建多次」工作流的意义。

## 16. 测试与工程工具链

CMake 生态自带的工程配套，面试聊「工程化」时按这张清单说：

**单元测试（CTest）**：

```cmake
enable_testing()                      # 顶层开启测试支持
add_test(NAME run_app COMMAND app)    # 注册一个测试：运行 app，退出码 0 即通过
```

```bash
ctest --test-dir build --output-on-failure   # 3.20+ 写法；老版本 cd build && ctest
```

配合 GoogleTest 有 `gtest_discover_tests()` 自动把每个 TEST 注册成 CTest 用例（FetchContent 拉 gtest 是标准组合）。

**编译数据库（clangd/clang-tidy 的口粮）**：

```bash
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
# 生成 build/compile_commands.json：每个源文件的完整编译命令
ln -s build/compile_commands.json .    # 软链到根目录，clangd 就能精准补全/跳转
```

注意只有 Makefile/Ninja 生成器支持导出；这正是 8.3 里 clang-tidy、以及日常 IDE 精准补全的数据来源。

**编译加速三件套**：

```bash
cmake -S . -B build -DCMAKE_CXX_COMPILER_LAUNCHER=ccache   # 编译缓存，重编秒级
cmake -S . -B build -DCMAKE_UNITY_BUILD=ON                 # 合并源文件减少编译单元（3.16+）
```

```cmake
target_precompile_headers(app PRIVATE <vector> <string>)   # 预编译头（3.16+）
```

**CMakePresets.json（3.19+）**：把「构建目录 + 生成器 + 构建类型 + 缓存变量」打包成命名预设（工具链字段 3.21 起支持），团队统一 `cmake --preset dev` 一条命令配置，告别口口相传的长命令行。CI 与本地用同一份预设，可复现性直接拉满。

**Sanitizer 接入**（呼应 8.3）：

```cmake
# 给目标加地址/未定义行为消毒器，编译链接都要加
target_compile_options(app PRIVATE -fsanitize=address,undefined -fno-omit-frame-pointer)
target_link_options(app PRIVATE -fsanitize=address,undefined)
```

## 17. 常见报错速查表

| 报错/现象 | 根因 | 处理 |
|-----------|------|------|
| `No CMAKE_CXX_COMPILER could be found` | 没装编译器或工具链路径错 | 装 build-essential；交叉编译检查工具链文件里的编译器路径 |
| `Compatibility with CMake < 3.5 has been removed` | 老项目 min 版本太老，CMake 4.x 拒绝兼容 | 调高 `cmake_minimum_required`，或暂用 3.x 版本 CMake |
| `target ... links to target "Foo::Foo" but the target was not found` | find_package 没调/没找到 | 先 `find_package(Foo REQUIRED)`；`::` 让错误在配置期暴露，这是好事 |
| `cannot find -lFoo` | 链接了不存在的**不带 :: 的名字**，被当成 `-lFoo` | 检查目标拼写；统一用带 `::` 的导入/别名目标 |
| `undefined reference to pthread_create` | 没链线程库 | `find_package(Threads)` + `Threads::Threads`（demo3） |
| `relocation ... can not be used when making a shared object` | 静态库没开 PIC 却被链进 .so | 该静态库 `POSITION_INDEPENDENT_CODE ON` |
| 换了编译器/工具链，行为诡异或直接报错 | 旧缓存固化了编译器信息 | 新开构建目录重新配置，别复用旧 build/ |
| install 后下游 `find_package` 找不到 | 安装前缀不在搜索路径 | 下游传 `-DCMAKE_PREFIX_PATH=<前缀>` 或 `-D<名>_DIR=<Config目录>` |
| 新增 .cpp 没被编译 | `file(GLOB)` 是 configure 期快照 | 显式列源文件；或重跑 configure |
| 交叉编译链接报库 `incompatible` | find_library 摸到了 host 的库 | 工具链文件设好 `CMAKE_FIND_ROOT_PATH_MODE_*`（demo5） |

## 18. 踩坑合集

1. **in-source 构建**：源码目录 `cmake .` 一时爽，`CMakeCache.txt`/`CMakeFiles/` 混进源码，之后想 out-of-source 都得先打扫。永远 `-S . -B build`。
2. **构建类型为空**：不设 `CMAKE_BUILD_TYPE` 就没有 `-O` 也没有 `-g`，性能测试和调试全都不对劲。单配置生成器务必显式设置。
3. **全局改 `CMAKE_CXX_FLAGS`**：字符串拼接容易覆盖别人的设置，还污染所有目标（含第三方）。警告和选项用 `target_compile_options` 按目标加。
4. **PUBLIC 一把梭**：所有依赖都 PUBLIC，头文件路径和宏传遍全工程，改一个底层头文件全量重编，依赖图变成蜘蛛网。默认 PRIVATE，接口真暴露了才升 PUBLIC——demo2 的判断标准。
5. **同一目标混用两种签名**：`target_link_libraries(app foo)`（plain）和 `target_link_libraries(app PRIVATE bar)`（keyword）混用直接报错。全工程统一 keyword 签名。
6. **find_package 成功≠已链接**：老式模块只给变量，不 `target_link_libraries` 照样 undefined reference。优先导入目标。
7. **`file(GLOB)` 收源文件**：新增文件不触发重新配置，「我明明加了文件怎么没编」。显式列出；3.12+ 的 `CONFIGURE_DEPENDS` 能自动重查但有构建期开销，官方也不推荐依赖它。
8. **换编译器/工具链不换构建目录**：缓存里固化着旧编译器，轻则不生效重则报错。工具链变更 = 新构建目录，没有例外。
9. **工具链文件传晚了**：工具链在 `project()` 探测编译器时就要用，第二次配置才 `-DCMAKE_TOOLCHAIN_FILE` 已经晚了。首次配置就传。
10. **交叉编译摸到 host 库**：`CMAKE_FIND_ROOT_PATH_MODE_*` 不设，find_library 找到 x86 库，链接或运行才炸。四个开关照 demo5 抄。
11. **安装接口写绝对路径**：`$<INSTALL_INTERFACE:/home/xxx/include>` 让包彻底不可重定位，换台机器就找不到头文件。INSTALL_INTERFACE 里只写相对前缀的路径。
12. **header-only 库用 STATIC/PUBLIC**：没有源文件的 `add_library(foo STATIC)` 报错；INTERFACE 库上写 PUBLIC 也报错。header-only 就老老实实 `INTERFACE` + `INTERFACE` 关键字（第 6 节）。

## 19. 面试真题

**Q1：CMake 和 make 是什么关系？**
CMake 是构建系统生成器，读 CMakeLists.txt 里的高层目标描述，生成具体平台的构建规则（Makefile/Ninja/VS 工程）；make/ninja 才是执行者，按规则做增量编译。所以完整链路是 CMake 描述生成 → make/ninja 执行 → gcc/clang 编译，三层各司其职。跨平台能力来自「描述一份、规则各平台各生成一套」。

**Q2：PRIVATE、PUBLIC、INTERFACE 的区别？**
它们决定设置写进目标的哪套属性：PRIVATE 只进「构建自己」，PUBLIC 两套都进，INTERFACE 只进「使用接口」，接口属性沿 target_link_libraries 传播给使用者。判断标准是依赖出现在头文件还是实现里：只在 .cpp 用 PRIVATE，头文件暴露了用 PUBLIC，header-only 库用 INTERFACE。补充亮点：PRIVATE 的静态库依赖仍会出现在最终链接行（LINK_ONLY），挡的是编译期接口不是链接期传递。

**Q3：为什么现代 CMake 强调 target_* 命令而不是全局命令？**
全局命令（include_directories/link_libraries）污染范围内所有目标，依赖关系不可见，项目大了没人说得清谁需要什么。target_* 把设置变成挂在目标上的属性，跟着目标走、随链接关系精确传播，每个目标的依赖一目了然。这也是导入目标、install/export 能工作的基础——接口信息必须长在目标上才能被导出。

**Q4：STATIC 和 SHARED 库的区别？CMake 怎么处理静态库的依赖？**
STATIC 是 .o 的归档，由 ar 打包不经过链接器，使用时符号拷进最终产物、运行时不需要它；SHARED 是链接过的共享对象，运行时由动态加载器加载，多进程共享一份。静态库的 target_link_libraries 只是记账：依赖不打包进 .a，而是记录下来等最终链接可执行文件时补进链接行。不写类型时默认 STATIC，可用 BUILD_SHARED_LIBS 统一切换。

**Q5：INTERFACE 库是什么？ALIAS 有什么用？**
INTERFACE 库没有产物，只携带使用接口（头文件路径、宏、标准要求），是 header-only 库的标准建模方式，其上只能用 INTERFACE 关键字。ALIAS 给目标起带命名空间的别名（myproj::net），统一内置库与外部包的命名风格，源码内置和 find_package 两种消费方式可无缝切换。带 :: 的名字找不到会在配置期立刻报错，比拖到链接期的 cannot find -l 友好得多。

**Q6：find_package 的两种模式？导入目标是什么？**
Module 模式找 Find<名>.cmake，靠经验规则猜库的位置，适合非 CMake 构建的老库；Config 模式找上游安装时自带的 <名>Config.cmake，信息最准确，是现代库的主流。导入目标（IMPORTED target）是 find_package 给出的现成目标，携带完整的头文件路径、宏、链接项，一行 target_link_libraries 全搞定。带 :: 的导入目标名让「没找到包」在配置期就报错。

**Q7：FetchContent 和 ExternalProject 的区别？**
FetchContent 在 configure 阶段下载源码并 add_subdirectory，目标当场可用可直接链接；ExternalProject 在 build 阶段才下载编译，主工程看不到它的目标，只能按路径引用产物。FetchContent 同名依赖「先声明者赢」，主工程可统一版本；GIT_TAG 建议钉 commit 哈希防漂移。3.24 起 FIND_PACKAGE_ARGS 还能先试系统包、没有再拉源码。

**Q8：交叉编译的工具链文件要写什么？为什么 PROGRAM 设 NEVER？**
核心是 CMAKE_SYSTEM_NAME/PROCESSOR 声明目标平台、CMAKE_C/CXX_COMPILER 指定交叉编译器，有 sysroot 再加 CMAKE_SYSROOT。四个 FIND_ROOT_PATH_MODE 开关划分搜索边界：构建期要运行的工具必须是 host 版所以 PROGRAM 设 NEVER，库/头文件/包必须是 target 版所以设 ONLY。不设的话 find_library 可能摸到 host 的 x86 库，这是交叉编译最经典的坑。

**Q9：裸机交叉编译为什么要设 CMAKE_TRY_COMPILE_TARGET_TYPE=STATIC_LIBRARY？**
CMake 配置阶段用 try_compile 真编一个最小可执行文件来验证编译器，裸机环境没有启动文件和系统调用实现，链接必然失败，CMake 会误判编译器不可用。改成 STATIC_LIBRARY 后探测只编译归档不链接，绕开了这个死结。这题考的是对 configure 阶段探测机制的理解，能答到 try_compile 这层基本就是加分项。

**Q10：BUILD_INTERFACE 和 INSTALL_INTERFACE 两个生成器表达式干什么用？**
同一个库在构建树内被使用和安装后被使用，头文件路径不同：前者在源码目录，后者在安装前缀下。两个 genex 让一条 target_include_directories 按消费场景取值，导出安装时各自只保留相关的部分。INSTALL_INTERFACE 里必须写相对路径，否则包不可重定位。genex 在 generate 阶段求值，不能拿进 if() 判断。

**Q11：CMAKE_BUILD_TYPE 为空会怎样？Release 和 RelWithDebInfo 怎么选？**
单配置生成器下为空就是不加任何优化和调试选项，既不是 Debug 也不是 Release，性能测试数据会失真。Release 是 -O3 -DNDEBUG，RelWithDebInfo 是 -O2 -g -DNDEBUG，线上服务后者是排障首选——有优化也有符号。多配置生成器（VS/Xcode）不看这个变量，用 --config 在构建时选。

**Q12：compile_commands.json 是什么？怎么生成？**
它是编译数据库，记录每个源文件的完整编译命令（含 -I/-D/-std），clangd、clang-tidy 等工具靠它精准解析代码。用 -DCMAKE_EXPORT_COMPILE_COMMANDS=ON 生成在构建目录，Makefile/Ninja 生成器支持。IDE 补全不准、静态分析报假错，先查它是不是过期了。

**Q13：怎么让你写的库被别人 find_package 到？**
安装四样东西：库产物（install TARGETS）、头文件、install(EXPORT) 生成的导入目标文件（带 NAMESPACE）、Config 文件加版本文件。Config 文件里 include 导入目标文件，PUBLIC 依赖用 find_dependency 补齐；版本文件用 write_basic_package_version_file 生成。接口路径全部用 INSTALL_INTERFACE 相对写法保证可重定位，下游加 CMAKE_PREFIX_PATH 即可找到。

## 20. 参考资料

本章知识点覆盖对照了以下公开资料，正文与全部示例代码为作者原创重写，未复制原文段落：

1. CMake 官方手册：cmake-buildsystem(7)（目标、属性与使用接口）—— https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html
2. CMake 官方手册：cmake-packages(7)（find_package 两种模式与 install/export）—— https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html
3. CMake 官方模块文档：FetchContent —— https://cmake.org/cmake/help/latest/module/FetchContent.html
4. CMake 官方手册：cmake-toolchains(7)（交叉编译与工具链文件）—— https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html
5. 牛津大学 OxRSE 课程：Modern CMake — Targets and libraries —— https://train.rse.ox.ac.uk/material/HPCu/technology_and_tooling/cmake/05_targets_and_libraries

延伸阅读：CMake 官方 Using Dependencies Guide、cmake-generator-expressions(7) 手册、《Professional CMake: A Practical Guide》（Craig Scott）。

## 上一节 | 下一节

- 上一节：[8.3 调试与性能分析](../03-debugging-profiling/README.md)
- 下一节：[8.5 内存池与高性能组件设计](../05-memory-pool/README.md)（编写中，每日自动更新）

> 我是青松与桑叶。CMake 的分水岭不是背命令，而是换脑子——从「全局变量一锅炖」换成「目标带着属性走」，PRIVATE/PUBLIC/INTERFACE、导入目标、install/export 就全是同一个思想的推论。把 demo2 的传播实验亲手做一遍，这一章就真正长在你身上了。欢迎给仓库点个 Star，也欢迎提 Issue 交流。我们下一节见。
