# 文档依赖清单

静态原文链接记录，不代表严格前置知识关系。P07 已合并；原文链接保留。

## 当前模块文章引用

- [三维计算几何基础](../../docs/geometry/3d.md) 原文 L3 → [二维计算几何基础](../../docs/geometry/2d.md)；`./2d.md`
- [凸包](../../docs/geometry/convex-hull.md) 原文 L297 → [Pick 定理](../../docs/geometry/pick.md)；`./pick.md`
- [随机增量法](../../docs/geometry/random-incremental.md) 原文 L19 → [最小圆覆盖](../../docs/geometry/smallest-enclosing-circle.md)；`smallest-enclosing-circle.md`
- [最小圆覆盖](../../docs/geometry/smallest-enclosing-circle.md) 原文 L27 → [随机增量法](../../docs/geometry/random-incremental.md)；`random-incremental.md`
- [最小圆覆盖](../../docs/geometry/smallest-enclosing-circle.md) 原文 L77 → [二维计算几何基础](../../docs/geometry/2d.md)；`./2d.md#求两条直线的交点`
- [最小圆覆盖](../../docs/geometry/smallest-enclosing-circle.md) 原文 L137 → [半平面交](../../docs/geometry/half-plane.md)；`./half-plane.md`

## 原跨模块引用

统一知识库已将九模块合并；跨领域引用的实际状态与章节行号见下列记录。

- [二维计算几何基础](../../docs/geometry/2d.md) 正文 L12（原文 L12） → [向量](../../docs/math/linear-algebra/vector.md)
- [二维计算几何基础](../../docs/geometry/2d.md) 正文 L12（原文 L12） → [弧度制与坐标系](../../docs/math/coordinate.md)；原锚点 `#平面极坐标系`；L76 平面极坐标系
- [扫描线](../../docs/geometry/scanning.md) 正文 L37（原文 L37） → [离散化](../../docs/misc/discrete.md)
- [平面最近点对](../../docs/geometry/nearest-points.md) 正文 L230（原文 L100） → [随机函数](../../docs/misc/random.md)；原锚点 `#shuffle`；L416 `shuffle`
- [平面最近点对](../../docs/geometry/nearest-points.md) 正文 L232（原文 L102） → [哈希表](../../docs/ds/hash.md)
- [最小圆覆盖](../../docs/geometry/smallest-enclosing-circle.md) 正文 L249（原文 L182） → [线性规划基础](../../docs/math/linear-programming.md)

## 外部代码片段来源

| 文档 | 输出行 | 代码来源 | 源码行 |
|---|---|---|---|
| [距离](../../docs/geometry/distance.md) | 133–149 | [docs/geometry/code/distance/distance_1.cpp](../../docs/geometry/code/distance/distance_1.cpp) | 1–17 |
| [距离](../../docs/geometry/distance.md) | 154–165 | [docs/geometry/code/distance/distance_1.py](../../docs/geometry/code/distance/distance_1.py) | 1–12 |
| [距离](../../docs/geometry/distance.md) | 310–327 | [docs/geometry/code/distance/distance_2.cpp](../../docs/geometry/code/distance/distance_2.cpp) | 1–18 |
| [距离](../../docs/geometry/distance.md) | 332–345 | [docs/geometry/code/distance/distance_2.py](../../docs/geometry/code/distance/distance_2.py) | 1–14 |
| [Pick 定理](../../docs/geometry/pick.md) | 30–69 | [docs/geometry/code/pick/pick_1.cpp](../../docs/geometry/code/pick/pick_1.cpp) | 1–40 |
| [三角剖分](../../docs/geometry/triangulation.md) | 98–307 | [docs/geometry/code/triangulation/triangulation_1.cpp:delaunay](../../docs/geometry/code/triangulation/triangulation_1.cpp) | 2–211 |
| [凸包](../../docs/geometry/convex-hull.md) | 281–396 | [docs/geometry/code/convex-hull/convex-hull_1.cpp](../../docs/geometry/code/convex-hull/convex-hull_1.cpp) | 1–116 |
| [凸包](../../docs/geometry/convex-hull.md) | 422–502 | [docs/geometry/code/3d/3d_1.cpp](../../docs/geometry/code/3d/3d_1.cpp) | 1–81 |
| [扫描线](../../docs/geometry/scanning.md) | 41–102 | [docs/geometry/code/scanning/scanning_1.cpp](../../docs/geometry/code/scanning/scanning_1.cpp) | 1–62 |
| [扫描线](../../docs/geometry/scanning.md) | 107–197 | [docs/geometry/code/scanning/scanning_2.cpp](../../docs/geometry/code/scanning/scanning_2.cpp) | 1–91 |
| [扫描线](../../docs/geometry/scanning.md) | 241–328 | [docs/geometry/code/scanning/scanning_3.cpp](../../docs/geometry/code/scanning/scanning_3.cpp) | 1–88 |
| [扫描线](../../docs/geometry/scanning.md) | 336–391 | [docs/geometry/code/scanning/scanning_4.cpp](../../docs/geometry/code/scanning/scanning_4.cpp) | 1–56 |
| [扫描线](../../docs/geometry/scanning.md) | 411–483 | [docs/geometry/code/scanning/scanning_5.cpp](../../docs/geometry/code/scanning/scanning_5.cpp) | 1–73 |
| [平面最近点对](../../docs/geometry/nearest-points.md) | 68–137 | [docs/geometry/code/nearest-points/nearest-points_1.cpp](../../docs/geometry/code/nearest-points/nearest-points_1.cpp) | 1–70 |
| [平面最近点对](../../docs/geometry/nearest-points.md) | 162–223 | [docs/geometry/code/nearest-points/nearest-points_2.cpp](../../docs/geometry/code/nearest-points/nearest-points_2.cpp) | 1–62 |
| [最小圆覆盖](../../docs/geometry/smallest-enclosing-circle.md) | 166–233 | [docs/geometry/code/smallest-enclosing-circle/smallest-enclosing-circle_1.cpp](../../docs/geometry/code/smallest-enclosing-circle/smallest-enclosing-circle_1.cpp) | 1–68 |
