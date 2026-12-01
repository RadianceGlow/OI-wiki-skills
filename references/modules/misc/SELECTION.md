# 杂项选型索引（项目辅助索引）

以下为候选导航而非已验证的解题结论。请阅读原文核对适用条件、复杂度与证明。

| 问题特征 | 候选知识 | 核对条件 |
|---|---|---|
| 压缩值域或线性双指针扫描 | [离散化](../../docs/misc/discrete.md)；[双指针](../../docs/misc/two-pointer.md) | 是否保序、窗口性质 |
| 离线处理多维偏序或批量判定 | [离线算法简介](../../docs/misc/offline.md)；[CDQ 分治](../../docs/misc/cdq-divide.md)；[整体二分](../../docs/misc/parallel-binsearch.md) | 时间维度、单调性、回滚 |
| 离线区间查询且可维护增删 | [莫队算法简介](../../docs/misc/mo-algo-intro.md)；[普通莫队算法](../../docs/misc/mo-algo.md)；[带修改莫队](../../docs/misc/modifiable-mo-algo.md)；[树上莫队](../../docs/misc/mo-algo-on-tree.md)；[回滚莫队](../../docs/misc/rollback-mo-algo.md)；[二维莫队](../../docs/misc/mo-algo-2dimen.md)；[莫队二次离线](../../docs/misc/mo-algo-secondary-offline.md)；[莫队配合 bitset](../../docs/misc/mo-algo-with-bitset.md) | 修改、树结构、增删代价 |
| 最优化比值 | [分数规划](../../docs/misc/frac-programming.md) | 分母、单调性、精度 |
| 随机化或启发式优化 | [随机函数](../../docs/misc/random.md)；[随机化技巧](../../docs/misc/rand-technique.md)；[爬山算法](../../docs/misc/hill-climbing.md)；[模拟退火](../../docs/misc/simulated-annealing.md) | 随机假设、最优性保证、预算 |
| 矩阵中满足条件的最大区域 | [悬线法](../../docs/misc/hoverline.md) | 连续性、合法区域 |
| 有限状态、表达式处理 | [有限状态自动机](../../docs/misc/fsm.md)；[表达式求值](../../docs/misc/expression.md) | 状态定义、运算符优先级 |
| 循环删除、主元素或任务排序 | [约瑟夫问题](../../docs/misc/josephus.md)；[主元素问题](../../docs/misc/main-element.md)；[在一台机器上规划任务](../../docs/misc/job-order.md) | 约束和最优性证明 |
| 区间赋值及颜色段维护 | [珂朵莉树/颜色段均摊](../../docs/misc/odt.md) | 操作分布、均摊假设 |
| 精度或空间优化 | [Kahan 求和](../../docs/misc/kahan-summation.md)；[空间优化简介](../../docs/misc/space-optimization.md) | 误差、内存、时间代价 |

## 完整导航

其余主题按 [INDEX.md](INDEX.md) 及 [GLOSSARY.md](GLOSSARY.md) 定位；避免把本表当作完整算法分类。
