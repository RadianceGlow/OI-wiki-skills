# 搜索选型索引（项目辅助索引）

以下为候选导航而非已验证的解题结论。请阅读原文核对适用条件、复杂度与证明。

| 问题特征 | 候选知识 | 核对条件 |
|---|---|---|
| 遍历状态空间或枚举可行解 | [DFS（搜索）](../../docs/search/dfs.md)；[回溯法](../../docs/search/backtracking.md) | 状态数、重复状态、剪枝 |
| 无权状态图最短步数 | [BFS（搜索）](../../docs/search/bfs.md)；[双向搜索](../../docs/search/bidirectional.md) | 边权、可逆性和搜索边界 |
| 有估价函数的最短路径搜索 | [启发式搜索](../../docs/search/heuristic.md)；[A*](../../docs/search/astar.md)；[IDA*](../../docs/search/idastar.md) | 估价性质、内存、终止条件 |
| 限制深度逐步扩展 | [迭代加深搜索](../../docs/search/iterative.md)；[IDA*](../../docs/search/idastar.md) | 深度上界、重复搜索成本 |
| 精确覆盖 | [Dancing Links](../../docs/search/dlx.md) | 约束建模与覆盖关系 |
| 对抗博弈树搜索 | [Alpha–Beta 剪枝](../../docs/search/alpha-beta.md) | 极大极小模型、剪枝条件 |
| 状态空间过大需要减少搜索 | [优化](../../docs/search/opt.md) | 剪枝安全性及状态表示 |

## 完整导航

其余主题按 [INDEX.md](INDEX.md) 及 [GLOSSARY.md](GLOSSARY.md) 定位；避免把本表当作完整算法分类。
