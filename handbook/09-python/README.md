# Python 面试题精讲 · 高频核心 11 题

> 每题结构：**场景还原 → 三句话版本 → 展开讲 → 高频追问**，按面试节奏组织，可直接当答题脚本用。
> 本篇为「语言扩展包」：考点筛选与知识组织参考了 interview_python 等开源项目（来源见文末），正文与示例为本仓库原创重写。示例基于 Python 3。

## 本篇目录

1. 函数参数传递：可变与不可变
2. is 与 ==
3. 浅拷贝与深拷贝
4. 迭代器与生成器
5. 闭包与装饰器
6. 类变量与实例变量
7. 实例方法、classmethod 与 staticmethod
8. GIL：多线程为什么"不提速"
9. 垃圾回收：引用计数 + 标记清除 + 分代
10. 作用域 LEGB
11. 单下划线与双下划线

---

### 1. 函数参数传递：可变与不可变

**场景还原**：Python 面试第一题常客。面试官给两段代码：函数里 `a = 2` 外面不变，函数里 `a.append(1)` 外面却变了——"Python 到底是值传递还是引用传递？"答"值传递"或"引用传递"都会被追问到墙角。

#### 三句话版本

- 标准答案是**传对象引用**（call by object reference）：变量是贴在对象上的标签，传参复制的是"标签"，不是对象本身。
- 函数内**重新赋值**只是让局部标签贴到别的对象上，外面不受影响；函数内**原地修改**可变对象，外面看得见。
- 分水岭是对象的可变性：int/str/tuple 不可变，list/dict/set 可变。

#### 展开讲

```python
def rebind(a):
    a = 2            # 让局部名字 a 指向新对象 2，与外界无关

def mutate(a):
    a.append(1)      # 沿着引用找到同一个列表对象，原地修改

x = 1
rebind(x)
print(x)             # 1：int 不可变，函数里只能换指向

lst = []
mutate(lst)
print(lst)           # [1]：list 可变，函数内外是同一个对象
```

用 `id()` 可以看清全过程：`rebind` 里赋值前后 `id(a)` 变了（换了对象）；`mutate` 里 `id(a)` 始终不变（同一个对象）。**类型属于对象，不属于变量**——这是和 C/C++ 最大的思维差异（C 的变量是有类型的一块内存，见 [1.1 指针与引用](../../docs/01-c-basics/pointer/README.md)）。

**最经典的连环坑：可变默认参数**：

```python
def bad(item, box=[]):       # 默认值在函数定义时创建，只创建一次！
    box.append(item)
    return box

print(bad(1))                # [1]
print(bad(2))                # [1, 2] —— 不是 [2]，两次调用共享同一个列表

def good(item, box=None):    # 正确姿势：默认 None，函数体内新建
    if box is None:
        box = []
    box.append(item)
    return box
```

#### 高频追问

**Q：怎么在函数里"改掉"外面的不可变变量？**
要么 return 新值让调用方重新赋值，要么把值装进可变容器（list/dict）传进去，要么用 global/nonlocal 声明（不推荐滥用）。

**Q：tuple 一定不可变吗？**
tuple 自身的引用序列不可变，但如果元素是可变对象（如 `t = ([], 1)`），`t[0].append(1)` 完全合法——"不可变"指引用不可换，不递归冻结内容。

**Q：`a += b` 对 list 和 tuple 行为一样吗？**
不一样。list 的 `+=` 走 `__iadd__` 原地扩展（等价 extend，id 不变）；tuple 没有 `__iadd__`，`+=` 退化为新建对象再赋值（id 变）。

---

### 2. is 与 ==

**场景还原**：一行题：`a = [1, 2]; b = [1, 2]`，问 `a == b` 和 `a is b`。答对之后追问"为什么 `x = 256; y = 256; x is y` 是 True，换成 257 就 False？"——考的是身份与相等、以及小整数缓存。

#### 三句话版本

- `==` 比**值**（调用 `__eq__`），`is` 比**身份**（是不是同一个对象，等价于比较 id）。
- 判断 None 永远用 `is None`：None 是全局单例，比身份既快又不会被自定义 `__eq__` 干扰。
- CPython 缓存了 **-5～256** 的小整数与部分字符串（驻留机制），这个区间内 is 可能"碰巧"为 True，但那是实现细节，不能依赖。

#### 展开讲

```python
a = [1, 2]
b = [1, 2]
print(a == b)    # True：内容相同
print(a is b)    # False：两个独立对象

x = 256; y = 256
print(x is y)    # True：小整数缓存，两个名字贴同一个对象
x = 257; y = 257
print(x is y)    # 交互式逐行输入时 False（同一行/同一编译单元可能被常量折叠成 True）
```

注意 257 的例子在**同一个代码块**里可能因为编译期常量折叠而 is 为 True——所以"is 对小整数以外必为 False"也是错的。结论只有一个：**is 只用于 None/单例判断，值比较一律 ==**。这与 Java 篇第 2 题的 Integer 缓存（-128～127）是同一类坑，两门语言都拿缓存区间设陷阱。

#### 高频追问

**Q：`__eq__` 重写后 is 会受影响吗？**
不会。is 不走任何用户代码，直接比对象身份；这也是 `is None` 比 `== None` 安全的原因——后者可能被恶意/奇葩的 `__eq__` 劫持。

**Q：id() 返回的是什么？**
CPython 里就是对象内存地址；标准只保证"生命周期内唯一且不变"。两个对象生命周期不重叠时 id 可能复用，先 `id(a) == id(b)` 再下结论要小心。

---

### 3. 浅拷贝与深拷贝

**场景还原**：给出 `a = [1, 2, [3, 4]]`，让手写 b 的四种"复制"：赋值、切片、copy、deepcopy，然后改 `a[2].append(5)`，问哪些 b 跟着变。这题能一次说全的人不多。

#### 三句话版本

- `b = a` 不是拷贝，是**多贴一个标签**，完全同一个对象。
- 浅拷贝（`a[:]`、`list(a)`、`copy.copy`）：新建外壳，**内部元素仍是共享引用**——改嵌套的可变元素，两边都变。
- 深拷贝（`copy.deepcopy`）：递归复制整棵对象图，彻底分家；能正确处理循环引用（备忘录字典）。

#### 展开讲

```python
import copy

a = [1, 2, [3, 4]]
b = a                    # 别名：同一个对象
c = a[:]                 # 浅拷贝：新列表，但 c[2] 与 a[2] 是同一个内层列表
d = copy.copy(a)         # 浅拷贝：同上
e = copy.deepcopy(a)     # 深拷贝：连内层列表也复制一份

a[2].append(5)           # 原地修改内层列表
print(b)                 # [1, 2, [3, 4, 5]]  别名，必然跟着变
print(c)                 # [1, 2, [3, 4, 5]]  浅拷贝共享内层
print(e)                 # [1, 2, [3, 4]]     深拷贝完全独立

a.append(9)              # 修改外层结构
print(c)                 # [1, 2, [3, 4, 5]]  浅拷贝的外壳是独立的，不受影响
```

记忆口诀：**浅拷贝只保一层，深拷贝管到底**。对不可变元素（int/str），浅拷贝共享也无所谓——反正改不了；坑全部出在嵌套可变对象上。

#### 高频追问

**Q：deepcopy 遇到循环引用会死循环吗？**
不会。deepcopy 内部用 memo 字典记录"已复制对象 → 新对象"，再次遇到直接复用，既防死循环也保持引用拓扑。

**Q：不可变对象 deepcopy 一定新建吗？**
不一定。对不可变且无嵌套可变内容的对象，deepcopy 可能直接返回原对象（没必要复制）；`copy.deepcopy((1, 2))` 通常返回同一个 tuple。

**Q：怎么自定义类的拷贝行为？**
实现 `__copy__` / `__deepcopy__(self, memo)` 钩子；有文件句柄、锁这类不可复制资源时必须自定义，否则 deepcopy 直接抛错。

---

### 4. 迭代器与生成器

**场景还原**：Python 特色题。"生成器和普通函数差在哪？yield 干了什么？把列表推导的 [] 换成 () 会怎样？"——数据处理岗位几乎必问，因为它是 Python 省内存的核心手段。

#### 三句话版本

- 可迭代对象（iterable）实现 `__iter__`；迭代器（iterator）实现 `__next__`，惰性逐个吐值，吐完抛 StopIteration。
- 生成器是**带 yield 的函数**：调用不执行，返回生成器对象；每次 next 执行到下一个 yield 处**暂停并保留现场**（局部变量、执行位置都在）。
- `[x*x for x in range(10)]` 是列表（立即算完、占内存），`(x*x for x in range(10))` 是生成器表达式（惰性、几乎不占内存）。

#### 展开讲

```python
def countdown(n):
    print("开始")
    while n > 0:
        yield n          # 暂停点：把 n 交出去，函数冻结在这一行
        n -= 1
    print("结束")

g = countdown(3)         # 此刻什么都不打印！只是创建了生成器
print(next(g))           # 打印"开始"，然后 3
print(next(g))           # 从上次 yield 处恢复，2
for x in g:              # for 自动处理 StopIteration
    print(x)             # 1，然后打印"结束"
```

**为什么省内存**：处理一亿行日志，列表推导要先把一亿个对象全造出来；生成器一次只在内存里持有一行。管道式写法 `sum(len(line) for line in open("big.log"))` 全程 O(1) 额外内存。

**生成器还是一次性的**：遍历完就耗尽，再遍历得到空。需要反复遍历就用列表，或每次重新调用生成器函数。

#### 高频追问

**Q：yield from 是干嘛的？**
把迭代委托给子生成器，等价于 `for x in sub: yield x` 但更高效，且是协程时代传递 send/throw 的通道；3.3 引入。

**Q：生成器和协程什么关系？**
生成器的"暂停/恢复"能力加上 send() 传值，就是早期 Python 协程的底座；async/await（3.5+）的原生协程在语法上独立了，但事件循环驱动的仍是"可暂停的执行体"这一思想。

**Q：iter() 和 next() 内建函数怎么用？**
`it = iter(iterable)` 拿迭代器，`next(it, default)` 取值可带默认值避免 StopIteration。for 循环本质就是这两步加异常捕获。

---

### 5. 闭包与装饰器

**场景还原**：手写题高频区。"写一个统计函数耗时的装饰器"，写完追问："functools.wraps 不加会怎样？带参数的装饰器为什么是三层函数？"

#### 三句话版本

- 闭包 = 内层函数 + 它捕获的外层作用域变量；外层函数返回后，这些变量依然活着。
- 装饰器是**接收函数、返回新函数**的高阶函数，`@deco` 只是 `f = deco(f)` 的语法糖，本质是 AOP：不改业务代码，织入日志/计时/鉴权。
- 标准写法三件套：`*args, **kwargs` 透传参数、`@functools.wraps(func)` 保留元信息、返回值记得 return。

#### 展开讲

```python
import time
import functools

def timing(func):
    @functools.wraps(func)               # 把原函数的 __name__/__doc__ 复制给 wrapper
    def wrapper(*args, **kwargs):        # 透传任意参数
        start = time.perf_counter()      # 计时起点
        result = func(*args, **kwargs)   # 调用原函数，拿到返回值
        cost = time.perf_counter() - start
        print(f"{func.__name__} 耗时 {cost:.6f}s")
        return result                    # 忘了 return，被装饰函数就"吞返回值"了
    return wrapper

@timing                                  # 等价于 work = timing(work)
def work(n):
    time.sleep(n)
    return n * 2

print(work(0.1))                         # 打印耗时后输出 0.2
```

**闭包的现场**：wrapper 捕获了外层的 func——timing 早已返回，func 却通过闭包单元格（cell）继续存活。用 `wrapper.__closure__` 能看到这些 cell。

**带参数的装饰器 = 再包一层**：`@repeat(3)` 先调用 `repeat(3)` 返回真正的装饰器，再装饰函数，所以是三层嵌套。

#### 高频追问

**Q：不加 wraps 有什么实际危害？**
函数的 `__name__`、`__doc__`、签名全变成 wrapper 的：调试日志错乱、依赖签名的框架（如 Flask 路由、pickle）直接出错。

**Q：闭包里改外层变量为什么要 nonlocal？**
赋值默认创建局部变量；nonlocal 声明后才能改外层绑定。只读或原地修改可变对象（list.append）不需要。

**Q：装饰器什么时候执行？**
**定义时**（import/def 执行到就装饰），不是调用时。装饰器里的 print 会在模块加载阶段输出，这是常见笔试题。

---

### 6. 类变量与实例变量

**场景还原**：给一段 `class Person: name = []`，两个实例各自 `p1.name.append(1)`，问 p2.name 是什么。答 `[1]` 只是及格，能解释"为什么 p1.name = 'x' 不影响 p2，而 append 影响"才算过关。

#### 三句话版本

- 类变量挂在类上，全体实例共享；实例变量挂在实例的 `__dict__` 里，各归各。
- 属性读取顺序：先实例 `__dict__`，没有再沿类（及 MRO 基类）找；**实例上赋值永远创建实例变量**，遮蔽同名类变量。
- 类变量是可变对象（list/dict）时，任何实例的原地修改全体可见——这是 Python 版"共享可变状态"事故现场。

#### 展开讲

```python
class Person:
    tags = []                # 类变量：所有实例共享同一个列表

p1, p2 = Person(), Person()
p1.tags.append("a")          # 原地修改：沿引用找到类上的列表
print(p2.tags)               # ['a'] —— p2 也"被标签"了

p1.tags = ["x"]              # 赋值：在 p1.__dict__ 新建实例变量，遮蔽类变量
print(p2.tags)               # ['a'] —— 类变量没动，p2 仍读类变量
print(Person.tags)           # ['a']
```

**count 陷阱**：`class Test: num = 0`，`__init__` 里写 `self.num += 1`——读的是类变量 0，加 1 后**赋值创建了实例变量**，类变量永远是 0，每个实例的 num 都是 1。要计数必须写 `Test.num += 1`（或 type(self).num）。

**工程守则**：每个实例各自的数据一律放 `__init__` 里用 self 定义；类变量只放真正的常量与共享配置。

#### 高频追问

**Q：`p1.__dict__` 里有什么？**
只有实例变量。类变量在 `Person.__dict__`。属性查找就是沿着"实例 dict → 类 dict → 基类 dict（按 MRO）"这条链。

**Q：继承时子类改类变量影响父类吗？**
`Child.num = 5` 是在子类创建自己的类变量，父类不变；但 `Parent.shared_list.append(...)` 这种原地修改，所有继承者都看得见。

---

### 7. 实例方法、classmethod 与 staticmethod

**场景还原**：三种方法摆在一起问区别，然后追问"classmethod 的典型用途是什么？为什么工厂方法用它而不是 staticmethod？"

#### 三句话版本

- 实例方法第一个参数是 self，绑定实例；classmethod 第一个参数是 cls，绑定类；staticmethod 谁都不绑定，就是挂在类命名空间里的普通函数。
- classmethod 的核心价值：**cls 是多态的**——子类调用时 cls 是子类，工厂方法/备选构造器能正确造出子类实例。
- staticmethod 只是逻辑归组（和类相关但不需要类/实例状态），用类名或实例都能调。

#### 展开讲

```python
class Date:
    def __init__(self, y, m, d):
        self.y, self.m, self.d = y, m, d

    def show(self):                          # 实例方法：需要实例状态
        print(f"{self.y}-{self.m}-{self.d}")

    @classmethod
    def from_str(cls, s):                    # 备选构造器：cls 是谁就造谁
        y, m, d = map(int, s.split("-"))
        return cls(y, m, d)

    @staticmethod
    def is_leap(year):                       # 工具函数：不碰类/实例状态
        return year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)

class FancyDate(Date):
    pass

obj = FancyDate.from_str("2026-12-14")       # cls 是 FancyDate！
print(type(obj).__name__)                    # FancyDate —— staticmethod 写死 Date 就做不到
```

调用关系表：

| 调用方 | 实例方法 | classmethod | staticmethod |
| --- | --- | --- | --- |
| 实例 a | a.show() ✅ | a.from_str() ✅ | a.is_leap() ✅ |
| 类 Date | Date.show(a) 需显式传实例 | Date.from_str() ✅ | Date.is_leap() ✅ |

#### 高频追问

**Q：为什么 self/cls 不是关键字？**
它们只是约定俗成的参数名，换成 this/xyz 语法上也成立——Python 把"绑定"做成了显式传参，不像 Java/C++ 隐式注入 this。

**Q：classmethod 能访问实例变量吗？**
不能直接访问，它拿不到具体实例；需要实例状态就该用实例方法。

---

### 8. GIL：多线程为什么"不提速"

**场景还原**：Python 并发必考题。"Python 多线程是鸡肋吗？"只答"有 GIL 所以没用"会被反杀："那为什么 IO 密集型多线程照样提速？CPU 密集怎么办？"

#### 三句话版本

- GIL（全局解释器锁）是 CPython 解释器级别的互斥锁：**同一时刻只有一个线程在执行 Python 字节码**。
- IO 阻塞（网络/磁盘/sleep）时线程会**释放 GIL**，所以 IO 密集型多线程有效；CPU 密集型多线程不但不能并行，还要付锁竞争与切换成本。
- CPU 密集的正解：**multiprocessing 多进程**（每个进程一个解释器一把 GIL）、C 扩展释放 GIL、或换无 GIL 的实现/新版本。

#### 展开讲

**GIL 为什么存在**：CPython 的内存管理核心是引用计数（下一题），`ob_refcnt` 的增减若不加保护，多线程并发改计数会导致对象提前释放或泄漏。给每个对象加细粒度锁开销太大且易死锁，一把全局大锁最简单——这是实现取舍，**不是 Python 语言规范**（Jython/IronPython 没有 GIL）。

```python
import threading, multiprocessing, time

def burn():
    x = 0
    for _ in range(5_000_000):   # 纯计算：全程握着 GIL
        x += 1

def bench():
    # 串行 vs 双线程：双线程与串行大致持平甚至更慢（GIL 挡住真并行，还有争抢/切换开销）
    t0 = time.perf_counter(); burn(); burn()
    print("串行:", round(time.perf_counter() - t0, 2))

    t0 = time.perf_counter()
    ts = [threading.Thread(target=burn) for _ in range(2)]
    [t.start() for t in ts]; [t.join() for t in ts]
    print("双线程:", round(time.perf_counter() - t0, 2))

    # 双进程：两个解释器两把 GIL，真正吃满两个核
    t0 = time.perf_counter()
    ps = [multiprocessing.Process(target=burn) for _ in range(2)]
    [p.start() for p in ps]; [p.join() for p in ps]
    print("双进程:", round(time.perf_counter() - t0, 2))

if __name__ == "__main__":       # multiprocessing 在 Windows/macOS 用 spawn，必须有此保护
    bench()
```

**选型速查**：IO 密集 → 多线程或 asyncio 协程（单线程事件循环，切换成本更低）；CPU 密集 → 多进程 / numpy 等释放 GIL 的 C 扩展。补充一个前沿加分点：Python 3.13 起官方提供**可选的自由线程构建**（free-threaded，PEP 703），GIL 可以关掉，但生态兼容仍在推进中，面试提到它说明你在跟进社区。

#### 高频追问

**Q：有 GIL 还需要线程锁吗？**
需要！GIL 只保证单条字节码执行的互斥，`x += 1` 是多条字节码，中间可能被切换；业务层的复合操作照样要 threading.Lock。

**Q：GIL 什么时候切换线程？**
基于时间片（默认约 5ms，sys.setswitchinterval 可调）与 IO 阻塞释放；不是"每条字节码切一次"。

**Q：协程为什么也能扛高并发 IO？**
asyncio 在单线程内用事件循环调度成千上万个协程，await 处主动让出；没有线程切换与锁竞争，内存占用也远小于线程栈。

---

### 9. 垃圾回收：引用计数 + 标记清除 + 分代

**场景还原**："Python 怎么回收内存？"答"引用计数"只拿一半分，面试官必追："循环引用怎么办？分代分的什么代？"——三件套要一次说全。

#### 三句话版本

- 主力是**引用计数**：每个对象带 ob_refcnt，引用 +1、解引 -1，归零立即回收——实时、简单，但怕循环引用。
- 补救是**标记-清除**：从根（栈/全局引用）出发遍历对象图，标不到的就是垃圾，专治容器间的循环引用。
- 提效是**分代回收**：新对象放 0 代，熬过回收就晋升；越老的代扫描越稀——基于"对象越老越不容易死"的经验假设（和 Java 分代思想同源，见 Java 篇第 11 题）。

#### 展开讲

```python
import gc

class Node:
    pass

a, b = Node(), Node()
a.peer = b               # a 引用 b
b.peer = a               # b 引用 a：计数互指，各自 ≥ 1
del a, b                 # 名字删除后，两个对象计数仍为 1，引用计数永远收不掉
collected = gc.collect() # 手动触发标记-清除：从根出发够不到这两个对象，回收
print(collected)         # > 0
```

- **引用计数的代价**：每次赋值/传参都要维护计数（这也是 GIL 存在的根因）；优点是回收时机确定，`__del__` 通常在计数归零时立刻触发。
- **标记-清除只扫容器对象**（list/dict/类实例这些可能形成环的），int/str 不可能循环引用，不参与。
- **分代**：默认三代（0/1/2），阈值可用 `gc.get_threshold()` 查看（默认 (700, 10, 10)：0 代净增 700 个对象触发一次，0 代扫 10 次带动 1 代扫一次，依此类推）。
- 小对象分配另有 **pymalloc 内存池**（arena/pool/block 分层），减少 malloc 次数——内存池是分配器优化，不是 GC 算法，面试别混为一谈。

#### 高频追问

**Q：怎么避免循环引用？**
弱引用 weakref：`b.peer = weakref.ref(a)` 不增加计数；树形结构"父指子强引用、子指父弱引用"是标准姿势（对照 C++ 的 shared_ptr/weak_ptr，[2.4 智能指针](../../docs/02-cpp-oop/smart-pointer/README.md)，问题与解法完全同构）。

**Q：gc.disable() 之后内存泄漏吗？**
引用计数照常工作，只是循环垃圾没人收；高频短生命周期服务常关自动 GC、在空闲期手动 collect，换取延迟稳定。

**Q：`__del__` 为什么不推荐用？**
调用时机受 GC 影响不确定；循环引用带 `__del__` 的对象在老版本会进 gc.garbage 无法回收（3.4+ 已改善但仍不建议依赖），资源清理用 with/上下文管理器。

---

### 10. 作用域 LEGB

**场景还原**：一段嵌套函数里读变量、改变量，问输出。考的是名字解析顺序，以及 global/nonlocal 到底改的是哪一层。

#### 三句话版本

- 名字查找顺序 **LEGB**：Local（当前函数）→ Enclosing（外层嵌套函数）→ Global（模块）→ Built-in（内置）。
- 函数内**赋值即声明局部**：只要函数体里出现对 x 的赋值，整个函数里 x 都按局部处理，先读后写会抛 UnboundLocalError。
- 要改外层：global 声明改模块层，nonlocal 声明改最近的外层函数绑定。

#### 展开讲

```python
x = "global"

def outer():
    x = "enclosing"
    def inner_read():
        print(x)              # 只读：沿 LEGB 找到 enclosing
    def inner_write():
        x = "local"           # 赋值：创建自己的局部 x，外层不动
    def inner_nonlocal():
        nonlocal x            # 声明后才有权改外层绑定
        x = "changed"
    inner_read()              # enclosing
    inner_write()
    inner_read()              # enclosing（没被改）
    inner_nonlocal()
    inner_read()              # changed

outer()
print(x)                      # global（模块层从未被动过）
```

**UnboundLocalError 现场**：`x = 1` 在模块层，函数里写 `print(x); x = 2`——因为函数里有赋值，x 整体被判为局部，print 时局部 x 还没绑定，直接抛错。这是"赋值即局部"规则最反直觉的地方。

#### 高频追问

**Q：列表推导式有自己的作用域吗？**
Python 3 有（推导式内的循环变量不外泄）；Python 2 没有，会污染外层同名变量——Py2/3 差异的经典考点。

**Q：闭包捕获的是值还是变量？**
变量本身（cell 引用）。经典坑：循环里生成一批 lambda 都引用同一个 i，调用时全拿到最终值；用默认参数 `lambda i=i: i` 在定义时固化当前值。Go 篇第 7 题的 range 闭包是同款坑。

---

### 11. 单下划线与双下划线

**场景还原**：`_x`、`__x`、`__x__` 三种写法各是什么意思？追问"双下划线是私有吗？怎么还能从外面访问？"——考名称改写（name mangling）机制。

#### 三句话版本

- `_x`：**约定私有**，语法上完全公开；`from module import *` 不会导入下划线开头的名字。
- `__x`（类内、尾部无下划线）：触发**名称改写**，实际存成 `_类名__x`——目的是防子类意外覆盖，不是安全隔离。
- `__x__`：Python 保留的**魔术方法/属性**命名（`__init__`、`__name__`），自己别发明这种名字。

#### 展开讲

```python
class Secret:
    def __init__(self):
        self._hint = "内部约定，别乱动"     # 单下划线：君子协定
        self.__key = "abc"                 # 双下划线：改写为 _Secret__key

s = Secret()
print(s._hint)          # 能访问，靠自觉
# print(s.__key)        # AttributeError：名字已被改写
print(s.__dict__)       # {'_hint': ..., '_Secret__key': 'abc'}
print(s._Secret__key)   # 'abc'：改写不是加密，绕过易如反掌

class Child(Secret):
    def __init__(self):
        super().__init__()
        self.__key = "child"   # 改写为 _Child__key，与父类的 _Secret__key 互不打架
```

**设计意图**：双下划线解决的是**继承冲突**——父类内部属性不想被子类同名字段意外覆盖，改写后各带类名前缀天然隔离。Python 的哲学是"我们都是成年人"，没有真正的 private。

#### 高频追问

**Q：模块级双下划线名字会改写吗？**
不会。名称改写只发生在**类体内**；模块级 `__x` 就是普通名字（但 import * 同样跳过下划线开头的名字）。

**Q：`_` 单独一个下划线呢？**
惯用法：丢弃不关心的值（`for _ in range(3)`）、交互式解释器里存上一次表达式结果、gettext 里做翻译函数别名。

---

## 来源与致谢

本篇考点范围与知识组织参考了以下开源项目/公开资料，正文与代码为本仓库原创重写：

- [interview_python（taizilongxu）](https://github.com/taizilongxu/interview_python)：Python 语言特性、GIL、垃圾回收、拷贝、作用域、下划线等高频考点的主要来源
- [python-interview（Gitee 镜像）](https://gitee.com/python_xym/python-interview)：同源题库对照
- [CPython 官方文档](https://docs.python.org/3/)：数据模型、gc 模块、threading 语义核对
- [PEP 703 – Making the GIL Optional](https://peps.python.org/pep-0703/)：自由线程构建（3.13+）进展