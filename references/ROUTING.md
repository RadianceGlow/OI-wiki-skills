# 跨领域组合检索路线（项目辅助）

先依据问题操作、约束和目标选出候选模块，再读取各篇原文。以下仅为检索入口，组合方式须由 Agent 论证。

| 问题特征 | 优先知识 | 扩展知识 |
|---|---|---|
| 树上路径修改与查询 | [树链剖分](docs/graph/hld.md) | [线段树基础](docs/ds/seg.md) |
| 连通性与最小生成树 | [并查集](docs/ds/dsu.md) | [最小生成树](docs/graph/mst.md) |
| 扫描线维护区间覆盖 | [扫描线](docs/geometry/scanning.md) | [线段树基础](docs/ds/seg.md) |
| 逆序对统计 | [归并排序](docs/basic/merge-sort.md) | [树状数组](docs/ds/fenwick.md) |
| 模运算与快速幂 | [快速幂](docs/math/binary-exponentiation.md) | [模逆元](docs/math/number-theory/inverse.md) |
| 树上离线询问 | [树上莫队](docs/misc/mo-algo-on-tree.md) | [最近公共祖先](docs/graph/lca.md) |
| 分块与莫队 | [分块思想](docs/ds/decompose.md) | [普通莫队算法](docs/misc/mo-algo.md) |
| 记忆化与搜索 | [记忆化搜索](docs/dp/memo.md) | [优化](docs/search/opt.md) |
| 位操作与状态压缩 | [位操作](docs/math/bit.md) | [状压 DP](docs/dp/state.md) |

需要更多候选时查各模块选型索引与跨领域引用。不要把引用关系视为适用条件或证明。
