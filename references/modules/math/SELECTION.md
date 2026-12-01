# 数学选型索引（项目辅助索引）

以下为候选导航而非已验证的解题结论。请阅读原文核对适用条件、复杂度与证明。

| 问题特征 | 候选知识 | 核对条件 |
|---|---|---|
| 模运算、指数与逆元 | [快速幂](../../docs/math/binary-exponentiation.md)；[模算术简介](../../docs/math/number-theory/mod-arithmetic.md)；[模逆元](../../docs/math/number-theory/inverse.md)；[费马小定理 & 欧拉定理](../../docs/math/number-theory/fermat.md) | 模数、互素性、指数范围 |
| 素数判定、质因数分解、筛 | [素数](../../docs/math/number-theory/prime.md)；[筛法](../../docs/math/number-theory/sieve.md)；[分解质因数](../../docs/math/number-theory/pollard-rho.md) | 数值范围、查询次数、概率保证 |
| GCD、不定方程、同余方程 | [最大公约数](../../docs/math/number-theory/gcd.md)；[裴蜀定理 & 一次不定方程](../../docs/math/number-theory/bezouts.md)；[线性同余方程](../../docs/math/number-theory/linear-equation.md)；[中国剩余定理](../../docs/math/number-theory/crt.md) | 可解条件、模数关系 |
| 积性函数、卷积、前缀和与反演 | [狄利克雷卷积](../../docs/math/number-theory/dirichlet.md)；[莫比乌斯反演](../../docs/math/number-theory/mobius.md)；[狄利克雷双曲线法 & 杜教筛](../../docs/math/number-theory/hyperbola.md)；[Min_25 筛](../../docs/math/number-theory/min-25.md)；[数论分块](../../docs/math/number-theory/sqrt-decomposition.md) | 积性、求和范围和复杂度 |
| 多项式乘法、按位卷积 | [快速傅里叶变换](../../docs/math/poly/fft.md)；[快速数论变换](../../docs/math/poly/ntt.md)；[快速沃尔什变换](../../docs/math/poly/fwt.md) | 模数和单位根、精度、卷积类型 |
| 形式幂级数、递推和插值 | [多项式牛顿迭代](../../docs/math/poly/newton.md)；[多项式初等函数](../../docs/math/poly/elementary-func.md)；[常系数齐次线性递推](../../docs/math/poly/linear-recurrence.md)；[多项式多点求值／快速插值](../../docs/math/poly/multipoint-eval-interpolation.md)；[普通生成函数](../../docs/math/poly/ogf.md)；[指数生成函数](../../docs/math/poly/egf.md) | 系数域、可逆条件、阶数 |
| 组合计数和对称计数 | [排列组合](../../docs/math/combinatorics/combination.md)；[容斥原理](../../docs/math/combinatorics/inclusion-exclusion-principle.md)；[Pólya 计数](../../docs/math/combinatorics/polya.md)；[卡特兰数](../../docs/math/combinatorics/catalan.md) | 对象、重复、对称群和模数 |
| 线性方程、矩阵、线性基 | [高斯消元](../../docs/math/numerical/gauss.md)；[矩阵](../../docs/math/linear-algebra/matrix.md)；[线性基](../../docs/math/linear-algebra/basis.md)；[行列式](../../docs/math/linear-algebra/determinant.md) | 系数域、秩、精度 |
| 概率、期望、方差 | [基本概念](../../docs/math/probability/basic-conception.md)；[条件概率与独立性](../../docs/math/probability/conditional-probability.md)；[随机变量的数字特征](../../docs/math/probability/exp-var.md) | 随机变量、独立性、分布 |
| 组合博弈或零和游戏 | [公平组合游戏](../../docs/math/game-theory/impartial-game.md)；[零和游戏](../../docs/math/game-theory/zero-sum-game.md) | 规则、终止、胜负条件 |
| 优化或数值求解 | [线性规划基础](../../docs/math/linear-programming.md)；[单纯形法](../../docs/math/simplex.md)；[牛顿迭代法](../../docs/math/numerical/newton.md)；[数值积分](../../docs/math/numerical/integral.md) | 可行域、收敛、误差 |
| 线性递推恢复 | [Berlekamp–Massey 算法](../../docs/math/berlekamp-massey.md) | 系数域、样本长度 |

## 完整导航

其余主题按 [INDEX.md](INDEX.md) 及 [GLOSSARY.md](GLOSSARY.md) 定位；避免把本表当作完整算法分类。
