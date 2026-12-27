<!-- pdf page 631 -->

## 附录

## A. 边界条件对量子态分布的影响

在本附录中，我们打算考查一下，在不同的边界条件下，有界连续区中单粒子态的渐近分布。为了简化起见，我们考虑边长为 \(a, b\) 和 \(c\) 的长方包壳。满足狄利克雷（Dirichlet）边界条件（即，边界上处处有 \(\psi = 0\)）的自由粒子的薛定谔方程为：

$$
\nabla^ {2} \psi + k ^ {2} \psi = 0, \quad (\boldsymbol {k} = \boldsymbol {p} \hbar^ {- 1}) \tag{1}
$$

其容许解因而由以下表达式给出：

$$
\psi_ {l m n} (\boldsymbol {r}) \propto \sin \left(\frac {l \pi x}{a}\right) \sin \left(\frac {m \pi y}{b}\right) \sin \left(\frac {n \pi z}{c}\right), \tag{2}
$$

并有

$$
\boldsymbol{k} = \pi \left( \frac{l^2}{a^2} + \frac{m^2}{b^2} + \frac{n^2}{c^2} \right)^{1/2}; \quad l, m, n = 1, 2, 3, \cdots \tag{3}
$$

重要的是要注意到，在这种情况下量子数 \(l, m\) 或 \(n\) 都不能为零，因为否则波函数就会恒变为零。另一方面，如果我们加上诺伊曼（Neumann）边界条件（即，边界上处处有 \(\partial \psi / \partial n = 0\)）的话，则期望的解变为

$$
\psi_ {l m n} (\boldsymbol {r}) \propto \cos \left(\frac {l \pi x}{a}\right) \cos \left(\frac {m \pi y}{b}\right) \cos \left(\frac {n \pi z}{c}\right), \tag{4}
$$

并有

$$
l, m, n = 0, 1, 2, \dots . \tag{5}
$$

量子数等于零不再是不允许的了！然而，在每种情形中，量子数为负整数值并不导出任何新的波函数。

波数 \(k\) 不超过给定值 \(K\) 的相异波函数 \(\psi\) 的总数 \(g(K)\) 可以写成：

$$
g (K) = \sum_ {l, m, n} ^ {\prime} f (l, m, n), \tag{6}
$$

---

<!-- pdf page 632 -->

[654] 其中 \(f(l,m,n)=1\)，而 \((l,m,n)\) 取相应于 (3) 式或 (5) 式的值，视其情况而定；并且求和 \(\sum'\) 由下列条件所约束：

$$
\left(\frac {l ^ {2}}{a ^ {2}} + \frac {m ^ {2}}{b ^ {2}} + \frac {n ^ {2}}{c ^ {2}}\right) \leqslant \frac {K ^ {2}}{\pi^ {2}}. \tag{7}
$$

我们现在定义一个数学和：

$$
G(K) = \sum_{l,m,n} {}'f^*(l,m,n), \tag{8}
$$

这里对于 \(l, m\) 和 \(n\) (正、负和零) 的所有整数值，\(f^{*}(l, m, n) = 1\)，对求和的约束条件形式上与 (7) 式相同。因而，通过建立起诸项之间的对应关系可以证明：

$$
\begin{array}{l} \sum_ {l, m, n} ^ {\prime} f (l, m, n) = \frac {1}{8} \bigg [ \sum_ {l, m, n} ^ {\prime} f ^ {*} (l, m, n) \\ \mp \left\{\sum_ {l, m} ^ {\prime} f ^ {*} (l, m, 0) + \sum_ {l, n} ^ {\prime} f ^ {*} (l, 0, n) + \sum_ {m, n} ^ {\prime} f ^ {*} (0, m, n) \right\} \\ + \left\{\sum_ {l} ^ {\prime} f ^ {*} (l, 0, 0) + \sum_ {m} ^ {\prime} f ^ {*} (0, m, 0) + \sum_ {n} ^ {\prime} f ^ {*} (0, 0, n) \right\} \mp 1 \bigg ], \end{array} \tag{9}
$$

加减号的上、下符号分别对应于狄利克雷边界条件和诺伊曼边界条件。

很明显，(9) 式右边的第一个和表示在椭球 \((X^{2}/a^{2}+Y^{2}/b^{2}+Z^{2}/c^{2})=K^{2}/\pi^{2}\) 中的格点数目①，其次三个和表示在椭圆（它是上述椭球与 Z 平面、Y 平面和 X 平面的截面）中的格点数目，而最后三个和表示在椭球主轴上的格点数目。于是，如果 a, b 和 c 远比 \(\pi/K\) 大，就可以用相应的体积、面积和长度来代替这些数目，其结果为：

$$
\begin{array}{l} g (K) = \frac {K ^ {3}}{6 \pi^ {2}} (a b c) \mp \frac {K ^ {2}}{8 \pi} (a b + c a + b c) + \frac {K}{4 \pi} (a + b + c) \\ \mp \frac {1}{8} + E (K), \end{array} \tag{10}
$$

\(E(K)\) 项表示由于使用 (近似) 替换所产生的净误差. 我们因而发现: 所得结果的主项与包壳所围的体积成正比, 第一修正项与包壳的表面积成正比 (因而表示 “表面效应”), 而下一阶项具有 “边缘效应” 的特性.

现在, 参考论述 “在一个给定区域中的格点数目” 的确定方法的数学文献, 可知在 (10) 式中的误差项 \(E(K)\) 为 \(O(K^{\alpha})\), 其中 \(1 < \alpha < 1.4\). 因此, \(g(K)\)

---

<!-- pdf page 633 -->

的表达式 (10) 只有把表面项计算在内才保险. 考虑到这一点, 我们可以写成:

$$
g (K) = \frac {K ^ {3}}{6 \pi^ {2}} V \mp \frac {K ^ {2}}{1 6 \pi} S + \text {更低阶余项}. \tag{11}
$$

利用 \(\varepsilon^{*}\)

$$
\varepsilon^ {*} = \frac {8 m L ^ {2}}{h ^ {2}} \varepsilon = \frac {4 L ^ {2}}{h ^ {2}} P ^ {2} = \frac {L ^ {2}}{\pi^ {2}} K ^ {2}, \tag{[655]}
$$

方程 (11) 化为方程 (1.4.15) 和方程 (1.4.16).

在周期边界条件下，即

$$
\psi (x, y, z) = \psi (x + a, y, z) = \psi (x, y + b, z) = \psi (x, y, z + c), \tag{13}
$$

合适的波函数是：

$$
\psi_ {l n m} (\boldsymbol {r}) \propto \exp \{\mathrm{i} (\boldsymbol {k} \cdot \boldsymbol {r}) \}, \tag{14}
$$

并有

$$
\boldsymbol{k} = 2\pi \left( \frac{l}{a}, \frac{m}{b}, \frac{n}{c} \right). \quad l, m, n = 0, \pm 1, \pm 2, \cdots \tag{15}
$$

因此，自由粒子态数 \(g(K)\) 为：

$$
g (K) = \sum_ {l, m, n} ^ {\prime} f ^ {*} (l, \bar {m}, n), \tag{16}
$$

其中 \(l, m, n\) 满足下列条件：

$$
(l ^ {2} / a ^ {2} + m ^ {2} / b ^ {2} + n ^ {2} / c ^ {2}) \leqslant K ^ {2} / (4 \pi^ {2}). \tag{17}
$$

这就是具有半轴 \(Ka/2\pi, Kb/2\pi\) 和 \(Kc/2\pi\) 的椭球中的格点数，考虑到在早先情形中所作的近似，这正好就等于 (11) 式中的体积项。因此，在周期边界条件的情形下，我们在态密度的表达式中得不到表面项。

这个课题的进一步信息请参考 Fedosov (1963, 1964), Pathria (1966), Chaba and Pathria (1973), 以及 Baltes and Hilf (1976).

## B. 一些数学函数

在本附录中，我们拟概述一下对本教程的课题有重大意义的一些数学函数的主要性质。

我们从 \(\Gamma\) 函数 \(\Gamma(\nu)\) 开始讨论，\(\Gamma\) 函数与阶乘函数 \((\nu - 1)!\) 是相同的，并由以下积分定义：

$$
\Gamma (\nu) \equiv (\nu - 1)! = \int_ {0} ^ {\infty} \mathrm{e} ^ {- x} x ^ {\nu - 1} \mathrm{d} x; \quad \nu > 0. \tag{1}
$$

---

<!-- pdf page 634 -->

首先我们注意到，

$$
\Gamma (1) \equiv 0! = 1. \tag{2}
$$

[656] 其次，由分部积分，我们求得递归公式：

$$
\Gamma (\nu) = \frac {1}{\nu} \Gamma (\nu + 1), \tag{3}
$$

由此得出：

$$
\Gamma (\nu + 1) = \nu (\nu - 1) \dots (1 + p) p \Gamma (p), \quad 0 <  p \leqslant 1, \tag{4}
$$

\(p\) 是 \(\nu\) 的分数部分. 对于 \(\nu\) 为整数值的情形 (如 \(\nu = n\)), 我们有最熟知的表达式, 即

$$
\Gamma(n+1) \equiv n! = n(n-1)\cdots 2 \cdot 1; \tag{5}
$$

另一方面，如果 \(\nu\) 是半奇整数，比如 \(\nu = m + \frac{1}{2}\)，则

$$
\begin{array}{l} F \left(m + \frac {1}{2}\right) \equiv \left(m - \frac {1}{2}\right)! = \binom {m - \frac {1}{2}}{m - \frac {1}{2}} \left(m - \frac {3}{2}\right) \cdot \frac {3}{2} \cdot \left(\frac {1}{2}\right) F \left(\frac {1}{2}\right) \\ := \frac {(2 m - 1) (2 m - 3)}{m} \cdot \frac {1}{3} \cdot \pi^ {1 / 2}, \end{array} \tag{6}
$$

其中已经利用了(21)式，于是

$$
\Gamma \left(\frac {1}{2}\right) \equiv \left(- \frac {1}{2}\right)! = \pi^ {1 / 2}. \tag{7}
$$

重复应用递归公式 (3)，我们能够把函数 \(\Gamma(\nu)\) 的定义扩展到所有 \(\nu\)，除了 \(\nu = 0, -1, -2, \cdots\) 这些函数存在奇异性的地方。在奇点附近 \(\Gamma(\nu)\) 的行为可通过令 \(\nu = -n + \varepsilon\) 来确定，其中 \(n = 0, 1, 2, \cdots, |\varepsilon| \ll 1\)，使用 (3) 式 \(n + 1\) 次，我们得到

$$
\Gamma (- n + \varepsilon) = \frac {1}{(- n + \varepsilon) (- n + 1 + \varepsilon) \cdots (- 1 + \varepsilon) \varepsilon} \Gamma (1 + \varepsilon) \approx \frac {(- 1) ^ {n}}{n ! \varepsilon}. \tag{8}
$$

将 \(\alpha y^{2}\) 用 \(x\) 代换，(1) 式取以下形式

$$
\Gamma (\nu) = 2 \alpha^ {\nu} \int_ {0} ^ {\infty} \mathrm{e} ^ {- \alpha y ^ {2}} y ^ {2 \nu - 1} \mathrm{d} y, \quad \nu > 0. \tag{9}
$$

这样，我们得到另一个密切相关的积分，即

$$
I _ {2 \nu - 1} \equiv \int_ {0} ^ {\infty} \mathrm{e} ^ {- \alpha y ^ {2}} y ^ {2 \nu - 1} \mathrm{d} y = \frac {1}{2 \alpha^ {\nu}} \Gamma (\nu), \quad \nu > 0; \tag{10}
$$

通过改变记号，上式可以写成

$$
I_{\nu} \equiv \int_{0}^{\infty} \mathrm{e}^{-\alpha y^{2}} y^{\nu} \mathrm{d}y = \frac{1}{2\alpha^{(\nu+1)/2}} \Gamma\left(\frac{\nu+1}{2}\right), \quad \nu > -1. \tag{11}
$$

---

<!-- pdf page 635 -->

容易看到，这个积分满足以下关系

$$
I_{\nu+2} = -\frac{\partial}{\partial \alpha} I_{\nu}. \tag{[657]}
$$

在我们的研究中，积分 \(I_{\nu}\) 出现得非常频繁，故而我们明确地写出某些积分的数值：

$$
I_{0}=\frac{1}{2}\left(\frac{\pi}{\alpha}\right)^{1/2},\quad I_{2}=\frac{1}{4}\left(\frac{\pi}{\alpha^{3}}\right)^{1/2},\quad I_{4}=\frac{3}{8}\left(\frac{\pi}{\alpha^{5}}\right)^{1/2}\cdots, \tag{13a}
$$

而

$$
I _ {1} = \frac {1}{2 \alpha}, I _ {3} = \frac {1}{2 \alpha^ {2}}, I _ {5} = \frac {1}{\alpha^ {3}}, \dots . \tag{13b}
$$

关于这些积分，我们还注意到，

$$
\begin{array}{l} \int_ {- \infty} ^ {\infty} \mathrm{e} ^ {- \alpha y ^ {2}} y ^ {\nu} \mathrm{d} y = 0 \quad \text {如果} \nu \text {是奇数} \\ \qquad = 2 I _ {\nu} \quad \text {如果} \nu \text {是偶数}. \end{array} \tag{14}
$$

接下来, 我们来讨论两个 gamma 函数 (比如 \(\Gamma(\mu)\) 和 \(\Gamma(\nu)\)) 的乘积. 使用表达式 (9), 取 \(\alpha = 1\), 我们有

$$
\Gamma (\mu) \Gamma (\nu) = 4 \int_ {0} ^ {\infty} \int_ {0} ^ {\infty} \mathrm{e} ^ {- (x ^ {2} + y ^ {2})} x ^ {2 \mu - 1} y ^ {2 \nu - 1} \mathrm{d} x \mathrm{d} y, \quad \mu > 0, \quad \nu > 0. \tag{15}
$$

变换成极坐标 \((r, \theta)\)，则 (15) 式变成：

$$
\begin{array}{l} \Gamma (\mu) \Gamma (\nu) = 4 \int_ {0} ^ {\infty} \mathrm{e} ^ {- r ^ {2}} \tau^ {2 (\mu + \nu)} \mathrm{d} r \int_ {0} ^ {\pi / 2} \mathrm{cos} ^ {2 \mu - 1} \theta \sin^ {2 \nu - 1} \theta \mathrm{d} \theta \\ = 2 \Gamma (\mu + \nu) \int_ {0} ^ {\pi / 2} \mathrm{cos} ^ {2 \mu - 1} \theta \sin^ {2 \nu - 1} \theta \mathrm{d} \theta . \end{array} \tag{16}
$$

现在, 用如下积分定义 beta 函数 \(B(\mu, \nu)\):

$$
B (\mu , \nu) = 2 \int_ {0} ^ {\pi / 2} \cos^ {2 \mu - 1} \theta \sin^ {2 \nu - 1} \theta \mathrm{d} \theta , \quad \mu > 0, \quad \nu > 0, \tag{17}
$$

我们求得一个重要关系：

$$
B(\mu, \nu) = \frac{\Gamma(\mu)\Gamma(\nu)}{\Gamma(\mu + \nu)} = B(\nu, \mu). \tag{18}
$$

作替换 \(\cos^2\theta = \eta\) 后，(17) 式具有标准形式：

$$
B (\mu , \nu) = \int_ {0} ^ {1} \eta^ {\mu - 1} (1 - \eta) ^ {\nu - 1} \mathrm{d} \eta , \quad \mu > 0, \nu > 0, \tag{19}
$$

---

<!-- pdf page 636 -->

[658] 而对于特别情形 \(p = \nu = \frac{1}{2}\)，给出

$$
B \left(\frac {1}{2}, \frac {1}{2}\right) = 2 \int_ {0} ^ {\pi / 2} \mathrm{d} \theta = \pi . \tag{20}
$$

(20) 式结合 (2) 式和 (18) 式, 给出

$$
\Gamma \left(\frac {1}{2}\right) = \pi^ {1 / 2}. \tag{21}
$$

## 以的斯特林公式

我们现在来推导 \(\nu \gg 1\) 时阶乘函数

$$
\nu! = \int_0^\infty \mathrm{e}^{-x} x^\nu \mathrm{d}x \tag{22}
$$

的渐近表达式. 不难看出, 对于 \(\nu \gg 1\) 情形, 对这个积分的主要贡献来自于点 \(x = \nu\) 附近的区域, 这个区域的宽度的数量级是 \(\sqrt{\nu}\). 有鉴于此, 我们自然引入以下变换,

$$
x = \nu + (\sqrt {\nu}) u, \tag{23}
$$

于是 (22) 式就有以下形式

$$
\nu ! = \sqrt {\nu} \left(\frac {\nu}{\mathrm{e}}\right) ^ {\nu} \int_ {- \sqrt {\nu}} ^ {\infty} \mathrm{e} ^ {- (\sqrt {\nu}) u} \left(1 + \frac {u}{\sqrt {\overline {{\nu}}}}\right) ^ {\nu} \mathrm{d} u. \tag{24}
$$

(24) 式中的被积函数在 \(u = 0\) 处达到其最大值1，在最大值两侧，被积函数迅速降为零，这意味着我们可以将它近似为高斯函数。因此，我们可以将被积函数的对数在 \(u = 0\) 附近展开，然后取最终表达式的指数形式重新构造被积函数；这就给出

$$
\nu ! = \sqrt {\nu} \left(\frac {\nu}{\mathrm{e}}\right) ^ {\nu} \int_ {- \sqrt {\nu}} ^ {\infty} \exp \left\{- \frac {u ^ {2}}{2} + \frac {u ^ {3}}{3 \sqrt {\nu}} - \frac {u ^ {4}}{4 \nu} + \dots \right\} \mathrm{d} u. \tag{25}
$$

如果 \(\nu\) 足够大，(25) 式中的被积函数可以用单个因子 \(\exp(-u^2/2)\) 代替。而且，由于对这个积分的主要贡献仅仅来自 \(|u|\) 量级为 1 的 \(u\) 区域，积分的下限可以用 \(-\infty\) 来替换，于是我们得到斯特林公式

$$
\nu ! \approx \sqrt {2 \pi \nu} (\nu / e) ^ {\nu}, \quad \nu \gg 1. \tag{26}
$$

更详细的分析可导出斯特林级数

$$
\nu ! = \sqrt {2 \pi \nu} \left(\frac {\nu}{\mathrm{e}}\right) ^ {\nu} \left[ 1 + \frac {1}{1 2 \nu} + \frac {1}{2 8 8 \nu^ {2}} - \frac {1 3 9}{5 1 8 4 0 \nu^ {3}} - \frac {5 7 1}{2 4 8 8 3 2 0 \nu^ {4}} + \dots \right]. \tag{27}
$$

---

<!-- pdf page 637 -->

其次，我们考虑函数 \(\ln (\nu !)\) 。对于大 \(\nu\) 的情形，相应于公式 (27)，我们有：

$$
\begin{array}{l} \ln (\nu !) = \left(\nu + \frac {1}{2}\right) \ln \nu - \nu + \frac {1}{2} \ln (2 \pi) \\ \qquad + \left[ \frac {1}{1 2 \nu} - \frac {1}{3 6 0 \nu^ {3}} + \frac {1}{1 2 6 0 \nu^ {5}} - \frac {1}{1 6 8 0 \nu^ {7}} + \dots \right]. \end{array} \tag{[659]}
$$

对于多数实际情形，我们可以写出：

$$
\ln (\nu !) \approx (\nu \ln \nu - \nu). \tag{29}
$$

这里值得注意的是，公式 (29) 可以非常简单地运用欧拉 - 麦克劳林 (Euler-Maclaurin) 公式求得. 因为 \(\nu\) 是很大的，所以我们可以只考虑整数值. 于是，根据定义，有：

$$
\ln (n!) = \sum_ {i = 1} ^ {n} (\ln i).
$$

用积分代替求和，我们求得：

$$
\begin{array}{l} \ln (n!) \simeq \int_ {1} ^ {n} (\ln x) \mathrm{d} x = (x \ln x - x) \Bigg | _ {x = 1} ^ {x = n} \\ \approx (n \ln n - n), \end{array}
$$

此式与(29)式是相同的.

然而，我们必须提醒一下，虽然近似式(29)本身完全是正确的，但是取其指数然后写出 \(\nu! \simeq (\nu / e)^{\nu}\) 则是错误的，因为这样对 \(\nu!\) 的估算会相差量级为 \(O(\nu^{1/2})\) 的一个因子，这种影响可以是很大的，见(26)式。在 \(\ln(\nu!)\) 的表达式中，相应的项确实是可以忽略不计的。

## 狄拉克 \(\delta\) 函数

我们从高斯分布函数

$$
p (x, x _ {0}, \sigma) = \frac {1}{\sqrt {2 \pi} \sigma} \mathrm{e} ^ {- (x - x _ {0}) ^ {2} / (2 \sigma^ {2})} \tag{30}
$$

开始，此式满足归一化条件：

$$
\int_ {- \infty} ^ {\infty} p (x, x _ {0}, \sigma) \mathrm{d} x = 1. \tag{31}
$$

函数 \(p(x)\) 对于 \(x_{0}\) 是对称的，在 \(x_{0}\) 处函数 \(p(x)\) 有一个最大值。最大值的高度与参数 \(\sigma\) 成反比，而最大值的宽度与 \(\sigma\) 成正比，在曲线下的总面积是一个常数。当 \(\sigma\) 变得越来越小时，函数 \(p(x)\) 在宽度上就变得越来越窄，在中心点 \(x_{0}\) 处高度则变得越来越高，对于 \(\sigma\) 的所有值都满足条件 (31) (请参看图 B.1).

---

<!-- pdf page 638 -->

在极限 \(\sigma \to 0\) 时，我们碰到一个函数，在 \(x = x_0\) 处这个函数值为无限大，而在 \(x \neq x_0\) 处该函数值小到变为零，而曲线下面的面积还是等于 1。函数 \(p(x, x_0, \sigma)\) 的这个极限形式就定义为狄拉克的 \(\delta\) 函数。我们能够将这个函数重新定义为满足以下条件的函数：

(i) \(\delta(x - x_0) = 0\), 对于所有的 \(x \neq x_0\)

和

(ii)

$$
\int_ {- \infty} ^ {\infty} \delta (x - x _ {0}) \mathrm{d} x = 1. \tag{33}
$$

图 B.1 对于不同 \(\sigma\) 值时高斯分布函数 (30).

考虑 (32) 和 (33) 内在地意味着，在 \(x = x_0\) 处，\(\delta(x - x_0) = \infty\) 以及在 (42) 式中的积分限无需远远扩展到从 \(-\infty\) 至 \(+\infty\)。实际上，包括 \(x = x_0\) 点的任何区域都是足够的。因而，我们可以将 (33) 式重写为：

$$
\int_ {A} ^ {B} \delta (x - x _ {0}) \mathrm{d} x = 1, \text {若} A <  x _ {0} <  B. \tag{34}
$$

由此得出，对于任意性态良好的函数 \(f(x)\)，

$$
\int_ {A} ^ {B} f (x) \delta (x - x _ {0}) \mathrm{d} x = f (x _ {0}), \text {若} A <  x _ {0} <  B. \tag{35}
$$

还有另一种来限过程，它经常被用来表示 \(\delta\) 函数，即

$$
\delta (x - x _ {0}) = \lim _ {\gamma \rightarrow 0} \frac {\gamma}{\pi \{(x - x _ {0}) ^ {2} + \gamma^ {2} \}}. \tag{36}
$$

[661] 为了弄清这个表示式的适用性，我们注意到，对于 \(x \neq x_0\) 情形，这个函数变为零（像 \(\gamma\) 一样），而对于 \(x = x_0\)，这个函数发散（像 \(\gamma^{-1}\) 一样）。此外，对于所有的 \(\gamma\)，

$$
\int_ {- \infty} ^ {\infty} \frac {\gamma}{\pi \{(x - x _ {0}) ^ {2} + \gamma^ {2} \}} \mathrm{d} x = \frac {1}{\pi} \left[ \tan^ {- 1} \frac {(x - x _ {0})}{\gamma} \right] _ {- \infty} ^ {\infty} = 1. \tag{37}
$$

---

<!-- pdf page 639 -->

\(\delta\) 函数的积分表示为

$$
\delta (x - x _ {0}) = \frac {1}{2 \pi} \int_ {- \infty} ^ {\infty} \mathrm{e} ^ {\mathrm{i} k (x - x _ {0})} \mathrm{d} k, \tag{38}
$$

在这种表示式中，\(\delta\) 函数是 “一个常数的傅里叶变换”。我们在这里看到，对于 \(x = x_0\)，在 (38) 式中被积函数始终等于 1，从而函数发散。另一方面，对于 \(x \neq x_0\) 情形，被积函数的振荡特性使得整个积分变为零。因而，最后，这个函数在包括 \(x = x_0\) 在内的 \(x\) 的区域内积分给出：

$$
\begin{array}{l} \frac {1}{2 \pi} \int_ {- \infty} ^ {\infty} \left[ \int_ {x _ {0} - L} ^ {x _ {0} + L} \mathrm{e} ^ {\mathrm{i} k (x - x _ {0})} \mathrm{d} x \right] \mathrm{d} k = \int_ {- \infty} ^ {\infty} \frac {\mathrm{e} ^ {\mathrm{i} k L} - \mathrm{e} ^ {- \mathrm{i} k L}}{2 \pi (\mathrm{i} k)} \mathrm{d} k \\ = \frac {1}{\pi} \int_ {- \infty} ^ {\infty} \frac {\sin (k L)}{k} \mathrm{d} k = 1, \end{array} \tag{39}
$$

此式与 \(L\) 的选择无关. 因而, 人们确信表示式 (38) 是完全正确的.

弄清楚 \(\delta\) 函数的积分表示式与它以前的表示式有何关系是有启发性的。为了弄清这点，我们在 (38) 式的被积函数中引进一个因子 \(\exp(-\gamma k^2)\)，其中 \(\gamma\) 是无限小的正数。最终函数在 \(\gamma \to 0\) 极限时必须化为 \(\delta\) 函数。相应地，我们必有：

$$
\delta (x - x _ {0}) = \frac {1}{2 \pi} \lim _ {\gamma \rightarrow 0} \int_ {- \infty} ^ {\infty} \mathrm{e} ^ {\mathrm{i} k (x - x _ {0}) - \gamma k ^ {2}} \mathrm{d} k. \tag{40}
$$

只要我们回想以下两个积分：

$$
\begin{array}{l} \int_ {- \infty} ^ {\infty} \cos (k x) \mathrm{e} ^ {- \gamma k ^ {2}} \mathrm{d} k = \sqrt {- \gamma} \int_ {- \infty} ^ {\infty} \cos (k x) \mathrm{e} ^ {- \gamma k ^ {2}} \mathrm{d} k \\ = \sqrt {- \gamma} \mathrm{e} ^ {- x ^ {2} / (\gamma)}, \end{array} \tag{41}
$$

和

$$
\int_ {- \infty} ^ {\infty} \sin (k x) \mathrm{e} ^ {- \gamma k ^ {2}} \mathrm{d} k = 0, \tag{42}
$$

则我们可以很容易计算 (40) 式中的积分值. 因此, (40) 式变为:

$$
\delta (x - x _ {0}) = \lim _ {\gamma \rightarrow 0} \frac {1}{\sqrt {4 \pi \gamma}} \mathrm{e} ^ {- (x - x _ {0}) ^ {2} / (4 \gamma)}. \tag{43}
$$

此式就是我们开始时给出的式子.①

最后，\(\delta\) 函数的记号能够很容易扩展到高于一维的空间。例如，在 \(n\) 维中，

$$
\delta (\boldsymbol {r}) = \delta (x _ {1}) \dots \delta (x _ {n}), \tag{[662]}
$$

① 读者可以检验一下, 在 (38) 式中引进收敛因子 \(\exp(-\gamma|k|)\), 而不是 \(\exp(-\gamma k^2)\), 即可导出表示式 (36).

---

<!-- pdf page 640 -->

因此，

(i) \(\delta(\boldsymbol{r}) = 0\) 对所有 \(r \neq 0\),

(ii)

$$
\int_ {- \infty} ^ {\infty} \dots \int_ {- \infty} ^ {\infty} \delta (\boldsymbol {r}) \mathrm{d} x _ {1} \dots \mathrm{d} x _ {n} = 1. \tag{46}
$$

\(\delta (\pmb {r})\) 的积分表示为

$$
\delta (\boldsymbol {r}) = \frac {1}{(2 \pi) ^ {n}} \int_ {- \infty} ^ {\infty} \dots \int_ {- \infty} ^ {\infty} \mathrm{e} ^ {\mathrm{i} (\boldsymbol {k} \cdot \boldsymbol {r})} \mathrm{d} ^ {n} k. \tag{47}
$$

我们又一次可以写出

$$
\delta (\boldsymbol {r}) = \frac {1}{(2 \pi) ^ {n}} \operatorname * {L i m} _ {\gamma \rightarrow 0} \int_ {- \infty} ^ {\infty} \dots \int_ {- \infty} ^ {\infty} \mathrm{e} ^ {\mathrm{i} (\boldsymbol {k} \cdot \boldsymbol {r}) - \gamma k ^ {2}} \mathrm{d} ^ {n} k \tag{48}
$$

$$
= \operatorname * {L i m} _ {\gamma \rightarrow 0} \left(\frac {1}{4 \pi \gamma}\right) ^ {n / 2} \mathrm{e} ^ {- r ^ {2} / 4 \gamma}. \tag{49}
$$

## C. 半径为 \(R\) 的 \(n\) 维球的“体积”和“表面积”

考虑一个 n 维空间, 其中一个点的位置用矢量 r 来表示, r 的直角坐标分量为  \( (x_{1}, x_{2}, \cdots, x_{n}) \) . 在这个空间中的体积元  \( dV_{n} \)  为:

$$
\mathrm{d} ^ {n} r = \prod_ {i = 1} ^ {n} (\mathrm{d} x _ {i})
$$

因此，半径为 \(R\) 的一个球的“体积” \(V_{n}\) 为：

$$
V_{n}(R) = \int\limits_{0 \leqslant \sum_{i=1}^{n} x_{i}^{2} \leqslant R^{2}} \cdots \int \prod_{i=1}^{n} (\mathrm{d}x_{i}). \tag{1}
$$

[663] 很明显， \( V_{n} \)  将正比于  \( R^{n} \) ，所以把它写成：

$$
V_{n}(R) = C_{n} R^{n}. \tag{2}
$$

这里， \(C_n\) 是一个仅取决于空间维数的常数。很显然，体积元 \(\mathrm{d}V_{n}\) 也能够写成：

$$
\mathrm{d} V _ {n} \equiv S _ {n} (R) \mathrm{d} R = n C _ {n} R ^ {n - 1} \mathrm{d} R,
$$

其中 \(S_{n}(R)\) 表示该球的“表面积”.

为了计算 \(C_n\)，我们利用公式

$$
\int_ {- \infty} ^ {\infty} \exp (- x ^ {2}) \mathrm{d} x = \pi^ {1 / 2}. \tag{4}
$$

---

<!-- pdf page 641 -->

将这样的积分作 \(n\) 次，对每一个变量 \(x_{i}\) 作一次积分，我们求得：

$$
\begin{array}{l} \pi^ {n / 2} = \int_ {x _ {i} = - \infty} ^ {x _ {i} = \infty} \dots \int \exp \left(- \sum_ {i = 1} ^ {n} x _ {i} ^ {2}\right) \prod_ {i = 1} ^ {n} (\mathrm{d} x _ {i}) \\ = \int_ {0} ^ {\infty} \exp (- R ^ {2}) n C _ {n} R ^ {n - 1} \mathrm{d} R \\ = n C _ {n} \cdot \frac {1}{2} \Gamma \left(\frac {n}{2}\right) = \left(\frac {n}{2}\right)! C _ {n}. \end{array} \tag{5}
$$

这里，已经利用了公式 (B.11)，且 \(\alpha = 1\)。因而

$$
C _ {n} = \pi^ {n / 2} / \left(\frac {n}{2}\right)! \tag{6}
$$

由此得出：

$$
V_{n}(R)=\frac{\pi^{n/2}}{(n/2)!}R^{n}\quad\text{和}\quad S(R)=\frac{2\pi^{n/2}}{\Gamma(n/2)}R^{n-1}, \tag{7a,b}
$$

这是所要求的结果.

有人会更愿意从一开始就使用球坐标形式，这也是一种选择——例如在计算傅里叶变换时

$$
I (\boldsymbol {k}) = \int f (r) \mathrm{e} ^ {\mathrm{i} \boldsymbol {k} \cdot \boldsymbol {r}} \mathrm{d} ^ {n} r. \tag{8}
$$

如此情形中

$$
\mathrm{d} ^ {n} r = r ^ {n - 1} (\sin \theta_ {1}) ^ {n - 2} \dots (\sin \theta_ {n - 2}) ^ {1} \mathrm{d} r \mathrm{d} \theta_ {1} \dots \mathrm{d} \theta_ {n - 2} \mathrm{d} \phi , \tag{9}
$$

其中 \(\theta_{i}\) 的范围是从 0 到 \(\pi\)，而 \(\phi\) 的范围是从 0 到 \(2\pi\)。我们将极坐标轴方向选在 \(k\) 方向，(8) 式有如下形式

$$
I (\boldsymbol {k}) = \int f (r) \mathrm{e} ^ {\mathrm{i} k r \cos \theta_ {1}} r ^ {n - 1} (\sin \theta_ {1}) ^ {n - 2} \dots (\sin \theta_ {n - 2}) ^ {1} \mathrm{d} r \mathrm{d} \theta_ {1} \dots \mathrm{d} \theta_ {n - 2} \mathrm{d} \phi . \tag{10}
$$

对角坐标 \(\theta_{1}, \theta_{2}, \theta_{3}, \cdots, \theta_{n-2}\) 和 \(\phi\) 积分，得到下面的因子

$$
\begin{array}{c} \pi^ {1 / 2} \Gamma \left(\frac {n - 1}{2}\right) \left(\frac {2}{k r}\right) ^ {(n - 2) / 2} J _ {(n - 2) / 2} (k r) \times B \left(\frac {n - 2}{2}, \frac {1}{2}\right). \\ B \left(\frac {n - 3}{2}, \frac {1}{2}\right) \dots B \left(1, \frac {1}{2}\right) \cdot 2 \pi , \end{array} \tag{[664]}
$$

其中 \(J_{\nu}(x)\) 是第一类贝塞尔函数，\(B(\mu,\nu)\) 是 beta 函数，参见 (B.17) 式和 (B.18) 式. (8) 式现在变为

$$
I(k)=(2\pi)^{n/2}\int_{0}^{\infty}f(r)\left(\frac{1}{kr}\right)^{(n-2)/2}J_{(n-2)/2}(kr)r^{n-1}\mathrm{d}r, \tag{11}
$$

---

<!-- pdf page 642 -->

这是我们的主要结果.

在极限 \(k \to 0\) 下，\(J_{\nu}(kr) \to \left(\frac{1}{2}kr\right)^{\nu} / \Gamma(\nu + 1)\)，于是有

$$
I (0) = \frac {2 \pi^ {n / 2}}{\Gamma (n / 2)} \int_ {0} ^ {\infty} f (r) r ^ {n - 1} \mathrm{d} r, \tag{12}
$$

这与 (3) 和 (7b) 一致. 另一方面, 如果我们将 \(f(r)\) 取为常数, 比如 \(1/(2\pi)^{n}\), 我们应当得到 \(n\) 维狄拉克 \(\delta\) 函数的另一个表示式; 见 (8) 式和 (B.47) 式. 这样, 我们从 (11) 式得到

$$
\delta (\boldsymbol {k}) = \frac {1}{(2 \pi) ^ {n / 2}} \int_ {0} ^ {\infty} \left(\frac {1}{k r}\right) ^ {(n - 2) / 2} J _ {(n - 2) / 2} (k r) r ^ {n - 1} \mathrm{d} r. \tag{13}
$$

作为检验，我们在(13)式的被积函数中引入一个因子 \(\exp(-\alpha r^2)\)，并求得

$$
\begin{array}{l} \delta (\boldsymbol {k}) = \operatorname * {L i m} _ {\alpha \rightarrow 0} \frac {1}{(2 \pi) ^ {n / 2}} \int_ {0} ^ {\infty} \mathrm{e} ^ {- \alpha r} \left(\frac {1}{k r}\right) ^ {(n - 2) / 2} J _ {(n - 2) / 2} (k r) r ^ {n - 1} \mathrm{d} r \\ = \operatorname * {L i m} _ {\alpha \rightarrow 0} \left(\frac {1}{4 \pi \alpha}\right) ^ {n / 2} \mathrm{e} ^ {- k ^ {2} / 4 \alpha}, \end{array} \tag{14}
$$

它与 (B.49) 完全一致. 另一方面, 如果我们使用的因子是 \(\exp(-\alpha r)\) 而非 \(\exp(-\alpha r^2)\), 我们得到

$$
\delta (\boldsymbol {k}) = \operatorname * {L i m} _ {\alpha \rightarrow 0} \Gamma \left(\frac {n + 1}{2}\right) \frac {\alpha}{\{\pi (k ^ {2} + \alpha^ {2}) \} ^ {(n + 1) / 2}}, \tag{15}
$$

它是(B.36)式的推广.

## D. 玻色-爱因斯坦积分

在应用玻色-爱因斯坦统计法的理论中，我们遇到一类积分：

$$
G _ {\nu} (z) = \int_ {0} ^ {\infty} \frac {x ^ {\nu - 1} \mathrm{d} x}{z ^ {- 1} \mathrm{e} ^ {x} - 1} \quad (0 \leqslant z <  1, \nu > 0; z = 1, \nu > 1). \tag{1}
$$

[665] 在本附录中, 我们打算研究在所述及的参数 \(z\) 的范围内 \(G_{\nu}(z)\) 的性态①. 首先, 我们注意到,

$$
\operatorname*{L i m}_{z\to0}G_{\nu}(z)=\int_{0}^{\infty}z\mathrm{e}^{-x}x^{\nu-1}\mathrm{d}x=z\varGamma(\nu). \tag{2}
$$

因而, 下列做法看来是有用的, 引进另一个函数, 比如 \(g_{\nu}(z)\), 使得对于 \(z\) 的所有有关值, 有:

$$
g _ {\nu} (z) \equiv \frac {1}{\Gamma (\nu)} G _ {\nu} (z) = \frac {1}{\Gamma (\nu)} \int_ {0} ^ {\infty} \frac {x ^ {\nu - 1} \mathrm{d} x}{z ^ {- 1} \mathrm{e} ^ {x} - 1}. \tag{3}
$$

①克卢曾讨特性 \(z > 1\) 情形下 \(G_{z}(z)\) 的特性 (Clunie, 1954).

---

<!-- pdf page 643 -->

对于 \(z\) 较小的情形，(3)式中的被积函数可以被展开成 \(z\) 的幂级数，其结果为：

$$
g _ {\nu} (z) = \frac {1}{\Gamma (\nu)} \int_ {0} ^ {\infty} x ^ {\nu - 1} \sum_ {l = 1} ^ {\infty} (z \mathrm{e} ^ {- x}) ^ {l} \mathrm{d} x = \sum_ {l = 1} ^ {\infty} \frac {z ^ {l}}{l ^ {\nu}} = z + \frac {z ^ {2}}{2 ^ {\nu}} + \frac {z ^ {3}}{3 ^ {\nu}} + \dots ; \tag{4}
$$

于是，在 \(z \ll 1\) 的情形，对于所有的 \(\nu\)，函数 \(g_{\nu}(z)\) 的特性就像 \(z\) 本身一样。\(g_{\nu}(z)\) 是 \(z\) 的单调增函数。在物理上感兴趣的范围内，当 \(z \to 1\) 时得到该函数的最大值；因而，对于所有 \(\nu > 1\)，该函数变成与黎曼 (Riemann) \(\zeta\) 函数 \(\zeta(\nu)\) 完全相同：

$$
g _ {\nu} (1) = \sum_ {l = 1} ^ {\infty} \frac {1}{l ^ {\nu}} = \zeta (\nu) \quad (\nu > 1). \tag{5}
$$

一些 \(\zeta (\nu)\) 的数值是：

$$
\begin{array}{l} \zeta (2) = \frac {\pi^ {2}}{6} \simeq 1. 6 4 4 9 3, \quad \zeta (4) = \frac {\pi^ {4}}{9 0} \simeq 1. 0 8 2 3 2, \quad \zeta (6) = \frac {\pi^ {6}}{9 4 5} \simeq 1. 0 1 7 3 4, \\ \zeta \left(\frac {3}{2}\right) \simeq 2. 6 1 2 3 8, \quad \zeta \left(\frac {5}{2}\right) \simeq 1. 3 4 1 4 9, \quad \zeta \left(\frac {7}{2}\right) \simeq 1. 1 2 6 7 3, \end{array}
$$

以及

$$
\zeta (3) \simeq 1. 2 0 2 0 6, \quad \zeta (5) \simeq 1. 0 3 6 9 3, \quad \zeta (7) \simeq 1. 0 0 8 3 5.
$$

对于 \(\nu \leqslant 1\)，函数 \(g_{\nu}(z)\) 当 \(z \to 1\) 时发散。\(\nu = 1\) 的情形更简单，假设 \(g_{\nu}(z)\) 函数为封闭形式：

$$
g_{1}(z) = \int_{0}^{\infty} \frac{\mathrm{d}x}{z^{-1}\mathrm{e}^{x}-1} = \left. \ln(1 - z\mathrm{e}^{-x}) \right|_{0}^{\infty} = -\ln(1-z). \tag{6}
$$

当 \(z \to 1\) 时，\(g_{1}(z)\) 以对数发散。令 \(z = \mathrm{e}^{-\alpha}\)，得到

$$
g _ {1} (\mathrm{e} ^ {- \alpha}) = - \ln (1 - \mathrm{e} ^ {- \alpha}) \xrightarrow [ \alpha \to 0 ]{} \ln (1 / \alpha).
$$

当 \(\nu < 1\) 时，\(g_{\nu}(e^{-\alpha})\) 随着 \(\alpha \to 0^{-}\) 的行为为可确定如下：

$$
g _ {\nu} (\mathrm{e} ^ {- \alpha}) = \frac {1}{\Gamma (\nu)} \int_ {0} ^ {\infty} \frac {x ^ {\nu - 1}}{\mathrm{e} ^ {\alpha + x} - 1} \mathrm{d} x \sim \frac {1}{\Gamma (\nu)} \int_ {0} ^ {\infty} \frac {x ^ {\nu - 1}}{\alpha + x} \mathrm{d} x. \tag{[666]}
$$

令 \(x = \alpha \tan^2\theta\) 并利用 (B.17) 式, 我们求得

$$
g_{\nu}(\mathrm{e}^{-\alpha}) \approx \frac{\Gamma(1-\nu)}{\alpha^{1-\nu}} \quad (0 < \nu < 1). \tag{8}
$$

表达式 (8) 将函数 \(g_{\nu}(\mathrm{e}^{-\alpha})\) 在 \(\alpha = 0\) 的奇点分离出来；函数的其余部分可用 \(\alpha\) 的幂次展开，其结果是（参见 Robinson, 1951）

$$
g _ {\nu} (\mathrm{e} ^ {- \alpha}) = \frac {\Gamma (1 - \nu)}{\alpha^ {1 - \nu}} + \sum_ {i = 0} ^ {\infty} \frac {(- 1) ^ {i}}{i !} \zeta (\nu - i) \alpha^ {i}, \tag{9}
$$

---

<!-- pdf page 644 -->

\(\zeta(s)\) 是黎曼泽塔函数，对所有 \(s \neq 1\)，它都是解析连续的.

对 \(g_{\nu}(z)\) 做简单的求导便可得到递归关系式

$$
z \frac {\partial}{\partial z} [ g _ {\nu} (z) ] \equiv \frac {\partial}{\partial (\ln z)} g _ {\nu} (z) = g _ {\nu - 1} (z). \tag{10}
$$

该关系式从级数展开式(4)很容易便能得到,但也可从定义积分式(3)推导出来.于是我们有

$$
z \frac {\partial}{\partial z} [ g _ {\nu} (z) ] = \frac {z}{\Gamma (\nu)} \int_ {0} ^ {\infty} \frac {\mathrm{e} ^ {x} x ^ {\nu - 1} \mathrm{d} x}{(\mathrm{e} ^ {x} - z) ^ {2}}.
$$

分部积分后，我们得到

$$
z \frac {\partial}{\partial z} [ g _ {\nu} (z) ] = \frac {z}{\Gamma (\nu)} \left[ - \frac {x ^ {\nu - 1}}{\mathrm{e} ^ {x} - z} \Big | _ {0} ^ {\infty} + (\nu - 1) \int_ {0} ^ {\infty} \frac {x ^ {\nu - 2} \mathrm{d} x}{\mathrm{e} ^ {x} - z} \right].
$$

已积分部分在上下限均为零 (只要 \(\nu > 1\)), 而未积分部分正好给出 \(g_{\nu-1}(z)\). 于是递归关系式 (10) 对所有 \(\nu > 1\) 都成立.

若要让 (10) 式成为函数 \(g_{\nu}(z)\) 定义的一部分，我们应将该函数的概念延拓到所有 \(\nu\)，包括 \(\nu \leqslant 0\)。按照这样的方法，Robinson 证明 (9) 式对所有 \(\nu < 1\) 和所有非整 \(\nu > 1\) 都适用。对于正整数 \(\nu = m\)，我们则有

$$
g_{m}(\mathrm{e}^{-\alpha}) = \frac{(-1)^{m - 1}}{(m - 1)!}\left[\sum_{i = 1}^{m - 1}\frac{1}{i} -\ln \alpha \right]\alpha^{m - 1} + \sum_{\substack{i = 0\\ i\neq m - 1}}^{\infty}\frac{(-1)^{i}}{i!}\zeta (m - i)\alpha^{i}. \tag{11}
$$

(9) 式和 (10) 式合在一起, 给出了当 \(\alpha\) 很小时, 函数 \(g_{\nu}(\mathrm{e}^{-\alpha})\) 的完整描述; 我们可以检验这两个表达式都符合递归关系式

$$
\frac {\partial}{\partial \alpha} g _ {\nu} (\mathrm{e} ^ {- \alpha}) = - g _ {\nu - 1} (\mathrm{e} ^ {- \alpha}). \tag{12}
$$

对于 \(\nu = \frac{5}{2}, \frac{3}{2}\) 和 \(\frac{1}{2}\) 这些特殊值，我们从 (9) 式求得：

$$
g _ {5 / 2} (\alpha) = 2. 3 6 \alpha^ {3 / 2} + 1. 3 4 - 2. 6 1 \alpha - 0. 7 3 0 \alpha^ {2} + 0. 0 3 4 7 \alpha^ {3} + \dots , \tag{13a}
$$

$$
g _ {3 / 2} (\alpha) = - 3. 5 4 \alpha^ {1 / 2} + 2. 6 1 + 1. 4 6 \alpha - 0. 1 0 4 \alpha^ {2} + 0. 0 0 4 2 5 \alpha^ {3} + \dots , \tag{13b}
$$

$$
g_{1/2}(\alpha) = 1.77 \alpha^{-1/2} - 1.46 + 0.208 \alpha - 0.0128 \alpha^2 + \cdots. \tag{13c}
$$

这里所引用的诸项在所有的 \(\alpha \leqslant 1\) 情形得到的精度好于百分之一. 伦敦已经将这些函数在 \(0 \leqslant \alpha \leqslant 2\) 范围内的数值列成表格 (London, 1954).

第7章和第9章中，相对论性玻色子所涉及的若干重要积分值如下：

$$
\int_ {0} ^ {\infty} x ^ {2} \ln (1 - \mathrm{e} ^ {- x}) \mathrm{d} x = - 2 \zeta (4) = - \frac {\pi^ {4}}{4 5}, \tag{14a}
$$

---

<!-- pdf page 645 -->

$$
\int_ {0} ^ {\infty} \frac {x ^ {2}}{\mathrm{e} ^ {x} - 1} \mathrm{d} x = 2 \zeta (3) \simeq 2. 4 0 4 1 1, \tag{14b}
$$

$$
\int_ {0} ^ {\infty} \frac {x ^ {3}}{\mathrm{e} ^ {x} - 1} \mathrm{d} x = 6 \zeta (4) = \frac {\pi^ {4}}{1 5}. \tag{14c}
$$

## E. 费米-狄拉克积分

在应用费米-狄拉克统计法的理论中，我们遇到一类积分：

$$
F _ {\nu} (z) = \int_ {0} ^ {\infty} \frac {x ^ {\nu - 1} \mathrm{d} x}{z ^ {- 1} \mathrm{e} ^ {x} + 1} \quad (0 \leqslant z <  \infty , \nu > 0). \tag{1}
$$

在本附录中，我们打算研究在参数 \(z\) 的整个区域内 \(F_{\nu}(z)\) 的性态。根据与玻色-爱因斯坦积分的情形中相同的理由，我们在这里引进另一个函数 \(f_{\nu}(z)\)，以使对于所有的 \(z\)，有：

$$
f _ {\nu} (z) \equiv \frac {1}{\Gamma (\nu)} F _ {\nu} (z) = \frac {1}{\Gamma (\nu)} \int_ {0} ^ {\infty} \frac {x ^ {\nu - 1} \mathrm{d} x}{z ^ {- 1} \mathrm{e} ^ {x} + 1}. \tag{2}
$$

对于 \(z\) 较小的情形，(2) 式中的被积函数可以展开成 \(z\) 的幂级数形式，其结果为：

$$
f_{\nu}(z)=\frac{1}{\Gamma(\nu)}\int_{0}^{\infty}x^{\nu-1}\sum_{l=1}^{\infty}(-1)^{l-1}(z\mathrm{e}^{-x})^{l}\mathrm{d}x=\sum_{l=1}^{\infty}(-1)^{l-1}\frac{z^{l}}{l^{\nu}}=z-\frac{z^{2}}{2^{\nu}}+\frac{z^{3}}{3^{\nu}}-\cdots; \tag{3}
$$

因而，在 \(z \ll 1\) 时，对于所有的 \(\nu\)，函数 \(f_{\nu}(z)\) 的特性就像 \(z\) 本身一样。

函数 \(f_{\nu}(z)\) 与玻色-爱因斯坦函数 \(g_{\nu}(z)\) 的关系如下：

$$
f _ {\nu} (z) = g _ {\nu} (z) \vdash 2 ^ {1 - \nu} g _ {\nu} (z ^ {2}) \quad (0 <  z <  1, \nu > 0; z = 1, \nu > 1).
$$

在第9章中我们需要确定相对论性费米-狄拉克积分的数值，此时便要用到上面的关系式：

$$
\int_ {0} ^ {\infty} x ^ {2} \ln (1 + \mathrm{e} ^ {- x}) \mathrm{d} x = \frac {7 \pi^ {4}}{3 6 0}, \tag{[668]}
$$

$$
\int_ {0} ^ {\infty} \frac {x ^ {2}}{\mathrm{e} ^ {x} + 1} \mathrm{d} x = \frac {3 \zeta (3)}{2} \simeq 1. 8 0 3 0 9, \tag{5a}
$$

$$
\int_ {0} ^ {\infty} \frac {x ^ {3}}{\mathrm{e} ^ {x} + 1} \mathrm{d} x = \frac {7 \pi^ {4}}{1 2 0}. \tag{5b}
$$

\(f_{\nu}(z)\) 和 \(f_{\nu -1}(z)\) 通过递归公式

$$
z \frac {\partial}{\partial z} [ f _ {\nu} (z) ] \equiv \frac {\partial}{\partial (\ln z)} f _ {\nu} (z) = f _ {\nu - 1} (z) \tag{6}
$$

---

<!-- pdf page 646 -->

相联系, 这个关系很容易从级数展开 (3) 得到, 但也能够从积分定义 (2) 得到.

为了研究大 z 情形的费米-狄拉克积分的行为, 我们引入变量

$$
\xi = \ln z, \tag{7}
$$

因此有

$$
F _ {\nu} (\mathrm{e} ^ {\xi}) \equiv T (\nu) f _ {\nu} (\mathrm{e} ^ {\xi}) = \int_ {0} ^ {\infty} \frac {x ^ {\nu - 1} \mathrm{d} x}{\mathrm{e} ^ {x - \xi} + 1}. \tag{8}
$$

对于 \(\xi\) 值较大的情形，主要由因子 \((\mathrm{e}^{x}-\xi+1)^{-1}\) 所控制。该因子与它的极限值，即零（当 \(x \to \infty\) 时）和几乎是 1（当 \(x \to 0\) 时）之间只有在 \(x = \xi\) 点邻近有显著偏差（请参看图 E.1）。这个“显著变化区域”的宽度为 \(O(1)\)，因而远比量级为 \(O(\xi)\) 的总有效积分区域小得多。因此，在最低阶近似下，可以用一个阶跃函数代替图 E.1 的实际曲线，阶跃函数如图上的虚线所示。（8）式于是化为：

$$
F _ {\nu} (\mathrm{e} ^ {\xi}) \approx \int_ {0} ^ {\xi} x ^ {\nu - 1} \mathrm{d} x = \frac {\xi^ {\nu}}{\nu}, \tag{[669]}
$$

图 E.1

$$
f _ {\nu} (\mathrm{e} ^ {\xi}) \approx \frac {\xi^ {\nu}}{\Gamma (\nu + 1)}.
$$

因而，相应地

$$
F_{\nu}(\mathrm{e}^{\xi}) = \int_{0}^{\xi} x^{\nu-1} \left[ 1 - \frac{1}{\mathrm{e}^{\xi-x} + 1} \right] \mathrm{d}x + \int_{\xi}^{\infty} x^{\nu-1} \frac{1}{\mathrm{e}^{x-\xi} + 1} \mathrm{d}x, \tag{10}
$$

为了发展一种更好的近似，我们将(8)式改写为：

并在两个积分中分别作以下代换

$$
x = \xi - \eta_ {1} \quad \text {和} \quad x = \xi + \eta_ {2}, \tag{12}
$$

其结果为：

$$
F _ {\nu} (\mathrm{e} ^ {\xi}) = \frac {\xi^ {\nu}}{\nu} - \int_ {0} ^ {\xi} \frac {(\xi - \eta_ {1}) ^ {\nu - 1} \mathrm{d} \eta_ {1}}{\mathrm{e} ^ {\eta_ {1}} + 1} + \int_ {0} ^ {\infty} \frac {(\xi + \eta_ {2}) ^ {\nu - 1} \mathrm{d} \eta_ {2}}{\mathrm{e} ^ {\eta_ {2}} + 1}. \tag{13}
$$

---

<!-- pdf page 647 -->

因为 \(\xi \gg 1\)，同时仅当 \(\eta\) 数量级为 1 时被积函数才是显著的，所以第一个积分中的下限可以用 \(\infty\) 代替。而且，可以在两个积分中使用相同的变量 \(\eta\)，其结果为：

$$
\begin{array}{l} F _ {\nu} (\mathrm{e} ^ {\xi}) \approx \frac {\xi^ {\nu}}{\nu} + \int_ {0} ^ {\infty} \frac {(\xi + \eta) ^ {\nu - 1} - (\xi - \eta) ^ {\nu - 1}}{\mathrm{e} ^ {\eta} + 1} \mathrm{d} \eta \\ = \frac {\xi^ {\nu}}{\nu} + 2 \sum_ {j = 1, 3, 5, \dots} \binom {\nu - 1} {j} \left[ \xi^ {\nu - 1 - j} \int_ {0} ^ {\infty} \frac {\eta^ {j}}{\mathrm{e} ^ {\eta} + 1} \mathrm{d} \eta \right]; \end{array} \tag{14}
$$

在最后一步 (14) 式中被积函数中的分子已被展成 \(\eta\) 的幂级数. 现在

$$
\frac {1}{\Gamma (j + 1)} \int_ {0} ^ {\infty} \frac {\eta^ {j}}{\mathrm{e} ^ {\eta} + 1} \mathrm{d} \eta = 1 - \frac {1}{2 ^ {j + 1}} + \frac {1}{3 ^ {j + 1}} - \dots = \left(1 - \frac {1}{2 ^ {j}}\right) \zeta (j + 1); \tag{16}
$$

参看 (2) 式和 (3) 式, 其中 \(\nu = j + 1\) 和 \(z = 1\). 将 (16) 式代入 (15) 式之后, 我们求得

$$
\begin{array}{l} f _ {\nu} (\mathrm{e} ^ {\xi}) = \frac {\xi^ {\nu}}{\Gamma (\nu + 1)} \left[ 1 + 2 \nu \sum_ {j = 1, 3, 5, \dots} \left\{(\nu - 1) \dots (\nu - j) \left(1 - \frac {1}{2 ^ {j}}\right) \frac {\zeta (j + 1)}{\zeta^ {j + 1}} \right\} \right] \\ = \frac {\xi^ {\nu}}{\Gamma (\nu + 1)} \left[ 1 + \nu (\nu - 1) \frac {\pi^ {2}}{6} \frac {1}{\xi^ {2}} + \nu (\nu - 1) (\nu - 2) (\nu - 3) \frac {7 \pi^ {4}}{3 6 0} \frac {1}{\xi^ {4}} + \dots \right], \end{array} \tag{17}
$$

此式是所要求的渐近公式——通常称为索末菲引理（请看 Sommer feld, 1928）. \( ^{①} \)

通过相同处理过程，可以导出以下渐近结果：

$$
\begin{array}{l} \int_ {0} ^ {\infty} \frac {\phi (x) \mathrm{d} x}{e ^ {x - \xi} + 1} = \int_ {0} ^ {\xi} \phi (x) \mathrm{d} x + \frac {\pi}{6} \left(\frac {\mathrm{d} \phi}{\mathrm{d} \xi}\right) _ {x = \xi} + \frac {\pi}{3 6 0} \left(\frac {\mathrm{d} ^ {3} \phi}{\mathrm{d} x ^ {3}}\right) _ {x = \xi} \\ + \frac {3 1 \pi^ {6}}{1 . 2 0} \left(\frac {\mathrm{d} ^ {5} \phi}{\mathrm{d} x ^ {5}}\right) _ {x = \xi} + \dots , \end{array} \tag{18}
$$

①罗兹对渐近展开式做了更加细致的研究(Rhodes, 1950)，后来丁格尔也做了跟进(Dingle, 1956)，他们证明从(13)式到(14)式的过程忽略了一项，对于 $\varepsilon$ 较大的情形，所忽略项的量级为 $e^{-\xi}$。这项结果就是 $\cos\{(\nu-1)\pi\}F_{\nu}(e^{-\xi}) \equiv \cos\{(\nu-1)\pi\}F_{\nu}(1/z)$。对于 $z$ 较大情形，这项项实际上等于 $\cos\{(\nu-1)\pi\}/z$，并且与展开式(17)中任何诸项比较，它都是可以略而不计的。当然，对于 $\nu=\frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \cdots$，这些都是在费米-约拉克统计法的大多数重要应用中出现的值，忽略的项是恒等于零的。

对于 \(\nu = 2\) 的情形，将忽略项包括进来就可得到恒等式

$$
f_{2}(\mathrm{e}^{\xi}) + f_{2}(\mathrm{e}^{-\xi}) = \frac{1}{2}\xi^{2} + \frac{\pi^{2}}{6},
$$

此式与8.3.B节的内容相关。

---

<!-- pdf page 648 -->

这个结果很显然是 (17) 式的推广. 其中, \(\varphi(x)\) 是 \(x\) 的任意品优函数. 可以指出, 在这个展开式中的数值系数趋于极限值 2.

布莱克莫尔 (Blakemore, 1962) 已经将函数 \( f_{\nu}(\mathrm{e}^{\xi}) \) 在 \( -4 \leqslant \xi \leqslant +10 \) 范围内的数值列成表格，他的表格涵盖了从 0 到 \( +5 \) 的所有整数阶和从 \( -\frac{1}{2} \) 到 \( +\frac{9}{2} \) 的所有半整数阶.

## F. 理想玻色气体的严格分析和玻色－爱因斯坦凝聚的发端

我们在这个附录中研究理想玻色气体问题，但这里我们不再武断地把(7.1.2)式中 \(N\) 的初始求和式里面的凝聚项 \((\varepsilon = 0)\) 去掉，并把剩余部分近似为从 \(\varepsilon = 0\) 到 \(\varepsilon = \infty\) 的积分。我们将转而借助一些数学恒等式来直接计算初始求和式，这些恒等式可追溯到泊松和雅可比在19世纪早期的工作。很幸运，这些恒等式让我们不再必须用积分近似代替求和，而得到的结果则对任意 \(N\) 值都有效（不过对于所有实用性目的而言，我们可以假定 \(N \gg 1\)）。有关这个方法的相应细节，参见 Pathria (1983) 及其中列举的参考文献。

我们考虑由质量为 m 的粒子构成的理想玻色气体，它囚禁在 \(L \times L \times L\) 的立方几何内，并附加周期性边界条件，这样的话单粒子能量本征值是

$$
\varepsilon := \frac {h ^ {2}}{2 n L ^ {2}} (n _ {1} ^ {2} + n _ {2} ^ {2} + n _ {3} ^ {2}), \quad (n _ {i} = 0, \pm 1, \pm 2, \dots). \tag{1}
$$

[671] 于是 (7.12) 式的求和就有如下形式

$$
\begin{array}{l} N = \sum_ {\varepsilon} (\mathrm{e} ^ {\alpha + \beta \varepsilon} - 1) ^ {- 1} = \sum_ {\varepsilon} \sum_ {j = 1} ^ {\infty} \mathrm{e} ^ {- j (\alpha + \beta \varepsilon)} \\ = \sum_ {j = 1} ^ {\infty} \mathrm{e} ^ {- j \alpha} \left[ \sum_ {n _ {1}} \mathrm{e} ^ {- j w n _ {1} ^ {2}} \sum_ {n _ {2}} \mathrm{e} ^ {- j w n _ {2} ^ {2}} \sum_ {n _ {3}} \mathrm{e} ^ {- j w n _ {3} ^ {2}} \right], \end{array} \tag{2}
$$

其中 \(\alpha = -\mu / kT, \beta = 1 / kT\)，以及

$$
w = \frac {\beta h ^ {2}}{2 m L ^ {2}} = \pi \left(\frac {\lambda}{L}\right) ^ {2}, \tag{3}
$$

\(\lambda \left( = h / \sqrt{2\pi mkT}\right)\) 是粒子的平均热波长.

为了计算 (2) 中的求和, 我们利用泊松求和公式 (参考 Schwartz, 1966):

$$
\sum_ {n = - \infty} ^ {\infty} f (n) = \sum_ {q = - \infty} ^ {\infty} F (q); \quad F (q) = \int_ {- \infty} ^ {\infty} f (x) \mathrm{e} ^ {2 \pi \mathrm{i} q x} \mathrm{d} x. \tag{4}
$$

---

<!-- pdf page 649 -->

函数 \(F(q)\) 自然而然是初始函数 \(f(n)\) 的傅里叶变换. 选择 \(f(n)=\mathrm{e}^{-jwn^{2}}\)，我们求得重要的恒等式

$$
\sum_ {n = - \infty} ^ {\infty} \mathrm{e} ^ {- j w n ^ {2}} = \sqrt {\frac {\pi}{j w}} \sum_ {q = - \infty} ^ {\infty} \mathrm{e} ^ {- \pi^ {2} q ^ {2} / j w}. \tag{5}
$$

(5) 式中 \(q = 0\) 的项，假如按照这个问题的通常处理方法，把对 \(n\) 的求和换成积分，求得的结果就正好等于这一项。注意到这一点会给我们带来启迪。因此，\(q \neq 0\) 的项就表示由于单粒子态的离散性而导致的修正。对 (2) 式中三个求和的每一个都利用 (5) 式，我们求得

$$
\begin{array}{l} N = \sum_ {j = 1} ^ {\infty} \mathrm{e} ^ {- j \alpha} \prod_ {i = 1} ^ {3} \left[ \sqrt {\frac {\pi}{j w}} \sum_ {q _ {i}} \mathrm{e} ^ {- \pi^ {2} q _ {i} ^ {2} / j w} \right] \\ = \left(\frac {\pi}{w}\right) ^ {3 / 2} \sum_ {\boldsymbol {q}} \sum_ {j = 1} ^ {\infty} \frac {\mathrm{e} ^ {- j \alpha}}{j ^ {3 / 2}} \exp \left[ - \frac {\pi^ {2}}{j w} (q _ {1} ^ {2} + q _ {2} ^ {2} + q _ {3} ^ {2}) \right] \\ = \frac {L ^ {3}}{\lambda^ {3}} \sum_ {j = 1} ^ {\infty} \left[ \frac {\mathrm{e} ^ {- j \alpha}}{j ^ {3 / 2}} + \sum_ {\boldsymbol {q}} ^ {\prime} \frac {\mathrm{e} ^ {- j \alpha}}{j ^ {3 / 2}} \exp \left(- \frac {\pi^ {2}}{j w} (q _ {1} ^ {2} + q _ {2} ^ {2} + q _ {3} ^ {2})\right) \right], \end{array} \tag{6}
$$

其中第二个求和项中带撇的求和号表示 \(q = 0\) 这一项已从这个求和中取出.

(6) 式中 \(q = 0\) 的项正是系统中处于激发态的总粒子数的大体积结果，即 \(Vg_{3/2}(\mathrm{e}^{-\alpha})/\lambda^3\)。在第二个求和项中，对 \(j\) 的求和可借助恒等式 (4) 的直接推广，即

$$
\sum_ {n = a} ^ {b} f (n) = \frac {1}{2} f (a) + \frac {1}{2} f (b) + \sum_ {l = - \infty} ^ {\infty} F _ {a, b} (l); \quad F _ {a, b} (l) = \int_ {a} ^ {b} f (x) \mathrm{e} ^ {2 \pi \mathrm{i} l x} \mathrm{d} x \tag{7}
$$

求出, (7) 式中 \(a\) 和 \(b\) 是满足 \(b > a\) 的整数. 将 (7) 式应用于 (6) 式中的带撇求和, 我们求得

$$
\begin{array}{l} \sum_ {j = 1} ^ {\infty} j ^ {- 3 / 2} \mathrm{e} ^ {- j \alpha} \mathrm{e} ^ {- \gamma (\boldsymbol {q}) / j} = \sum_ {j = 0} ^ {\infty} j ^ {- 3 / 2} \mathrm{e} ^ {- j \alpha} \mathrm{e} ^ {- \gamma (\boldsymbol {q}) / j} \\ = \sqrt {\frac {\pi}{\gamma (\boldsymbol {q})}} \sum_ {l = - \infty} ^ {\infty} \exp [ - 2 \sqrt {\gamma (\boldsymbol {q})} (\alpha + 2 \pi \mathrm{i} l) ^ {1 / 2} ], \end{array} \tag{[672]}
$$

其中

$$
\gamma (\boldsymbol {q}) = \frac {\pi^ {2} q ^ {2}}{w} = \frac {\pi L ^ {2} q ^ {2}}{\lambda^ {2}} > 0. \tag{8}
$$

我们容易注意到，无论 \(\alpha\) 取何值，\(l \neq 0\) 的项最多是 \(\exp(-L/\lambda)\) 数量级，当 \(L \gg \lambda\) 时，这些项统统可以忽略。这样的话，如果我们只保留 \(l = 0\) 的项，并不会产生

---

<!-- pdf page 650 -->

出 \((\lambda /L)^{n}\) 数量级的误差. 于是我们求得

$$
N \approx \frac {L ^ {3}}{\lambda^ {3}} [ g _ {3 / 2} (\mathrm{e} ^ {- \alpha}) + \pi^ {1 / 2} c ^ {1 / 2} s (y) ], \tag{9}
$$

其中

$$
S (y) = \sum_ {q} ^ {\prime} \frac {\mathrm{e} ^ {- 2 R (q)}}{R (q)}; \quad R (q) = y \sqrt {q _ {1} ^ {2} + q _ {2} ^ {2} + q _ {3} ^ {2}}, \tag{10}
$$

而 \(y\) 则由下式给出

$$
y = \pi^ {1 / 2} \alpha^ {1 / 2} \frac {L}{\lambda}. \tag{11}
$$

从 (13.6.36) 式可以看到, 参量 \(y\) 是以关联长度 \(\xi\) 表示的系统横向维度 \(L\) 的测度——确切而言, \(y = L / 2\xi\). 于是我们预期, 随着我们降低系统温度并且进入到相变区域, 在相变点附近的一个极小温度范围之内, 这个参量会从非常大的值变到非常小的值. 稍后我们就会考查本问题的这一方面.

在这里,值得注意一下如果把(10)式中出现的对q的求和换成积分——这只在\(y\to0\)极限下是合理的——由(9)式我们求得

$$
N \approx \frac {L ^ {3}}{\lambda^ {3}} \left[ g _ {3 / 2} (\mathrm{e} ^ {- \alpha}) + \pi^ {1 / 2} \alpha^ {1 / 2} \left(\frac {\pi}{y ^ {3}}\right) \right] = \frac {L ^ {3}}{\lambda^ {3}} g _ {3 / 2} (\mathrm{e} ^ {- \alpha}) + \frac {1}{\alpha}, \tag{12}
$$

[673] 与7.1节中我们求得的大体积结果完美吻合。为了了解做此替换所产生的“误差度”，我们必须更精确地计算这个求和。为此，我们利用另一个数学恒等式，该式由Chaba和Pathria最先建立(Chaba and Pathria, 1975)，如下

$$
\sum_ {q} ^ {\prime} \left[ \frac {y ^ {2}}{q ^ {2} (y ^ {2} + \pi^ {2} q ^ {2})} + \frac {\pi}{q} \mathrm{e} ^ {- 2 y q} \right] = 2 \pi y + \frac {\pi^ {2}}{y ^ {2}} + C _ {3}, \tag{13}
$$

其中

$$
C _ {3} = \pi \lim _ {y \rightarrow 0} \left(\sum_ {q} ^ {\prime} \frac {\mathrm{e} ^ {- 2 y q}}{q} - \int_ {\text {所有} q} \frac {\mathrm{e} ^ {- 2 y q}}{q} \mathrm{d} q\right) \simeq - 8. 9 1 3 6. \tag{14}
$$

有必要注意到常数 \(C_3\) 与简单立方晶格的马德隆常数直接相关；参考文献举例而言可看 Harris and Monkhorst (1970). 现在，由于 (13) 式等号左边的求和式的第二部分直接正比于 \(S(y)\)，我们可将 (9) 式重写为如下形式

$$
N \approx \frac {L ^ {3}}{\lambda^ {3}} g _ {3 / 2} (\mathrm{e} ^ {- \alpha}) + \frac {L ^ {2}}{\lambda^ {2}} \frac {\pi}{y ^ {2}} + \frac {L ^ {2}}{\lambda^ {2}} \left(\frac {C _ {3}}{\pi} + 2 y - \frac {y ^ {2}}{\pi} \sum_ {q} ^ {\prime} \frac {1}{q ^ {2} (y ^ {2} + \pi^ {2} q ^ {2})}\right). \tag{15}
$$

我们观察到 (15) 式等号右边的第二项等于 \(1/\alpha\) —— 当 \(\alpha \ll 1\) 时它正好是 \(N_{0}\)。这样一来，我们的分析中自然而然地产生出了凝聚，而不用像通常的处理那样早早地抽取出来。

---

<!-- pdf page 651 -->

现在，鉴于对于小 \(\alpha\)，

$$
g _ {3 / 2} (\mathrm{e} ^ {- \alpha}) \approx \zeta \left(\frac {3}{2}\right) - 2 \pi^ {1 / 2} \alpha^ {1 / 2}, \tag{16}
$$

(15) 式可进一步简化为

$$
N \approx \frac {L ^ {3}}{\lambda^ {3}} \zeta (3 / 2) + N _ {0} + \frac {L ^ {2}}{\lambda^ {2}} \left(\frac {C _ {3}}{\pi} - \frac {y ^ {2}}{\pi} \sum_ {q} ^ {\prime} \frac {1}{q ^ {2} (y ^ {2} + \pi^ {2} q ^ {2})}\right). \tag{17}
$$

引入大体积临界温度 \(T_{c}(\infty)\)，就如 (7.1.24) 式所定义的那样，

$$
T _ {\mathrm{c}} (\infty) = \frac {h ^ {2}}{2 \pi m k} \left[ \frac {N}{L ^ {3} \zeta \left(\frac {3}{2}\right)} \right] ^ {2 / 3} = T \frac {\lambda^ {2}}{L ^ {2}} \left[ \frac {N}{\zeta \left(\frac {3}{2}\right)} \right] ^ {2 / 3}, \tag{18}
$$

我们从(17)式求得想要的结果，即

$$
N _ {0} = N \left[ 1 - \left(\frac {T}{T _ {c} (\infty)}\right) ^ {3 / 2} \right] + \frac {L ^ {2}}{\lambda^ {2}} \left(- \frac {C _ {3}}{\pi} + \frac {y ^ {2}}{\pi} \sum_ {q} \frac {1}{q ^ {2} (y ^ {2} + \pi^ {2} q ^ {2})}\right). \tag{19}
$$

这个表达式的第一部分是 \(N_{0}\) 的标准大体积结果，而第二部分表示这个量的“有限尺度修正”。更重要的是，这里的主体项是 \(N\) 量级，而修正项是 \(N^{2/3}\) 量级。在热力学极限下，修正项全然失去了重要性，于是我们就剩下通常处理方法得到的传统结果。

最后，我们研究作为 \(T\) 的函数的标度参量 \(y\) 的变化；这也使我们能够考查随着温度从高于 \(T_{\mathrm{c}}(\infty)\) 降到低于 \(T_{\mathrm{c}}(\infty)\)，关联长度 \(\xi\) 和凝聚分数 \(f(= N_0 / N)\) 是以何种方式增进的。为此，我们引入标度化温度，定义为 \(t = [T - T_{\mathrm{c}}(\infty)] / T_{\mathrm{c}}(\infty)\)，并在三个不同的区域中研究该问题：

(a) 对于 \(t > 0\)，且满足 \(1 \gg t \gg N^{-1/3}\)，我们利用习题 7.3 所给出的 \(\alpha\) 的结果。将该结果结合 (11) 式，我们得到

$$
y \approx \frac {3}{4} \left[ \zeta \left(\frac {3}{2}\right) \right] ^ {2 / 3} N ^ {1 / 3} t, \tag{20a}
$$

$$
\xi \approx \frac {2}{3} \left[ \zeta \left(\frac {3}{2}\right) \right] ^ {- 2 / 3} q _ {t} ^ {- 1}, \tag{20b}
$$

$$
f \approx \frac {1 6 \pi}{9} \left[ \zeta \left(\frac {3}{2}\right) \right] ^ {- 2} N ^ {- 1} t ^ {- 2}, \tag{20c}
$$

其中 \(\ell (= L / N^{1/3})\) 是系统中平均原子间距.

---

<!-- pdf page 652 -->

(b) 对于 \(|t|=O(N^{-1/3})\)，参量 \(y=O(1)\)，其值必须通过数值方法确定。当 \(t=0\) 时，其值可由方程 \(S(y_0)=2\) 确定；参见 (9) 式和 (16) 式。我们这就得到：\(y_0 \simeq 0.973\)。在这个区域中关联长度 \(\xi\) 是 \(O(L)\)，凝聚分数是 \(O(N^{-1/3})\)。

(c) 对于 \(t < 0\)，且满足 \(1 \gg |t| \gg N^{-1/3}\)，我们得到

$$
y \approx \sqrt {\frac {2 \pi}{3}} \left[ \zeta \left(\frac {3}{2}\right) \right] ^ {- 1 / 3} N ^ {- 1 / 6} | t | ^ {- 1 / 2}, \tag{21a}
$$

$$
\xi \approx \sqrt {\frac {3}{8 \pi}} \left[ \zeta \left(\frac {3}{2}\right) \right] ^ {1 / 3} \frac {L ^ {3 / 2}}{\ell^ {1 / 2}} | t | ^ {1 / 2}, \tag{21b}
$$

$$
f \approx \frac {3}{2} | t |. \tag{21c}
$$

这样我们就看到了在 \(t=0\) 附近的极小温度范围 \(O(N^{-1/3})\) 内，参量 \(y\) 是如何从 \(O(N^{1/3})\) 的值降到 \(O(N^{-1/6})\) 的值的，与此同时关联长度 \(\xi\) 从 \(O(\ell)\) 的值升至 \(O(L^{3/2}/\ell^{1/2})\) 的值，以及凝聚分数从 \(O(N^{-1})\) 的值升至 \(O(1)\) 的值。随着 \(N \to \infty\)，相变区域塌缩到奇点 \(t=0\)，并且玻色－爱因斯坦凝聚现象成为一个临界现象。

## [675] G. Watson 函数

在本附录中我们考查函数

$$
W_{d}(\phi) = \int_{0}^{\infty} \mathrm{e}^{-\phi x} [\mathrm{e}^{-x} I_{0}(x)]^{d} \mathrm{d}x \tag{1}
$$

的渐近行为，其中 \(0 \leqslant \phi \ll 1\)。首先，我们注意到如果我们令 \(\phi = 0\)，则积分结果只有在 \(d > 2\) 的情况下才是收敛的。为了看清这一点，我们观察到当取 \(\phi = 0\) 时，收敛与否主要取决于 \(x\) 很大时的情况，在大 \(x\) 极限下，被积函数

$$
[ \mathrm{e} ^ {- x} I _ {0} (x) ] ^ {d} \approx (2 \pi x) ^ {- d / 2} \quad (x \gg 1). \tag{2}
$$

很清楚，当 \(d > 2\) 时，这个积分就将是收敛的；否则就会发散。由此我们得出结论，

$$
W _ {d} (0) = \int_ {0} ^ {\infty} [ \mathrm{e} ^ {- x} I _ {0} (x) ] ^ {d} \mathrm{d} x \tag{3}
$$

当 \(d > 2\) 时存在.

然后我们再来看导数

$$
W _ {d} ^ {\prime} (\phi) = - \int_ {0} ^ {\infty} \mathrm{e} ^ {- \phi x} [ \mathrm{e} ^ {- x} I _ {0} (x) ] ^ {d} x \mathrm{d} x. \tag{4}
$$

---

<!-- pdf page 653 -->

通过和上面一样的论证，我们可以得出结论，

$$
W _ {d} ^ {\prime} (0) = - \int_ {0} ^ {\infty} [ \mathrm{e} ^ {- x} I _ {0} (x) ] ^ {d} x \mathrm{d} x \tag{5}
$$

当 \(d > 4\) 时存在. 当 \(d < 4\) 时, \(W_{d}^{\prime}(\phi)\) 随 \(\phi \rightarrow 0\) 发散的方式如下:

$$
\begin{array}{l} W _ {d} ^ {\prime} (\phi) = - \int_ {0} ^ {\infty} \mathrm{e} ^ {- y [ \mathrm{e} ^ {- y / \phi} I _ {\phi} ]} \int_ {0} ^ {\infty} \mathrm{d} \frac {1}{\phi^ {2}} y \mathrm{d} y \\ \sim - \frac {1}{(\Gamma \pi) ^ {d / 2} \phi^ {(4 - d) / 2}} \int_ {0} ^ {\infty} \mathrm{e} ^ {- y (2 - d) / 2} \mathrm{d} y (\phi \ll 1) \\ = - \frac {\Gamma \{(4 - d) / 2 \}}{(2 \pi) ^ {d / 2} \phi^ {(4 - d) / 2}}. \end{array}
$$

将 (6) 式对 \(\phi\) 进行积分, 同时忆及先前关于 \(W_{d}(0)\) 的评论, 我们就能求得想要的结果:

$$
W_{d}(\phi)\approx\left\{\begin{array}{ll}(2\pi)^{-d/2}\Gamma\{(2-d)/2\}\phi^{-(2-d)/2}+\text{常数}&\text{当}d<2\\ (2\pi)^{-1}\ln(1/\phi)+\text{常数}&\text{当}d=2\\ W_{d}(0)^{-(2\pi)^{-d/2}}[\Gamma\{(2+d)/2\}|\phi^{(d-2)/2}&\text{当}2<d.\end{array}\right. \tag{[676]}
$$

对于 \(d > 4\)，由于此时 \(W_{d}(0)\) 和 \(W_{d}^{\prime}(0)\) 均存在，因而我们有较为简单的结果：

$$
W_{d}(\phi) \approx W_{d}(0) - |W_{d}^{\prime}(0)|\phi. \tag{8}
$$

中间情形 \(d = 4\) 所出现的一些问题可通过将积分 (4) 拆分为两个部分而得到简化：

$$
\int_ {0} ^ {\infty} = \int_ {0} ^ {1} + \int_ {1} ^ {\infty}. \tag{9}
$$

第一部分显然是有限的；函数 \(W_{4}^{\prime}(\phi)\) 随着 \(\phi \to 0\) 而呈现出的发散性源于第二部分，当 \(\phi \ll 1\) 时，这部分可写作

$$
\approx \int_ {1} ^ {\infty} \mathrm{e} ^ {- \phi x} (2 \pi x) ^ {- 2} x \mathrm{d} x = \frac {1}{4 \pi^ {2}} E _ {1} (\phi), \tag{10}
$$

其中 \(E_{1}(\phi)\) 是指数积分；参阅 Abramowitz and Stegun (1964)，第五章. 由于当 \(\phi \ll 1\) 时，\(E_{1}(\phi) \approx -\ln \phi\)，我们可以得出结论

$$
W _ {4} ^ {\prime} (\phi) \approx \frac {1}{4 \pi^ {2}} \ln \phi . \tag{11}
$$

将 (11) 式对 \(\phi\) 进行积分, 我们求得

$$
W_{4}(\phi) \approx W_{4}(0) - \frac{1}{4\pi^{2}}\phi \ln(1/\phi). \tag{12}
$$

(7) 式, (8) 式以及 (12) 式就是本附录的主要结果.

作为记录，我们在此写出以下两个数：

$$
W_{3}(0) = 0.50546, \quad W_{4}(0) = 0.30987. \tag{13}
$$

---

<!-- pdf page 654 -->

## H. 热力学关系式

下面四个方程有时被称作为“四大著名公式”，它们给出了偏导数之间的关系。借助它们，我们可以轻而易举地推导出任意一个系集中的热力学关系，也可以得到不同系集之间的变换关系；“系集（assembly）”意指系统所依赖的一组热力学参量。如果 \(x, y, z\) 这几个量是互为关联的，那么

[677]

$$
\left(\frac {\partial x}{\partial y}\right) _ {z} = 1 / \left(\frac {\partial y}{\partial x}\right) _ {z}, \tag{1a}
$$

$$
\left(\frac {\partial}{\partial z} \left(\frac {\partial y}{\partial x}\right) _ {z}\right) _ {x} = \left(\frac {\partial}{\partial x} \left(\frac {\partial y}{\partial z}\right) _ {x}\right) _ {z}, \tag{1b}
$$

$$
\left(\frac {\partial x}{\partial y}\right) _ {z} \left(\frac {\partial y}{\partial z}\right) _ {x} ^ {\prime} \left(\frac {\partial z}{\partial x}\right) _ {y} = - 1, \tag{1c}
$$

$$
\left(\frac {\partial x}{\partial y}\right) _ {w} = \left(\frac {\partial x}{\partial y}\right) _ {z} + \left(\frac {\partial x}{\partial z}\right) _ {y} \left(\frac {\partial z}{\partial y}\right) _ {w}. \tag{1d}
$$

熵 \(S(N,V,U)\) 和微正则系综

我们用熵来描述一个封闭、等容、绝热系集，因此它是内能、体积、分子数的函数：

$$
\mathrm{d} S = \frac {1}{T} \mathrm{d} U + \frac {P}{T} \mathrm{d} V - \frac {\mu}{T} \mathrm{d} N, \tag{2a}
$$

$$
\frac {1}{T} = \left(\frac {\partial S}{\partial U}\right) _ {V, N}, \tag{2b}
$$

$$
\frac {P}{T} = \left(\frac {\partial S}{\partial V}\right) _ {U, N}, \tag{2c}
$$

$$
\frac {\mu}{T} = - \left(\frac {\partial S}{\partial N}\right) _ {U, V}. \tag{2d}
$$

有关熵的麦克斯韦关系式是

$$
\left(\frac {\partial (1 / T)}{\partial V}\right) _ {U, N} = \left(\frac {\partial (P / T)}{\partial U}\right) _ {V, N}, \tag{3a}
$$

$$
\left(\frac{\partial(1/T)}{\partial N}\right)_{U,V} = -\left(\frac{\partial(\mu/T)}{\partial U}\right)_{V,N}, \tag{3b}
$$

$$
\left(\frac{\partial(P/T)}{\partial N}\right)_{U,V} = -\left(\frac{\partial(\mu/T)}{\partial V}\right)_{U,N}. \tag{3c}
$$

熵可通过微正则系综中微观态的数目

$$
\Gamma (N, V, U; \Delta U) = \operatorname{Tr} (\Delta_ {\Delta U} (U - \mathcal {H})) \tag{4}
$$

---

<!-- pdf page 655 -->

来确定，其中 \(\mathcal{H}\) 是系统的哈密顿量，而 \(\Delta_{\Delta U}(x)\) 则是阶跃函数，在 0 到 \(\Delta U\) 区间内它等于 1，其他范围内等于零。这里的量 \(\Gamma(N,V,U;\Delta U)\) 表示能量处于 \(U\) 和 \(U + \Delta U\) 之间的离散量子态数目。于是熵就由下式给出

$$
S(N, V, U) = k \ln \Gamma(N, V, U; \Delta U). \tag{5}
$$

大体积系统的熵值并不依赖于 \(\Delta U\) 的取值.

亥姆霍兹自由能 \(A(N,V,T) = U - TS\) 和正则系综

我们用亥姆霍兹自由能来描述一个封闭、等容、等温系集，因此它是温度、体积、分子数的函数：

$$
\mathrm{d} A = - S \mathrm{d} T - P \mathrm{d} V + \mu \mathrm{d} N, \tag{6a}
$$

$$
S = - \left(\frac {\partial A}{\partial T}\right) _ {V, N}, \tag{6b}
$$

$$
P = - \left(\frac {\partial A}{\partial V}\right) _ {T, N}, \tag{6c}
$$

$$
\mu = \left(\frac {\partial A}{\partial N}\right) _ {T, V}. \tag{6d}
$$

有关亥姆霍兹自由能的麦克斯韦关系式是

$$
\left(\frac {\partial S}{\partial V}\right) _ {T, N} = \left(\frac {\partial P}{\partial T}\right) _ {V, N}, \tag{7a}
$$

$$
\left(\frac{\partial S}{\partial N}\right)_{T,V} = -\left(\frac{\partial \mu}{\partial T}\right)_{V,N}, \tag{7b}
$$

$$
\left(\frac{\partial P}{\partial N}\right)_{T,V} = -\left(\frac{\partial \mu}{\partial V}\right)_{T,N}. \tag{7c}
$$

通过正则配分函数

$$
Q _ {N} (V, T) = \mathrm{Tr} (\exp (- \beta \mathcal {H})) = \int \mathrm{e} ^ {- \beta U} \left\{\frac {1}{\Delta U} \Gamma (N, V, U; \Delta U) \right\} \mathrm{d} U, \tag{8}
$$

我们可以确定亥姆霍兹自由能

$$
A(N, V, T) = -kT \ln Q_N(V, T). \tag{9}
$$

---

<!-- pdf page 656 -->

[679]

热力学势 \(\Pi (\mu ,V,T) = -A + \mu N = PV\) 和巨正则系综

我们用热力学势来描述一个开放、等容、等温系集，因此它是温度、体积、化学势的函数：

$$
\mathrm{d} \Pi = S \mathrm{d} T + P \mathrm{d} V + N \mathrm{d} \mu ,
$$

$$
S = \left(\frac {\partial \Pi}{\partial T}\right) _ {V, \mu}, \tag{10a}
$$

$$
P = \left(\frac{\partial \Pi}{\partial V}\right)_{T, \mu}, \tag{10b}
$$

$$
N = \left(\frac {\partial \Pi}{\partial \mu}\right) _ {T, V}. \tag{10c}
$$

有关热力学势的麦克斯韦关系式是

$$
\left(\frac {\partial S}{\partial V}\right) _ {T, \mu} = \left(\frac {\partial P}{\partial T}\right) _ {V, \mu}, \tag{11a}
$$

$$
\left(\frac {\partial S}{\partial \mu}\right) _ {T, V} = \left(\frac {\partial N}{\partial T}\right) _ {V, \mu}, \tag{11b}
$$

$$
\left(\frac {\partial P}{\partial \mu}\right) _ {T, V} = \left(\frac {\partial N}{\partial V}\right) _ {T, \mu}. \tag{11c}
$$

热力学势的宗量中只有 \(V\) 是广延量，因此我们可以这样写： \(\Pi (\mu ,V,T) = P(\mu ,T)V\) ，这就是说，压强是每单位体积的热力学势。因此，我们可以用压强 \(P\) 、熵密度 \(s = S / V\) 、数密度 \(n = N / V\) 写出更简单的热力学关系式：

$$
\mathrm{d} P = s \mathrm{d} T + n \mathrm{d} \mu , \tag{12a}
$$

$$
s = \left(\frac {\partial P}{\partial T}\right) _ {\mu}, \tag{12b}
$$

$$
n = \left(\frac{\partial P}{\partial \mu}\right)_T, \tag{12c}
$$

$$
\left(\frac{\partial s}{\partial \mu}\right)_{T} = \left(\frac{\partial n}{\partial T}\right)_{\mu}. \tag{12d}
$$

$$
\mathcal {Q} (\mu , V, T) = \mathrm{tr} (\exp (- \beta \mathcal {Q} + \beta \mu N)) = \sum_ {N = 0} ^ {\infty} \mathrm{e} ^ {\beta \mu N} Q _ {N} (V, T),
$$

通过巨正则配分函数

我们可以确定热力学势和压强

$$
P (\mu , T) = \frac {\Pi (\mu , V , T)}{V} = \frac {k T}{V} \ln \mathcal {Q} (\mu , V, T). \tag{[680]}
$$

---

<!-- pdf page 657 -->

吉布斯自由能 \(G(N,P,T) = A + PV = U - TS + PV = \mu N\) 和等压系综

我们用吉布斯自由能来描述一个封闭、等压、等温系集，因此它是温度、压强、分子数的函数：

$$
\mathrm{d} G = - S \mathrm{d} T + V \mathrm{d} P + \mu \mathrm{d} N \tag{15a}
$$

$$
S = - \left(\frac {\partial G}{\partial T}\right) _ {P, N}, \tag{15b}
$$

$$
V = \left(\frac {\partial G}{\partial P}\right) _ {T, N}, \tag{15c}
$$

$$
\mu = \left(\frac{\partial G}{\partial N}\right)_{T,P}. \tag{15d}
$$

有关吉布斯自由能的麦克斯韦关系式是

$$
\left(\frac{\partial S}{\partial P}\right)_{T,N} = -\left(\frac{\partial V}{\partial T}\right)_{P,N}, \tag{16a}
$$

$$
\left(\frac{\partial S}{\partial N}\right)_{T,P} = -\left(\frac{\partial \mu}{\partial T}\right)_{P,N}, \tag{16b}
$$

$$
\left(\frac {\partial V}{\partial N}\right) _ {T, P} = \left(\frac {\partial \mu}{\partial P}\right) _ {T, N}. \tag{16c}
$$

吉布斯自由能的宗量中只有 \(N\) 是广延量，因此我们可以这样写：\(G(N,P,T)=N\mu(P,T)\)，这就是说，化学势是每个粒子的吉布斯自由能。因此，我们可以用压强 \(P\)、每个粒子的熵 \(s=S/N\)、比体积 \(v=V/N\) 写出更简单的热力学关系式：

$$
\mathrm{d} \mu = - s \mathrm{d} T + v \mathrm{d} P, \tag{17a}
$$

$$
s = - \left(\frac {\partial \mu}{\partial T}\right) _ {P}, \tag{17b}
$$

$$
v = \left(\frac{\partial \mu}{\partial P}\right)_T, \tag{17c}
$$

$$
\left(\frac {\partial s}{\partial P}\right) _ {T} = - \left(\frac {\partial v}{\partial T}\right) _ {P}. \tag{17d}
$$

通过等压配分函数

$$
Y_{N}(P,T)=\mathrm{Tr}(\exp(-\beta{\mathcal{H}}-\beta PV))=\frac{1}{\lambda^{3}}\int_{0}^{\infty}\mathrm{e}^{-\beta PV}Q_{N}(V,T)\mathrm{d}V \tag{18}
$$

我们可以确定吉布斯自由能和化学势；这里出现了热德布罗意波长的3次方，

---

<!-- pdf page 658 -->

目的是使得配分函数无量纲化，它在经典热力学极限下是无关紧要的。于是我们有如下结果

$$
G (N, P, T) = N \mu (P, T) = - k T \ln Y _ {N} (P, T). \tag{19}
$$

人们常在计算机模拟中使用等压系综，这样可以避开一级相变中出现的二相共存区域。

内能 \(U(N,V,S)\)

我们用内能来描述一个封闭、等容、绝热系集，因此它是熵、体积、分子数的函数：

$$
\mathrm{d} U = T \mathrm{d} S - P \mathrm{d} V + \mu \mathrm{d} N, \tag{20a}
$$

$$
T = \left(\frac {\partial U}{\partial S}\right) _ {V, N}, \tag{20b}
$$

$$
P = - \left(\frac {\partial U}{\partial V}\right) _ {S, N}, \tag{20c}
$$

$$
\mu = \left(\frac{\partial U}{\partial N}\right)_{S,V}. \tag{20d}
$$

有关内能的麦克斯韦关系式是

$$
\left(\frac{\partial T}{\partial V}\right)_{S,N} = -\left(\frac{\partial P}{\partial S}\right)_{V,N}, \tag{21a}
$$

$$
\left(\frac {\partial T}{\partial N}\right) _ {S, V} = \left(\frac {\partial \mu}{\partial S}\right) _ {V, N}, \tag{21b}
$$

$$
\left(\frac{\partial P}{\partial N}\right)_{S,V} = -\left(\frac{\partial \mu}{\partial V}\right)_{S,N}. \tag{21c}
$$

焓 \(H(N,P,S) = U + PV\)

我们用焓来描述一个封闭、等压、绝热系集，因此它是熵、压强、分子数的函数：

$$
\mathrm{d} H = T \mathrm{d} S + V \mathrm{d} P + \mu \mathrm{d} N, \tag{22a}
$$

$$
T = \left(\frac{\partial H}{\partial S}\right)_{P,N}, \tag{22b}
$$

$$
V = \left(\frac{\partial H}{\partial P}\right)_{S,N}, \tag{22c}
$$

$$
\mu = \left(\frac{\partial H}{\partial N}\right)_{S,P}. \tag{22d}
$$

---

<!-- pdf page 659 -->

有关焓的麦克斯韦关系式是

$$
\left(\frac {\partial T}{\partial P}\right) _ {S, N} = \left(\frac {\partial V}{\partial S}\right) _ {P, N}, \tag{[682]}
$$

$$
\left(\frac {\partial T}{\partial N}\right) _ {S, P} = \left(\frac {\partial \mu}{\partial S}\right) _ {P, N}, \tag{23a}
$$

$$
\left(\frac {\partial V}{\partial N}\right) _ {S, P} = \left(\frac {\partial \mu}{\partial P}\right) _ {S, N}. \tag{23b}
$$

化学家常使用这个系集来描述在实验室固定压强环境中发生的化学反应，反应速度非常之快，因此系统与环境之间来不及有大量热能交换。

磁自由能 \(F(T,B) = U(S,M) - TS - BM\)

我们用磁自由能来描述处于温度 \(T\) 和磁场 \(B\) 环境中，具有固定数目磁偶极子的系统。热力学关系式和麦克斯韦关系式是

$$
\mathrm{d} F = - S \mathrm{d} T - M \mathrm{d} B, \tag{24a}
$$

$$
S = - \left(\frac {\partial F}{\partial T}\right) _ {B}, \tag{24b}
$$

$$
M = - \left(\frac {\partial F}{\partial B}\right) _ {T}, \tag{24c}
$$

$$
\left(\frac{\partial S}{\partial B}\right)_{T} = \left(\frac{\partial M}{\partial T}\right)_{B}. \tag{24d}
$$

这一系集是用定场正则系综来定义的，对于自旋为 \(\{s_i\}\)、偶极矩 \(\mu\)、交换能 \(J_{ij}\) 的系统，正则配分函数是

$$
Q _ {N} (T, B) = \operatorname{Tr} (\exp (- \beta \mathcal {H})) = \sum_ {\{\boldsymbol {s} \}} \exp \left(\sum_ {(i, j)} K _ {i j} \boldsymbol {s} _ {i} \cdot \boldsymbol {s} _ {j} + b \sum_ {i} s _ {z, i}\right), \tag{25}
$$

其中耦合常数 \(K_{ij} = J_{ij}/kT\)，外场耦合是 \(b = \mu B/kT\)。于是磁自由能由下式给出

$$
F(T, B) = -k T \ln Q_N(T, B). \tag{26}
$$

## 下凸性和方差

熵 \(S\) 的下凸性 (convexity) (可由热力学第二定律得出) 要求自由能的所有二阶导数的符号都相同. 这些导数全都与一些统计量的方差成正比. 重要的例子有比热、等温压缩率和磁化率:

---

<!-- pdf page 660 -->

[683]

$$
C _ {V} = T \left(\frac {\partial S}{\partial T}\right) _ {V, N} = - T \left(\frac {\partial^ {2} A}{\partial T ^ {2}}\right) _ {V, N} = \frac {\langle \mathcal {H} ^ {2} \rangle - \langle \mathcal {H} \rangle^ {2}}{k T ^ {2}} \geqslant 0, \tag{27}
$$

$$
\kappa_ {T} = \frac {1}{n ^ {2}} \left(\frac {\partial n}{\partial \mu}\right) _ {T} = \frac {1}{n ^ {2}} \left(\frac {\partial^ {2} P}{\partial \mu^ {2}}\right) _ {T} = \left(\frac {1}{n k T}\right) \frac {\langle N ^ {2} \rangle - \langle N \rangle^ {2}}{\langle N \rangle} \geqslant 0, \tag{28}
$$

$$
\chi_ {T} = \left(\frac {\partial M}{\partial H}\right) _ {T} = - \left(\frac {\partial^ {2} F}{\partial H ^ {2}}\right) _ {T} = \frac {\langle M ^ {2} \rangle - \langle M \rangle^ {2}}{k T} \geqslant 0. \tag{29}
$$

## I. 伪随机数

计算机模拟运算中所使用到的随机数其实并不是真正随机的，它们实际上都是伪随机数。伪随机数尽可能地表现出随机数列的特征，但它们是用简单的整数算法生成的。“任何设想用算术方法生成随机数字的人无疑都是走火入魔了，我们已经多次指出过这样是产生不了随机数的——有一些方法能够生成随机数，但是严格的算术方法是不行的。”(von Neumann, 1951)冯·诺伊曼的这句名言并非意在阻止人们使用伪随机数，而是要促使伪随机数的使用者们去了解伪随机数是如何生成的、它们的统计性质、还有它们潜在的缺陷。在许多领域的计算机模拟计算中，伪随机数生成器都是必不可少的，但我们在对其进行充分的测试之前不应该盲目地信任它。有大量文献从理论角度阐述了创建及通过实际操作检测伪随机数生成器的方法，读者可以参阅 Knuth (1997), L'Ecuyer (1988, 1999)，以及 Press et al. (2007).

最常使用、也经过了最多测试的一类伪随机数生成器，基于大数（通常是素数）的整数算术模。最简单的一类生成器使用素数模线性同余方法，它们（伪）随机地生成 \([1,2,\cdots,m-1]\) 范围内的数字，其中 \(m\) 是一个素数。新数字的产生基于先前的数字，公式是

$$
r_{j} = ar_{j-1} \bmod m, \tag{1}
$$

其中乘子 \(a\) 是一个小于 \(m\) 的整数，我们选择它，实际操作来模拟它；如果 \(a\) 合适，那么在所选 \(m-1\) 次序列中所生成的整数序列应当有 \(m-2, \cdots, m-1\) 中的所有整数，每个整数都严格地经过一次；在这之后，我们会出现整数。用 \(m^{-1}\) 获得序列的浮点数，我们就能得到开区间 \((0,1)\) 范围内的故障码点数。这样能够生成 0 到 1 之间均匀分布的 \(m-1\) 个浮点数，而浮点数 0.0 和 1.0 则不会出现在所有中。操作中所选用的模数一般小于 2，这样我们使用 4 个字节来存储它。这种形式中，模数会在 20 次调用后重复。在某些应用中，这可能是合适的，但对于用作科研的代码而言，往往是不合适的。即使是并不复杂的模拟也会耗尽这简单的生成过程。不过，我们可以组合不同模数和同乘子的细节同合成器，这样给出的周期就是 888，统计 888 的体积小 (L'Euryer 1988)。下面的算法，是组合使用

---

<!-- pdf page 661 -->

两个线性同余生成器来生成均匀分布伪随机浮点数 r，相比起使用单个生成器，这个算法所得到的不重复数字序列要长得多。

算法

$$
\begin{array}{l} q _ {j} = a _ {1} q _ {j - 1} \mathrm{mod} m _ {1} \\ s _ {j} = a _ {2} s _ {j - 1} \mathrm{mod} m _ {2} \\ z = (q _ {j} - s _ {j}) \\ \text { if } z \leqslant 0, \text { then } z = z + m _ {1} - 1 \\ r = z m _ {1} ^ {- 1} \end{array}
$$

组合生成器的周期长度等于素数因子 \(m_{1}-1\) 和 \(m_{2}-1\) (两者不相等) 的乘积。L'Ecuyer 推荐如下乘子和模 (L'Ecuyer, 1988): \(m_{1}=2147483563=2^{31}-85\), \(a_{1}=40014\), \(m_{2}=2147483399=2^{31}-249\), \(a_{2}=40692\). 这两个生成器的每一个都在谱测试以及其他关联测试中表现得很好 (Knuth, 1997), 另外 \((m_{1}-1)/2\) 和 \((m_{2}-1)/2\) 是互质的, 因此这个生成器的周期是 \(2.3\times10^{18}\). 由于 \(a_{i}m_{i}<2^{53}\), 我们可以很容易地在使用 IEEE 双精度浮点数计算的高级语言中实现它。L'Ecuyer 和 Press 等人也展示了如何通过 4 字节整数计算来实现这个生成器 (L'Ecuyer, 1988 和 Press et al., 2007). 我们也可以打乱伪随机数字的实际次序, 这样就能提高统计性 (Bays and Durham, 1976).

还有一些其他种类的随机数算法以及许多可用的优秀生成器，它们在计算机领域经过了大量的测试，在科研领域得到了广泛的应用；相关总结见Newman and Barkema(1999)、Gentle(2003)，以及Landau and Binder(2009)。然而，在得到伪随机序列的平衡，其微的关联能够产生极大的波动（相较于严格解而言），因此使用生成器时必须多加小心。参见Ferrenberg, Landau and Wong(1992), Beale(1996)，以及图1.1.1不同种类的生成器，有不同的关联性。因此，在测试计算代码时，改用一下基于不同算法的生成器有时候会是一个管用的策略。

## 高斯分布伪随机数

人们经常需要从高斯分布中抽取伪随机数，这个高斯分布中心在原点，方差为1：\(P(g)=\exp(-g^{2}/2)/\sqrt{2\pi}\)。以下算法基于Box和Muller的算法(Box and Muller, 1958)，可以从一对对均匀伪随机数生成高斯分布伪随机数。

## 算法

从均匀分布伪随机数 \(x\) 和 \(y\) 生成一对高斯分布伪随机数 \(g_{1}\) 和 \(g_{2}\).

---

<!-- pdf page 662 -->

REPEAT

$$
x = 2 \operatorname{rand}() - 1.0
$$

$$
y = 2 \operatorname{rand}() - 1. 0
$$

$$
s = x^{2} + y^{2}
$$

$$
\begin{array}{l} \text {UNTIL} s <  \frac {1}{2} \\ w = \sqrt {\frac {- 2 \ln s}{s}} \\ g _ {1} = x w \\ g _ {2} = y w \end{array}
$$

(a) 

(b) 

图1.1 (a) \(32 \times 32\) 伊辛晶格在长度度上能量的分布（实线表示）和使用Wolfe算法计算出的分布结果所用的伪随机算法基于R250的移位寄存器（虚线表示）。①卡罗算法使用Wolfe的卡罗算法、错误分析（Press et al., 2007）的ran2()计算得到的结果，不过难以判断如下，这个分布难以与严格分布的误差区分开来的误差罗结果与误差分布的偏差，单位是每个点的统值乘数加号表示的\(x^{2}\)的结果，\(x\)号表表示移位寄存器的结果，另两种情况下的\(x^{2}\)值，一者有210个有2点，给出\(x^{2}\)的值是一者有217个有零点，给出\(x^{2}\)值是\(5 \times 10^{4}\)，算出的偏差分别是-0.5和(1300\(\sigma\)；参见13.4.A节和Beale (1996)。