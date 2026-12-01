# 图论选型索引（项目辅助索引）

以下为候选导航而非已验证的解题结论。请阅读原文核对适用条件、复杂度与证明。

| 问题特征 | 候选知识 | 核对条件 |
|---|---|---|
| 图遍历、连通或无权最短路 | [图论相关概念](../../docs/graph/concept.md)；[图的存储](../../docs/graph/save.md)；[DFS（图论）](../../docs/graph/dfs.md)；[BFS（图论）](../../docs/graph/bfs.md) | 有向性、规模、边权 |
| 树上祖先、路径或子树查询 | [最近公共祖先](../../docs/graph/lca.md)；[树链剖分](../../docs/graph/hld.md)；[树上启发式合并](../../docs/graph/dsu-on-tree.md)；[虚树](../../docs/graph/virtual-tree.md) | 根、更新与查询类型 |
| 树的距离、中心和分治 | [树的直径](../../docs/graph/tree-diameter.md)；[树的中心](../../docs/graph/tree-center.md)；[树的重心](../../docs/graph/tree-centroid.md)；[树分治](../../docs/graph/tree-divide.md)；[动态树分治](../../docs/graph/dynamic-tree-divide.md) | 边权、树结构、动态要求 |
| 有向无环依赖 | [有向无环图](../../docs/graph/dag.md)；[拓扑排序](../../docs/graph/topo.md) | 是否有环、拓扑顺序 |
| 带权最短路及差分约束 | [最短路](../../docs/graph/shortest-path.md)；[差分约束](../../docs/graph/diff-constraints.md)；[k 短路](../../docs/graph/kth-path.md)；[同余最短路](../../docs/graph/mod-shortest-path.md) | 负权、负环、单源或多源 |
| 最小代价连通或有向生成树 | [最小生成树](../../docs/graph/mst.md)；[最小树形图](../../docs/graph/dmst.md)；[最小直径生成树](../../docs/graph/mdst.md)；[斯坦纳树](../../docs/graph/steiner-tree.md) | 无向/有向、连通性、目标函数 |
| 强连通、割点桥、双连通 | [强连通分量](../../docs/graph/scc.md)；[双连通分量](../../docs/graph/bcc.md)；[割点和桥](../../docs/graph/cut.md)；[圆方树](../../docs/graph/block-forest.md)；[点/边连通度](../../docs/graph/connectivity.md) | 图类型、点/边连通 |
| 布尔二元约束可满足性 | [2-SAT](../../docs/graph/2-sat.md) | 蕴含关系和 SCC |
| 遍历每条边或每个点的路径 | [欧拉图](../../docs/graph/euler.md)；[哈密顿图](../../docs/graph/hamilton.md) | 路径定义、存在条件 |
| 容量约束、最小割、费用 | [网络流简介](../../docs/graph/flow.md)；[最大流](../../docs/graph/flow/max-flow.md)；[最小割](../../docs/graph/flow/min-cut.md)；[费用流](../../docs/graph/flow/min-cost.md)；[上下界网络流](../../docs/graph/flow/bound.md)；[Stoer–Wagner 算法](../../docs/graph/stoer-wagner.md) | 容量、费用、上下界、源汇 |
| 配对或分配优化 | [图匹配](../../docs/graph/graph-matching/graph-match.md)；[二分图最大匹配](../../docs/graph/graph-matching/bigraph-match.md)；[二分图最大权匹配](../../docs/graph/graph-matching/bigraph-weight-match.md)；[一般图最大匹配](../../docs/graph/graph-matching/general-match.md)；[一般图最大权匹配](../../docs/graph/graph-matching/general-weight-match.md)；[稳定匹配](../../docs/graph/graph-matching/stable-match.md) | 二分或一般图、权重、稳定性 |

## 完整导航

其余主题按 [INDEX.md](INDEX.md) 及 [GLOSSARY.md](GLOSSARY.md) 定位；避免把本表当作完整算法分类。
