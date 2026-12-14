# Java 面试题精讲 · 高频核心 12 题

> 每题结构：**场景还原 → 三句话版本 → 展开讲 → 高频追问**，按面试节奏组织，可直接当答题脚本用。
> 本篇为「语言扩展包」：考点筛选与知识组织参考了 JavaGuide、advanced-java 等开源项目（来源见文末），正文与示例为本仓库原创重写。

## 本篇目录

1. == 与 equals、hashCode 契约
2. 基本类型与包装类型、Integer 缓存
3. String 不可变性、StringBuilder 与 StringBuffer
4. 接口与抽象类
5. ArrayList 与 LinkedList
6. HashMap 底层结构与 put 流程
7. HashMap 线程安全与 ConcurrentHashMap
8. volatile 与 synchronized
9. 线程池参数、执行流程与拒绝策略
10. JVM 运行时内存区域
11. 堆为什么分代、对象何时进老年代
12. 类加载器与双亲委派模型

---

### 1. == 与 equals、hashCode 契约

**场景还原**：Java 面试的开场题，十有八九是它。只答"== 比地址、equals 比值"能及格，但面试官接下来一定会问："为什么重写 equals 必须重写 hashCode？不重写会发生什么？"这一刀才是分水岭。

#### 三句话版本

- `==`：基本类型比**值**，引用类型比**是否指向同一个对象**（地址）。
- `equals()`：Object 默认实现就是 `==`；String、Integer 等类重写后比较的是**内容**。
- 契约：`equals` 相等的两个对象，`hashCode` 必须相等；反过来不要求。只重写 equals 不重写 hashCode，对象进 HashMap/HashSet 就会"存得进去、找不出来"。

#### 展开讲

**为什么契约这么定？** HashMap 找 key 分两步：先用 hashCode 定位桶，再在桶里用 equals 逐个比对。两个"内容相等"的对象如果 hashCode 不同，就会落到不同的桶里——你拿一个逻辑上相等的 key 去 get，定位到的桶里根本没有它，返回 null。

```java
import java.util.HashMap;

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    // 只重写了 equals：内容相同就算相等
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                    // 同一个对象，直接相等
        if (!(o instanceof Point)) return false;       // 类型不同，不相等
        Point p = (Point) o;
        return x == p.x && y == p.y;                   // 逐字段比较内容
    }
    // 故意不重写 hashCode，用的是 Object 的默认实现（与对象身份相关）
}

public class Demo {
    public static void main(String[] args) {
        HashMap<Point, String> map = new HashMap<>();
        map.put(new Point(1, 2), "A");                 // 存入时的 hashCode 来自对象 1
        System.out.println(map.get(new Point(1, 2)));  // 新对象 hashCode 不同 → 定位到别的桶 → null
    }
}
```

编译运行：`javac Demo.java && java Demo`，输出 `null`。补上 `hashCode()`（比如 `return 31 * x + y;`）再跑，输出 `A`。

#### 高频追问

**Q：hashCode 相等的两个对象 equals 一定相等吗？**
不一定。哈希值空间有限，不同内容完全可能撞出同一个 hashCode（哈希冲突），所以桶内还要用 equals 精确比对。契约只约束"equals 相等 ⇒ hashCode 相等"这一个方向。

**Q：String 用 == 比较为什么有时是 true？**
字符串字面量会进字符串常量池，`String a = "ab"; String b = "ab";` 两个引用指向池里同一个对象，== 为 true；而 `new String("ab")` 一定在堆上新建对象，== 为 false。比较字符串内容永远用 equals，别赌常量池。

**Q：为什么哈希计算常用 31 做乘数？**
31 是奇素数，散列效果好；且 `31 * i == (i << 5) - i`，JIT 可以把乘法优化成移位加减法，性能好。这是《Effective Java》里的经典写法。

---

### 2. 基本类型与包装类型、Integer 缓存

**场景还原**：面试官甩出一段代码问输出：`Integer a = 127, b = 127; Integer c = 128, d = 128;` 然后问 `a == b` 和 `c == d` 各是什么。答错的人很多，答对但说不清"缓存在哪、谁能改"的人更多。

#### 三句话版本

- Java 有 8 种基本类型（byte/short/int/long/float/double/char/boolean），各有对应包装类；基本类型存值，包装类型是对象。
- 自动装箱本质是调用 `Integer.valueOf()` 这类工厂方法，而 valueOf 对 **-128～127** 的整数直接返回缓存对象。
- 所以 `a == b` 是 true（同一个缓存对象），`c == d` 是 false（超出缓存范围，各 new 了一个）。包装类型比值一律用 equals。

#### 展开讲

| 基本类型 | 字节 | 默认值 | 包装类 |
| --- | --- | --- | --- |
| byte | 1 | 0 | Byte |
| short | 2 | 0 | Short |
| int | 4 | 0 | Integer |
| long | 8 | 0L | Long |
| float | 4 | 0f | Float |
| double | 8 | 0d | Double |
| char | 2 | '\u0000' | Character |
| boolean | 未明确规定 | false | Boolean |

与 C/C++ 不同，Java 每种基本类型的宽度**不随机器架构变化**，这是跨平台可移植性的基础（对照本仓库 [1.1 指针与引用](../../docs/01-c-basics/pointer/README.md) 里 C 语言"位宽看平台"的讨论，正好是一组反差）。

装箱缓存的源码逻辑（以 Integer 为例）：

```java
public static Integer valueOf(int i) {
    // 落在缓存区间 [-128, high] 内：直接返回缓存数组里的现成对象
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + (-IntegerCache.low)];
    // 区间外：新建对象，两个 128 就是两个不同对象
    return new Integer(i);
}
```

- Byte/Short/Integer/Long 缓存 **-128～127**；Character 缓存 **0～127**；Boolean 直接返回 TRUE/FALSE 两个常量。
- 只有 Integer 的缓存上限可以用 JVM 参数 `-XX:AutoBoxCacheMax=<size>` 调大，下限 -128 固定；其他包装类范围不可调。
- 成员变量不赋值：基本类型有默认值（0/false），包装类型是 **null**——线上 NPE 的常见来源就是包装类型自动拆箱。

#### 高频追问

**Q：`Integer a = 128; int b = 128; a == b` 是什么？**
true。包装类型和基本类型用 == 比较时，包装类型会**自动拆箱**成基本类型，比的是值，缓存不再影响结果。

**Q：为什么阿里开发手册强制"整型包装类比较全部用 equals"？**
因为 == 的结果依赖值是否落在缓存区间，127 和 128 表现完全不同，属于隐蔽性极强的大坑；equals 永远比内容，行为稳定。

**Q：泛型为什么不能用基本类型？**
泛型在编译后按 Object 处理（类型擦除），基本类型不是 Object 的子类，只能装包装类型。这也是 `List<Integer>` 而不是 `List<int>` 的原因。

---

### 3. String 不可变性、StringBuilder 与 StringBuffer

**场景还原**："String、StringBuilder、StringBuffer 有什么区别"是 Java 字符串题的标准问法。背完"可变不可变、线程安全不安全"之后，追问"String 为什么设计成不可变？final 修饰数组就能不可变吗？"才是真正的考点。

#### 三句话版本

- String 不可变：每次"修改"都生成新对象；StringBuilder/StringBuffer 内部字符数组可变，append 不新建对象。
- StringBuffer 的方法加了同步锁，线程安全但慢；StringBuilder 不加锁，单线程下最快。**日常拼接选 StringBuilder**。
- String 不可变是为了安全与性能：常量池复用、hashCode 缓存、天然线程安全、字符串作 HashMap key 可靠。

#### 展开讲

**不可变的实现**：String 类本身被 final 修饰（不能被继承篡改行为），内部保存字符的数组是 `private final` 的，且类没有暴露任何修改数组内容的方法。注意一个常被说错的点：**final 修饰数组只是让引用不能换指向，并不阻止数组内容被改**——String 的不可变靠的是"数组私有 + 不提供修改入口"的封装，final 只是其中一环。

```java
public class StringDemo {
    public static void main(String[] args) {
        String s = "ab";
        s += "c";                          // 不是修改原对象，而是新建 "abc" 再让 s 指向它

        StringBuilder sb = new StringBuilder("ab");
        sb.append("c");                    // 直接在内部字符数组上追加，不新建对象
        System.out.println(sb.toString()); // abc

        // 循环里拼接字符串：用 String 会每轮产生中间对象，用 StringBuilder 只维护一份缓冲区
        StringBuilder result = new StringBuilder();
        for (int i = 0; i < 100; i++) {
            result.append(i).append(',');  // append 返回自身，支持链式调用
        }
        System.out.println(result.length());
    }
}
```

**不可变带来的四个好处**：

1. **常量池复用**：内容相同的字面量共享一个对象，省内存；可变的话一个引用改动会殃及所有共享者。
2. **hashCode 缓存**：String 的 hash 算一次就能缓存，做 HashMap 的 key 高效又可靠。
3. **线程安全**：不可变对象天然线程安全，不需要同步。
4. **安全**：类加载路径、网络连接地址等大量用字符串传递，不可变杜绝了"校验后被偷改"。

#### 高频追问

**Q：`String s = new String("ab")` 创建了几个对象？**
最多两个：常量池里一个 "ab"（如果之前没有），堆里一个 new 出来的对象。s 指向堆里那个。

**Q：StringBuilder 和 StringBuffer 的公共父类是什么？**
AbstractStringBuilder，内部用一个**没有 final 修饰**的字符数组存内容，并提供 append/insert 等修改方法。StringBuffer 在此基础上给方法加 synchronized。

**Q：编译器会自动优化字符串拼接吗？**
单行表达式里的 `+` 拼接会被编译成 StringBuilder（JDK 9+ 是 invokedynamic 的字符串拼接策略）；但**循环体内**每轮都会新建一个 builder，所以循环拼接必须手动在循环外建 StringBuilder。

---

### 4. 接口与抽象类

**场景还原**：这道题背表格的人很多，但面试官想听的是**设计意图**："什么时候用接口、什么时候用抽象类？Java 8 接口能有默认方法了，抽象类还有存在价值吗？"

#### 三句话版本

- 接口约束**行为**（"能做什么"，can-do），抽象类强调**归属与复用**（"是什么"，is-a）。
- 类只能单继承（抽象类也算类），但可以实现多个接口；接口字段只能是 `public static final` 常量。
- Java 8 起接口可以有 default/static 方法，Java 9 起可以有 private 方法，但接口仍**没有构造器和实例状态**，需要共享字段和构造逻辑时仍然用抽象类。

#### 展开讲

| 对比项 | 接口 | 抽象类 |
| --- | --- | --- |
| 设计目的 | 行为契约，实现它就具备该能力 | 代码复用，模板方法骨架 |
| 继承数量 | 一个类可实现多个接口 | 只能继承一个 |
| 成员变量 | 只能 public static final | 任意修饰符，可被子类重定义 |
| 方法 | 抽象方法 + default/static（Java 8+）/private（Java 9+） | 抽象方法 + 普通方法 |
| 构造器 | 没有 | 有，供子类初始化公共状态 |

```java
// 接口：定义"会飞"这个行为契约
interface Flyable {
    void fly();                                  // 默认 public abstract
    default void check() {                       // Java 8 默认方法：给接口加新功能不破坏老实现类
        System.out.println("起飞前检查");
    }
}

// 抽象类：复用公共状态与骨架流程
abstract class Bird {
    protected String name;                       // 接口做不到：共享的实例字段
    Bird(String name) { this.name = name; }      // 接口做不到：构造器
    void breathe() { System.out.println(name + " 呼吸"); }  // 公共实现直接复用
    abstract void sing();                        // 差异部分留给子类
}

class Sparrow extends Bird implements Flyable {  // 单继承 + 多实现，两者配合
    Sparrow() { super("麻雀"); }
    @Override void sing() { System.out.println("叽叽喳喳"); }
    @Override public void fly() { System.out.println("麻雀起飞"); }
}
```

default 方法的动机是**接口演进的向后兼容**：给 Collection 加 `stream()` 这类新方法时，不可能让全世界的实现类都改代码，默认方法让老实现类"零改动"获得新能力。

#### 高频追问

**Q：两个接口有同名 default 方法，实现类怎么办？**
编译报错，必须显式重写冲突方法；可以用 `接口名.super.方法名()` 指定调用某一个接口的默认实现。

**Q：接口和抽象类都不能实例化，那抽象类的构造器给谁用？**
给子类用。子类构造器第一行 super(...) 会调用它，用来初始化抽象类里定义的公共字段。

**Q：什么时候优先接口？**
默认优先接口（面向契约编程，方便多实现与替换）；只有需要**共享实例字段、构造逻辑或受保护的模板方法**时才升级为抽象类，或者"接口 + 抽象骨架类"组合（如 Collection 与 AbstractList）。

---

### 5. ArrayList 与 LinkedList

**场景还原**：集合题的第一问。人人都会背"数组 vs 链表、随机访问快 vs 增删快"，但追问"ArrayList 扩容多少次、扩容因子多少""LinkedList 在中间插入真的 O(1) 吗"，能答准的人立刻脱颖而出。

#### 三句话版本

- ArrayList 底层是**动态数组**：支持 O(1) 随机访问，尾部追加均摊 O(1)，中间插删要搬移元素 O(n)。
- LinkedList 底层是**双向链表**：头尾操作 O(1)，但按下标访问要遍历 O(n)，"中间插入 O(1)"的前提是你已经拿到了那个节点的引用。
- 绝大多数业务场景选 ArrayList：数组内存连续、缓存友好，实测常常连"链表擅长"的场景都跑赢 LinkedList。

#### 展开讲

**ArrayList 扩容**：默认容量 10，但 new 出来时是空数组，**第一次 add 才真正分配**（懒初始化）。容量不够时扩为原来的 **1.5 倍**（`oldCapacity + (oldCapacity >> 1)`），再用 Arrays.copyOf 把旧数据整体搬到新数组。已知数据量时用 `new ArrayList<>(expectedSize)` 预设容量，避免反复扩容搬移——这个思路和本仓库 [3.1 STL 容器](../../docs/03-cpp-advanced/stl/README.md) 里 vector 的 reserve 完全同源，只是扩容因子不同（GCC vector 是 2 倍）。

**LinkedList 的"增删快"要拆开看**：

- 已经持有节点引用（比如用迭代器停在某处）时，摘链/挂链确实 O(1)；
- 但 `list.add(i, e)` 这种按下标的接口，得先从头或尾遍历到第 i 个节点，**定位本身就是 O(n)**；
- 每个节点额外背着 prev/next 两个指针，内存开销大、不连续，CPU 缓存命中率差。

两者都**不是线程安全**的，且都实现了 List；LinkedList 还实现了 Deque，可以当队列/双端队列用（这个用途下 ArrayDeque 通常更快）。

#### 高频追问

**Q：ArrayList 和 Vector 的区别？**
Vector 是全方法 synchronized 的老古董，扩容默认 2 倍；单线程用 ArrayList，并发场景用 CopyOnWriteArrayList 或 Collections.synchronizedList，没人再选 Vector。

**Q：遍历 ArrayList 时删除元素会怎样？**
触发 fail-fast：modCount 与迭代器记录的 expectedModCount 不一致，抛 ConcurrentModificationException。正确姿势是迭代器的 `remove()`，或 `removeIf()`。

**Q：Arrays.asList 返回的是 ArrayList 吗？**
不是，是 Arrays 的内部类，定长视图，add/remove 抛 UnsupportedOperationException，但 set 会影响原数组。要可变列表得 `new ArrayList<>(Arrays.asList(...))`。

---

### 6. HashMap 底层结构与 put 流程

**场景还原**：Java 集合的"终极大题"，从校招问到 P7。面试官要的不是名词，而是你能把"hash 怎么算 → 桶怎么定位 → 冲突怎么挂 → 什么时候树化 → 什么时候扩容"整条链路推演下来。

#### 三句话版本

- JDK 1.7：数组 + 链表；JDK 1.8：**数组 + 链表 + 红黑树**，链表长度 ≥ 8 且数组长度 ≥ 64 才树化，否则先扩容。
- 定位桶：`(n - 1) & hash`，其中 hash 是 hashCode 高 16 位与低 16 位异或的"扰动"结果；容量恒为 2 的幂，位运算代替取模。
- 默认容量 16、负载因子 0.75，size 超过 容量×0.75 就扩容为 2 倍；树节点退化到 ≤ 6 时退回链表。

#### 展开讲

**为什么要扰动函数？** 桶下标只用 hash 的低几位，如果 hashCode 只有高位有区分度，低位全相同就会疯狂冲突。把高 16 位异或进低 16 位，让高位信息参与定位：

```java
static final int hash(Object key) {
    int h;
    // null key 固定放 0 号桶；其余取 hashCode，高 16 位异或到低 16 位（扰动，减少碰撞）
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

**put 的完整链路（JDK 1.8）**：

1. 算 hash，定位桶 `(n - 1) & hash`；
2. 桶空 → 直接放新节点；
3. 桶不空 → 首节点 key 相同就覆盖；是红黑树就走树的插入；是链表就尾插遍历，途中发现相同 key 覆盖；
4. 链表插入后长度 ≥ 8（TREEIFY_THRESHOLD）→ 调 treeifyBin：**数组长度 < 64 时优先 resize 扩容而不是树化**；
5. size > threshold → resize，容量与阈值都翻倍。

**几个数字的由来**：

- **容量 2 的幂**：让 `(n-1) & hash` 等价于取模且更快，扩容时节点要么留在原位置、要么移动"旧容量"个偏移，不用重算 hash。
- **负载因子 0.75**：空间与时间的折中——太大冲突多、查找慢，太小浪费内存、扩容频繁。
- **树化阈值 8**：理想散列下桶内节点数服从泊松分布，达到 8 的概率约千万分之六，树化是给极端情况兜底，不是常态；红黑树节点占用约是普通节点两倍，不能轻易树化。

**1.7 → 1.8 的另外两个变化**：插入从头插改为**尾插**（头插在并发扩容时可能把链表接成环，导致 get 死循环）；扩容不再逐个 rehash，用 hash 与旧容量的位判断新位置。

#### 高频追问

**Q：HashMap 允许 null 吗？**
允许一个 null key（固定 0 号桶）、多个 null value。Hashtable 和 ConcurrentHashMap 都不允许 null 键值。

**Q：为什么用红黑树不用 AVL？**
红黑树是"弱平衡"，插入删除的旋转次数更少；HashMap 读写混合，红黑树综合性能更好（对照本仓库 [7.1 MySQL 索引](../../docs/07-database/01-index-transaction/README.md)：B+ 树面向磁盘、红黑树面向内存，选型逻辑一脉相承）。

**Q：初始化时传 17，容量是多少？**
17 会被 tableSizeFor 向上取整到 32。想要"装 1000 个元素不扩容"，应传 `1000 / 0.75 + 1 ≈ 1334`，实际容量 2048。

---

### 7. HashMap 线程安全与 ConcurrentHashMap

**场景还原**：上一题答得漂亮，面试官顺势追问："HashMap 并发用会出什么事？ConcurrentHashMap 怎么解决的？1.7 和 1.8 的实现差在哪？"这是并发容器方向的必考链路。

#### 三句话版本

- HashMap 并发写会丢数据、size 不准；JDK 1.7 并发扩容还可能把链表接成**环**，get 时死循环打满 CPU。
- ConcurrentHashMap 1.7：**Segment 分段锁**，默认 16 段，每段一把 ReentrantLock，段间并行、段内互斥。
- ConcurrentHashMap 1.8：抛弃分段，**Node 数组 + 链表/红黑树**，空桶用 CAS 写入，非空桶对**头节点加 synchronized**，锁粒度细到单个桶。

#### 展开讲

**1.7 分段锁**：结构是 Segment 数组 + HashEntry 数组 + 链表。Segment 继承 ReentrantLock，个数初始化后不可变（默认 16），所以理论并发度就是 16——两个线程写不同段互不干扰，写同一段要抢锁。

**1.8 的思路转变**：锁住"一段"还是太粗，直接锁"一个桶"：

```java
// putVal 的核心逻辑（简化示意）
for (Node<K,V>[] tab = table;;) {
    if (tab == null) tab = initTable();            // 初始化：自旋 + CAS 修改 sizeCtl，抢不到就 yield
    else if ((f = tabAt(tab, i)) == null) {        // 桶为空
        if (casTabAt(tab, i, null, new Node<>(hash, key, value)))
            break;                                 // CAS 直接放，全程无锁
    } else if (fh == MOVED) {                      // 发现 ForwardingNode：正在扩容
        tab = helpTransfer(tab, f);                // 当前线程先去帮忙搬数据
    } else {
        synchronized (f) {                         // 桶非空：只锁这个桶的头节点
            // 链表尾插或红黑树插入，其他桶的读写完全不受影响
        }
    }
}
```

- 初始化靠 **CAS + 自旋**（sizeCtl = -1 表示有线程正在初始化）；
- 计数用 baseCount + CounterCell 分散热点（思路同 LongAdder）；
- 扩容支持**多线程协助搬运**，每个线程认领一段桶区间。

synchronized 在 1.8 敢委以重任，是因为锁升级优化（偏向锁 → 轻量级锁 → 重量级锁）让无竞争/低竞争场景的开销已经很小。

#### 高频追问

**Q：ConcurrentHashMap 的 get 需要加锁吗？**
不需要。Node 的 val 和 next 用 volatile 修饰，读操作靠可见性保证，全程无锁。

**Q：它保证复合操作的原子性吗？**
不保证。`if (!map.containsKey(k)) map.put(k, v)` 依然是两步，可能被插队；要用 `putIfAbsent`、`computeIfAbsent` 这类原子方法。

**Q：为什么不允许 null key/value？**
并发下无法区分"get 到 null 是没有这个 key，还是 value 本来就是 null"——单线程可以再 containsKey 确认，并发下这个确认本身就不原子，二义性无解，干脆禁止。

---

### 8. volatile 与 synchronized

**场景还原**：并发第一题。"volatile 保证可见性、不保证原子性"人人会背，但面试官要的是**证据**：为什么 `volatile int i; i++` 会丢更新？两者到底该怎么选？

#### 三句话版本

- volatile 两件事：**可见性**（写立即对读线程可见，happens-before 保证）+ **有序性**（内存屏障禁止重排序）；不保证复合操作的原子性。
- synchronized 三件事都保证：原子性、可见性、有序性，代价是互斥——竞争激烈时线程阻塞、上下文切换。
- 只要可见性（状态标志位、DCL 单例的实例引用）用 volatile；要原子性（i++、check-then-act）必须 synchronized/Lock/原子类。

#### 展开讲

**i++ 丢更新的现场**：`inc++` 是"读 → 加 1 → 写回"三步。线程 1 读到 100 后被挂起，线程 2 也读到 100、加 1 写回 101；线程 1 恢复，拿着手里的 100 加 1 写回 101——两次自增只涨了 1。volatile 只保证每一步读到最新值，**挡不住三步之间被插队**。

```java
public class VolatileDemo {
    public static volatile int inc = 0;            // volatile 也救不了 i++

    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> { for (int j = 0; j < 500; j++) inc++; };
        Thread[] ts = new Thread[5];
        for (int i = 0; i < 5; i++) { ts[i] = new Thread(task); ts[i].start(); }
        for (Thread t : ts) t.join();              // join：等所有线程跑完
        System.out.println(inc);                   // 期望 2500，实际几乎每次都小于 2500
    }
}
```

修复三选一：方法加 `synchronized`；换 `AtomicInteger.getAndIncrement()`（CAS）；换 `ReentrantLock`。

**volatile 的有序性从哪来**：JMM 在 volatile 读写前后插入内存屏障，禁止编译器和 CPU 把屏障两侧的指令重排。经典应用是 DCL 单例：`new` 分"分配内存 → 初始化 → 赋值引用"三步，重排后别的线程可能拿到"已赋值但未初始化"的半成品对象，实例引用加 volatile 才能堵住。

**对比一张表**：

| 维度 | volatile | synchronized |
| --- | --- | --- |
| 原子性 | 不保证（单次读/写除外） | 保证 |
| 可见性/有序性 | 保证 | 保证 |
| 阻塞 | 永不阻塞 | 竞争时阻塞、上下文切换 |
| 作用位置 | 变量 | 方法、代码块 |
| 实现 | 内存屏障 | monitor（锁升级优化） |

对照 C++：`std::atomic` + 内存序解决的问题域和 volatile + happens-before 高度重合，但 **Java volatile 自带跨线程可见性语义，C++ 的 volatile 完全不保证线程安全**（见 [3.5 多线程编程](../../docs/03-cpp-advanced/multithreading/README.md)），两门语言的同名关键字语义不同，面试官很爱考这个对比。

#### 高频追问

**Q：volatile 能替代锁吗？**
不能。它没有互斥能力，只适合"一写多读的标志位"这类场景；凡是需要"读-改-写"整体不可分割，就必须上锁或 CAS。

**Q：synchronized 锁的是什么？**
修饰实例方法锁 this，修饰静态方法锁 Class 对象，修饰代码块锁括号里指定的对象。答"锁方法/锁代码"是不准确的。

**Q：双重检查锁为什么还要 synchronized？**
volatile 只解决"半成品对象可见"的问题；synchronized 保证同一时刻只有一个线程执行创建，两者缺一不可。

---

### 9. 线程池参数、执行流程与拒绝策略

**场景还原**：线程池是 Java 并发面试的"压轴大题"，参数背得出来只是入场券。面试官真正想听：**任务提交后走哪条路？为什么队列满了才开非核心线程？为什么大厂手册禁用 Executors？**

#### 三句话版本

- ThreadPoolExecutor 七大参数：corePoolSize、maximumPoolSize、keepAliveTime、unit、workQueue、threadFactory、handler。
- 执行流程：核心线程未满 → 新建核心线程；满了 → 入队；**队列满了** → 开非核心线程到 max；线程也满了 → 走拒绝策略。
- 四种内置拒绝策略：AbortPolicy 抛异常（默认）、CallerRunsPolicy 调用者自己跑、DiscardPolicy 静默丢弃、DiscardOldestPolicy 丢最老的再试。

#### 展开讲

**七大参数逐个说**：

| 参数 | 是什么 | 备注 |
| --- | --- | --- |
| corePoolSize | 常驻核心线程数 | 默认不回收，可 allowCoreThreadTimeOut(true) 让核心也超时 |
| maximumPoolSize | 线程总数上限 | 核心 + 非核心 |
| keepAliveTime + unit | 空闲线程存活时间 | 超出核心数的线程空闲超过它就回收 |
| workQueue | 任务阻塞队列 | ArrayBlockingQueue 有界 / LinkedBlockingQueue 默认无界 |
| threadFactory | 线程工厂 | 生产环境务必自定义线程名，方便排障 |
| handler | 拒绝策略 | 默认 AbortPolicy |

**一个反直觉的细节**：非核心线程执行完手头任务后**不是干等着被销毁**，而是继续从队列里抢任务（`poll(keepAliveTime)`），只有超时抢不到才退出；核心线程用 `take()` 无限等。所以"非核心线程只处理溢出任务"的说法并不准确。

**为什么禁用 Executors**（阿里手册强制条款）：

- `newFixedThreadPool` / `newSingleThreadExecutor`：用**无界** LinkedBlockingQueue，任务堆积可一路吃到 OOM；
- `newCachedThreadPool`：maximumPoolSize 是 Integer.MAX_VALUE，瞬时高并发能创建海量线程，同样 OOM。

正确姿势是手动 `new ThreadPoolExecutor(...)`，显式给出**有界队列 + 合理的 max + 有名字的线程工厂 + 想清楚的拒绝策略**：

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    4,                                   // 核心线程数：常驻 4 个
    8,                                   // 最大线程数：队列满后最多再开 4 个
    60L, TimeUnit.SECONDS,               // 非核心线程空闲 60 秒后回收
    new ArrayBlockingQueue<>(200),       // 有界队列：最多缓冲 200 个任务，防 OOM
    r -> {                               // 自定义线程工厂：给线程起名，日志里一眼认出
        Thread t = new Thread(r, "biz-pool-" + r.hashCode() % 100);
        return t;
    },
    new ThreadPoolExecutor.CallerRunsPolicy()  // 拒绝时让提交线程自己执行，天然反压限速
);
```

#### 高频追问

**Q：CPU 密集和 IO 密集怎么配线程数？**
经验公式：CPU 密集 ≈ 核数 + 1；IO 密集 ≈ 核数 × (1 + 等待时间/计算时间)。公式只是起点，最终以压测为准。

**Q：CallerRunsPolicy 有什么副作用？**
提交线程被拖去干活期间无法继续提交，等于给上游"踩刹车"（反压）；好处是任务不丢，代价是提交侧吞吐下降。线程池已 shutdown 时该策略会直接丢任务。

**Q：execute 和 submit 的区别？**
submit 有返回值（Future），且任务异常被吞进 Future，get 时才抛出；execute 的异常直接走线程的 UncaughtExceptionHandler。排查"任务默默失败"时先想到这一条。

---

### 10. JVM 运行时内存区域

**场景还原**：JVM 开场题。报菜名（堆、栈、方法区……）只值 60 分，面试官要的是"哪些线程共享、哪些线程私有、各存什么、JDK 8 改了什么、各区分别抛什么错"。

#### 三句话版本

- 线程共享：**堆**（对象实例，GC 主战场）、**方法区**（类元信息，逻辑概念；JDK 8 起 HotSpot 用**元空间**实现，放本地内存）。
- 线程私有：**虚拟机栈**（栈帧：局部变量表/操作数栈）、**本地方法栈**（native 方法）、**程序计数器**（当前字节码行号，唯一不会 OOM 的区域）。
- 堆抛 OutOfMemoryError: Java heap space；栈深递归抛 StackOverflowError；元空间不足抛 OOM: Metaspace。

#### 展开讲

**对照 C/C++ 程序员的理解方式**（本仓库读者福利）：

- Java 的"栈"里放的是**栈帧**，基本类型局部变量直接存值、引用变量存指向堆的地址——对应 C 里"栈上局部变量 + 指向 malloc 内存的指针"；
- 但 Java **没有 free/delete**，堆对象由 GC 管理，也没有指针运算；
- C++ 程序员熟悉的"对象可以在栈上"（[1.3 内存管理](../../docs/01-c-basics/memory/README.md)），Java 规范层面几乎都在堆上——不过 JIT 的**逃逸分析 + 标量替换**可能把不逃逸的对象拆散成局部变量，实际不分配堆内存，效果类似栈分配（Go 篇第 6 题的逃逸分析是同一思想）。

**JDK 8 的大改动**：永久代（PermGen，堆内、大小受 -XX:MaxPermSize 限制）被**元空间**取代，类元数据挪到**本地内存**，默认只受物理内存限制（可用 -XX:MaxMetaspaceSize 封顶）。动机：永久代大小难预估、容易 OOM，且与 JRockit 融合需要。另一个常考细节：**静态变量和字符串常量池在 JDK 7 就已挪进堆**，不跟着元空间走。

**运行时常量池**属于方法区：Class 文件常量池里的字面量与符号引用，加载后进入运行时常量池，解析后符号引用变直接引用。

#### 高频追问

**Q：`String s = new String("a")` 各部分在哪个区？**
"s" 字面量对象在堆的字符串常量池；new 出来的对象在堆；引用变量 s 在当前栈帧的局部变量表；String 类的元信息在元空间。

**Q：程序计数器为什么不 OOM？**
它只记录一个字节码地址（native 方法时为空），占用极小且生命周期随线程，规范明确它是唯一没有规定 OOM 的区域。

**Q：栈上一定没有对象吗？**
规范说"几乎所有对象在堆分配"。HotSpot 经逃逸分析确认对象不逃出方法后，可做标量替换把对象字段打散为栈上局部变量——所以"Java 对象一定在堆上"作为面试答案是错的。

---

### 11. 堆为什么分代、对象何时进老年代

**场景还原**：紧接内存区域的第二刀："新生代老年代为什么要分开？一个对象从 new 出来到进老年代，完整走一遍？"能讲出**动态年龄判定**的人，基本就锁定这块的满分了。

#### 三句话版本

- 分代依据是**弱分代假说**：绝大多数对象朝生夕死。新生代用复制算法（只搬活着的，死得越多越划算），老年代用标记-清除/整理。
- 常规路线：Eden 出生 → Minor GC 存活进 Survivor（年龄 1）→ 每熬过一次 GC 年龄 +1 → 达到阈值（默认上限 15，可调）晋升老年代。
- 三条捷径：大对象直接进老年代；**动态年龄判定**（Survivor 中同龄对象总大小超一半，≥ 该年龄的全部晋升）；Survivor 放不下的直接担保进老年代。

#### 展开讲

**为什么复制算法适合新生代**：复制算法的成本只和**存活对象**成正比。新生代 98% 都活不过第一轮，把极少数幸存者从 Eden 拷到 Survivor，再整体清空 Eden，又快又无碎片。两块 Survivor（S0/S1）轮换使用，任何时刻总有一块是空的，这就是经典的 8:1:1 布局。老年代对象存活率高，复制不划算，改用标记-清除（有碎片）或标记-整理（搬移成本高）。

**年龄为什么最大 15**：年龄记在对象头 Mark Word 里，只有 **4 个 bit**，最大 1111 = 15。`-XX:MaxTenuringThreshold` 设 20 会直接报错。注意默认值受收集器与自适应策略影响，不能一概说"默认就是 15"。

**动态年龄判定**（很多人不知道的加分点）：Minor GC 时按年龄从小到大累加 Survivor 里对象的大小，累加到某个年龄超过 Survivor 的一半（TargetSurvivorRatio 默认 50%），就取"该年龄"与 MaxTenuringThreshold 的较小值作为新晋升阈值——**不用等熬满 15 次**，一批同龄对象就能提前集体晋升。设计意图：防止 Survivor 被塞爆。

```text
new 对象 ──→ Eden ──Minor GC 存活──→ S0（年龄1）
                │                        │ 下次 GC
                │ 大对象                  ↓
                ↓                     S1（年龄2）…… 反复横跳
             老年代 ←──年龄≥阈值 / 动态年龄 / Survivor 装不下──┘
```

#### 高频追问

**Q：为什么需要两块 Survivor？**
一块的话，复制后新旧对象混在一起产生碎片；两块轮换，复制目标永远是空区，紧凑无碎片。代价是 10% 空间闲置，换来分配速度。

**Q：Minor GC、Major GC、Full GC 怎么区分？**
Minor/Young GC 只收新生代；Major GC 常指老年代回收（语境有歧义）；Full GC 收整堆 + 方法区。面试重点是触发条件：Eden 满触发 Minor，晋升失败/空间不足/显式 System.gc() 等触发 Full。

**Q：对象一定先在 Eden 分配吗？**
不一定。超过 PretenureSizeThreshold 的大对象直接进老年代（避免在 Eden 和 Survivor 间来回大拷贝），这是 G1 之前经典分代收集器的行为；G1 有专门的 Humongous 区处理大对象。

---

### 12. 类加载器与双亲委派模型

**场景还原**：JVM 收尾题。"说一下双亲委派"背流程不难，难的是后两刀："为什么要这么设计？""什么场景要打破它、怎么打破？"——Tomcat 是标准答案素材。

#### 三句话版本

- 三层内置加载器：Bootstrap（JVM 内置，加载核心类库，Java 里表现为 null）→ Extension/Platform（扩展/平台类）→ Application（classpath 应用类），可再加自定义加载器。
- 双亲委派：加载请求**先逐级向上委派**，父加载器能加载就加载，加载不了才轮到自己——"自底向上查缓存，自顶向下试加载"。
- 目的：**安全**（自定义 java.lang.String 永远会被 Bootstrap 拦下，核心类库不可冒充）+ **唯一性**（同一个类只被加载一次，避免类型混乱）。

#### 展开讲

**先明确"类相同"的判定**：JVM 里两个类相等，要求**全限定名相同且加载它的 ClassLoader 是同一个**。同一个 .class 被两个不同加载器加载，得到的 Class 对象互不相等，instanceof 判 false——这是理解一切类隔离问题的钥匙。

**loadClass 的骨架**（双亲委派就写在这几行里）：

```java
protected Class<?> loadClass(String name, boolean resolve) {
    // 1. 先查这个加载器是否已经加载过该类（缓存）
    Class<?> c = findLoadedClass(name);
    if (c == null) {
        try {
            if (parent != null) c = parent.loadClass(name, false); // 2. 委派给父加载器
            else c = findBootstrapClassOrNull(name);               //    没有父就找 Bootstrap
        } catch (ClassNotFoundException ignored) { }
        if (c == null) c = findClass(name);   // 3. 父加载器都失败，才自己找（自定义加载器重写这里）
    }
    return c;
}
```

**怎么打破**：重写 `loadClass()`（而不是 findClass），改成"先自己加载、再考虑委派"。典型场景 **Tomcat**：一个容器跑多个 Web 应用，可能依赖同一个库的不同版本；每个应用一个 WebAppClassLoader，**优先加载自己 /WEB-INF 下的类**，实现应用间类隔离——按标准双亲委派，两个应用会被同一个父加载器加载同一份类，版本冲突无解。类似的还有 JDBC 的 SPI（线程上下文类加载器）、OSGi/热部署。

**注意**：双亲委派是 JDK 的**推荐实现**而非 JVM 强制规范；另外"双亲"是翻译习惯，实际只有一条 parent 链（组合而非继承），没有"父""母"两个加载器。

#### 高频追问

**Q：自定义类加载器该重写哪个方法？**
遵守双亲委派重写 `findClass()`（只定义"怎么找字节码"）；要打破委派才重写 `loadClass()`。面试常拿这两个方法设陷阱。

**Q：自己写一个 java.lang.String 放进 classpath 会怎样？**
永远不会被加载：请求委派到 Bootstrap，它加载了官方 String 就返回；就算绕开委派自定义加载，JVM 对 java.* 包也有保护，直接抛 SecurityException。

**Q：类加载的完整生命周期？**
加载 → 验证 → 准备（静态变量赋零值）→ 解析（符号引用转直接引用）→ 初始化（执行 clinit，静态变量赋真值/静态块）→ 使用 → 卸载。"准备阶段赋零值、初始化阶段赋真值"是高频陷阱点。

---

## 来源与致谢

本篇考点范围与知识组织参考了以下开源项目/公开资料，正文与代码为本仓库原创重写：

- [JavaGuide（Snailclimb）](https://github.com/Snailclimb/JavaGuide)：[Java 基础(上)](https://javaguide.cn/java/basis/java-basic-questions-01.html)、[Java 基础(中)](https://javaguide.cn/java/basis/java-basic-questions-02.html)、[HashMap 源码分析](https://javaguide.cn/java/collection/hashmap-source-code.html)、[ConcurrentHashMap 源码分析](https://javaguide.cn/java/collection/concurrent-hash-map-source-code.html)、[并发面试题(中)](https://javaguide.cn/java/concurrent/java-concurrent-questions-02.html)、[线程池详解](https://javaguide.cn/java/concurrent/java-thread-pool-summary.html)、[Java 内存区域详解](https://javaguide.cn/java/jvm/memory-area.html)、[类加载器详解](https://javaguide.cn/java/jvm/classloader.html)
- [advanced-java（doocs）](https://github.com/doocs/advanced-java)：高并发/分布式方向的延伸题库（本仓库数据库与工程章节已覆盖部分主题）
- [CS-Notes（CyC2018）](https://github.com/CyC2018/CS-Notes)：计算机基础与 Java 知识体系参考
- 《阿里巴巴 Java 开发手册》：包装类 equals 比较、禁用 Executors 等强制条款