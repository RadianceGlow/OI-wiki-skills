# 数据结构选型（项目辅助索引）

先按操作约束选择候选，再读原文确认适用条件及复杂度；以下不是唯一选型或正确性证明。

| 问题特征 | 候选知识 | 核对条件 |
|---|---|---|
| 后进先出、括号匹配等 | [栈](../../docs/ds/stack.md) | 栈的基本操作；具体应用结合题意推导。 |
| 先进先出、双端插入删除 | [队列](../../docs/ds/queue.md) | 区分普通队列、双端队列与循环队列。 |
| 动态节点相邻关系、插入删除 | [链表](../../docs/ds/linked-list.md) | 已知节点位置时考虑链表；定位开销另算。 |
| 键值查找、哈希冲突 | [哈希表](../../docs/ds/hash.md) | 检查哈希函数、冲突解决、最坏情况。 |
| 集合合并、连通性查询 | [并查集](../../docs/ds/dsu.md)；[并查集复杂度](../../docs/ds/dsu-complexity.md) | 普通并查集不支持低复杂度集合分离；按需阅读路径压缩、启发式合并、带权扩展。 |
| 动态极值、优先级队列 | [堆简介](../../docs/ds/heap.md)；[二叉堆](../../docs/ds/binary-heap.md) | 读插入、删除、建堆及对顶堆。 |
| 需要合并两个堆 | [配对堆](../../docs/ds/pairing-heap.md)；[左偏树](../../docs/ds/leftist-tree.md) | 比较合并和其他操作的复杂度。 |
| 分块维护区间信息、块内排序 | [分块思想](../../docs/ds/decompose.md)；[块状数组](../../docs/ds/block-array.md)；[块状链表](../../docs/ds/block-list.md) | 检查整块及零散块操作成本。 |
| 最近更大或更小元素 | [单调栈](../../docs/ds/monotonic-stack.md) | 核对相等元素的处理方式。 |
| 滑动窗口最值 | [单调队列](../../docs/ds/monotonic-queue.md) | 维护单调性和窗口有效性。 |
| 静态区间最值 | [ST 表](../../docs/ds/sparse-table.md) | 检查幂等性及查询方法。 |
| 单点加、前缀和、区间和 | [树状数组](../../docs/ds/fenwick.md) | 检查差分能力、下标及逆运算。 |
| 区间加、区间和 | [树状数组](../../docs/ds/fenwick.md)；[线段树基础](../../docs/ds/seg.md) | 比较区间加区间和章节和线段树懒惰标记。 |
| 一般区间修改、区间查询 | [线段树基础](../../docs/ds/seg.md) | 验证信息合并、修改作用及标记复合条件。 |
| 线段树合并、分裂 | [线段树合并 & 分裂](../../docs/ds/seg-merge-split.md) | 检查权值域、节点所有权、复杂度。 |
| 直线插入及指定位置最值查询 | [李超线段树](../../docs/ds/li-chao-tree.md) | 确认函数类型与交点条件。 |
| 区间 chmin/chmax、历史最值 | [区间最值操作 & 区间历史最值](../../docs/ds/seg-beats.md) | 先确认操作组合是否属于原文支持的问题。 |
| 静态区间第 k 小 | [划分树](../../docs/ds/dividing.md)；[可持久化线段树](../../docs/ds/persistent-seg.md) | 比较划分树与可持久化线段树的空间和时间。 |
| 动态有序集合、排名、前驱后继 | [二叉搜索树 & 平衡树](../../docs/ds/bst.md)；[Treap](../../docs/ds/treap.md)；[Splay 树](../../docs/ds/splay.md)；[替罪羊树](../../docs/ds/sgt.md)；[WBLT](../../docs/ds/wblt.md)；[Size Balanced Tree](../../docs/ds/sbt.md)；[AVL 树](../../docs/ds/avl.md)；[红黑树](../../docs/ds/rbtree.md)；[左偏红黑树](../../docs/ds/llrbt.md)；[AA 树](../../docs/ds/aa-tree.md)；[跳表](../../docs/ds/skiplist.md) | 先确认重复值、复杂度要求、操作类型。 |
| 序列区间翻转、分裂与合并 | [Treap](../../docs/ds/treap.md)；[Splay 树](../../docs/ds/splay.md) | 查看无旋 Treap 与 Splay 序列操作。 |
| 按顺序构造笛卡尔树 | [笛卡尔树](../../docs/ds/cartesian-tree.md)；[单调栈](../../docs/ds/monotonic-stack.md) | 检查堆序及中序约束。 |
| 历史版本读写 | [可持久化数据结构简介](../../docs/ds/persistent.md)；[可持久化线段树](../../docs/ds/persistent-seg.md)；[可持久化平衡树](../../docs/ds/persistent-balanced.md)；[可持久化字典树](../../docs/ds/persistent-trie.md)；[可持久化可并堆](../../docs/ds/persistent-heap.md) | 先区分部分、完全可持久化及实际操作。 |
| 二维或多层区间查询 | [线段树套线段树](../../docs/ds/seg-in-seg.md)；[线段树套平衡树](../../docs/ds/balanced-in-seg.md)；[树状数组套权值线段树](../../docs/ds/seg-in-bit.md)；[分块套树状数组](../../docs/ds/bit-in-block-array.md)；[K-D Tree](../../docs/ds/kdt.md) | 区分坐标、在线性、内存与操作需求。 |
| 动态森林连通、路径或子树信息 | [Link Cut Tree](../../docs/ds/lct.md)；[Euler Tour Tree](../../docs/ds/ett.md)；[Top Tree](../../docs/ds/top-tree.md) | 按路径、子树、连通性等要求选型；阅读各自限制。 |
| 高维空间查询 | [K-D Tree](../../docs/ds/kdt.md) | 检查维数、距离定义及数据分布。 |
| 最小带权路径长度、前缀编码 | [霍夫曼树](../../docs/ds/huffman-tree.md) | 阅读霍夫曼算法和正确性证明。 |
