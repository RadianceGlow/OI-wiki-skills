# OI Wiki Agent Skill

**面向 AI Agent 的全静态、本地优先算法竞赛知识库。**

*An offline-first competitive programming knowledge base for AI agents, powered by OI Wiki and the Agent Skills standard.*

[知识目录](references/INDEX.md) · [完整文章清单](references/CATALOG.md) · [安装指南](#安装) · [使用示例](#使用示例) · [来源与许可](#来源与许可)

## 项目简介

本项目将 [OI Wiki](https://oi-wiki.org/) 的九个算法知识领域整合为一个统一的 `oi-wiki` Agent Skill，为 Codex、Claude Code 等具备本地文件读取和检索能力的 Agent 提供算法学习、数据结构选型、数学推导、正确性证明、复杂度分析、代码实现与调试所需的参考知识。

知识库采用 Markdown、参考代码和原始资源文件存储，遵循 [Agent Skills](https://agentskills.io/specification) 的渐进式披露（Progressive Disclosure）设计：Agent 先读取 `SKILL.md`，再按任务选择知识领域、检索索引并阅读相关正文。

本项目是基于 OI Wiki 的独立整理项目，非 OI Wiki 官方发布的 Skill。

## 核心特性

- **全静态、本地优先**：知识检索无需网络、MCP Server、向量数据库、Embedding 模型或额外运行服务。
- **单一技能入口**：一个 `SKILL.md` 覆盖九个算法领域，支持跨领域组合问题。
- **按需加载**：通过目录、术语、算法选型、章节行号和依赖索引定位知识，减少无关上下文。
- **保留知识细节**：保留官方理论、LaTeX 公式、证明、例题、图示和参考代码，预先展开外部代码片段引用。
- **跨领域检索**：共享文档目录，支持沿原文相对链接查阅关联算法，并提供组合检索路线。
- **来源可追溯**：固定上游 Git commit，保留作者字段与许可记录，区分官方正文和项目生成的辅助索引。

知识库本身可离线访问；Agent 的模型推理、工具权限和代码执行能力取决于所使用的客户端及运行环境。

## 知识覆盖

| 知识领域 | 文章数 | 代表主题 | 导航 |
| --- | ---: | --- | --- |
| 算法基础 | 26 | 复杂度、排序、二分、前缀和、贪心、分治 | [basic](references/modules/basic/INDEX.md) |
| 搜索 | 12 | DFS、BFS、剪枝、迭代加深、A* | [search](references/modules/search/INDEX.md) |
| 动态规划 | 22 | 背包、区间 DP、树形 DP、数位 DP、DP 优化 | [dp](references/modules/dp/INDEX.md) |
| 字符串 | 22 | KMP、Trie、AC 自动机、后缀数组、回文 | [string](references/modules/string/INDEX.md) |
| 数学 | 113 | 数论、组合、概率、线性代数、FFT/NTT、博弈论 | [math](references/modules/math/INDEX.md) |
| 数据结构 | 59 | 并查集、堆、树状数组、线段树、平衡树、动态树 | [ds](references/modules/ds/INDEX.md) |
| 图论 | 61 | 最短路、生成树、LCA、树链剖分、网络流 | [graph](references/modules/graph/INDEX.md) |
| 计算几何 | 14 | 向量、凸包、扫描线、半平面交 | [geometry](references/modules/geometry/INDEX.md) |
| 杂项 | 32 | 离散化、莫队、CDQ 分治、随机化 | [misc](references/modules/misc/INDEX.md) |
| **合计** | **361** | | |

当前快照包括 **361 篇官方导航文章（其中 3 篇为上游空白占位）、2,442 个配套资源、4,114 个章节索引条目及 667 处已展开的外部代码引用**。

## 安装

### 环境要求

- 支持本地 Agent Skills 的客户端，例如 Codex 或 Claude Code。
- Agent 能够读取 Markdown 及其配套文件；具有文本搜索工具时检索更便捷。
- 保留整个 `oi-wiki/` 目录及内部结构，无需单独安装知识库运行时依赖。

### 获取 Skill

下载或复制本仓库的完整内容，放入一个名为 `oi-wiki` 的目录，确保 `oi-wiki/SKILL.md` 与 `oi-wiki/references/` 存在。安装时不要仅复制 `SKILL.md`。

### 用户级安装（macOS / Linux）

在包含 `oi-wiki/` 的父目录中执行对应命令。已有同名 Skill 时，请先备份旧目录。

**Codex**

```bash
mkdir -p ~/.agents/skills
cp -R ./oi-wiki ~/.agents/skills/
```

**Claude Code**

```bash
mkdir -p ~/.claude/skills
cp -R ./oi-wiki ~/.claude/skills/
```

### 安装路径一览

| 客户端 | 用户级 | 项目级（相对于项目根目录） |
| --- | --- | --- |
| Codex | `~/.agents/skills/oi-wiki/` | `.agents/skills/oi-wiki/` |
| Claude Code | `~/.claude/skills/oi-wiki/` | `.claude/skills/oi-wiki/` |

项目级安装只需将完整 Skill 目录复制到对应项目级路径。Windows 用户可以通过文件管理器复制到相应目录（`~` 表示用户主目录）。安装后可开启新会话检查 Skill 是否被发现。

如果曾安装旧版九个独立 OI Skills，建议将其移出技能搜索路径，统一使用 `oi-wiki`。

平台文档：[Codex Skills](https://developers.openai.com/codex/skills) · [Claude Code Skills](https://code.claude.com/docs/en/skills)

## 使用示例

在 Codex 或其他支持该标准的 Agent 中，可以直接说明 `使用 oi-wiki Skill`；Claude Code 还支持 `/oi-wiki` 显式调用。

### 算法学习

```text
使用 oi-wiki Skill，从本地知识库学习树状数组。
解释 lowbit、维护不变量、单点修改与前缀查询，推导时间复杂度，
并给出 C++ 参考实现及实际读取的文档章节。
```

### 跨领域算法选型

```text
使用 oi-wiki Skill，解决树上路径修改与查询问题。
检索树链剖分与线段树的相关知识，分析适用条件，
推导组合算法的正确性与复杂度，再实现并测试。
知识检索仅使用本地资料，并注明来源。
```

### 代码分析与调试

```text
使用 oi-wiki Skill，检查我的带懒惰标记的线段树实现。
对照本地参考代码，重点分析标记复合顺序、边界条件、
整数溢出及区间长度处理，给出最小反例或对拍方案。
```

## 目录结构

```text
oi-wiki/
├── README.md                  # 项目说明
├── SKILL.md                   # 唯一 Agent Skill 入口
├── SOURCE.md                  # 上游版本、来源及转换记录
├── LICENSE.md                 # 上游许可与署名说明
└── references/
    ├── INDEX.md               # 全局知识导航
    ├── CATALOG.md             # 完整文章目录
    ├── CROSS-MODULE.md        # 跨领域引用及未收录依赖
    ├── ROUTING.md             # 组合算法检索路线
    ├── modules/               # 九个领域的静态索引
    │   └── <module>/
    │       ├── INDEX.md       # 官方目录
    │       ├── SELECTION.md   # 算法选型
    │       ├── GLOSSARY.md    # 术语与别名
    │       ├── SECTIONS.md    # 章节与行号
    │       ├── DEPENDENCIES.md
    │       ├── SOURCE.md
    │       └── LICENSE.md
    └── docs/                  # 知识正文与配套资源
        ├── basic/
        ├── search/
        ├── dp/
        ├── string/
        ├── math/
        ├── ds/
        ├── graph/
        ├── geometry/
        └── misc/
```

## 知识调用机制

```mermaid
flowchart TD
    A[用户提出算法任务] --> B[激活 oi-wiki Skill]
    B --> C[读取统一导航或组合检索路线]
    C --> D[检索领域索引及相关章节]
    D --> E[按需读取理论、公式与参考代码]
    E --> F{知识是否充分}
    F -->|否| G[沿跨领域链接补充检索]
    G --> E
    F -->|是| H[算法推导、实现与验证]
    H --> I[输出结论及知识来源]
```

所有领域共享 `references/docs/`，保留原有文档之间的相对路径。索引与检索路线属于辅助资料，具体算法结论应以官方正文、数学推导及实际题目约束为准。

## 状态

当前版本：`0.3.0-p07-p08-local`（本地使用预发布快照）。

- 当前已完成本地静态完整性检查。
- 官方 `skills-ref` CLI 尚未运行。

当前范围与限制

- 收录九个算法知识领域；语言基础、比赛、专题、简介等其他栏目尚未纳入。
- 32 处指向未收录栏目或其他范围外文章的引用已登记；3 篇上游空白文章原样保留。
- 外部题目、网页与图示渲染未全面验证。知识库收录参考链接不代表已包含完整外部题面。

## 来源与许可

本项目的知识内容来源于 [OI Wiki](https://github.com/OI-wiki/OI-wiki)，感谢 OI Wiki Team 及所有文档、代码和资源贡献者。

- 上游网站：<https://oi-wiki.org/>
- 上游源码：[OI-wiki/OI-wiki](https://github.com/OI-wiki/OI-wiki)
- 固定版本：[e46d3cb05fa86a700da7b3025402153402c9efca](https://github.com/OI-wiki/OI-wiki/tree/e46d3cb05fa86a700da7b3025402153402c9efca)
- 本地处理：展开代码引用、静态化网站扩展语法、必要的图片路径修复、索引生成及统一目录整合。详见 [SOURCE.md](SOURCE.md)。

根据上游声明，除特别注明外，非代码内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 及附加的 [SATA](https://github.com/zTrix/sata-license) 许可。再分发时应遵守署名、相同方式共享等适用要求。上游通用声明排除代码部分，各代码及特殊资源的许可需分别确认。

本项目保留上游作者字段及许可记录，详见 [LICENSE.md](LICENSE.md)。

如果本项目对你的算法学习有所帮助，欢迎为 [OI Wiki 官方仓库](https://github.com/OI-wiki/OI-wiki) 点亮 Star，支持原始知识的维护与发展。
