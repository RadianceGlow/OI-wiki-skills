# 动态规划选型索引（项目辅助索引）

以下为候选导航而非已验证的解题结论。请阅读原文核对适用条件、复杂度与证明。

| 问题特征 | 候选知识 | 核对条件 |
|---|---|---|
| 具有重叠子问题与最优子结构 | [动态规划基础](../../docs/dp/basic.md)；[记忆化搜索](../../docs/dp/memo.md) | 状态、转移、拓扑顺序 |
| 物品选择与容量约束 | [背包 DP 基础](../../docs/dp/knapsack/basic.md)；[背包 DP 进阶](../../docs/dp/knapsack/advanced.md) | 物品数量、容量、是否恰好装满 |
| 连续区间合并或分割 | [区间 DP](../../docs/dp/interval.md)；[四边形不等式优化](../../docs/dp/opt/quadrangle.md) | 区间转移和优化成立条件 |
| 有向无环依赖或树结构 | [DAG 上的 DP](../../docs/dp/dag.md)；[树形 DP](../../docs/dp/tree.md) | 依赖顺序、根和子树状态 |
| 集合或边界连通状态较小 | [状压 DP](../../docs/dp/state.md)；[插头 DP](../../docs/dp/plug.md) | 状态数量、连通编码 |
| 按数字位施加约束 | [数位 DP](../../docs/dp/number.md) | 前导零、上界、状态含义 |
| 计数或随机过程 | [计数 DP](../../docs/dp/count.md)；[概率 DP](../../docs/dp/probability.md) | 计数重叠、概率转移 |
| 修改输入后维护 DP | [动态 DP](../../docs/dp/dynamic.md) | 转移结构及更新复杂度 |
| 转移存在单调性、线性形式或参数凸性 | [DP 优化简介](../../docs/dp/opt/dp-opt.md)；[单调队列/单调栈优化](../../docs/dp/opt/monotonic-queue-stack.md)；[斜率优化](../../docs/dp/opt/slope.md)；[四边形不等式优化](../../docs/dp/opt/quadrangle.md)；[Slope Trick 优化](../../docs/dp/opt/slope-trick.md)；[WQS 二分](../../docs/dp/opt/wqs-binary-search.md)；[状态设计优化](../../docs/dp/opt/state.md) | 分别证明优化所需性质 |

## 完整导航

其余主题按 [INDEX.md](INDEX.md) 及 [GLOSSARY.md](GLOSSARY.md) 定位；避免把本表当作完整算法分类。
