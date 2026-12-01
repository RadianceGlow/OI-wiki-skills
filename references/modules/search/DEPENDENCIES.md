# 文档依赖清单

静态原文链接记录，不代表严格前置知识关系。P07 已合并；原文链接保留。

## 当前模块文章引用

- [双向搜索](../../docs/search/bidirectional.md) 原文 L9 → [BFS（搜索）](../../docs/search/bfs.md)；`./bfs.md`
- [双向搜索](../../docs/search/bidirectional.md) 原文 L9 → [DFS（搜索）](../../docs/search/dfs.md)；`./dfs.md`
- [A*](../../docs/search/astar.md) 原文 L3 → [BFS（搜索）](../../docs/search/bfs.md)；`./bfs.md`
- [A*](../../docs/search/astar.md) 原文 L17 → [BFS（搜索）](../../docs/search/bfs.md)；`./bfs.md`
- [IDA*](../../docs/search/idastar.md) 原文 L1 → [A*](../../docs/search/astar.md)；`./astar.md`
- [IDA*](../../docs/search/idastar.md) 原文 L1 → [迭代加深搜索](../../docs/search/iterative.md)；`./iterative.md`
- [回溯法](../../docs/search/backtracking.md) 原文 L5 → [DFS（搜索）](../../docs/search/dfs.md)；`./dfs.md`
- [回溯法](../../docs/search/backtracking.md) 原文 L5 → [BFS（搜索）](../../docs/search/bfs.md)；`./bfs.md`
- [Dancing Links](../../docs/search/dlx.md) 原文 L132 → [Dancing Links](../../docs/search/dlx.md)；`#x-算法`
- [Dancing Links](../../docs/search/dlx.md) 原文 L296 → [Dancing Links](../../docs/search/dlx.md)；`#过程`
- [Dancing Links](../../docs/search/dlx.md) 原文 L540 → [A*](../../docs/search/astar.md)；`astar.md`

## 原跨模块引用

统一知识库已将九模块合并；跨领域引用的实际状态与章节行号见下列记录。

- [DFS（搜索）](../../docs/search/dfs.md) 正文 L3（原文 L3） → [DFS（图论）](../../docs/graph/dfs.md)
- [BFS（搜索）](../../docs/search/bfs.md) 正文 L3（原文 L3） → [BFS（图论）](../../docs/graph/bfs.md)
- [双向搜索](../../docs/search/bidirectional.md) 正文 L134（原文 L53） → [二分](../../docs/basic/binary.md)
- [A*](../../docs/search/astar.md) 正文 L17（原文 L17） → [最短路](../../docs/graph/shortest-path.md)；原锚点 `#dijkstra-算法`；L334 Dijkstra 算法
- [A*](../../docs/search/astar.md) 正文 L37（原文 L37） → [k 短路](../../docs/graph/kth-path.md)
- [优化](../../docs/search/opt.md) 正文 L33（原文 L33） → [记忆化搜索](../../docs/dp/memo.md)

## 外部代码片段来源

| 文档 | 输出行 | 代码来源 | 源码行 |
|---|---|---|---|
| [DFS（搜索）](../../docs/search/dfs.md) | 125–155 | [docs/search/code/dfs/dfs_1.cpp](../../docs/search/code/dfs/dfs_1.cpp) | 1–31 |
| [BFS（搜索）](../../docs/search/bfs.md) | 25–73 | [docs/search/code/bfs/bfs-1.cpp](../../docs/search/code/bfs/bfs-1.cpp) | 1–49 |
| [BFS（搜索）](../../docs/search/bfs.md) | 86–118 | [docs/search/code/bfs/bfs-2.cpp](../../docs/search/code/bfs/bfs-2.cpp) | 1–33 |
| [双向搜索](../../docs/search/bidirectional.md) | 47–128 | [docs/search/code/bidirectional/bidirectional_1.cpp](../../docs/search/code/bidirectional/bidirectional_1.cpp) | 1–82 |
| [双向搜索](../../docs/search/bidirectional.md) | 162–216 | [docs/search/code/bidirectional/bidirectional_2.cpp](../../docs/search/code/bidirectional/bidirectional_2.cpp) | 1–55 |
| [启发式搜索](../../docs/search/heuristic.md) | 25–67 | [docs/search/code/heuristic/heuristic_1.cpp](../../docs/search/code/heuristic/heuristic_1.cpp) | 1–43 |
| [A*](../../docs/search/astar.md) | 57–136 | [docs/search/code/astar/astar_1.cpp](../../docs/search/code/astar/astar_1.cpp) | 1–80 |
| [IDA*](../../docs/search/idastar.md) | 144–205 | [docs/search/code/idastar/idastar_1.cpp](../../docs/search/code/idastar/idastar_1.cpp) | 1–62 |
| [回溯法](../../docs/search/backtracking.md) | 51–89 | [docs/search/code/backtracking/backtracking_1.cpp](../../docs/search/code/backtracking/backtracking_1.cpp) | 1–39 |
| [回溯法](../../docs/search/backtracking.md) | 97–151 | [docs/search/code/backtracking/backtracking_2.cpp](../../docs/search/code/backtracking/backtracking_2.cpp) | 1–55 |
| [Dancing Links](../../docs/search/dlx.md) | 546–635 | [docs/search/code/dlx/dlx_1.cpp](../../docs/search/code/dlx/dlx_1.cpp) | 1–90 |
| [Dancing Links](../../docs/search/dlx.md) | 684–795 | [docs/search/code/dlx/dlx_2.cpp](../../docs/search/code/dlx/dlx_2.cpp) | 1–112 |
| [Dancing Links](../../docs/search/dlx.md) | 809–931 | [docs/search/code/dlx/dlx_3.cpp](../../docs/search/code/dlx/dlx_3.cpp) | 1–123 |
| [Dancing Links](../../docs/search/dlx.md) | 970–1138 | [docs/search/code/dlx/dlx_4.cpp](../../docs/search/code/dlx/dlx_4.cpp) | 1–169 |
| [优化](../../docs/search/opt.md) | 124–172 | [docs/search/code/opt/opt_1.cpp](../../docs/search/code/opt/opt_1.cpp) | 1–49 |
