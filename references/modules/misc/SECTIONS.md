# 章节定位

行号对应本包规范化后的 Markdown。

## [杂项简介](../../docs/misc/index.md)

- 无显式 Markdown 标题，直接读取全文。

## [离散化](../../docs/misc/discrete.md)

- L3: 简介
- L11: 实现
  - L15: 方法一
  - L53: 方法二
  - L81: 复杂度
- L91: 习题

## [双指针](../../docs/misc/two-pointer.md)

- L3: 引入
- L11: 维护区间信息
  - L15: 例题 1
    - L22: 过程
    - L26: 实现
  - L43: 例题 2
    - L50: 过程
  - L55: 习题
- L59: 子序列匹配
  - L64: 过程
  - L68: 实现
- L93: 利用序列有序性
  - L100: 过程
  - L112: 实现
  - L134: 习题
- L138: 在单向链表中找环
  - L140: 过程
  - L159: 实现

## [离线算法简介](../../docs/misc/offline.md)

- 无显式 Markdown 标题，直接读取全文。

## [CDQ 分治](../../docs/misc/cdq-divide.md)

- L3: 简介
- L13: 解决和点对有关的问题
  - L37: 例题
- L298: CDQ 分治优化 1D/1D 动态规划的转移
  - L323: 转移过程的正确性证明
  - L357: 例题
- L537: 将动态问题转化为静态问题
  - L552: 例题
- L1098: 参考资料与注释

## [整体二分](../../docs/misc/parallel-binsearch.md)

- L1: 引入
- L13: 解释
- L24: 过程
  - L32: 查询全局第 k 小
  - L88: 查询区间第 k 小
  - L244: 带修区间第 k 小
  - L309: 针对静态序列的优化
  - L389: 区间前驱后继
  - L401: 构造单调性序列
  - L441: 参考习题
- L448: 参考资料与注释

## [莫队算法简介](../../docs/misc/mo-algo-intro.md)

- 无显式 Markdown 标题，直接读取全文。

## [普通莫队算法](../../docs/misc/mo-algo.md)

- L3: 形式
- L7: 解释
- L11: 排序方法
- L15: 实现
- L36: 复杂度分析
- L89: 例题 & 代码
  - L96: 过程
  - L152: 实现
- L219: 普通莫队的优化
  - L221: 过程
  - L237: 实现
- L273: 参考资料

## [带修改莫队](../../docs/misc/modifiable-mo-algo.md)

- L5: 特点
- L70: 例题
  - L82: 过程
  - L101: 实现

## [树上莫队](../../docs/misc/mo-algo-on-tree.md)

- L3: 括号序树上莫队
  - L11: 过程
  - L28: 例题
    - L37: 过程
    - L55: 实现
- L216: 真·树上莫队
  - L222: 询问的排序
  - L244: 指针的移动
    - L246: 过程
    - L258: 实现
  - L304: 时间复杂度
  - L315: 例题「WC2013」糖果公园

## [回滚莫队](../../docs/misc/rollback-mo-algo.md)

- L3: 引入
- L9: 例题 \[JOISC 2014 Day1 历史研究\](https://loj.ac/problem/2874)
- L15: 过程
- L27: 复杂度证明
- L34: 实现
- L136: 参考资料

## [二维莫队](../../docs/misc/mo-algo-2dimen.md)

- L5: 块长选定
- L17: 例题 1
- L112: 例题 2

## [莫队二次离线](../../docs/misc/mo-algo-secondary-offline.md)

- L3: 综述
- L17: 例题

## [莫队配合 bitset](../../docs/misc/mo-algo-with-bitset.md)

- L5: 例题 \[「Ynoi2016」掉进兔子洞\](https://www.luogu.com.cn/problem/P4688)
- L96: 习题

## [分数规划](../../docs/misc/frac-programming.md)

- L13: 求解
  - L15: 二分法
  - L30: Dinkelbach 算法
- L34: 例题
- L276: 习题
- L284: 参考资料与注释

## [随机函数](../../docs/misc/random.md)

- L1: 概述
  - L5: 随机数与伪随机数
- L20: 随机数生成方法
  - L22: `rand`
  - L43: 预定义随机数生成器
    - L50: 梅森缠绕器
    - L77: 线性同余随机数生成器
  - L137: 随机数引擎适配器
  - L159: 非确定随机数的均匀分布整数随机数生成器
  - L202: 随机数分布
  - L230: 其他实现方法
    - L234: Xorshift
    - L283: SplitMix
    - L339: 时滞斐波那契随机数生成器
- L395: 随机算法
  - L399: `random_shuffle`
  - L416: `shuffle`
  - L508: `sample`
- L539: 参考资料与注释

## [随机化技巧](../../docs/misc/rand-technique.md)

- L3: 概述
- L17: 用随机集合覆盖目标元素
  - L21: 例：三部图的判定
  - L40: 例：\[CodeChef SELEDGE\](https://www.codechef.com/problems/SELEDGE)
- L78: 用随机元素命中目标集合
  - L82: 例：\[Gym 101550I\](https://codeforces.com/gym/101550/attachments)
  - L122: 例：\[CSES 1685 New Flight Routes\](https://cses.fi/problemset/task/1685)
- L178: 用随机化获得随机数据的性质
  - L182: 例：随机增量法
  - L188: 例：\[TopCoder MagicMolecule\](https://archive.topcoder.com/ProblemStatement/pm/11705) 随机化解法
- L218: 随机化用于哈希
  - L220: 例：\[UOJ #207 共价大爷游长沙\](https://uoj.ac/problem/207)
  - L242: 例：\[CodeChef PANIC\](https://www.codechef.com/problems/PANIC) 及其错误率分析
  - L280: 例：\[UOJ #552 同构判定鸭\](https://uoj.ac/problem/552) 及其错误率分析
  - L342: 例：（\*）子矩阵不同元素个数
- L376: 随机化在算法中的其他应用
  - L385: 例：\[「TJOI2015」线性代数\](https://loj.ac/problem/2100)
  - L431: 例：（\*）随机堆\[^ref3\]
- L478: 与随机性有关的证明技巧
  - L484: 概率上界的分析
  - L495: 「耦合」思想
    - L499: 引子：随机图的连通性
    - L515: 应用：\[NERC 2019 Problem G: Game Relics\](https://codeforces.com/contest/1267/problem/G)
- L579: 参考资料

## [爬山算法](../../docs/misc/hill-climbing.md)

- L1: 简介
- L19: 具体实现
- L27: 例题
- L137: 优化
- L143: 劣势

## [模拟退火](../../docs/misc/simulated-annealing.md)

- L1: 引入
- L5: 解释
  - L14: 过程
  - L30: 如何退火（降温）
- L42: 实现
- L102: 一些技巧
  - L104: 分块模拟退火
  - L110: 卡时
- L118: 习题

## [悬线法](../../docs/misc/hoverline.md)

- L3: 引入
- L13: 例题
  - L24: 过程
  - L34: 实现
- L113: 最大子矩形
- L154: 习题

## [有限状态自动机](../../docs/misc/fsm.md)

- L7: 自动机入门
- L45: 确定性有限状态自动机
- L110: 非确定性有限状态自动机
- L142: DFA 与 NFA 的等价性
- L159: 计算 DFA 与 NFA 的时间复杂度
- L165: 正则表达式与正则语言
  - L169: 正则表达式
  - L204: 正则语言
- L238: Myhill–Nerode 定理
  - L267: 例题
  - L502: 习题
- L507: DFA 最小化
  - L666: 例题
  - L860: 习题
- L865: 自动机常见应用
  - L869: 字典树
  - L873: KMP 自动机
  - L888: AC 自动机
  - L892: 后缀自动机
  - L896: 广义后缀自动机
  - L902: 回文自动机
  - L910: 序列自动机
  - L914: DP 套 DP
- L918: 后缀链接
- L924: 拓展阅读

## [计算理论基础](../../docs/misc/cc-basic.md)

- L7: 问题
  - L9: 语言
  - L19: 判定问题
  - L27: 功能性问题
- L35: 图灵机
  - L37: 确定性图灵机
  - L63: 非确定性图灵机
  - L71: 多带图灵机
  - L79: 图灵机的编码
  - L85: 通用图灵机
- L94: 可计算性
  - L96: 不可计算问题
  - L102: 停机问题
- L123: 丘奇 - 图灵论题
- L134: 复杂度类
  - L138: R 和 RE
  - L150: DTIME
  - L154: P
  - L164: EXPTIME
  - L174: NTIME
  - L178: NP
    - L188: NP-hard
    - L194: NP-complete
    - L204: co-NP
    - L210: NP-intermediate
  - L218: NEXPTIME
  - L226: #P
  - L232: DSPACE
  - L244: NSPACE
- L258: 多项式时间
  - L264: Strongly polynomial time 强多项式时间
  - L272: Weakly polynomial time 弱多项式时间
  - L278: Pseudo-polynomial time 伪多项式时间
- L286: 可构造函数
  - L288: 时间可构造函数
  - L296: 空间可构造函数
- L302: 复杂度类之间的关系
  - L304: 时间谱系定理
    - L306: 确定性时间谱系定理
    - L325: 非确定性时间谱系定理
  - L331: 空间谱系定理
  - L339: 萨维奇定理
  - L351: P?=NP
- L366: 参考资料

## [字节顺序](../../docs/misc/endianness.md)

- L3: 简介
- L7: 分类
  - L13: 小端序
  - L23: 大端序
  - L33: 两种顺序的区别
- L39: 顺序选择惯例

## [约瑟夫问题](../../docs/misc/josephus.md)

- L3: 问题描述
- L9: 过程
  - L11: 朴素算法
  - L15: 简单优化
  - L19: 线性算法
  - L38: 对数算法

## [表达式求值](../../docs/misc/expression.md)

- L9: 表达式树与逆波兰表达式
- L47: 只含左结合的二元运算符的含括号表达式
  - L138: 一元运算符与右结合的运算符
- L273: 参考资料
- L277: 延伸阅读
- L282: 习题

## [在一台机器上规划任务](../../docs/misc/job-order.md)

- L9: 特殊的代价函数
  - L11: 线性代价函数
  - L29: 指数代价函数
  - L35: 相同的单增函数
- L39: Livshits–Kladov 定理

## [主元素问题](../../docs/misc/main-element.md)

- L3: 问题介绍
- L7: 做法
  - L9: 离线算法
  - L15: 在线算法
- L26: 例题
- L97: 参考资料

## [Garsia–Wachs 算法](../../docs/misc/garsia-wachs.md)

- L1: 简介
- L5: 问题描述
  - L9: 最优二叉查找树
  - L13: 字母霍夫曼码
- L17: 过程
- L41: 应用
- L48: 例题
- L61: 参考资料与拓展阅读

## [15-puzzle](../../docs/misc/15-puzzle.md)

- L1: 简介
- L12: 定义
- L18: 可解性证明
- L22: 算法
  - L32: 群理论
- L36: 习题
- L43: 参考资料与拓展阅读

## [Kahan 求和](../../docs/misc/kahan-summation.md)

- L1: 引入
- L7: 舍入误差
- L17: 过程
- L23: 实现
- L40: 习题
- L50: 编程语言的求和
- L56: 参考资料与注释

## [珂朵莉树/颜色段均摊](../../docs/misc/odt.md)

- L1: 简介
- L7: 实现（std::set）
  - L9: 结点类型
  - L29: 结点存储
  - L35: split 操作
  - L55: assign 操作
  - L80: perform 操作
- L97: 实现（std::map）
  - L101: 结点存储
  - L107: split 操作
  - L130: assign 操作
  - L146: perform 操作
- L160: 实现（链表）
  - L164: 结点存储
  - L181: split 操作
  - L214: assign 操作
  - L227: perform 操作
- L238: 复杂度分析
  - L240: perform 以后立即对同一区间调用 assign
  - L244: perform 以后不进行 assign
- L250: 习题
- L258: 扩展阅读
- L262: 参考资料和注释

## [空间优化简介](../../docs/misc/space-optimization.md)

- L3: 信息熵
  - L24: 例题
- L38: 常见技巧
  - L40: 避免存储不必要的数据
  - L49: 利用数据特性
- L91: 习题
- L96: 参考资料与拓展阅读

