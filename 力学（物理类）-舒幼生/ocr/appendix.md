# 附录 数学补充知识


<!-- PDF p.367 -->

## 附录 数学补充知识

## A 行列式

## A.1 行列式

行列式的符号用||表示，其内横行竖列放置的数学量或者数学运算符号称为元素，记为\(a_{ij}\)，下标中的i为行标，j为列标。行列式内行数与列数相同，含有n行n列元素的行列式称为n阶行列式。例如：

$$
\left| \begin{array}{c c c} 2 & 1 & 1 \\ 1 & - 2 & - 1 \\ - 1 & - 1 & 2 \end{array} \right|, \quad \left| \begin{array}{c c c} i & x & F _ {x} \\ j & y & F _ {y} \\ k & z & F _ {z} \end{array} \right|
$$

是两个具体的3阶行列式.左边行列式内的第1行3个元素为2,1,1;右边行列式内的第3列3个元素为 \( F_{x},F_{y},F_{z} \) .3阶行列式可以一般地表述成：

$$
\left| \begin{array}{c c c} a _ {1 1} & a _ {1 2} & a _ {1 3} \\ a _ {2 1} & a _ {2 2} & a _ {2 3} \\ a _ {3 1} & a _ {3 2} & a _ {3 3} \end{array} \right|.
$$

2阶、1阶、零阶行列式可分别表述成：

$$
\left| \begin{array}{c c} a _ {1 1} & a _ {1 2} \\ a _ {2 1} & a _ {2 2} \end{array} \right|, \quad | a _ {1 1} |, \quad | \quad |,
$$

其中零阶行列式内不包含元素.

正如分式 \(a / b\) 是一种称为除法的数学运算，行列式也是一种数学运算。行列式的运算规则可用下述递归方式定义：

$$
\begin{array}{l} | \quad | = 1, \\ | a _ {1 1} | = a _ {1 1} | \quad | = a _ {1 1}, \\ - \dots \left| \begin{array}{c c} a _ {1 1} & a _ {1 2} \\ a _ {2 1} & a _ {2 2} \end{array} \right| = a _ {1 1} | a _ {2 2} | - a _ {2 1} | a _ {1 2} | = \dots , \\ \left| \begin{array}{c c c} a _ {1 1} & a _ {1 2} & a _ {1 3} \\ a _ {2 1} & a _ {2 2} & a _ {2 3} \\ a _ {3 1} & a _ {3 2} & a _ {3 3} \end{array} \right| = a _ {1 1} \left| \begin{array}{c c} a _ {2 2} & a _ {2 3} \\ a _ {3 2} & a _ {3 3} \end{array} \right| - a _ {2 1} \left| \begin{array}{c c} a _ {1 2} & a _ {1 3} \\ a _ {3 2} & a _ {3 3} \end{array} \right| + a _ {3 1} \left| \begin{array}{c c} a _ {1 2} & a _ {1 3} \\ a _ {2 2} & a _ {2 3} \end{array} \right| = \dots , \\ \vdots \\ \end{array}
$$

这一定义方式实为按第1列递归展开方式，规则如下：

零阶行列式的运算结果为1.


<!-- PDF p.368 -->

将 \(n\) 阶行列式记为 \(A_{n}\)，当 \(n \geqslant 1\) 时，顺次取 \(A_{n}\) 的第 1 列中第 \(i (i = 1,2,\cdots,n)\) 个元素 \(a_{i1}\)，删去第 1 列和第 \(i\) 行，余下 \((n-1)^{2}\) 个元素组成 \((n-1)\) 阶行列式，记为 \(A_{n-1}^{[i]}\)，则有

$$
A _ {n} = \sum_ {i = 1} ^ {n} (- 1) ^ {i - 1} a _ {i 1} A _ {n - 1} ^ {[ i ]}.
$$

行列式有诸多数学性质，其中之一是行、列可全置换性。将 \(n\) 阶行列式中的第 \(i=1,2,\cdots,n\) 行元素依次改排为第 \(j=1,2,\cdots,n\) 列元素（此时第 \(j=1,2,\cdots,n\) 列元素自然地改排成第 \(j=1,2,\cdots,n\) 行元素），组成新的 \(n\) 阶行列式，其运算结果与原 \(n\) 阶行列式运算结果相同。例如：

$$
\left| \begin{array}{c c c} 2 & 1 & 1 \\ 1 & - 2 & - 1 \\ - 1 & - 1 & 2 \end{array} \right| = \left| \begin{array}{c c c} 2 & 1 & - 1 \\ 1 & - 2 & - 1 \\ 1 & - 1 & 2 \end{array} \right|,
$$

$$
\left| \begin{array}{c c c} i & x & F _ {x} \\ j & y & F _ {y} \\ k & z & F _ {z} \end{array} \right| = \left| \begin{array}{c c c} i & j & k \\ x & y & z \\ F _ {x} & F _ {y} & F _ {z} \end{array} \right|.
$$

据行、列可全置换性，不难导出行列式按第1行递归展开的规则，此处从略。

## A.2 应用

线性代数方程组解式可用行列式简洁地表述. 例如对含有 3 个未知量 \(x_{1}, x_{2}, x_{3}\) 的线性代数方程组：

$$
\left\{ \begin{array}{l} a _ {1 1} x _ {1} + a _ {1 2} x _ {2} + a _ {1 3} x _ {3} = b _ {1}, \\ a _ {2 1} x _ {1} + a _ {2 2} x _ {2} + a _ {2 3} x _ {3} = b _ {2}, \\ a _ {3 1} x _ {1} + a _ {3 2} x _ {2} + a _ {3 3} x _ {3} = b _ {3}. \end{array} \right.
$$

## 引入分母行列式

$$
D = \left| \begin{array}{c c c} a _ {1 1} & a _ {1 2} & a _ {1 3} \\ a _ {2 1} & a _ {2 2} & a _ {2 3} \\ a _ {3 1} & a _ {3 2} & a _ {3 3} \end{array} \right|,
$$

## 和分子行列式

$$
D _ {1} = \left| \begin{array}{c c c} b _ {1} & a _ {1 2} & a _ {1 3} \\ b _ {2} & a _ {2 2} & a _ {2 3} \\ b _ {3} & a _ {3 2} & a _ {3 3} \end{array} \right|, \quad D _ {2} = \left| \begin{array}{c c c} a _ {1 1} & b _ {1} & a _ {1 3} \\ a _ {2 1} & b _ {2} & a _ {2 3} \\ a _ {3 1} & b _ {3} & a _ {3 3} \end{array} \right|, \quad D _ {3} = \left| \begin{array}{c c c} a _ {1 1} & a _ {1 2} & b _ {1} \\ a _ {2 1} & a _ {2 2} & b _ {2} \\ a _ {3 1} & a _ {3 2} & b _ {3} \end{array} \right|,
$$

则在 \(D \neq 0\) 时，可以证明方程组的解能表述为

$$
x _ {i} = \frac {D _ {i}}{D}, i = 1, 2, 3.
$$

含有 \(n\) 个未解量的线性代数方程组解，可类似地写出。

行列式在数学其他方面和在物理中的某些应用，后面陆续给出。


<!-- PDF p.369 -->

例1 导出3阶行列式的最后结果.

解 接前述内容，有

$$
\left| \begin{array}{c c} a _ {1 1} & a _ {1 2} \\ a _ {2 1} & a _ {2 2} \end{array} \right| = a _ {1 1} a _ {2 2} - a _ {2 1} a _ {1 2},
$$

$$
\begin{array}{l} \left| \begin{array}{c c c} a _ {1 1} & a _ {1 2} & a _ {1 3} \\ a _ {2 1} & a _ {2 2} & a _ {2 3} \\ a _ {3 1} & a _ {3 2} & a _ {3 3} \end{array} \right| = a _ {1 1} (a _ {2 2} a _ {3 3} - a _ {3 2} a _ {2 3}) - a _ {2 1} (a _ {1 2} a _ {3 3} - a _ {3 2} a _ {1 3}) + a _ {3 1} (a _ {1 2} a _ {2 3} - a _ {2 2} a _ {1 3}) \\ = (a _ {1 1} a _ {2 2} a _ {3 3} + a _ {2 1} a _ {3 2} a _ {1 3} + a _ {3 1} a _ {1 2} a _ {2 3}) - (a _ {1 1} a _ {3 2} a _ {2 3} + a _ {2 1} a _ {1 2} a _ {3 3} + a _ {3 1} a _ {2 2} a _ {1 3}). \end{array}
$$

例2 前面用递归方式给出了行列式的运算规则，下面试用递归的思想方法求解两个数学题.

(1) 导出 \(n\) 个不同元素无重复的全排列公式 \(P_{n}\);

(2) 已知首项为 \(a\)，公比 \(0 \leqslant q < 1\) 的无穷等比级数之和 \(S\) 是有限量，试求 \(S\).

解 （1）n 个不同元素所有无重复全排列个数记为 \(P_{n}\)；用 \((a_{i})\) 表示元素，用_表示元素间和首、尾外可有的空位，每一个全排列可图示为

$$
_ {-} (a _ {i 1}) _ {-} (a _ {i 2}) _ {-} (a _ {i 3}) _ {-} \dots_ {-} (a _ {i n}) _ {-}
$$

新增第 \(n+1\) 个元素，有 \(n+1\) 个空位可供其加入。在 \(P_{n}\) 基础上用这种方式得到 \(P_{n+1}\)，排列方式之间不会有重复。考虑到 \(P_{1}=1\)，即有 \(P_{n}\) 的下述递归关系：

$$
P _ {n + 1} = (n + 1) P _ {n}, \quad P _ {1} = 1,
$$

即得

$$
P _ {n} = n!.
$$

本题中的递归方式与行列式中递归方式相似，是相邻者之间从复杂到简单的约化式关联.

(2) s 可表述为

$$
s = a + a q + a q ^ {2} + a q ^ {3} + a q ^ {4} + \dots = a + q (a + a q + a q ^ {2} + a q ^ {3} + \dots),
$$

圆括号中的内容与原表达式内容比较，似乎少了“最后”一项，但该项趋于零，因此两者仍为同构。即有

$$
s = a + q s, \quad \text {解得} \quad s = a / (1 - q).
$$

本题中的递归方式具有自返性，建立的是自身与自身的关联。

## B 矢量的代数运算

## B.1 矢量的叠加与分解

简单地可以说，没有方向的量是标量，标量带有正、负号；既有大小又有方向的量是矢量，记为 \(A\). \(A\) 的大小称为 \(A\) 的模量，是个正的量，记作 \(A\). 标量 \(\alpha\) 与矢量 \(A\) 的乘积仍是一个矢量，记为

$$
\alpha A = B,
$$


<!-- PDF p.370 -->

## B的模量便是

$$
B = | a | A,
$$

此处 \(|\alpha|\) 表示的是 \(\alpha\) 绝对值. \(\alpha\) 为正时，\(\pmb{B}\) 的方向与 \(\pmb{A}\) 的方向一致；\(\alpha\) 为负时，\(\pmb{B}\) 的方向与 \(\pmb{A}\) 的方向相反. 例如 \(\alpha = -1\) 时，\(\pmb{B} = -\pmb{A}\)，\(\pmb{B}\) 的模量与 \(\pmb{A}\) 的模量相同，\(\pmb{B}\) 的方向与 \(\pmb{A}\) 的方向相反. 非零标量 \(\alpha\) 去除矢量 \(\pmb{A}\)，相当于标量 \(\beta = 1 / \alpha\) 去乘矢量 \(\pmb{A}\).

顺着 A 的方向引入一个单位方向矢量(简称方向矢量)a，不考虑量纲，a 的模量是 1. A 与 a 的关系为

$$
\boldsymbol {A} = A \boldsymbol {a}, \quad \text {或} \quad \boldsymbol {a} = A / A.
$$

力学中的一个质点 P 相对某参考点 O 的位置可用由 O 引向 P 的空间矢量 r 来表示，称 r 为位置矢量，简称位矢。力也是矢量，常记作 F。

如图 B-1 所示，质量 m 的质点相对质量为 M 质点的位矢记为 r，前者受后者的万有引

力可表述成

图 B-1

$$
\boldsymbol {F} = - G \frac {M m}{r ^ {3}} \boldsymbol {r},
$$

式中 \(G\) 是一个常量.

对若干个矢量做某些运算时，常将它们平行移动到一个起始点进行。

同类矢量可以相加，或者说可以叠加。最基本的是两个同类矢量 A 与 B 间的叠加，所得仍是一个同类矢量，记作 C，可表述为

$$
\boldsymbol {A} + \boldsymbol {B} = \boldsymbol {C}.
$$

A,B,C之间的关系如图B-2(a)所示，即成矢量的平行四边形叠加法则。也可如图B-2(b)所示，等效地对应有矢量的三角形叠加法则。若干个同类矢量的叠加，按逆归方式可归结为两个同类矢量的叠加，这就是结合律，例如

(a) 

(b) 

图 B-2

$$
\boldsymbol {A} _ {1} + \boldsymbol {A} _ {2} + \boldsymbol {A} _ {3} = (\boldsymbol {A} _ {1} + \boldsymbol {A} _ {2}) + \boldsymbol {A} _ {3}.
$$

矢量 A 减去矢量 B，可等效为矢量 A 加上矢量 -B，因此矢量间的减运算可归结为矢量间的加运算：

$$
\boldsymbol {A} - \boldsymbol {B} = \boldsymbol {A} + (- \boldsymbol {B}).
$$

矢量 \(A, B\) 相加得矢量 \(C\)，也可说成是矢量 \(C\) 分解为矢量 \(A, B\)，这种分解仍可用图 B-2 几何地描述，构成矢量的平行四边形分解法则。一般而言，若干个矢量 \(A_{i}(i=1,2,\cdots,k)\) 叠加成矢量 \(B\)，反之，矢量 \(B\) 可相应地分解成若干个矢量 \(A_{i}(i=1,2,\cdots,k)\)。

在 3 维空间中建立正交的 \(Oxyz\) 坐标系，任何一个矢量 \(A\) 可正交地分解成 \(x, y, z\) 轴上的三个分量 \(A_x, A_y, A_z\)，即有

$$
\boldsymbol {A} = \boldsymbol {A} _ {x} + \boldsymbol {A} _ {y} + \boldsymbol {A} _ {z}.
$$

将 \(x, y, z\) 轴正方向的方向矢量分别记为 \(i, j, k\)，那么 \(A_x, A_y, A_z\) 各自可表述成

$$
\boldsymbol {A} _ {x} = A _ {x} \boldsymbol {i}, \quad \boldsymbol {A} _ {y} = A _ {y} \boldsymbol {j}, \quad \boldsymbol {A} _ {z} = A _ {z} \boldsymbol {k},
$$

其中 \(A_{x}, A_{y}, A_{z}\) 都带有正负号，也可为零。例如，若 \(A_{x}\) 为正，\(A_{x}\) 方向与 \(i\) 方向一致，\(A_{x}\) 若为


<!-- PDF p.371 -->

负， \( A_{x} \)  方向与 i 方向相反， \( A_{x} \)  若为零，则 A 为 yz 平面上的矢量. A 又可表述为

$$
\boldsymbol {A} = A _ {x} \boldsymbol {i} + A _ {y} \boldsymbol {j} + A _ {z} \boldsymbol {k},
$$

或简书成

$$
\boldsymbol {A}: \{A _ {x}, A _ {y}, A _ {z} \} \quad \text {或} \quad (A _ {x}, A _ {y}, A _ {z}).
$$

几何图像上， \( A_{x}, A_{y}, A_{z} \)  与 A 间具有长方体三条棱与一条长对角线间的关系，如图 B-3 所示。由勾股定理可得

$$
A = \sqrt {A _ {x} ^ {2} + A _ {y} ^ {2} + A _ {z} ^ {2}}.
$$

图 B-3

图 B-4

两个同类矢量 A 和 B 相加，也可通过各自对应分量相加来实现，即有

$$
\begin{array}{r l} \boldsymbol {A} + \boldsymbol {B} & = (A _ {x} \boldsymbol {i} + A _ {y} \boldsymbol {j} + A _ {z} \boldsymbol {k}) + (B _ {x} \boldsymbol {i} + B _ {y} \boldsymbol {j} + B _ {z} \boldsymbol {k}) \\ & = (A _ {x} + B _ {x}) \boldsymbol {i} + (A _ {y} + B _ {y}) \boldsymbol {j} + (A _ {z} + B _ {z}) \boldsymbol {k}. \end{array}
$$

图 B-4 所示的是 \(A_{z}=0, B_{z}=0\) 特例.

1 维空间只有左右 1 对延展方向，2 维空间有相互垂直的左右、前后 2 对延展方向，3 维空间有相互垂直的左右、前后、上下 3 对延展方向。可以从数学上想像，若再增加与左右、前后、上下都垂直的 1 对延展方向，便构成 4 维空间。如此继续下去，可在数学上构建高维空间。若空间彼此垂直的延展方向对数为 k，便称这一空间为 k 维空间。事实上，科学发展至今，多维空间已不再是纯粹的数学想像。近代基础物理学家提出超弦理论，认为宇宙的微观结构空间是 10 维空间，只是宏观上卷曲成 3 维空间。类似地，纸上写一个“囚”字，宏观粗粗看去，是一个 2 维“箱子”里关住了一个 2 维的“人”，深入到笔墨颗粒，细细考量，却会发现这“箱子”和“人”其实都是 3 维结构的。

k 维空间中每一对延展方向上设定一个正方向，沿此方向建立坐标轴 \(x_{i}\) 和相应的方向矢量 \(e_{i}\)，那么 k 维空间矢量 A 可一般地分解成

$$
\boldsymbol {A} = A _ {1} \boldsymbol {e} _ {1} + A _ {2} \boldsymbol {e} _ {2} + \dots + A _ {k} \boldsymbol {e} _ {k} = \sum_ {i = 1} ^ {k} A _ {i} \boldsymbol {e} _ {i}, \quad \text {且有} \quad A = \sqrt {\sum_ {i = 1} ^ {k} A _ {i} ^ {2}}.
$$

k维空间两个矢量A和B相现，也可通过各自对应的量相加来实现，即有

$$
\boldsymbol {A} + \boldsymbol {B} = \sum_ {i = 1} ^ {k} (A _ {i} + B _ {i}) \boldsymbol {e} _ {i}.
$$


<!-- PDF p.372 -->

## B.2 矢量的标积

两个矢量 \(A, B\) 的标积，书写和定义为

$$
\boldsymbol {A} \cdot \boldsymbol {B} = A B \cos \phi ,
$$

其中 \(\phi\) 是 \(A\) 与 \(B\) 间的夹角，规定取 \(0 \leqslant \phi \leqslant \pi\)，\(A \cdot B\) 所得结果为一标量，因此称这一运算为标积，又称点乘。\(\phi\) 取锐角、直角和钝角的三种情况，分别有

$$
\boldsymbol {A} \cdot \boldsymbol {B} \left\{ \begin{array}{l l} > 0, & \frac {\pi}{2} > \phi \geqslant 0, \\ = 0, & \phi = \frac {\pi}{2}, \\ <  0, & \pi \geqslant \phi > \frac {\pi}{2}. \end{array} \right.
$$

参照图 B-5，引入 B 沿 A 方向的投影 \(B_{//}\)，或 A 沿 B 方向的投影 \(A_{//}\)，即有

$$
B _ {/ /} = B \cos \phi , \quad A _ {/ /} = A \cos \phi ,
$$

图 B-5

则有

$$
\boldsymbol {A} \cdot \boldsymbol {B} = A B _ {\parallel} = A _ {\parallel} B,
$$

其中 \(B_{//}, A_{//}\) 均可正，可负，也可为零。图 B-5 所示，\(\phi\) 取成锐角，\(B_{//}, A_{//}\) 都为正。

通过标积，可将 \(A\) 的模量和分量各自表述成

$$
\boldsymbol {A} = \sqrt {\boldsymbol {A} \cdot \boldsymbol {A}},
$$

$$
A _ {x} = A \cdot i, \quad A _ {y} = A \cdot j, \quad A _ {z} = A \cdot k.
$$

由标积的定义式，不难导出它的一些基本性质，如

$$
(\alpha \boldsymbol {A}) \cdot \boldsymbol {B} = \alpha (\boldsymbol {A} \cdot \boldsymbol {B}) \quad (\alpha \text {为标量}),
$$

$$
\boldsymbol {A} \cdot \boldsymbol {B} = \boldsymbol {B} \cdot \boldsymbol {A}
$$

$$
\left(\boldsymbol {A} _ {1} + \boldsymbol {A} _ {2}\right) \cdot \boldsymbol {B} = \boldsymbol {A} _ {1} \cdot \boldsymbol {B} + \boldsymbol {A} _ {2} \cdot \boldsymbol {B} \quad (\text {分配律}).
$$

进一步可以导出其他公式，例如：

$$
\begin{array}{r l} (A _ {1} + A _ {2} + A _ {3}) \cdot B & = [ (A _ {1} + A _ {2}) + A _ {3} ] \cdot B \\ & = (A _ {1} + A _ {2}) \cdot B + A _ {3} \cdot B \\ & = A _ {1} \cdot B + A _ {2} \cdot B + A _ {3} \cdot B, \end{array}
$$

$$
\begin{array}{l} \left(\boldsymbol {A} _ {1} + \boldsymbol {A} _ {2}\right) \cdot \left(\boldsymbol {B} _ {1} + \boldsymbol {B} _ {2}\right) = \boldsymbol {A} _ {1} \cdot \left(\boldsymbol {B} _ {1} + \boldsymbol {B} _ {2}\right) + \boldsymbol {A} _ {2} \cdot \left(\boldsymbol {B} _ {1} + \boldsymbol {B} _ {2}\right) \\ = \left(\boldsymbol {B} _ {1} + \boldsymbol {B} _ {2}\right) \cdot \boldsymbol {A} _ {1} + \left(\boldsymbol {B} _ {1} + \boldsymbol {B} _ {2}\right) \cdot \boldsymbol {A} _ {2} \\ = \boldsymbol {B} _ {1} \cdot \boldsymbol {A} _ {1} + \boldsymbol {B} _ {2} \cdot \boldsymbol {A} _ {1} + \boldsymbol {B} _ {1} \cdot \boldsymbol {A} _ {2} + \boldsymbol {B} _ {2} \cdot \boldsymbol {A} _ {2} \\ = \boldsymbol {A} _ {1} \cdot \boldsymbol {B} _ {1} + \boldsymbol {A} _ {1} \cdot \boldsymbol {B} _ {2} + \boldsymbol {A} _ {2} \cdot \boldsymbol {B} _ {1} + \boldsymbol {A} _ {2} \cdot \boldsymbol {B} _ {2}. \\ \end{array}
$$

3 维空间中有

$$
\boldsymbol {i} \cdot \boldsymbol {j} = \boldsymbol {j} \cdot \boldsymbol {k} = \boldsymbol {k} \cdot \boldsymbol {i} = 0, \quad - \boldsymbol {i} \cdot \boldsymbol {i} = \boldsymbol {i} \cdot \boldsymbol {j} = \boldsymbol {k} \cdot \boldsymbol {k} = 1.
$$

## 借此可导出标积的表达式


<!-- PDF p.373 -->

$$
\boldsymbol {A} \cdot \boldsymbol {B} = A _ {x} B _ {x} + A _ {y} B _ {y} + A _ {z} B _ {z}.
$$

k维空间中有

$$
\boldsymbol {e} _ {i} \boldsymbol {e} _ {j} = \delta_ {i j} = \left\{ \begin{array}{l l} 0, & i \neq j, \\ 1, & i = j, \end{array} \right.
$$

\(\delta_{i,j}\)称为克罗内克尔符号. 两个 \(k\) 维空间矢量 \(\pmb{A}, \pmb{B}\) 的标积可表述成

$$
\boldsymbol {A} \cdot \boldsymbol {B} = \sum_ {i = 1} ^ {k} A _ {i} B _ {i}.
$$

标积在力学中有着重要的应用，功的计算便是一例。质点 \(P\) 在运动中的一段无限小的

位移矢量若记为 \(\Delta I\)，其间受力 \(F\)，力 \(F\) 在此过程中对

质点 \(P\) 作功量 \(\Delta W\) 定义为

$$
\Delta W = \boldsymbol {F} \cdot \Delta \boldsymbol {I}.
$$

若如图 B-6 所示，P 自 a 点经路线 L 运动到 b 点，全过程中力 F 所作总功为

图 B-6

$$
\boldsymbol {W} = \sum_ {a} ^ {b} \Delta \boldsymbol {W} \stackrel {\text {一}} {=} \sum_ {a} ^ {b} \boldsymbol {F} \cdot \Delta \boldsymbol {l},
$$

式中 \(F\) 就全路径 \(L\) 而言，一般是变化的，对每一无限小位移 \(\Delta l\)，则处理成不变的。

例3 导出重力功的计算公式.

解：图B-7中z轴竖直向下，另一条直线代表某一xy水平面，质点P从a到b的一条

空间运动曲线便可用图中一条平面曲线代表. \(P\) 的质量记为 \(m\), 重力作功

$$
\begin{array}{l} W = \sum_ {a} ^ {b} (m g) \cdot \Delta l = \sum_ {a} ^ {b} m g \Delta l _ {\parallel} \\ = \sum_ {a} ^ {b} m g \Delta z = m g (z _ {b} - z _ {a}), \end{array}
$$

图 B-7

式中 \(z_{b}-z_{a}\) 是 P 从 a 到 b 下降的高度，改记为 h，重力功可写成

$$
W = m g h.
$$

a 如果在 b 的上方，h 为正，a 如果在 b 的下方，h 为负.

## B.3 矢量的矢积

三维空间两个矢量 \(A, B\) 的矢积，书写和定义为

$$
\boldsymbol {A} \times \boldsymbol {B} = \boldsymbol {C}: \left\{ \begin{array}{l} \boldsymbol {C} = A B \sin \phi , \\ \boldsymbol {C} \text {的方向或由右} \end{array} \right.
$$

\(0 \leqslant \phi \leqslant \pi\)，确保 \(C\) 不取负。按图 B-8 所示，\(B \sin \phi\) 是 \(B\) 的矢端到 \(A\) 的距离，也是 \(A, B\) 构成的平行四边形 \(A\) 边上的高，可见 \(C\) 值等于此平行四边形的面积。\(A \times B\) 所得结果为一矢量，因


<!-- PDF p.374 -->

此称这一运算为矢积，又称叉乘。C的方向，由右手系和左手系两种定义方式确定。

图 B-8

若取右手系，那么沿着 A 的方向伸出右手拇指，沿着 B 的方向伸出食指，中指垂直地伸出的方向定为 C 的方向，如图 B-9 所示。等效的另一种方法是沿着 A 的方向伸出右手除拇指之外的四

指，再将四指朝着 B 所在位置扫过  \( \phi \)  角区域旋转过去，顺势伸出的拇指的指向便是 C 的方向，如图 B-10 所示。前一种方法在  \( A \perp B \)  时象征着 3 维直角坐标框架，取右手系时，空间坐标框架 Oxyz 便如图 B-11 所示。后一种方法称为右手螺旋法。生活用品中常见的螺旋接口，旋转方向与进动方向也分别对应于右手四指握住的方向与拇指伸出的方向，这是因为多数人惯用右手操作，自然适应于右手进动方向。

图 B-9

图 B-10

图 B-11

若取左手系，只要将上述内容中的右手改成左手即可。与图B-9相对应的是图B-12，与图B-10相对应的是图B-13。矢积所得C的方向，在左手系中和在右手系中相反。取左手系时，3维空间坐标框架如图B-14所示。与右手螺旋法对应的是左手螺旋法。生活用品中有个别的螺旋接口，旋转方向与进动方向分别对应左手四指握住的方向与拇指伸出的方向。这样的设计常出于某种安全考虑，例如天然气罐出气端与灶具软管进气端之间便是左手螺旋接口，以防止儿童拧开。

图 B-12

图 B-13

图 B-14

数学上右手系与左手系是平等的。考虑到多数人惯于使用右手，应用时一般都约定选取右手系。

矢积也有一些基本性质，如

$$
(\alpha \boldsymbol {A}) \times \boldsymbol {B} = \alpha (\boldsymbol {A} \times \boldsymbol {B}),
$$

$$
\boldsymbol {A} \times \boldsymbol {B} = - \boldsymbol {B} \times \boldsymbol {A}
$$

(反交换律)，

$$
\left(\boldsymbol {A} _ {1} + \boldsymbol {A} _ {2}\right) \times \boldsymbol {B} = \boldsymbol {A} _ {1} \times \boldsymbol {B} + \boldsymbol {A} _ {2} \times \boldsymbol {B} (\text {分配律}).
$$


<!-- PDF p.375 -->

进一步可导出其他公式，例如

$$
(A _ {1} + A _ {2} + A _ {3}) \times B = A _ {1} \times B + A _ {2} \times B + A _ {3} \times B,
$$

$$
(A _ {1} + A _ {2}) \times (B _ {1} + B _ {2}) = A _ {1} \times B _ {1} + A _ {1} \times B _ {2} + A _ {2} \times B _ {1} + A _ {2} \times B _ {2}.
$$

矢积只能在3维空间中进行，对于坐标基矢有

$$
\boldsymbol {i} \times \boldsymbol {i} = \boldsymbol {j} \times \boldsymbol {j} = \boldsymbol {k} \times \boldsymbol {k} = 0,
$$

$$
i \times j = k, \quad j \times k = i, \quad k \times i = j.
$$

## 借此可导出矢积的行列式表达式

$$
\boldsymbol {A} \times \boldsymbol {B} = \left| \begin{array}{c c c} \boldsymbol {i} & A _ {x} & B _ {x} \\ \boldsymbol {j} & A _ {y} & B _ {y} \\ \boldsymbol {k} & A _ {z} & B _ {z} \end{array} \right|.
$$

矢积在物理学中有广泛的应用. 力学中相对于某参考点位矢为 \(r\) 的质点若受力 \(F\), 则 \(F\) 相对于此参考点的力矩定义为

$$
\boldsymbol {M} = \boldsymbol {r} \times \boldsymbol {F}.
$$

如果质点的动量为 \(p\)，那么它相对于此参考点的角动量定义为

$$
\boldsymbol {L} = \boldsymbol {r} \times \boldsymbol {p}.
$$

矢积方向随右手系、左手系而异，可见 \(M, L\) 方向的设定具有人为因素.

在电学中，电量为 \(q\) 、速度为 \(\pmb{v}\) 的粒子在磁场中所受洛伦兹力可表述为

$$
\boldsymbol {F} = q \boldsymbol {v} \times \boldsymbol {B},
$$

其中 B 是粒子所在处磁场的磁感应强度. 通有电流 I 的导线中, 取无穷小一段, 为线元矢量  \( \Delta I \) , 大小为小段导线长度, 方向为电流方向. 这一小段电流所受磁场的安

$$
\Delta \boldsymbol {F} = I \Delta \boldsymbol {I} \times \boldsymbol {B},
$$

图 B-15 中整段导线电流所受安培力便是

图 B-15

$$
\boldsymbol {F} = \sum_ {a} ^ {b} I \Delta l \times \boldsymbol {B}.
$$

\(\Delta l\) 是空间矢量；\(\pmb{v}\) 是单位时间的空间位移量，因时间是标量，\(\pmb{v}\) 的矢量性便归结为空间位移的矢量性。据牛顿第二定律 \(F = ma\)，\(m\) 是标量，\(a\) 是单位时间的速度变化量，\(a\) 的矢量性归结为 \(\pmb{v}\) 的矢量性，于是 \(F\) 的矢量性最终也递归为空间位移的矢量性。空间矢量方向是客观的，与右手系、左手系选取无关。为使 \(\pmb{v}, B\) 矢积或 \(\Delta l, B\) 矢积所得的 \(F\) 或 \(\Delta F\) 方向与右手系、左

手系选取无关，B必定手系中方向和在左手系中的方向必定相反，与此相应，电学中央子定常串流周围磁场分布的半圆-萨伐尔定律如下：

图 B-16

$$
\Delta \boldsymbol {B} = \frac {\mu_ {0} I \Delta l \times \boldsymbol {r}}{\frac {4}{\pi} r ^ {3}},
$$

式中 \(\mu_{0}\) 是一常量，\(I\Delta I\) 取自定常电流，如图 B-16 所示，r 是空


<!-- PDF p.376 -->

间 \(P\) 点相对于 \(I\Delta I\) 的位矢，\(\Delta B\) 是 \(I\Delta I\) 对 \(P\) 点的磁场贡献，\(\Delta B\) 的总和构成 \(P\) 点的磁感应强度 \(B\). 这一定律直接表明，\(B\) 方向的设定具有人为因素.

## B.4 矢量的三重积

3维空间中3个矢量间形如

$$
\boldsymbol {A} \cdot (\boldsymbol {B} \times \boldsymbol {C})
$$

的运算，称为矢量的三重标积，所得是个标量，可正、可负。不难证明，3个不共面矢量三重标积的绝对值，等于图B-17中由这3个矢量构成的平行六面体体积。3个共面矢量的三重标积必为零，反之，三重标积为零的3个矢量必定共面。考虑到标积等于矢量分量乘积之和，结合矢积的行列式表述，可导得三重标积的行列式表述：

$$
\begin{array}{l} \boldsymbol {A} \cdot (\boldsymbol {B} \times \boldsymbol {C}) = \left| \begin{array}{c c c} A _ {x} & B _ {x} & C _ {x} \\ A _ {y} & B _ {y} & C _ {y} \\ A _ {z} & B _ {z} & C _ {z} \end{array} \right| \\ = A _ {x} (B _ {y} C _ {z} - B _ {z} C _ {y}) - A _ {y} (B _ {x} C _ {z} - B _ {z} C _ {x}) + A _ {z} (B _ {x} C _ {y} - B _ {y} C _ {x}). \end{array}
$$

利用行列式的循环，进而可得三有标积的循环可交换性，即有

$$
\boldsymbol {A} \cdot (\boldsymbol {B} \times \boldsymbol {C}) = \boldsymbol {B} \cdot (\boldsymbol {C} \times \boldsymbol {A}) = \boldsymbol {C} \cdot (\boldsymbol {A} \times \boldsymbol {B}).
$$

图 B-17

图 B-18

3维空间中3个矢量间形如

$$
\mathbf {A} \times (\mathbf {B} \times \mathbf {C})
$$

的运算，称为矢量的三重矢积，所得是个矢量。将 \(B, C\) 确定的平面记为 \(\sigma\)，\(A\) 可在 \(\sigma\) 内，也可在 \(\sigma\) 外。引入矢量

$$
\boldsymbol {D} = \boldsymbol {B} \times \boldsymbol {C},
$$

D 必垂直于平面 \(\sigma\)，如图 B-18 所示. \(A \times D\) 应与 D 垂直，也必在平面 \(\sigma\) 内，故可分解为 B, C 的线性组合：

$$
\boldsymbol {A} \times (\boldsymbol {B} \times \boldsymbol {C}) = \boldsymbol {A} \times \boldsymbol {D} = \alpha_ {1} \boldsymbol {B} + \alpha_ {2} \boldsymbol {C}.
$$


<!-- PDF p.377 -->

为使推导简化，在 \(\sigma\) 平面上沿 \(B\) 方向设置 \(x\) 轴，于是便有

$$
\boldsymbol {B} = B _ {x} \boldsymbol {i}, \quad \boldsymbol {C} = C _ {x} \boldsymbol {i} + C _ {y} \boldsymbol {j}, \quad \boldsymbol {A} = A _ {x} \boldsymbol {i} + A _ {y} \boldsymbol {j} + A _ {z} \boldsymbol {k}.
$$

A,B,C的三重矢积展开如下

$$
\begin{array}{l} \boldsymbol {A} \times (\boldsymbol {B} \times \boldsymbol {C}) = \left(A _ {x} \boldsymbol {i} + A _ {y} \boldsymbol {j} + A _ {z} \boldsymbol {k}\right) \times \left[ \left(B _ {x} \boldsymbol {i}\right) \times \left(C _ {x} \boldsymbol {i} + C _ {y} \boldsymbol {j}\right) \right] \\ = \left(A _ {x} \boldsymbol {i} + A _ {y} \boldsymbol {j} + A _ {z} \boldsymbol {k}\right) \times \left(B _ {x} C _ {y} \boldsymbol {k}\right) \\ = - A _ {x} B _ {x} C _ {y} \boldsymbol {j} + A _ {y} B _ {x} C _ {y} \boldsymbol {i} \\ = A _ {x} C _ {x} B _ {x} \boldsymbol {i} + A _ {y} B _ {x} C _ {y} \boldsymbol {i} - A _ {x} B _ {x} C _ {x} \boldsymbol {i} - A _ {x} B _ {x} C _ {y} \boldsymbol {j} \\ = \left(A _ {x} C _ {x} + A _ {y} C _ {y}\right) B _ {x} \boldsymbol {i} - A _ {x} B _ {x} \left(C _ {x} \boldsymbol {i} + C _ {y} \boldsymbol {j}\right), \\ \end{array}
$$

即得

$$
\alpha_ {1} = \boldsymbol {A} \cdot \boldsymbol {C}, \quad \alpha_ {2} = - \boldsymbol {A} \cdot \boldsymbol {B}, \quad \boldsymbol {A} \times (\boldsymbol {B} \times \boldsymbol {C}) = (\boldsymbol {A} \cdot \boldsymbol {C}) \boldsymbol {B} - (\boldsymbol {A} \cdot \boldsymbol {B}) \boldsymbol {C} = \alpha_ {1} \boldsymbol {B} + \cdot \alpha_ {2} \boldsymbol {C}.
$$

例4 已知 \(A=(1,2,3)\), \(B=(2,3,1)\), \(C=(3,1,2)\)，求 \(A \cdot (B \times C)\) 和 \(A \times (B \times C)\).

## 解

$$
\begin{array}{l} \boldsymbol {A} \cdot (\boldsymbol {B} \times \boldsymbol {C}) = \left| \begin{array}{c c c} 1 & 2 & 3 \\ 2 & 3 & 1 \\ 3 & 1 & 2 \end{array} \right| \\ = (1 \times 3 \times 2 + 2 \times 1 \times 3 + 3 \times 2 \times 1) - (1 \times 1 \times 1 + 2 \times 2 \times 2 + 3 \times 3 \times 3) = - 1 8, \end{array}
$$

$$
\boldsymbol {A} \times (\boldsymbol {B} \times \boldsymbol {C}) = (\boldsymbol {A} \cdot \boldsymbol {C}) \boldsymbol {B} - (\boldsymbol {A} \cdot \boldsymbol {B}) \boldsymbol {C},
$$

$$
\boldsymbol {A} \cdot \boldsymbol {C} = 1 \times 3 + 2 \times 1 + 3 \times 2 = 1 1, \quad \boldsymbol {A} \cdot \boldsymbol {B} = 1 \times 2 + 2 \times 3 + 3 \times 1 = 1 1,
$$

$$
\boldsymbol {A} \times (\boldsymbol {B} \times \boldsymbol {C}) = 1 1 (\boldsymbol {B} - \boldsymbol {C}) = 1 1 [ (2 - 3) \boldsymbol {i} + (3 - 1) \boldsymbol {j} + (1 - 2) \boldsymbol {k} ] = - 1 1 \boldsymbol {i} + 2 2 \boldsymbol {j} - 1 1 \boldsymbol {k}.
$$

例5 对已给的 \(B, \alpha\)，求 \(A\)，使得 \(A \cdot B = \alpha\).

解 参考图 B-19，将 A 沿平行于 B 和垂直于 B 的方向分解为

$$
\boldsymbol {A} = \boldsymbol {A} _ {\parallel} + \boldsymbol {A} _ {\perp};
$$

则

$$
\begin{array}{l} \alpha = A \cdot B = (A _ {\parallel} + A _ {\perp}) \cdot B \\ = A _ {\parallel} \cdot B + A _ {\perp} \cdot B = A _ {\parallel} \cdot B = A _ {\parallel} B, \end{array}
$$

得

$$
\boldsymbol {A} _ {\parallel} = \frac {\alpha}{B}, \quad \boldsymbol {A} _ {\parallel} = \boldsymbol {A} _ {\parallel} \frac {\boldsymbol {B}}{B} = \frac {\alpha}{B ^ {2}} \boldsymbol {B}.
$$

图 B-19

\(A_{\perp}\)与B垂直，但具有不定性，可表达成

\(A_{\perp} = C \times B\)，\(C\) 为任意矢量，

所求便为

$$
\boldsymbol {A} = \frac {\alpha}{B ^ {2}} \boldsymbol {B} + \boldsymbol {C} \times \boldsymbol {B}.
$$

本例表明，数学中的逆运算解常具有不定性。


<!-- PDF p.378 -->

## C 一元函数微积分

## C.1 微分

一元函数可记为

图 C-1

$$
y = y (x) \quad \text {或} \quad \dot {y} = F (x),
$$

在它的连续区域内，如图C-1所示，自变量x从x增大到\(x+\Delta x\)，称\(\Delta x\)为自变量x的增量。相应地，函数从\(y(x)\)增大到\(y(x+\Delta x)\)，称\(\Delta y=y(x+\Delta x)-y(x)\)为函数增量。\(\Delta x,\Delta y\)既可以是正的，也可以是负的。几个函数的\(\Delta y,\Delta x\)间关系如下：

$$
y = A x + B, \quad \Delta y = [ A (x + \Delta x) + B ] - (A x + B) = A \Delta x,
$$

$$
y = A x ^ {2}, \quad \Delta y = A (x + \Delta x) ^ {2} - A x ^ {2} = 2 A x \Delta x + A (\Delta x) ^ {2},
$$

$$
y = \sin x, \quad \Delta y = \sin (x + \Delta x) - \sin x = \sin x (\cos \Delta x - 1) + \cos x \sin \Delta x,
$$

$$
y = \mathrm{e} ^ {x}, \quad \Delta y = \mathrm{e} ^ {x + \Delta x} - \mathrm{e} ^ {x} = \mathrm{e} ^ {x} (\mathrm{e} ^ {\Delta x} - 1),
$$

其中 A, B 均是常量.

自变量增量 \(\Delta x \to 0\) 时，称为自变量微分，改记成 \(dx.dx\) 是无穷小量，但不是零。在连续区域内，自变量增量取微分 \(dx\) 时，函数增量 \(\Delta y \to 0\)，称为函数微分，记成 \(dy\)，它也是无穷小量，可正，可负。\(dy\) 与 \(dx\) 间关系为

$$
\mathrm{d} y = y (x + \mathrm{d} x) - y (x).
$$

几个实例如下：

$$
\begin{array}{l l} y = A x + B, & \mathrm{d} y = A \mathrm{d} x; \\ y = A x ^ {2}, & \mathrm{d} y = A (2 x + \mathrm{d} x) \mathrm{d} x; \\ y = \sin x, & \mathrm{d} y = \sin x (\cos \mathrm{d} x - 1) + \cos x \sin \mathrm{d} x; \\ y = \mathrm{e} ^ {x}, & \mathrm{d} y = \mathrm{e} ^ {x} (\mathrm{e} ^ {\mathrm{d} x} - 1). \end{array}
$$

数学中可以证明，对无穷小量 \(dx\)，有

$$
A x + B \mathrm{d} x \rightarrow A x, \quad \text {简书为} \quad A x + B \mathrm{d} x = A x,
$$

$$
\cos d x \rightarrow 1, \quad \text { 简书为 } \quad \cos d x = 1;
$$

$$
\sin \mathrm{d} x \rightarrow \mathrm{d} x, \quad \text { 简书为 } \quad \sin \mathrm{d} x = \mathrm{d} x;
$$

$$
\tan \mathrm{d} x \rightarrow \mathrm{d} x, \quad \text { 简书为 } \quad \tan \mathrm{d} x = \mathrm{d} x;
$$

$$
(1 + \mathrm{d} x) ^ {\frac {1}{\mathrm{d} x}} \rightarrow \mathrm{e}, \quad \text {简书为} (1 + \mathrm{d} x) ^ {\frac {1}{\mathrm{d} x}} = \mathrm{e} = 2. 7 1 8 2 8 1 8 2 8 \dots .
$$

例6 试证 \(\sin dx = \tan dx = dx\).

证 以 \(O\) 为圆心，\(R\) 为半径的圆如图 C-2 所示，其中圆心角 \(\theta\) 对应的直线段 \(AA', BB'\)


<!-- PDF p.379 -->

圆弧AB的长度分别是

$$
\overline {{{{A A ^ {\prime}}}}} = R \sin \theta , \quad \overline {{{{B ^ {\prime} B}}}} = R \tan \theta , \quad \widehat {A B} = R \theta .
$$

\(\theta \rightarrow 0\) 时，\(A, A', B', B\) 四点无限靠近，\(\overline{AA'}\)，\(\overline{B'B}\) 均趋于 \(AB\)，因此

$$
\curvearrowleft
$$

$$
\text {当} \theta \rightarrow 0 \text {时，} \sin \theta = \tan \theta = \theta .
$$

将 \(\theta \rightarrow 0\) 改书为无穷小量 \(d\theta\) 或 \(dx\)，得

$$
\sin \mathrm{d} x = \tan \mathrm{d} x = \mathrm{d} x.
$$

图 C-2

图 C-3

## C.2 微商(导数)

自变量微分去除函数对应的微分，称为函数的微商（即两个微分的商），记作

$$
y ^ {\prime} (x) = \frac {\mathrm{d} y}{\mathrm{d} x} \quad \text {或} \quad y ^ {\prime} = \frac {\mathrm{d} y}{\mathrm{d} x},
$$

微商也常称为导数.可以将

$$
\frac {\Delta y}{\Delta x} = \frac {y (x + \Delta x) - y (x)}{\Delta x}
$$

解释为函数在 \(x\) 到 \(x + \Delta x\) 区间内的平均变化率，那么

$$
y ^ {\prime} = \frac {\mathrm{d} y}{\mathrm{d} x} = \frac {y (x + \mathrm{d} x) - y (x)}{\mathrm{d} x}
$$

可解释为函数在 \(x\) 邻域(即 \(x\) 到 \(x + \mathrm{d}x\) 无限小区间)的变化率. 图 C-3 中自变量从 \(x\) 变化到 \(x + \Delta x\), 函数从曲线的 \(P\) 点移动到 \(Q\) 点, 函数平均变化率对应图中 \(\phi\) 角的正切, 即有

$$
\Delta y / \Delta x = \tan \phi ,
$$

逐渐缩短 \(\Delta x, Q\) 点便向 \(P\) 点靠近. \(\Delta x \to 0\) 时，\(Q\) 点无限靠近 \(P\) 点，\(P, Q\) 间连线成为函数曲线在 \(P\) 处的切线，\(\phi\) 角称为切线与 \(x\) 轴之间的夹角，\(\tan \phi\) 便是切线斜率，即有

$$
\mathrm{d} y / \mathrm{d} x = \tan \phi .
$$

这可以叙述为：函数在 \(x\) 处的导数等于函数曲线在 \(x\) 处切线的斜率. 函数导数的几个实例如下：


<!-- PDF p.380 -->

$$
y = A x + B, \quad y ^ {\prime} = \frac {\mathrm{d} y}{\mathrm{d} x} = \frac {A \mathrm{d} x}{\mathrm{d} x} = A;
$$

$$
y = A x ^ {2}, \quad y ^ {\prime} = \frac {\mathrm{d} y}{\mathrm{d} x} = \frac {A (2 x + \mathrm{d} x) \mathrm{d} x}{\mathrm{d} x} = A (2 x + \mathrm{d} x) = 2 A x;
$$

$$
y = \sin x, \quad y ^ {\prime} = \frac {\mathrm{d} y}{\mathrm{d} x} = \sin x \frac {\cos \mathrm{d} x - 1}{\mathrm{d} x} + \cos x \frac {\sin \mathrm{d} x}{\mathrm{d} x} = \cos x;
$$

$$
\begin{array}{l} y ^ {\prime} = \frac {\mathrm{d} y}{\mathrm{d} x} = \mathrm{e} ^ {x} \frac {\mathrm{e} ^ {\mathrm{d} x} - 1}{\mathrm{d} x} = \mathrm{e} ^ {x} \frac {\left\{\left[ (1 + \mathrm{d} x) ^ {1 / \mathrm{d} x} \right] ^ {\mathrm{d} x} - 1 \right\}}{\mathrm{d} x} \\ = \frac {\mathrm{e} ^ {x} \{(1 + \mathrm{d} x) - 1 \}}{\mathrm{d} x} = \mathrm{e} ^ {x}. \end{array}
$$

导数有一些重要性质，举例如下：

设 \(y_{1}, y_{2}\) 分别是 \(x\) 的函数，\(A_{1}, A_{2}\) 是常量，那么

(1) 若 \(y = A_{1}y_{1} + A_{2}y_{2}\)，则 \(y' = A_{1}y_{1}' + A_{2}y_{2}'\)；

$$
(2) \text {若} y = y _ {1} y _ {2}, \quad \text {则} y ^ {\prime} = y _ {1} ^ {\prime} y _ {2} + y _ {1} y _ {2} ^ {\prime};
$$

$$
(3) \text {若} y = y _ {1} / y _ {2}, \quad \text {则} y ^ {\prime} = (y _ {1} ^ {\prime} y _ {2} - y _ {1} y _ {2} ^ {\prime}) / y _ {2} ^ {2}.
$$

导数运算中常用的公式 \((Ay)' = Ay'\) 已包含在第(1)式中，有了这一常用公式，上面第(2)、(3)式中不必再引入 \(A_{1}, A_{2}\) 常量。(2)式的证明简述如下：

$$
\begin{array}{l} y ^ {\prime} (x) = \frac {\mathrm{d} y}{\mathrm{d} x} = \frac {y _ {1} (x + \mathrm{d} x) y _ {2} (x + \mathrm{d} x) - y _ {1} (x) y _ {2} (x)}{\mathrm{d} x} \\ = \frac {y _ {1} (x + \mathrm{d} x) y _ {2} (x + \mathrm{d} x) - y _ {1} (x) y _ {2} (x + \mathrm{d} x)}{\mathrm{d} x} + \frac {y _ {1} (x) y _ {2} (x + \mathrm{d} x) - y _ {1} (x) y _ {2} (x)}{\mathrm{d} x} \\ = \frac {y _ {1} (x + \mathrm{d} x) - y _ {1} (x)}{\mathrm{d} x} y _ {2} (x + \mathrm{d} x) + y _ {1} (x) \frac {y _ {2} (x + \mathrm{d} x) - y _ {2} (x)}{\mathrm{d} x}. \\ = y _ {1} ^ {\prime} (x) y _ {2} (x + \mathrm{d} x) + y _ {1} (x) y _ {2} ^ {\prime} (x). \end{array}
$$

正如开始指出的，这里讨论的范围都是函数连续区域，很容易理解必有

$$
y _ {2} (x + \mathrm{d} x) = y _ {2} (x),
$$

即得第(2)式. 对于第(3)式, 可将 \(y = y_{1} / y_{2}\) 改写为

$$
y _ {1} = y y _ {2}.
$$

据第(2)式有

$$
y _ {1} ^ {\prime} = y ^ {\prime} y _ {2} + y y _ {2} ^ {\prime} = y ^ {\prime} y _ {2} + \frac {y _ {1}}{y _ {2}} y _ {2} ^ {\prime},
$$

即可得第(3)式.

(4) 设 \(y\) 是 \(u\) 的函数，\(u\) 是 \(x\) 的函数，通过这种复合关系，\(y\) 最终是 \(x\) 的函数，这可表述成

$$
y = y (u), \quad u = u (x).
$$

将 \(y\) 对 \(u\) 的导数记作 \(y_{u}^{\prime}, u\) 对 \(x\) 的导数记作 \(y_{x}^{\prime}, y\) 最终对 \(x\) 的导数记作 \(y_{x}^{\prime}\)，那么就有

$$
y _ {x} ^ {\prime} = y _ {u} ^ {\prime} u _ {x} ^ {\prime}.
$$


<!-- PDF p.381 -->

考虑到导数(微商)即各微分间的商运算，复合函数的这种导数性质很容易导出如下：

$$
y _ {x} ^ {\prime} = \frac {\mathrm{d} y}{\mathrm{d} x} = \frac {\mathrm{d} y}{\mathrm{d} u} \frac {\mathrm{d} u}{\mathrm{d} x} = y _ {u} ^ {\prime} u _ {x} ^ {\prime}.
$$

例 7 计算 \(y=A\sin(Bx+C), y=A\cos x, y=\tan x, y=x^{k}(k=1,2,\cdots)\) 的导数.

解 \(y = A\sin (Bx + C)\) 可分解为复合关系：\(y = A\sin u, u = Bx + C\)，得

$$
y _ {x} ^ {\prime} = y _ {u} ^ {\prime} u _ {x} ^ {\prime} = (A \cos u) B,
$$

还原到初始函数关系，可写成

$$
y ^ {\prime} = B A \cos (B x + C).
$$

\(y = A \cos x\) 可形变为 \(y = A \sin (x + \pi / 2)\)，即得

$$
y ^ {\prime} = A \cos (x + \pi / 2) = - A \sin x.
$$

\(y=\tan x\) 可展开成 \(y=\sin x/\cos x\)，得

$$
y = \frac {(\sin x) ^ {\prime} \cos x - \sin x (\cos x) ^ {\prime}}{\cos^ {2} x} = \frac {1}{\cos^ {2} x}.
$$

\( y=x^{k}(k=1,2,\cdots) \) ，可递归得到

$$
\begin{array}{l} (x ^ {k}) ^ {\prime} = (x \cdot x ^ {k - 1}) ^ {\prime} = x ^ {\prime} (x ^ {k - 1}) + x (x ^ {k - 1}) ^ {\prime} = x ^ {k - 1} + x (x ^ {k - 1}) ^ {\prime}, k = 2, 3, \dots , \\ \vdots \end{array}
$$

$$
x ^ {\prime} = 1,
$$

即有

$$
y ^ {\prime} = k x ^ {k - 1}.
$$

常用函数的导数公式均可在一般数学手册中查到，其中3个频繁使用的导数公式如下：

(1) \((x^{a})^{\prime}=\alpha x^{a-1}\)，\(\alpha\) 为任意实数；

(2) \((a^{x})^{\prime} = a^{x}\ln a;\)

(3) \((\ln x)' = \frac{1}{x}\).

\(y'\)是 \(y\) 的一阶导数，除非 \(y'\) 是常数，否则 \(y'\) 仍是 \(x\) 的函数，可对 \(x\) 再求导数，构成

$$
(y ^ {\prime}) ^ {\prime} = \frac {\mathrm{d} y ^ {\prime}}{\mathrm{d} x} = \frac {\mathrm{d}}{\mathrm{d} x} \left(\frac {\mathrm{d} y}{\mathrm{d} x}\right)
$$

称为函数 \(y\) 的二阶导数，简写成

$$
y ^ {\prime \prime} = \frac {\mathrm{d} ^ {2} y}{\mathrm{d} x ^ {2}}.
$$

以此类推，可引入函数 y 的  \( n=1,2,\cdots \)  阶导数，记作

$$
y ^ {[ n ]} = \frac {\mathrm{d} ^ {n} y}{\mathrm{d} x ^ {n}}.
$$

算例：

(1) 

$$
(\sin x) ^ {[ 4 k + 1 ]} = \cos x, \quad k = 0, 1, 2, \dots ,
$$

(2) \( (\sin x)^{[4k+2]} = -\sin x, \quad k=0,1,2,\cdots, \)

(3) \( (\sin x)^{[4k+3]} = -\cos x, \quad k=0,1,2,\cdots, \)

$$
(4) (\sin x) ^ {[ 4 k + 4 ]} = \sin x, \quad k = 0, 1, 2, \dots ,
$$

$$
(5) \ (\mathrm{e}^{x})^{[n]} = \mathrm{e}^{x}, \quad n = 1, 2, \cdots.
$$


<!-- PDF p.382 -->

数学上，导数可用来讨论函数曲线的极值位置.

函数在某 \(x\) 点的导数是 \(y'(x)\)，\(x\) 有一无穷小增量 \(\mathrm{d}x\) 时，函数值对应的增量是

$$
\mathrm{d} y = y ^ {\prime} \mathrm{d} x.
$$

取 \(dx > 0\)，那么就有

若 \(y'(x)>0\)，则 \(dy>0\)，\(y\) 随 \(x\) 的增大而增大；

若 \(y'(x)<0\)，则 \(dy<0\)，\(y\) 随 \(x\) 的增大而减小；

若 \(y'(x)=0\)，则 \(dy=0\)，在无限靠近 \(x\) 处，\(y\) 不随 \(x\) 变化。

讨论图 C-4 所示两种情况，函数 \(y(x)\) 在 \(x_{0}\) 点都有 \(y'(x_{0})=0\)。图 C-4(a) 中从 \(x_{0}\) 点左侧近邻到 \(x_{0}\) 点右侧近邻（其间包括 \(x_{0}\) 点），曲线的切线斜率单调下降。若引入 \(z=y'\)，则 \(z\) 随 \(x\)

(a) 

增大而减小. 取 \(dx > 0\)，有

(b) 

$$
\mathrm{d} z = z ^ {\prime} (x) \mathrm{d} x = y ^ {\prime \prime} (x) \mathrm{d} x <  0,
$$

图 C-4

因此

$$
y ^ {\prime \prime} (x) <  0,
$$

\(x_{0}\) 点也在此范围内，即有

$$
y ^ {\prime \prime} (x _ {0}) <  0.
$$

此处讨论的区域是 \(x_0\) 两侧邻域，因为在离 \(x_0\) 点较远处函数曲线可能会有新的起伏。

图 C-4(a) 中 \(x_{0}\) 点的 \(y\) 值与其邻域相比为最大，称 \(x_{0}\) 点为极大值点.

图 C-4(b) 中从 \(x_{0}\) 点左侧到 \(x_{0}\) 点右侧近邻（其间包括 \(x_{0}\) 点），曲线的切线斜率单调上升，即 \(z=y'\) 随 \(x\) 增大而增大。取 \(dx>0\)，有

$$
\mathrm{d} z = z ^ {\prime} (x) \mathrm{d} x = y ^ {\prime \prime} (x) \mathrm{d} x > 0,
$$

因此

$$
y ^ {\prime \prime} (x) > 0,
$$

\(x_{0}\) 点也在此范围内，即有

$$
y ^ {\prime \prime} (x _ {0}) > 0.
$$

图C-4(b)中 \(x_0\) 点的 \(y\) 值与其近邻相比为最小，称 \(x_0\) 为极小值点.

综上所述，有

若 \(y'(x_0)=0, y''(x_0)<0\)，则 \(x_0\) 点是函数的一个极大值点；

若 \(y'(x_0)=0, y''(x_0)>0\)，则 \(x_0\) 点是函数的一个极小值点.

极大值点和极小值点合称为极值点.

需要指出，上还有出的是两种常见类型的极值点，还有其他类型的极值点。例如 \(x_{0}=0\) 点分别是 \(y=-x^{3}\) 和 \(y=x^{3}\) 的极大值点和极小值点，它们都有 \(y'(x_{0})=0, y''(x_{0})=0\)，不属于上述两种类型的极值点。另一方面，对于 \(y=-x^{3}\) 和 \(y=x^{3}\)，在 \(x_{0}=0\) 点，虽然也有 \(y'(x_{0})=0\) 和 \(y''(x_{0})=0\)，但 \(x_{0}=0\) 点并不是它们的极值点，而是数学上称为拐点的点。这些方面内容的讨论，高等数学课程中会详细展开。

例8 找出 \( y = Ax^{2} + Bx + C \) 和 \( y = \sin x \) 的全部极值点.


<!-- PDF p.383 -->

解 对 \(y = Ax^{2} + Bx + C\)，由

$$
y ^ {\prime} = 2 A x + B, \quad y ^ {\prime \prime} = 2 A,
$$

可知

$$
x _ {0} = - B / 2 A, \quad y ^ {\prime} (x _ {0}) = 0, \quad y ^ {\prime \prime} (x _ {0}) = 2 A.
$$

因此

若 \(A > 0\)，则 \(y'(x_0) = 0\)，\(x''(x_0) \geqslant 0\)，\(x_0 = -B / 2A\) 为极小值点；

若 \(A<0\)，则 \(y''(x_0)=0\)，\(y'(x_0)\leqslant0\)，\(x_0=-B/2A\) 为极大值点.

对 \(y=\sin x\)，由

$$
(\sin x) ^ {\prime} = \cos x = 0,
$$

可知

$$
x _ {0} = \left(n + \frac {1}{2}\right) \pi , \quad n = 0, \pm 1, \dots
$$

是可能的极值点. 将 \(x_{0}\) 值代入到

$$
(\sin x) ^ {\prime \prime} = - \sin x,
$$

并将 \(n\) 分成 \(2k\) 与 \(2k+1\) 两组，其中 \(k=0, \pm 1, \cdots\)，则有

$$
- \sin \left(2 k + \frac {1}{2}\right) \pi <  0, - \sin \left[ (2 k + 1) + \frac {1}{2} \right] \pi > 0,
$$

因此

$$
x _ {0} = \left(2 k + \frac {1}{2}\right) \pi , \quad k = 0, \pm 1, \dots \text {为极大值点},
$$

$$
x _ {0} = \left[ (2 k + 1) + \frac {1}{2} \right] \pi , \quad k = 0, \pm 1, \dots \text {为极小值点}.
$$

导数也可用来将许多函数展开成幂级数的形式.

自变量从 \(x_{0}\) 增加到 \(x = x_{0} + \mathrm{d}x\) ，函数增量为

$$
y (x) - y \left(x _ {0}\right) = \mathrm{d} y = y ^ {\prime} \left(x _ {0}\right) \mathrm{d} x = y ^ {\prime} \left(x _ {0}\right) \left(x - x _ {0}\right),
$$

也可写成

$$
y (x) = y \left(x _ {0}\right) \left(x - x _ {0}\right) ^ {0} + y ^ {\prime} \left(x _ {0}\right) \left(x - x _ {0}\right)
$$

相当于把 \(y(x)\) 表述成 \((x - x_0)\) 的零次方项与一次方项的线性叠加，这仅在 \(x\) 无限靠近 \(x_0\) 时才成立。如果 \(x\) 与 \(x_0\) 之间的差量 \(\Delta x\) 未必是无穷小量，即取一般的

$$
\Delta x = x - x _ {0},
$$

那么可以猜想到也许有如下的幂级数展开：

$$
\begin{array}{l} y (x) = A _ {0} (x - x _ {0} A _ {1} (x - A _ {1} x _ {0}) ^ {n} - x _ {0}) + A _ {2} (x - x _ {0}) ^ {n} + \dots A _ {3} x - x _ {0} + \dots \\ = \sum_ {n = 0} ^ {\infty} A _ {n} (x - x _ {0}) ^ {n}, \end{array}
$$

这一幂级数称为泰勒(Taylor)级数. 若有这样的展开, 令 \(x = x_{0}\), 即得 \(A_{0} = y(x_{0})\). 展开式两边先对 \(x\) 求导, 再取 \(x = x_{0}\), 可得 \(A_{1} = y'(x_{0})\). 如此进行下去, 相继可得

$$
A _ {0} = y (x _ {0}), \quad A _ {n} = \frac {1}{n !} y ^ {[ n ]} (x _ {0}), \quad n = 1, 2, \dots .
$$


<!-- PDF p.384 -->

并非所有函数都可展开成泰勒级数，因为 \(y(x)\) 是有限的，所以至少要求

$$
n \rightarrow \infty \text { 时，} A _ {n} (x - x _ {0}) ^ {n} = \frac {1}{n !} y ^ {[ n ]} (x _ {0}) (x - x _ {0}) ^ {n} \rightarrow 0.
$$

事实上还有更严格的要求，高等数学课程中会专门讨论。

函数 \(y(x)\) 若能在 \(x_{0}\) 两侧某范围内展开成泰勒级数，便称这一范围为 \(y(x)\) 的收敛区域. 例如，数学上可以证得：

<table><tr><td>函数</td><td>在\(x_{0}=0\)两侧收敛区域</td></tr><tr><td>\(\sin x\)</td><td>\(-\infty < x < +\infty\),</td></tr><tr><td>\(\cos x\)</td><td>\(-\infty < x < +\infty\),</td></tr><tr><td>\(e^{x}\)</td><td>\(-\infty < x < +\infty\),</td></tr><tr><td>\((1 \pm x)^{-1}\)</td><td>\(-1 < x < 1\),</td></tr><tr><td>\(\sqrt{1 \pm x}\)</td><td>\(-1 \leqslant x \leqslant 1\),</td></tr><tr><td>\(\ln(1+x)\)</td><td>\(-1 < x \leqslant 1\).</td></tr></table>

\(x_{0}=0\) 的泰勒级数，也称为马克劳林(Maclaurin)级数.

由复数自变量 \(z\) 构成的某些复变函数 \(F(z)\)，也可展开成与上面形式相同的泰勒级数和马克劳林级数.

例9 导出 \(x\) 的 \(e^x, y = \cos x, y = \sin x\) 的马克劳林级数.

解 (1) \( y = e^{x} \)，有

$$
A _ {0} = y (0) = 1, \quad y ^ {[ n ]} (x) = \mathrm{e} ^ {x}, \quad A _ {n} = \frac {1}{n !} y ^ {[ n ]} (0) = \frac {1}{n !},
$$

$$
y = \mathrm{e} ^ {x} = \sum_ {n = 0} ^ {\infty} A _ {n} x ^ {n} = 1 + x + \frac {1}{2 !} x ^ {2} + \frac {1}{3 !} x ^ {3} + \frac {1}{4 !} x ^ {4} + \frac {1}{5 !} x ^ {5} + \frac {1}{6 !} x ^ {6} + \frac {1}{7 !} x ^ {7} + \dots .
$$

(2) \( y=\cos x \),有

$$
A _ {0} = y (0) = 1,
$$

$$
y ^ {[ 1 ]} (x) = - \sin x, \quad A _ {1} = \frac {1}{1 !} y ^ {[ 1 ]} (0) = 0,
$$

$$
y ^ {[ 2 ]} (x) = - \cos x, A _ {2} = - \frac {1}{2 !} y ^ {[ 2 ]} (0) = - \frac {1}{2 !},
$$

$$
y ^ {[ 3 ]} (x) = \sin x, \quad A _ {3} = \frac {1}{3 !} y ^ {[ 3 ]} (0) = 0,
$$

$$
y ^ {[ 4 ]} (x) = \cos x, \quad A _ {4} = \frac {1}{4 !} y ^ {[ 4 ]} (0) = \frac {1}{4 !},
$$

$$
y ^ {[ 5 ]} (x) = - \sin x, A _ {5} = \frac {1}{5 !} y ^ {[ 5 ]} (0) = 0,
$$

$$
y ^ {[ 6 ]} (x) = - \cos x, \quad A _ {6} = \frac {1}{6 !} y ^ {[ 6 ]} (0) = - \frac {1}{6 !},
$$

$$
\vdots
$$

$$
y = \cos x = \sum_ {n = 0} ^ {\infty} A _ {n} x ^ {n} = 1 - \frac {1}{2 !} \frac {1}{x ^ {2}} + \frac {1}{4 !} x ^ {4} - \frac {1}{6 !} x ^ {6} + \dots .
$$


<!-- PDF p.385 -->

(3) \( y=\sin x \)，有

$$
A _ {0} = 0
$$

$$
y ^ {[ 1 ]} (x) = \cos x, \quad A _ {1} = 1,
$$

$$
y ^ {[ 2 ]} (x) = - \sin x, \quad A _ {2} = 0,
$$

$$
y ^ {[ 3 ]} (x) = - \cos x, \quad A _ {3} = - \frac {1}{3 !},
$$

$$
\vdots
$$

$$
y = \sin x = \dots = x - \frac {1}{3 !} x ^ {3} + \frac {1}{5 !} x ^ {5} - \frac {1}{7 !} x ^ {7} + \dots .
$$

例 10 导出欧拉公式 \(e^{ix}=\cos x+i\sin x\)，其中 i 为单位虚数，x 为实变量.

解 仿照产的马克劳林级数展开，考虑到

$$
\mathrm{i} ^ {0} = 1, \quad \mathrm{i} ^ {1} = \mathrm{i}, \quad \mathrm{i} ^ {2} = - 1, \quad \mathrm{i} ^ {3} = - \mathrm{i}, \quad \mathrm{i} ^ {4} = 1, \quad \mathrm{i} ^ {5} = \mathrm{i}, \quad \dots
$$

可将 \(e^{ix}\) 展开成下述马克劳林级数：

$$
\begin{array}{l} \mathrm{e} ^ {\mathrm{i} x} = 1 + (\mathrm{i} x) + \frac {1}{2 !} (\mathrm{i} x) ^ {2} + \frac {1}{3 !} (\mathrm{i} x) ^ {3} + \frac {1}{4 !} (\mathrm{i} x) ^ {4} + \frac {1}{5 !} (\mathrm{i} x) ^ {5} + \frac {1}{6 !} (\mathrm{i} x) ^ {6} + \frac {1}{7 !} (\mathrm{i} x) ^ {7} + \dots \\ = 1 + \mathrm{i} x - \frac {1}{2 !} x ^ {2} - \mathrm{i} \frac {1}{3 !} x ^ {3} + \frac {1}{4 !} x ^ {4} + \mathrm{i} \frac {1}{5 !} x ^ {5} - \frac {1}{6 !} x ^ {6} - \mathrm{i} \frac {1}{7 !} x ^ {7} + \dots \\ = \left(1 - \frac {1}{3 !} x ^ {2} + \frac {1}{4 !} x ^ {4} - \frac {1}{6 !} x ^ {6} + \dots\right) + \mathrm{i} \left(x - \frac {1}{2 !} x ^ {3} + \frac {1}{5 !} x ^ {5} - \frac {1}{7 !} x ^ {7} + \dots\right). \end{array}
$$

对照 \(\cos x, \sin x\) 的马克劳林展开，即得

$$
\mathrm{e} ^ {\mathrm{i} x} = \cos x + \mathrm{i} \sin x.
$$

物理学中有诸多矢量及矢量间的标积和矢积，理论展开中自然会涉及这些量的导数。例如力学中运动质点的位矢 \(r\) 随时间 \(t\) 而变化，即 \(r\) 是 \(t\) 的函数。\(r\) 随 \(t\) 的变化率便是质点运动速度 \(v\)，有

$$
\boldsymbol {v} = \mathrm{d} \boldsymbol {r} / \mathrm{d} t,
$$

这就涉及矢量的导数.

任意矢量 \(A(t)\) 可分解为

$$
\boldsymbol {A} (t) = A _ {x} (t) \boldsymbol {i} + A _ {y} (t) \boldsymbol {j} + A _ {z} (t) \boldsymbol {k},
$$

其中 \(i,j,k\) 均不随 \(t\) 变化. \(A\) 对 \(t\) 的导数，或者说 \(A\) 随 \(t\) 的变化率为

$$
\begin{array}{l} \frac {\mathrm{d} \boldsymbol {A}}{\mathrm{d} t} = \frac {\boldsymbol {A} (t + \mathrm{d} t) - \boldsymbol {A} (t)}{\mathrm{d} t} \\ = \frac {A _ {x} (t + \mathrm{d} t) - A _ {x} (t)}{\mathrm{d} t} \boldsymbol {i} + \frac {A _ {y} (t + \mathrm{d} t) - A _ {y} (t)}{\mathrm{d} t} \boldsymbol {j} + \frac {A _ {z} (t + \mathrm{d} t) - A _ {z} (t)}{\mathrm{d} t} \boldsymbol {k}. \end{array}
$$

三个分子项分别是一元函数 \(A_{x}(t), A_{y}(t), A_{z}(t)\) 的微分量 \(\mathrm{d}A_{x}(t), \mathrm{d}A_{y}(t), \mathrm{d}A_{z}(t)\)，即有

$$
\frac {\mathrm{d} \boldsymbol {A}}{\mathrm{d} t} = \frac {\mathrm{d} A _ {x}}{\mathrm{d} t} \boldsymbol {i} + \frac {\mathrm{d} A _ {y}}{\mathrm{d} t} \boldsymbol {j} + \frac {\mathrm{d} A _ {z}}{\mathrm{d} t} \boldsymbol {k}.
$$


<!-- PDF p.386 -->

可见，矢量导数由各个分量导数构成。

例如，将质点位矢 \(r\) 分解成

$$
\boldsymbol {r} (t) = x (t) \boldsymbol {i} + y (t) \boldsymbol {j} + z (t) \boldsymbol {k},
$$

速度便是

$$
\boldsymbol {v} = \frac {\mathrm{d} \boldsymbol {r}}{\mathrm{d} t} = v _ {x} \boldsymbol {i} + v _ {y} \boldsymbol {j} + v _ {z} \boldsymbol {k},
$$

$$
v _ {x} = \mathrm{d} x / \mathrm{d} t, v _ {y} = \mathrm{d} y / \mathrm{d} t, v _ {z} = \mathrm{d} z / \mathrm{d} t,
$$

\(v_{x}, v_{y}, v_{z}\) 是质点的三个分速度. 若 \(\pmb{v}\) 也是 \(t\) 的函数, 可引入加速度

$$
\boldsymbol {a} = \frac {\mathrm{d} \boldsymbol {v}}{\mathrm{d} t} = a _ {x} i + a _ {y} j + a _ {z} k,
$$

$$
a _ {x} = \mathrm{d} v _ {x} / \mathrm{d} t, \quad a _ {y} = \mathrm{d} v _ {y} / \mathrm{d} t, \quad a _ {z} = \mathrm{d} v _ {z} / \mathrm{d} t,
$$

\(a_{x}, a_{y}, a_{z}\) 是质点的三个分加速度，或者说是加速度的三个分量. \(a\) 也是位矢 \(\boldsymbol{r}\) 对 \(t\) 的二阶导数，即有

$$
\boldsymbol {a} = \frac {\mathrm{d} ^ {2} \boldsymbol {r}}{\mathrm{d} t ^ {2}},
$$

$$
a _ {x} = \frac {\mathrm{d} ^ {2} x}{\mathrm{d} t ^ {2}}, \quad a _ {y} = \frac {\mathrm{d} ^ {2} y}{\mathrm{d} t ^ {2}}, \quad a _ {z} = \frac {\mathrm{d} ^ {2} z}{\mathrm{d} t ^ {2}}.
$$

值得一提的是 \(dA/dt\) 是矢量 \(A(t)\) 对 \(t\) 求导的整体表达式，分量形式是在整体式基础上的导出式。处理具体问题时，采用得较多的是分量导出式，但也有些问题，取整体式也许更为方便。由 \(r\) 求 \(v\) 和由 \(v\) 求 \(a\) 时，两种处理方式可灵活选择。

例 11 在 xy 平面上以原点 O 为圆心，R 为半径作圆，质点 P 沿此圆周逆时针方向运动。设 t=0 时，P 相对 O 的径矢 r 与 x 轴夹角为  $\phi$，运动中 r 在单位时间扫过的圆心角为常量  $\omega$，试求 t 时刻 P 的速度 v 和加速度 a。

解 运动学中称 \(\omega\) 为角速度，\(\omega\) 为常量时，\(P\) 的运动称作匀速圆周运动.

t 时刻，如图 C-5 所示，有

$$
\begin{array}{l} \boldsymbol {r} = x \boldsymbol {i} + y \boldsymbol {j}, \\ x = R \cos (\omega t + \phi), \quad y = R \sin (\omega t + \phi). \\ \boldsymbol {v} = v _ {x} \boldsymbol {i} + v _ {y} \boldsymbol {j}, \\ v _ {x} = \mathrm{d} x / \mathrm{d} t = - \omega R \sin (\omega t + \phi), \quad v _ {y} = \mathrm{d} y / \mathrm{d} t = \omega R \cos (\omega t + R), \\ v = \sqrt {v _ {x} ^ {2} + v _ {y} ^ {2}} = \omega R, \end{array}
$$

$$
\tan \theta = v _ {y} / (- v _ {x}) = \cot (\omega t + \phi) \Rightarrow \theta = \frac {\pi}{2} - (\omega t + \phi).
$$

因此，

$$
\boldsymbol {v}: \left\{ \begin{array}{l} \text {方向：圆切线方向，} \\ \text {大小：} v = \omega R. \end{array} \right.
$$


<!-- PDF p.387 -->

图 C-5

图 C-6

继而有

$$
\boldsymbol {a} = a _ {x} \boldsymbol {i} + a _ {y} \boldsymbol {j},
$$

$$
a _ {x} = \mathrm{d} v _ {x} / \mathrm{d} t = - \omega^ {2} R \cos (\omega t + \phi), \quad a _ {y} = \mathrm{d} v _ {y} / \mathrm{d} t = - \omega^ {2} R \sin (\omega t + \phi),
$$

$$
a = \sqrt {a _ {x} ^ {2} + a _ {y} ^ {2}} = \omega^ {2} R = v ^ {2} / R.
$$

参照图C-6，有

$$
\tan \gamma = - a _ {y} / (- a _ {x}) = \tan (\omega t + \phi) \Rightarrow \gamma = \omega t + \phi .
$$

因此，

$$
\boldsymbol {a}: \left\{ \begin{array}{l} \text {方向：指向圆心} \\ \text {大小：} a = \omega^ {2} R = v ^ {2} / R. \end{array} \right.
$$

本题也可用定值式 \(v = \mathrm{d}t / \mathrm{d}t, a = \mathrm{d}v / \mathrm{d}t\) 求解，此处从略.

例 12 三质点 A, B, C 在同一平面上运动. 每一时刻, A 速度总对准 B, 速度大小为常量 u; B 速度总对准 C, 速度大小同为 u; C 速度总对准 A, 速度大小仍为 u. 某时刻, A, B, C 恰好位于各边长 l 的三角形三个顶点上, 求此时 A 的加速度 a.

解 所给时刻记为 \(t\)，经 \(dt\)，质点 \(A, B, C\) 移至图 C-7 中用虚线画出的等边三角形 \(A'B'C'\) 各顶点上。\(A\) 速度从 \(\boldsymbol{u}(t)\) 变为 \(\boldsymbol{u}(t + dt)\)，其间转过无穷小角度 \(d\phi\)，得速度增量 \(du\)，构成的图示速度矢量三角形为底角趋于直角的等腰三角形，即得

$$
\mathrm{d} \boldsymbol {u}: \left\{ \begin{array}{l l} \text {方向：与} \boldsymbol {u} (t) \text {垂直，} \\ \text {大小：} \mathrm{d} \boldsymbol {u} = u \mathrm{d} \phi . \end{array} \right.
$$

为建立 \(d\phi\) 与 \(dt\) 关联，参考图中给出辅助等腰三角形 \(A^{\prime}BD\)，它的底角也趋于直角。由

$$
\overline {{{{B D}}}} = (l - u \mathrm{d} t) \mathrm{d} \phi = l \mathrm{d} \phi ,
$$

$$
\overline {{{{B D}}}} = \overline {{{{B B ^ {\prime}}}}} \cos (9 0 ^ {\circ} - 6 0 ^ {\circ}) = \frac {\sqrt {3}}{2} \overline {{{{B B ^ {\prime}}}}},
$$

$$
\overline {{{{B B ^ {\prime}}}}} = u \mathrm{d} t,
$$

得

$$
\mathrm{d} \phi = \frac {\sqrt {3}}{2} \frac {u}{l} \mathrm{d} t, \quad \mathrm{d} u = u \mathrm{d} \phi = \frac {\sqrt {3}}{2} \frac {u ^ {2}}{l} \mathrm{d} t,
$$


<!-- PDF p.388 -->

$$
\boldsymbol {a} = \frac {\mathrm{d} \boldsymbol {u}}{\mathrm{d} t} \cdot \left\{ \begin{array}{l l} \text {方向：同} \mathrm{d} \boldsymbol {u} \text {方向，即与} \boldsymbol {u} (t) \text {垂直} \\ \text {大小：} a = \frac {\mathrm{d} \boldsymbol {u}}{\mathrm{d} t} = \frac {\sqrt {3}}{2} \frac {\boldsymbol {u} ^ {2}}{l}. \end{array} \right.
$$

标量与矢量的乘积为矢量，这一乘积对 \(t\) 的求导可归结为矢量求导.

## 矢量 \(A(t)\) 与矢量 \(\pmb{B}(t)\) 的标积

$$
\boldsymbol {A} \cdot \boldsymbol {B} = A _ {x} B _ {x} + A _ {y} B _ {y} + A _ {z} B _ {z},
$$

对 \(t\) 求导，为

$$
\begin{array}{r l} \frac {\mathrm{d} (\boldsymbol {A} \cdot \boldsymbol {B})}{\mathrm{d} t} & = \frac {\mathrm{d} (A _ {x} B _ {x})}{\mathrm{d} t} + \frac {\mathrm{d} (A _ {x} B _ {y})}{\mathrm{d} t} + \frac {\mathrm{d} (A _ {x} B _ {z})}{\mathrm{d} t} \\ & = \left(\frac {\mathrm{d} A _ {x}}{\mathrm{d} t} B _ {x} + \frac {\mathrm{d} A _ {x}}{\mathrm{d} t} B _ {y} + \frac {\mathrm{d} A _ {x}}{\mathrm{d} t} B _ {z}\right) + \left(A _ {x} \frac {\mathrm{d} B _ {x}}{\mathrm{d} t} + A _ {y} \frac {\mathrm{d} B _ {y}}{\mathrm{d} t} + A _ {z} \frac {\mathrm{d} B _ {z}}{\mathrm{d} t}\right), \\ & \quad \frac {\mathrm{d} (\boldsymbol {A} \cdot \boldsymbol {B})}{\mathrm{d} t} = \frac {\mathrm{d} \boldsymbol {A}}{\mathrm{d} t} \cdot \boldsymbol {B} + \boldsymbol {A} \cdot \frac {\mathrm{d} \boldsymbol {B}}{\mathrm{d} t}. \end{array}
$$

即得

对于 A 与 B 的矢积，利用展开式

$$
\boldsymbol {A} \times \boldsymbol {B} = \left| \begin{array}{c c c} \boldsymbol {i} & A _ {x} & B _ {x} \\ \boldsymbol {j} & A _ {y} & B _ {y} \\ \boldsymbol {k} & A _ {z} & B _ {z} \end{array} \right|,
$$

不难导得

$$
\frac {\mathrm{d} (\boldsymbol {A} \times \boldsymbol {B})}{\mathrm{d} t} = \frac {\mathrm{d} \boldsymbol {A}}{\mathrm{d} t} \times \boldsymbol {B} + \boldsymbol {A} \times \frac {\mathrm{d} \boldsymbol {B}}{\mathrm{d} t}.
$$

图 C-7

图 C-8

## C.3 积分

为方便，将 \(y\) 随 \(x\) 的变化关系和 \(y'\) 随 \(x\) 的变化关系分别记为

$$
y = F (x) \quad \text {和} \quad y ^ {\prime} = f (x),
$$

称 \(f(x)\) 是 \(F(x)\) 的导函数，\(F(x)\) 是 \(f(x)\) 的原函数.

自变量从 \(x_{1}\) 增加到 \(x_{2}\) 时，函数从相应的 \(y_{1}\) 增加到 \(y_{2}\). 图 C-8 中将 \(x_{1}\) 到 \(x_{2}\) 区间分割成


<!-- PDF p.389 -->

无穷多个小间隔 \(dx\)，相应地 \(y_{1}\) 到 \(y_{2}\) 区间也分割成无穷多个无穷小间隔 \(dy\)，便有

$$
y _ {2} - y _ {1} = \sum_ {y _ {1}} ^ {y _ {2}} \mathrm{d} y = \sum_ {x _ {1}} ^ {x _ {2}} f (x) \mathrm{d} x.
$$

将给定区域内这种形式的无穷多个无穷小量求和称为函数 \( f(x) \) 在该区域内的定积分，并引入专门的数学符号来表示，即

$$
\int_ {x _ {1}} ^ {x _ {2}} f (x) \mathrm{d} x = \sum_ {x _ {1}} ^ {x _ {2}} f (x) \mathrm{d} x.
$$

符号\(\int\)称为积分号，\(x_{1}\)和\(x_{2}\)分别称为定积分的下限和上限。对已给定的\(f(x)\)，若能找到它的原函数\(F(x)\)，便可获得上述定积分为

$$
\int_ {x _ {1}} ^ {x _ {2}} f (x) \mathrm{d} x = y _ {2} - y _ {1} = F (x _ {2}) - F (x _ {1}).
$$

由 \(f(x)\) 找 \(F(x)\) 的运算可对应地表述成

$$
\int f (x) \mathrm{d} x = F (x),
$$

称为 \(f(x)\) 的不定积分. 不定积分是导数运算或者说微商运算的逆运算. 前文例 5 表明, 矢量标积的逆运算结果是不定的, 与此类似, 不定积分所给结果也将具有不定性.

任何一个函数 \( f(x) \) 对应的原函数 \( F(x) \) 并不惟一，如果 \( F_{1}(x) \) 是一个原函数，那么 \( F_{1}(x) \) 加上任意一个常量 \( C \) 构成的函数 \( F_{2}(x) \) 也是 \( f(x) \) 的一个原函数。计算定积分时，这些常量不起作用，因为

$$
F _ {2} (x _ {2}) - F _ {2} (x _ {1}) = F _ {1} (x _ {2}) - F _ {1} (x _ {1}).
$$

由前文给出的某些导数公式，可得

$$
\begin{array}{l} \int x ^ {\alpha} \mathrm{d} x = \frac {1}{\alpha + 1} x ^ {\alpha + 1} + C, \quad \alpha \neq - 1, \\ \int \cos x \mathrm{d} x = \sin x + C, \\ \int \sin x \mathrm{d} x = - \cos x + C, \\ \int \mathrm{e} ^ {x} \mathrm{d} x = \mathrm{e} ^ {x} + C, \\ \int \frac {1}{x} \mathrm{d} x = \ln x + C. \end{array}
$$

不定积分的一个重要性质是

$$
\int [ A _ {1} f _ {1} (x) + A _ {2} f _ {2} (x) ] \mathrm{d} x = A _ {1} \int f _ {1} (x) \mathrm{d} x + A _ {2} \int f _ {2} (x) \mathrm{d} x.
$$

一些常用函数的不定积分可在数学手册中查到。求解函数不定积分也有相应的方法和技巧，高等数学课程中会有介绍。

例13 找出函数 \( y = f(x) \) 曲线段与 \( x \) 轴所夹面积与定积分的关系.


<!-- PDF p.390 -->

解 参照图 C-9，将第 I 象限中从 \(x_{1}\) 到 \(x_{2}\) 一段函数 \(y=f(x)\) 曲线与 \(x\) 轴所夹区域，分割成一系列宽 \(dx\) 的无限细窄条，窄条上端趋于无限短直线段，窄条面积

$$
\mathrm{d} S = y \mathrm{d} x + \frac {1}{2} \mathrm{d} x \cdot \mathrm{d} y = (y + \frac {1}{2} \mathrm{d} y) \mathrm{d} x.
$$

因 \(y + \frac{1}{2} dy = y\)，得

$$
\mathrm{d} S = y \mathrm{d} x = f (x) \mathrm{d} x.
$$

总面积 S 为所有 dS 相加，即有

$$
S = \sum_ {x _ {1}} ^ {x _ {2}} f (x) \mathrm{d} x = \int_ {x _ {1}} ^ {x _ {2}} f (x) \mathrm{d} x.
$$

这就是定积分的几何面积图像。如果函数曲线段在其他象限，还需涉及面积与定积分各自正、负号的问题，此处不再讨论。

例14. 找出函数 \( y = f(x) \) 的线段长度与定积分的关系.

解 参照图 C-10，在函数 \(y=f(x)\) 曲线上取无限小的一段，长度为

$$
\mathrm{d} l = \sqrt {(\mathrm{d} x) ^ {2} + (\mathrm{d} y) ^ {2}} = \sqrt {1 + [ f ^ {\prime} (x) ] ^ {2}} \mathrm{d} x,
$$

从 \(x_{1}\) 到 \(x_{2}\) 一段函数曲线的长度便是

$$
l = \sum_ {x _ {1}} ^ {x _ {2}} \mathrm{d} l = \int_ {x _ {1}} ^ {x _ {2}} \sqrt {1 + [ f ^ {\prime} (x) ] ^ {2}} \mathrm{d} x.
$$

图 C-9

图 C-10

## D 多元函数微积分

## D.1 偏微商（偏导数）

多元函数是由多个独立自变量构成的函数. 将 \(k\) 个自变量记为 \(x_{i}(i=1,2,\cdots,k)\)，多元函数可书写成

$$
y = y (x _ {1}, x _ {2}, \dots , x _ {k}).
$$

仅由自变量 \(x_{1}\) 的无穷小变化引起的函数增量

$$
y(x_{1} + \mathrm{d}x_{1}, x_{2}, \cdots, x_{k}) - y(x_{1}, x_{2}, \cdots, x_{k})
$$


<!-- PDF p.391 -->

称为函数对 \(x_{1}\) 的偏微分，将

$$
y _ {x _ {1}} ^ {\prime} = \left[ y (x _ {1} + \mathrm{d} x, x _ {2}, \dots , x _ {k}) - y (x _ {1}, x _ {2}, \dots , x _ {k}) \right] / \mathrm{d} x _ {1}
$$

称为函数对 \(x_{1}\) 的偏微商或偏导数. 为在形式上与一元函数导数 \(\mathrm{dy} / \mathrm{dx}\) 有所区别, 将它书写成

$$
y _ {x _ {1}} ^ {\prime} = \partial y / \partial x _ {1};
$$

同样有对 \(x_{2}\) 的偏导数

$$
y _ {x _ {2}} ^ {\prime} = \partial y / \partial x _ {2} = [ y (x _ {1}, x _ {2} + \dots) d x _ {2}, x _ {3}, \dots , x _ {k}) - y (x _ {1}, x _ {2}, x _ {3}, \dots , x _ {k}) ] / d x _ {2};
$$

其他依次类推. \(y\) 对 \(x_{i}\) 的偏导数，相当于将 \(x_{i}\) 之外的自变量均处理成常量时的一元函数导数. 例如理想气体平衡态温度 \(T\) 随压强 \(p\) 和体积 \(V\) 的变化关系构成二元函数：

$$
T = p V / \nu R,
$$

其中 \(\nu, R\) 都是常量. \(T\) 对 \(p\) 求偏导数时将 \(V\) 处理为常量, \(T\) 对 \(V\) 求偏导数时将 \(P\) 处理为常量, 分别有

$$
\partial T / \partial p = V / \nu R, \quad \partial T / \partial V = p / \nu R.
$$

k个自变量均有无穷小增量时引起的y增量，称为多元函数的全微分，记作dy，数学上可导得

$$
\mathrm{d} y = \frac {\partial y}{\partial x _ {1}} \mathrm{d} x _ {1} + \frac {\partial y}{\partial x _ {2}} \mathrm{d} x _ {2} + \dots + \frac {\partial y}{\partial x _ {k}} \mathrm{d} x _ {k}.
$$

例如由理想气体的上述状态方程，可得

$$
\mathrm{d} T = \frac {V}{\nu R} \mathrm{d} p + \frac {p}{\nu R} \mathrm{d} V, \quad \text {即} \quad p \mathrm{d} V + V \mathrm{d} p = \nu R \mathrm{d} T.
$$

## D.2 线积分、面积分和体积分

物理学中有些标量是空间位置 \(r\) 的函数，例如非均匀物质的密度 \(\rho\) ，静电场中的电势 \(U\) 都是这样的量。这类标量与位置之间的函数关系可一般地记作

$$
\phi (r) \quad \text {或} \quad \phi (x, y, z),
$$

它是一个由空间三个独立坐标量 \(x, y, z\) 构成的三元函数. 某些情况中(例如表征 \(xy\) 平面上的物理量或 \(x\) 坐标轴上的物理量时), \(\phi\) 可降为二元或一元函数.

物理学中也有些矢量是 \(r\) 的函数，例如行星在太阳周围不同位置受到的太阳万有引力 \(F\) 、静电场中的电场强度 \(E\) 都是这样的量。这类矢量与位置之间的函数关系可一般地记作

$$
\boldsymbol {A} (\boldsymbol {r}) \quad \text {或} \quad \boldsymbol {A} (x, y, z).
$$

它可分解成

$$
\boldsymbol {A} (\boldsymbol {r}) = A _ {x} (\boldsymbol {r}) \boldsymbol {i} + A _ {y} (\boldsymbol {r}) \boldsymbol {j} + A _ {z} (\boldsymbol {r}) \boldsymbol {k},
$$

三个分量

$$
A _ {x} (\boldsymbol {r}) \quad \text {或} \quad A _ {x} (x, y, z),
$$

$$
A _ {y} (\boldsymbol {r}) \quad \text {或} \quad A _ {y} (x, y, z),
$$


<!-- PDF p.392 -->

$$
A _ {z} (\boldsymbol {r}) \quad \text {或} \quad A _ {z} (x, y, z),
$$

均是 \(x, y, z\) 的标量性三元函数. 某些情况中, 它们也可降为二元或一元函数.

将图 D-1 中 \(a\) 到 \(b\) 的一段空间曲线（包括直线）\(L\)，分解为一系列无穷短的线段，称为线元，长度一般地记成 \(dl\)。线元中各点的位置差异可略，统记为 \((x, y, z)\)。该位置处某标量函数 \(\phi(x, y, z)\) 与 \(dl\) 的乘积，从 \(a\) 到 \(b\) 沿曲线 \(L\) 的叠加，即

$$
\sum_ {a} ^ {b} \phi (x, y, z) d l = \int_ {L} \phi (x, y, z) d l
$$

称为标量 \(\phi(x, y, z)\) 沿 \(L\) 的线积分. 若取 \(\phi = 1\), 这一线积分所得便是曲线 \(L\) 的长度. 如果 \(L\) 是一条闭合曲线 (\(a\) 与 \(b\) 重合), 这样的积分特别地写成

$$
\oint_ {L} \phi (x, y, z) \mathrm{d} l.
$$

图 D-2 中从线元始端到终端的位置移动矢量 \(dI\)，也可称为曲线 \(L\) 从 \(a\) 到 \(b\) 的线元矢量。各 \(dI\) 所在位置 \((x, y, z)\) 若均有矢量函数 \(A(x, y, z)\)，那么 \(A\) 与 \(dI\) 的标积是从 \(a\) 到 \(b\) 沿曲线 \(L\) 的叠加，即

$$
\sum_ {a} ^ {b} \boldsymbol {A} (x, y, z) \cdot \mathrm{d} \boldsymbol {l} = \int_ {L} \boldsymbol {A} (x, y, z) \cdot \mathrm{d} \boldsymbol {l}
$$

图 D-1

图 D-2

图 D-3

称为矢量 \(A(x,y,z)\) 沿 \(L\) 的标积性线积分. 前文图 B-6 所示力 \(F\) 对质点 \(P\) 沿曲线 \(L\) 作的功，是此类积分的一个实例. 如果 \(L\) 是一条闭合曲线, 这样的积分特别地写成

$$
\oint_ {L} \boldsymbol {A} (x, y, z) \cdot \mathrm{d} l.
$$

将一个曲面(包括平面)S，如图D-3所示，分割成一系列线度无穷短的小片，称为面元，面积一般地记成dS。在面元所在处引一个与面元垂直的方向矢量n，规定曲面的某一侧为内侧，另一侧为外侧，n的方向便定为从内侧指向外侧，称

$$
\mathrm{d} \boldsymbol {S} = \mathrm{d} S \boldsymbol {n}
$$

为面元矢量. dS 所在位置的标量函数 \(\phi(x, y, z)\) 与 dS 的乘积在全 S 面上求和，即

$$
\sum_ {s} \phi (x, y, z) \mathrm{d} S = \int_ {s} \phi (x, y, z) \mathrm{d} S
$$


<!-- PDF p.393 -->

称为标量 \(\phi(x,y,z)\) 在 \(S\) 面上的面积分。这种求和显然是在曲面的两个方向上进行（例如从左到右的方向和从上到下的方向，就如电子束在荧光屏上的二维扫描），数学上将它改记为

$$
\iint_ {S} \phi (x, y, z) \mathrm{d} S,
$$

两个积分号是指两个方向上的积分，称为二重积分。若取 \(\phi = 1\)，这一面积分所得便是曲面 \(S\) 的面积。dS 所在位置的矢量函数 \(A(x, y, z)\) 与 dS 的标积在全 \(S\) 面上求和，即

$$
\sum_ {S} A (x, y, z) \cdot \mathrm{d} S = \iint_ {S} A (x, y, z) \cdot \mathrm{d} S
$$

称为矢量 \(A(x,y,z)\) 在 \(S\) 面上的标积性面积分。如果 \(S\) 是一个闭合曲面，通常将 \(S\) 包围的空间区域取为 \(S\) 面的内侧，外空间区域取为外侧。也有例外情况，在有关的数学课和物理课上会涉及。对闭合曲面，上述两种积分特别地写成

$$
\iint_ {S} \phi (x, y, z) \mathrm{d} S, \quad \iint_ {S} A (x, y, z) \cdot \mathrm{d} S.
$$

将某空间区域 \(V\) 分割成一系列线度无穷短的小块，称为体元，体积一般地记成 \(\mathrm{d}V\)。体元所在位置的标量函数 \(\phi(x, y, z)\) 与 \(\mathrm{d}V\) 的乘积在全 \(V\) 区域内求和，即

$$
\sum_ {V} \phi (x, y, z) \mathrm{d} V = \iiint_ {V} \phi (x, y, z) \mathrm{d} V
$$

称为标量 \(\phi(x,y,z)\) 在空间区域 \(V\) 内的体积分。书写中有三个积分号，意指需在三个方向上进行积分，称为三重积分。若取 \(\phi=1\)，这一体积分所得便是 \(V\) 区域的体积。

关于线积分、面积分、体积分的完整讨论和各种具体算例，将会在后续的数学和物理课程中述及。安排在大学第一学期进行的力学课程中，教学内容若涉及到上述积分的，一般只要求能看懂和理解，即使有个别算例，通常都可以转化成为一元函数的单向积分。

例15. 对密度为球对称分布的球体，导出计算其质量的积分式，并给出算例.

解 将球心取为坐标原点 \(x\)，球体 \(x\) 的密度 \(\rho\) 可以是位置 \(x(x,y,z)\) 的函数，球体质量为

$$
m = \iiint_ {V} \rho (x, y, z) \mathrm{d} V,
$$

球体各处与球心的距离为

$$
r = \sqrt {x ^ {2} + y ^ {2} + z ^ {2}}, \quad 0 \leqslant r \leqslant R,
$$

R 是球半径. 若 r 相同处  \( \rho \)  相同, 便称密度具有球对称分布. 此时  \( \rho \)  降为关于 r 的一元函数, 即

$$
\rho = \rho (r).
$$

把球体从中心向外分割成一系列无限薄的同心球壳，各球壳的内半径用变量 \(r\) 标记，外半径便可用 \(r + dr\) 标记，球壳体积等于 \(4\pi r^2 dr\) ，内含质量 \(\rho (r)4\pi r^2 dr\) ，球体质量便是

$$
m = \int_ {0} ^ {R} \rho (r) 4 \pi r ^ {2} \mathrm{d} r.
$$

这就是所求的积分式.


<!-- PDF p.394 -->

球对称分布时，把一般情况下计算物体质量所需进行的三个方向上积分降为一个方向上的积分，这是因为在写出球壳内含质量为 \(\rho(r)4\pi r^{2}dr\) 时，已经完成了球壳面上两个方向的积分（即求和），余下的就只有 \(r\) 方向上的积分.

算例：设

$$
\rho = \rho_ {0} \left(1 + \frac {x}{R}\right),
$$

则有

$$
m = \int_ {0} ^ {R} \rho_ {0} \left(1 + \frac {r}{R}\right) 4 \pi r ^ {2} \mathrm{d} r = 4 \pi \rho_ {0} \left[ \int_ {0} ^ {R} r ^ {2} \mathrm{d} r + \frac {1}{R} \int_ {0} ^ {R} r ^ {3} \mathrm{d} r \right] = \frac {7}{3} \pi R ^ {3} \rho_ {0}.
$$

## 习题

## A 组

附-1 使用递归方法，导出 \(n\) 阶行列式展开项数 \(L_{n}\)

附-2 应用行列式求解方程组：

$$
\left\{ \begin{array}{l} 2 x + y + z = 2, \\ x + 2 y - z = 7, \\ - x - y + 2 z = - 9. \end{array} \right.
$$

附-3 (1) 已知 \(A: (4, -4, -3), B: (-1, 2, -6)\)，求：\(A, B, A + B, A - B\)，并证明 \((A + B) \perp (A - B)\).

(2) 对给定的两个矢量 \(A, B\)，若 \(A \neq \pm B\)，但 \(A = B\)，试证：\((A + B) \perp (A - B)\).

附-4 试证

$$
\boldsymbol {A} \times \boldsymbol {B} = \left| \begin{array}{c c c} i & A _ {x} & B _ {x} \\ j & A _ {y} & B _ {y} \\ k & A _ {z} & B _ {z} \end{array} \right|.
$$

附-5 试证：

$$
\boldsymbol {A} \cdot (\boldsymbol {B} \times \boldsymbol {C}) = \left| \begin{array}{c c c} A _ {x} & B _ {x} & C _ {x} \\ A _ {y} & B _ {y} & C _ {y} \\ A _ {z} & B _ {z} & C _ {z} \end{array} \right|.
$$

附-6 已知 \(A:(3,1,-1)\), \(B:(1,-1,-1)\), \(C:(-1,3,2)\), 试证 \(A,B,C\) 共面.

附-7 试证 \(A \times (B \times C) + B \times (C \times A) + C \times (A \times B) = 0\).

附-8 求下列函数的导数：

$$
y = \frac {a - x}{a + x}, \quad y = \sqrt {x ^ {2} - a ^ {2}}, \quad y = \cos^ {2} (a x + b), \quad y = x ^ {2} e ^ {- a x}.
$$

附-9 求 \(xe^{x}\) 的极值点，判定是极大值点还是极小值点，再画出函数曲线检查解答的正确性.

附-10 在 \(|x|\leqslant 1\) 的区域内将 \((1 + x)^{-1}\) 展开成马克劳林级数，在 \(-1 < x\leqslant 1\) 的区域内将 \(\ln (1 + x)\) 展开成马克劳林级数.

附-11 质点沿 \(y=x^{2}/A\) 曲线运动，位矢 \(\boldsymbol{r}=x\boldsymbol{i}+y\boldsymbol{j}\) 中 \(x\) 随时间 \(t\) 的变化规律为 \(x=v_{0}t\)，其中 \(v_{0}\) 是常量，试求质点运动速度 \(\boldsymbol{v}\) 和加速度 \(\boldsymbol{a}\).

附-12 设 \(a_{11}, a_{12}, a_{21}, a_{22}\) 均为 \(t\) 的函数，它们对 \(t\) 的导数分别为 \(a_{11}^{\prime}, a_{12}^{\prime}, a_{21}^{\prime}, a_{22}^{\prime}\)，试证


<!-- PDF p.395 -->

$$
\frac {\mathrm{d}}{\mathrm{d} t} \left| \begin{array}{c c} a _ {1 1} & a _ {1 2} \\ a _ {2 1} & a _ {2 2} \end{array} \right| = \left| \begin{array}{c c} a _ {1 1} ^ {\prime} & a _ {1 2} \\ a _ {2 1} ^ {\prime} & a _ {2 2} \end{array} \right| + \left| \begin{array}{c c} a _ {1 1} & a _ {1 2} ^ {\prime} \\ a _ {2 1} & a _ {2 2} ^ {\prime} \end{array} \right|.
$$

附-13 (1) 设 \(\int f(x)\mathrm{d}x = F(x)\)，试证 \(\int f(ax)\mathrm{d}x = \frac{1}{a} F(ax)\).

(2) 求不定积分 \(\int \sin(ax) dx\) 和 \(\int \cos(ax) dx\).

附-14 试求不定积分：\(\int \sin^2 x \, dx\)，\(\int \sin^3 x \, dx\)，\(\int \sin^4 x \, dx\)。

附-15 计算抛物线 \( y = x^{2} \) 从 \( x = 0 \) 到 \( x = 1 \) 的一段曲线与 \( x \) 轴所夹面积 \( S \).

附-16 查阅数学手册中有关的不定积分公式，计算抛物线 \( y = x^2 / 2 \) 从 \( x = 0 \) 到 \( x = 1 \) 的一段曲线长度 \( l \).

附-17 设 \(y=x_{1}x_{2}\sin x_{1}x_{2}\)，求 y 的全微分。再将 y 处理成复合函数，即 \(y=u\sin u\)，\(u=x_{1}x_{2}\)，重新求 y 的全微分，检查所得结果是否与前相同。

附-18 半径 \(R\)、质量 \(m\) 的匀质圆盘，绕着过中心且与质平面垂直的轴旋转，角速度为 \(\omega\)，试求圆盘动能 \(E_{k}\)

## B 组

附-19 取火柴游戏.

放置一堆火柴，根数 \(n\) 多取两人交 \(\geqslant 1\) 中拿取，每根少取 1 根，至多取 \(a\) 根 (\(a \geqslant 1\))，取走最后一根者为输家，对另一为赢家。试问 \(n\) 是什么数时，开局先取者必能找到一种策略使自己成为赢家？\(n\) 是什么数为，开局后取者必能找到一种策略，使先取者为输家？

附-20 机器猫和玩具鼠.

如图所示，在 \(x\) 坐标轴的原点 \(O\) 处有一个不动的玩具鼠，在 \(x = 1\) 处有一个机器猫。机器猫在 \(x\) 轴上分别以二分之一的概率或朝着 \(O\) 点，或背离 \(O\) 点一步一步行走，步长恒为 \(|\Delta x| = 1\) 。规定猫到达 \(O\) 点“捉

附-20题

到”鼠，游戏结束，否则将继续进行下去。试求机器捕捉到玩具鼠的概率。

附-21 矢积逆运算.

对已给出的两个彼此垂直的矢量 \(\overrightarrow{B},\overrightarrow{C}\)，试求 \(A\)，使得 \(A\times B = C\)

附-22 安培力.

(1) 匀强磁场中一个任意形状的单连通闭合电流线圈，若其中电流处处相同，试证它所受的安培力为零.

(2) 匀强磁场中，试证匀强磁场空间任意一点 \(a\) 经过不同的曲线（包括直线）受到空间另一点 \(b\) 所受到的安培力相同.

附-22题

(3) 匀强磁场中，日字形电阻网络如图所示，电流 I 从 a 端流

入，d端流出，网络内形成电流分布。试证此网络电流所受安培力，等于电流I从a端经过直线段到达d端时所受安培力.

附-23 \(k\) 维正方体.

3维正方体有8个顶点，12条棱，6个面。若棱长为a，它的体积\(V_{3}=a^{3}\)，面积\(S_{3}=6a^{2}\)。

为了一致，可将2维空间的正方形的范地称作2维空间的正方“体”，原正方形的边成为这个正方“体”的“面”，“面”与棱重合。2维空间正方“体”有4个顶点，4条棱，4个“面”。若棱长为a，它的“体积” \( V_{2}=a^{2} \) ，“面积” \( S_{2}=4a \) .


<!-- PDF p.396 -->

同样，1维空间的一条棱重可称线维空间的正合“面”，则“的顶点与棱重合，原线段的顶点成为这个正方“体”的“面”，即“面”与顶点重合。1维空间正方“体”有2个顶点，1条棱，2个“面”。若棱长为a，

则“的”积“V”=a“面”积“S”=

(1) 从度量的角度分析，为什么数学上给出 \(S_{1}=2\)？

(2) 对 k 维空间正方体棱递归方法求出它的顶点数为棱数和面积，若棱长为 a，则求它的体积 \(V_{k}\) 和

## 附-24 加速度的分解计算.

质点 \(P\) 沿半径为 \(R\) 的的变逆时称为角运动，转位率心角对时点的变化率称为角速度，记作 \(a\) 角速度对时间点的变化率称为角加速度，记作 \(\vec{a}\) 一时时刻点的量速度 \(a\) 分解为沿圆周切线方向的分量 \(a_{\text{切}}\) 和指向中心的分量，或求 \(a_{\text{切}} = \frac{1}{R} a\)

## 附-25 加速度的整体计算.

水平面上有一固定圆环，细绳绕环的外侧，一端连接小球 P. 让 P 在此水平面上运动，使环上的绳不断打开. 设打开的绳始终处于拉直状态，P 的速度 v 大小恒定，且总与绳长方向垂直，如图所示. 当打开的绳段长为 l 时，试求 P 的加速度 a. k 维球.

3 维空间球的表面方程为 \(x^{2}+y^{2}+z^{2}=R^{2}\)，\(R\) 为半径，面积 \(S_{3}=4\pi R^{2}\)，体积 \(V_{3}=\frac{4}{3}\pi R^{3}\)。圆是 2 维空间“球”，圆周是它的“球面”，方程为 \(x^{2}+y=R^{2}\)，\(R\) 为半

附-25题

径，“面积”（即圆周长）段是 \(2\pi R\)， “体积”（即圆面积）段是 \(\pi R^{2}\) 的，线段是 1 维空间 “R”，两个端点是它的 “P” 为半径为 \(x^{2}=R^{2}\)，R 为半径，“面积” \(S_{1}=2(R^{2}-2R)\)， “体积”（即线段长） \(V_{1}=2R\)。 k 是空间球的球面方程可表示为 \(x_{1}^{2}+x_{2}^{2}+\cdots+x_{k}^{2}=R^{2}\)，R 为半径，面积记为 \(S_{k}(R)\)，体积记为 \(V_{k}(R)\)。试通过建立 \(V_{k}(R)\) 与 \(S_{k}(R)\) 的关系、\(S_{k}(R)\) 与 \(S_{k-1}(R)\) 间的递归关系、\(V_{k}(R)\) 与 \(V_{k-1}(R)\) 间的递归关系，得出 \(S_{k}(R)\) 和 \(V_{k}(R)\) 表达式。
