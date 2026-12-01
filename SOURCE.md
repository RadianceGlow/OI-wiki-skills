# 统一知识库来源与版本

- 上游：OI Wiki Team 及各文档作者；https://github.com/OI-wiki/OI-wiki
- Git commit：`e46d3cb05fa86a700da7b3025402153402c9efca`（原始上传 ZIP 注释）。
- 版本：0.3.0-p07-p08-local；合并九个已构建的模块，保留 361 篇官方导航文档、2442 个配套资源。
- 2803 个正文及资源文件逐字节迁移；原 Markdown 站内链接保持原样，因统一 docs 目录而恢复九领域间相对链接。
- 原 P06 转换：展开外部代码、静态化区块和选项卡、必要图片路径修复；五类模块索引移至 references/modules/，仅重定位索引链接及更新跨模块状态。
- P07：253 处原跨模块链接恢复目标文件访问；32 处范围外链接仍不可本地读取。详见 [跨领域引用](references/CROSS-MODULE.md)。
- 上游 3 篇空文件原样保留；此前 P08 记录的 SVG ICC、同名标题及例题格式边界仍适用。未逐张渲染、未全面编译参考代码、未完成真实 Agent 测试及正式对外发布审核。
- 每个模块的历史来源记录及许可位于 `references/modules/<module>/SOURCE.md` 和 `LICENSE.md`；历史目录与阶段状态已被此文件取代。
