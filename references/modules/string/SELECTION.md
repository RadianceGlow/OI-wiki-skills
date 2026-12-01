# 字符串选型索引（项目辅助索引）

以下为候选导航而非已验证的解题结论。请阅读原文核对适用条件、复杂度与证明。

| 问题特征 | 候选知识 | 核对条件 |
|---|---|---|
| 单模式精确匹配 | [字符串匹配](../../docs/string/match.md)；[前缀函数与 KMP 算法](../../docs/string/kmp.md)；[Boyer–Moore 算法](../../docs/string/bm.md)；[Z 函数（扩展 KMP）](../../docs/string/z-func.md) | 模式长度、文本长度、匹配语义 |
| 子串相等或快速比较 | [字符串哈希](../../docs/string/hash.md)；[后缀数组简介](../../docs/string/sa.md) | 哈希冲突、确定性要求 |
| 字典或前缀查询 | [字典树 (Trie)](../../docs/string/trie.md) | 字符集和空间 |
| 多模式匹配 | [AC 自动机](../../docs/string/ac-automaton.md) | 输出数量、字符集 |
| 后缀排序、LCP、子串分析 | [后缀数组简介](../../docs/string/sa.md)；[最优原地后缀排序算法](../../docs/string/sa-optimal-inplace.md)；[后缀自动机 (SAM)](../../docs/string/sam.md)；[后缀树](../../docs/string/suffix-tree.md)；[后缀平衡树](../../docs/string/suffix-bst.md)；[广义后缀自动机](../../docs/string/general-sam.md) | 静态或动态、多串、状态规模 |
| 回文子串及回文统计 | [Manacher](../../docs/string/manacher.md)；[回文树](../../docs/string/pam.md) | 最长回文或不同回文 |
| 子序列匹配 | [序列自动机](../../docs/string/seq-automaton.md) | 字符集、状态构造 |
| 循环移位最小表示或字典序分解 | [最小表示法](../../docs/string/minimal-string.md)；[Lyndon 分解](../../docs/string/lyndon.md) | 比较规则、周期 |
| 重复子串 | [Main–Lorentz 算法](../../docs/string/main-lorentz.md) | 重复定义与输出规模 |

## 完整导航

其余主题按 [INDEX.md](INDEX.md) 及 [GLOSSARY.md](GLOSSARY.md) 定位；避免把本表当作完整算法分类。
