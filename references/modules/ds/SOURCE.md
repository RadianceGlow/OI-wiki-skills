> 历史模块构建记录（P06/P08）；当前合并状态以根 SOURCE.md 及 CROSS-MODULE.md 为准。旧目录和阶段说明仅供追溯。

# 知识来源及转换记录

- 上游：[OI Wiki](https://github.com/OI-wiki/OI-wiki)，作者：OI Wiki Team 及每篇文章的 `author:` 字段。
- Git commit：`e46d3cb05fa86a700da7b3025402153402c9efca`（来自所提供 ZIP 注释）。
- ZIP SHA-256：`303e5f6386dc5effa6c96c26b9ca8a7a05ac1b348af5584784b6009cb557a967`。
- 原始文档：`https://github.com/OI-wiki/OI-wiki/blob/e46d3cb05fa86a700da7b3025402153402c9efca/docs/ds/`。
- 构建规则：0.1.0-p06。
- 范围：官方导航数据结构 59 篇；全部 `docs/ds/` 资源。

## 转换规则

1. 正文、公式、作者、标题、脚注、参考资料保持原文；全部外部代码引用展开，删除嵌入片段中的控制标记行，完整源代码文件保持原字节。
2. 折叠/提示框、选项卡标记替换为可读标签，保留原有缩进和顺序；面向 Agent 原文读取，非通用 Markdown 渲染器的像素级复刻。
3. 修复 HTML 图片相对路径；原始站内链接、跨模块链接及外部参考 URL 保留。
4. INDEX、GLOSSARY、SELECTION、SECTIONS、DEPENDENCIES 是项目生成的辅助资料；以原文为知识基准。

## 已知边界

- 跨模块引用未复制对应文章，详见 `references/DEPENDENCIES.md`；P07 待执行。
- 未编译代码、未执行例题、未开展 Agent 效果评估；P08/P09 正式验证尚未执行。
- 上游空文件（保留并在索引中标注）：persistent-block-array.md, seg-in-balanced.md。
- 未重新生成网站的动态作者历史、渲染扩展或图示替代文字。图片源文件可直接读取；需要图形理解时使用 Agent 自身图像能力。
- 版权边界见 LICENSE.md；本包不是正式发布版本。
