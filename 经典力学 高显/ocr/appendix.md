<!-- page 1 -->

## 附录 A 数学附录

## A.1 \(\epsilon\)-符号

## A.1.1 ε-符号

所谓 “\(\epsilon\)-符号” 即 \(\epsilon_{ijk}\)，定义为

$$
\epsilon_ {i j k} = \left\{ \begin{array}{l l} + 1, & \{i, j, k \} = \{1, 2, 3 \} \text {或} \{2, 3, 1 \} \text {或} \{3, 1, 2 \}, \\ - 1, & \{i, j, k \} = \{1, 3, 2 \} \text {或} \{2, 1, 3 \} \text {或} \{3, 2, 1 \}, \\ 0, & \text {其他情况}. \end{array} \right. \tag{A.1}
$$

\(\epsilon_{ijk}\) 的取值规律如图A.1所示，顺时针顺序转一圈为 \(+1\)，逆时针顺序转一圈为 \(-1\)，其他情况为 0。

图 A.1: \(\epsilon\)-符号的取值。

根据 (A.1)， \( \epsilon_{ijk} \)  的一个重要性质是，其任意两个指标是反对称的，即任一两个指标对换，相差一个负号。例如

$$
\epsilon_ {i j k} = - \epsilon_ {j i k} = - \epsilon_ {i k j}, \tag{A.2}
$$

等等。这种性质又被称作对所有指标全反对称（completely antisymmetric）。实际上，全反对称这一性质也可以作为 \(\epsilon_{ijk}\) 的定义。

涉及 \(\epsilon_{ijk}\) 的计算中，一个有用的关系是

$$
\epsilon_ {i j m} \epsilon^ {k l n} = \delta_ {i} ^ {k} \delta_ {j} ^ {l} \delta_ {m} ^ {n} + \delta_ {i} ^ {l} \delta_ {j} ^ {n} \delta_ {m} ^ {k} + \delta_ {i} ^ {n} \delta_ {j} ^ {k} \delta_ {m} ^ {l} - \delta_ {i} ^ {k} \delta_ {j} ^ {n} \delta_ {m} ^ {l} - \delta_ {i} ^ {l} \delta_ {j} ^ {k} \delta_ {m} ^ {n} - \delta_ {i} ^ {n} \delta_ {j} ^ {l} \delta_ {m} ^ {k}, \tag{A.3}
$$

其中 \(\delta_j^i\) 为单位矩阵。(A.3) 可以直接代入具体指标验证。将 (A.3) 中一对指标求和，得到另一个重要等式

$$
\epsilon_ {i j m} \epsilon^ {k l m} = \delta_ {i} ^ {k} \delta_ {j} ^ {l} - \delta_ {i} ^ {l} \delta_ {j} ^ {k} \equiv \delta_ {i} ^ {k} \delta_ {j} ^ {l} - \delta_ {j} ^ {k} \delta_ {i} ^ {l}. \tag{A.4}
$$

---

<!-- page 2 -->

将 (A.3) 中两对指标求和，又可得到

$$
\epsilon_ {i k l} \epsilon^ {j k l} = 2 \delta_ {i} ^ {j}. \tag{A.5}
$$

## A. 1.2 又乘

3 维空间中矢量的叉乘（cross product）是一种 “二元运算”，即由两个矢量得到另一个矢量的操作。对于基矢 \(\{e_1, e_2, e_3\}\)，叉乘满足反对称和 “右手规则”：

$$
\boldsymbol {e} _ {1} \times \boldsymbol {e} _ {2} = - \boldsymbol {e} _ {2} \times \boldsymbol {e} _ {1} = \boldsymbol {e} _ {3}, \quad \boldsymbol {e} _ {2} \times \boldsymbol {e} _ {3} = - \boldsymbol {e} _ {3} \times \boldsymbol {e} _ {2} = \boldsymbol {e} _ {1}, \tag{A.6}
$$

$$
\boldsymbol {e} _ {3} \times \boldsymbol {e} _ {1} = - \boldsymbol {e} _ {1} \times \boldsymbol {e} _ {3} = \boldsymbol {e} _ {2}, \quad \boldsymbol {e} _ {1} \times \boldsymbol {e} _ {1} = \boldsymbol {e} _ {2} \times \boldsymbol {e} _ {2} = \boldsymbol {e} _ {3} \times \boldsymbol {e} _ {3} = 0. \tag{A.7}
$$

这些关系可以统一用 \(\epsilon\) -符号写成

$$
\boldsymbol {e} _ {i} \times \boldsymbol {e} _ {j} = \epsilon_ {i j} ^ {k} \boldsymbol {e} _ {k}, \quad i, j = 1, 2, 3. \tag{A.8}
$$

这里默认指标由欧氏度规 \(\delta_{ij}\) 和 \(\delta^{ij}\) 升降，即 \(\epsilon_{ij}^k \equiv \delta^{kl} \epsilon_{lij}\)。

由基矢的叉乘可以得到任意两个矢量的叉乘，

$$
\boldsymbol {A} \times \boldsymbol {B} = \left(A ^ {j} \boldsymbol {e} _ {j}\right) \times \left(B ^ {k} \boldsymbol {e} _ {k}\right) = A ^ {j} B ^ {k} \boldsymbol {e} _ {j} \times \boldsymbol {e} _ {k} = A ^ {j} B ^ {k} \epsilon_ {j k} ^ {i} \boldsymbol {e} _ {i},
$$

因此即有

$$
\left(\boldsymbol {A} \times \boldsymbol {B}\right) ^ {i} = \epsilon_ {j k} ^ {i} A ^ {j} B ^ {k}, \quad i = 1, 2, 3. \tag{A.9}
$$

由 (A.9) 可以看出，矢量叉乘，是 3 维空间中才有的操作。

利用 \(\epsilon\)-符号可以方便进行涉及叉乘的运算。例如，3 个矢量的“混合积”

$$
\boldsymbol {A} \cdot (\boldsymbol {B} \times \boldsymbol {C}) = \delta_ {i j} A ^ {i} (\boldsymbol {B} \times \boldsymbol {C}) ^ {j} = \delta_ {i j} A ^ {i} \epsilon_ {k l} ^ {j} B ^ {k} C ^ {l},
$$

因此

$$
\boldsymbol {A} \cdot (\boldsymbol {B} \times \boldsymbol {C}) = \epsilon_ {i j k} A ^ {i} B ^ {j} C ^ {k}. \tag{A.10}
$$

4个矢量有

$$
\begin{array}{r c l} (\boldsymbol {A} \times \boldsymbol {B}) \cdot (\boldsymbol {C} \times \boldsymbol {D}) & = & \delta_ {i j} (\boldsymbol {A} \times \boldsymbol {B}) ^ {i} (\boldsymbol {C} \times \boldsymbol {D}) ^ {j} = \delta_ {i j} \epsilon_ {k l} ^ {i} A ^ {k} B ^ {l} \epsilon_ {m n} ^ {j} C ^ {m} D ^ {n} \\ & = & (\delta_ {k m} \delta_ {l n} - \delta_ {k n} \delta_ {l m}) A ^ {k} B ^ {l} C ^ {m} D ^ {n}, \end{array}
$$

因此

$$
(\boldsymbol {A} \times \boldsymbol {B}) \cdot (\boldsymbol {C} \times \boldsymbol {D}) = (\boldsymbol {A} \cdot \boldsymbol {C}) (\boldsymbol {B} \cdot \boldsymbol {D}) - (\boldsymbol {A} \cdot \boldsymbol {D}) (\boldsymbol {B} \cdot \boldsymbol {C}). \tag{A.11}
$$

作为特例，有

$$
\left(\boldsymbol {A} \times \boldsymbol {B}\right) ^ {2} = \boldsymbol {A} ^ {2} \boldsymbol {B} ^ {2} - \left(\boldsymbol {A} \cdot \boldsymbol {B}\right) ^ {2}. \tag{A.12}
$$

经典力学

---

<!-- page 3 -->

此外，

$$
\begin{array}{r c l} \boldsymbol {A} \times (\boldsymbol {B} \times \boldsymbol {C}) & = & [ \boldsymbol {A} \times (\boldsymbol {B} \times \boldsymbol {C}) ] ^ {i} \boldsymbol {e} _ {i} = \epsilon_ {j k} ^ {i} A ^ {j} (\boldsymbol {B} \times \boldsymbol {C}) ^ {k} \boldsymbol {e} _ {i} \\ & = & \epsilon_ {j k} ^ {i} A ^ {j} \epsilon_ {m n} ^ {k} B ^ {m} C ^ {n} \boldsymbol {e} _ {i} = \left(\delta_ {m} ^ {i} \delta_ {j n} - \delta_ {n} ^ {i} \delta_ {j m}\right) A ^ {j} B ^ {m} C ^ {n} \boldsymbol {e} _ {i} \\ & = & A ^ {j} B ^ {i} C _ {j} \boldsymbol {e} _ {i} - A ^ {j} B _ {j} C ^ {i} \boldsymbol {e} _ {i}, \end{array}
$$

因此

$$
\boldsymbol {A} \times (\boldsymbol {B} \times \boldsymbol {C}) = \boldsymbol {B} (\boldsymbol {A} \cdot \boldsymbol {C}) - (\boldsymbol {A} \cdot \boldsymbol {B}) \boldsymbol {C}. \tag{A.13}
$$

## A.1.3 对偶

在 3 维，\(\epsilon\)-符号的一个重要的作用是在 \(3 \times 3\) 的“反对称”矩阵与 3 维矢量之间建立起一一对应，也被称作“对偶”。一个 \(3 \times 3\) 的反对称矩阵 X 可以写成

$$
\boldsymbol {X} \equiv \left( \begin{array}{c c c} X _ {1 1} & X _ {1 2} & X _ {1 3} \\ X _ {2 1} & X _ {2 2} & X _ {2 3} \\ X _ {3 1} & X _ {3 2} & X _ {3 3} \end{array} \right) = \left( \begin{array}{c c c} 0 & - x ^ {3} & x ^ {2} \\ x ^ {3} & 0 & - x ^ {1} \\ - x ^ {2} & x ^ {1} & 0 \end{array} \right), \tag{A.14}
$$

具有3个独立参数 \(x^{1}, x^{2}, x^{3}\)，于是可以将这个3个参数对偶到一个3维矢量上，记作列矩阵

$$
\boldsymbol {x} = \left( \begin{array}{c} x ^ {1} \\ x ^ {2} \\ x ^ {3} \end{array} \right). \tag{A.15}
$$

这样得到的矢量被称作“赝矢量”。以 \(x^{1}\) 为例，矩阵 \(\pmb{X}\) 中与 \(x^{1}\) 有关的两个矩阵元为 \(X_{23} = -x^{1}\) 和 \(X_{32} = x^{1}\)，可以用 \(\epsilon\)-符号统一写成

$$
X_{ij} = -\epsilon_{ijk} x^k. \tag{A.16}
$$

另一方面， \( x^{1}=-\frac{1}{2}(X_{23}-X_{32}) \) ，也可以用  \( \epsilon \) -符号写成

$$
x ^ {i} = - \frac {1}{2} \epsilon^ {i j k} X _ {j k}. \tag{A.17}
$$

可以验证 (A.16) 和 (A.17) 也是自洽的，例如将 (A.16) 代入 (A.17)，利用 (A.5)，即得到 \(x^{i} = -\frac{1}{2}\epsilon^{ijk} \left(-\epsilon_{jkl} x^{l}\right) = \delta_{l}^{i} x^{l} \equiv x^{i}\).

利用这种对应关系，还可以把矢量的叉乘改写成对偶的反对称矩阵表达式。由(A.9)，设矢量 \(x\) 和 \(y\) 对偶的反对称矩阵分别为 \(X\) 和 \(Y\)，于是叉乘 \(x \times y\) 的对偶反对称矩阵为（利用(A.4)）

$$
- \epsilon_ {i j k} (\boldsymbol {x} \times \boldsymbol {y}) ^ {k} = - \epsilon_ {i j k} \epsilon_ {l m} ^ {k} x ^ {l} y ^ {m} = - (\delta_ {i l} \delta_ {j m} - \delta_ {i m} \delta_ {j l}) x ^ {l} y ^ {m} = - x _ {i} y _ {j} + x _ {j} y _ {i}. \tag{A.18}
$$

高显

经典力学

---

<!-- page 4 -->

另一方面，矩阵对易子的分量为

$$
\begin{array}{l} [ \boldsymbol {X}, \boldsymbol {Y} ] _ {i j} = X _ {i k} Y _ {j} ^ {k} - Y _ {i k} X _ {j} ^ {k} = \epsilon_ {i k m} \epsilon_ {j n} ^ {k} \left(x ^ {m} y ^ {n} - y ^ {n} x ^ {n}\right) \\ = - \left(\delta_ {i j} \delta_ {m n} - \delta_ {i n} \delta_ {m j}\right) \left(x ^ {n} y ^ {n} - y ^ {m} x ^ {n}\right) = - x _ {i} y _ {j} + x _ {j} y _ {i}, \\ \end{array}
$$

与 (A.18) 完全一致。可见矢量的叉乘 \(x \times y\) 与对偶反对称矩阵的对易子 \([X, Y]\) 之间也有对偶

$$
\div \epsilon_ {i j k} (\boldsymbol {x} \times \boldsymbol {y}) ^ {k} = [ \boldsymbol {X}, \boldsymbol {Y} ] _ {i j}. \tag{A.19}
$$

这些关系总结如下：

<table><tr><td>反对称矩阵</td><td>X</td><td>Y</td><td>[X,Y]</td></tr><tr><td>偶矢量</td><td>x</td><td>y</td><td>x×y</td></tr></table>

## A.2 矢量与矩阵的求导

## A.2.1 矢量的求导

记 \(\delta_{ij}\) 为欧氏度规，\(A = A^i e_i\) 为矢量，则

$$
\frac {\partial A ^ {i}}{\partial A ^ {j}} = \delta_ {j} ^ {i}. \tag{A.20}
$$

上式意味着 \(\frac{\partial A^{1}}{\partial A^{1}} = \frac{\partial A^{2}}{\partial A^{2}} = \cdots = 1\)，而 \(\frac{\partial A^{1}}{\partial A^{2}} = \frac{\partial A^{1}}{\partial A^{3}} = \cdots = 0\)。定义 \(A^{2} = \delta_{ij} A^{i} A^{j}\)，则

\(\frac{\partial A^{2}}{\partial A^{i}} = \frac{\partial}{\partial A^{i}} \left( \delta_{kl} A^{k} A^{l} \right) = \delta_{kl} \frac{\partial A^{k}}{\partial A^{i}} A^{l} + \delta_{kl} A^{k} \frac{\partial A^{l}}{\partial A^{i}} = \delta_{kl} \delta_{i}^{k} A^{l} + \delta_{kl} A^{k} \delta_{i}^{l} = 2A_{i}\). (A.21)

欧氏空间中的梯度算符定义为 \(\nabla = e^{i \frac{\partial}{\partial x^{i}}}\)，因此若记 \(x^{2} \equiv \delta_{ij} x^{i} x^{j}\)，即有

$$
\nabla x^2 = 2e^i x_i \equiv 2x. \tag{A.22}
$$

## A.2.2 矩阵的求导

假设指标由欧氏度规升降，两个同阶矩阵 \(A\) 和 \(B\) 的乘积的指标形式为 \((AB)_{ij} = A_{ik}B_{j}^{k}\equiv A_{i}^{k}B_{kj}\) 。由矩阵的“迹”的定义 \(\operatorname {tr}A = \delta^{ij}A_{ij}\equiv A_i^i\equiv A_i^i\) ，两个矩阵乘积的迹为

$$
\operatorname{tr} \left(\boldsymbol {A} \boldsymbol {B}\right) = \delta^ {i j} \left(\boldsymbol {A} \boldsymbol {B}\right) _ {i j} = \delta^ {i j} A _ {i k} B ^ {k} _ {j} = A _ {i j} B ^ {j i}, \tag{A.23}
$$

从而 \(A_{ij}B^{ij}=A_{ij}\left(\boldsymbol{B}^{\mathrm{T}}\right)^{ji}=\operatorname{tr}\left(\boldsymbol{A}\boldsymbol{B}^{\mathrm{T}}\right)\)，依此类推。对于方阵 \(\boldsymbol{A}\) 的函数 \(f(\boldsymbol{A})\)，有 \(\delta f=\frac{\partial f}{\partial A_{ii}}\delta A_{ij}\)，利用上面的关系，可以写成

$$
\delta \boldsymbol {f} = \frac {\partial f}{\partial \boldsymbol {A} _ {i j}} \delta \boldsymbol {A} _ {i j} = \operatorname{tr} \left(\frac {\partial f}{\partial \boldsymbol {A}} \delta \boldsymbol {A} ^ {\mathrm{T}}\right) = \operatorname{tr} \left(\frac {\partial f}{\partial \boldsymbol {A} ^ {\mathrm{T}}} \delta \boldsymbol {A}\right). \tag{A.24}
$$

经典力学

---

<!-- page 5 -->

将 (A.23) 对矩阵 \(A\) 变分，得到 \(\delta\mathrm{tr}(\boldsymbol{AB}) = \delta A_{ij} B^{ji}\)，即 \(\frac{\partial \mathrm{tr}(\boldsymbol{AB})}{\partial A_{ij}} = B^{ji}\)，注意 \(B^{ji}\) 的指标与 \(A_{ij}\) 指标顺序相反。写成矩阵形式即有

$$
\frac {\partial \operatorname{tr} (\boldsymbol {A B})}{\partial \boldsymbol {A}} = \boldsymbol {B} ^ {\mathrm{T}}. \tag{A.25}
$$

如果 A 或 B 有（反）对称性，例如，A 是对称矩阵，则

$$
\operatorname{tr} (\boldsymbol {A B}) \equiv \frac {1}{2} \operatorname{tr} \left(\boldsymbol {A} \left(\boldsymbol {B} + \boldsymbol {B} ^ {\mathrm{T}}\right)\right), \quad \Rightarrow \quad \frac {\partial \operatorname{tr} (\boldsymbol {A B})}{\partial \boldsymbol {A}} = \boldsymbol {B} + \boldsymbol {B} ^ {\mathrm{T}}, \tag{A.26}
$$

因此导数也是对称矩阵。反之若 \(A\) 是反对称矩阵，则

$$
\operatorname{tr} (\boldsymbol {A B}) \equiv \frac {1}{2} \operatorname{tr} \left(\boldsymbol {A} \left(\boldsymbol {B} - \boldsymbol {B} ^ {\mathrm{T}}\right)\right), \quad \Rightarrow \quad \frac {\partial \operatorname{tr} (\boldsymbol {A B})}{\partial \boldsymbol {A}} = \boldsymbol {B} ^ {\mathrm{T}} - \boldsymbol {B}, \tag{A.27}
$$

也是反对称矩阵。

## A.3 \(\delta\)-函数作为泛函

给定一个函数 \(f(t)\)，便知道了其在某一点 \(t_{0}\) 的值 \(f(t_{0})\)。也就是说，输入一个函数，输出一个数。根据泛函的定义，这当然应该是一个泛函。于是，将函数在某一点的值视为这个函数自身的泛函，记作

$$
f \left(t _ {0}\right) \equiv \delta \left(t - t _ {0}\right) [ f ]. \tag{A.28}
$$

本来这个泛函并不需要什么积分，但是可以形式地定义所谓 \(\delta\)-函数（\(\delta\)-function），将其写成如 (1.3) 一样积分的形式：

$$
f \left(t _ {0}\right) = \int_ {t _ {1}} ^ {t _ {2}} \mathrm{d} t \delta \left(t - t _ {0}\right) f (t), \quad t _ {0} \in \left(t _ {1}, t _ {2}\right), \tag{A.29}
$$

这里明确起见写出了积分上下限。可见 \(\delta\)-函数其实不是普通的函数，而是泛函。因为有线性关系

$$
\delta \left(t - t _ {0}\right) [ a f + b g ] = a \delta \left(t - t _ {0}\right) [ f ] + b \delta \left(t - t _ {0}\right) [ g ], \tag{A.30}
$$

\(\delta\)-函数还是一种线性泛函（linear functional 或 linear form），也被称作“分布”。\(\delta\)-函数在变分法及微分方程求解中都有重要应用。例如，对 (A.29) 所定义的 \(\delta(t - t_0)[f]\) 变分得到

$$
\delta f \left(t _ {0}\right) = \int_ {t _ {1}} ^ {t _ {2}} \mathrm{d} x \delta \left[ \delta \left(t - t _ {0}\right) f (t) \right] = \int_ {t _ {1}} ^ {t _ {2}} \mathrm{d} t \delta \left(t - t _ {0}\right) \delta f (x),
$$

于是根据一阶泛函导数的定义 \(\frac{\delta f(t_0)}{\delta f(t)} = \delta (t - t_0)\)，即函数对自身的泛函导数是 \(\delta\)-函数。

\(\delta\)-函数的用处之一是表示低维对象在高维的密度分布。例如在3维空间，点粒子的质量密度可以表示为 \(\rho(x,y,z)=m\delta(x)\delta(y)\delta(z)\)，质量为 \(m\)、长 \(l\) 的细杆的质量密度可以表示为 \(\rho(x,y,z)=\frac{m}{l}\delta(x)\delta(y)\) (\(0\leq z\leq l\))。

高显

---

<!-- page 6 -->

## A.4 空间与流形

数学上，位形空间——系统全部可能位形的集合——对应的数学对象是光滑流形，广义坐标则是位形流形的参数化。流形一般不是线性空间，所以广义坐标 \(q^{a}\) 虽然带有指标 \(a\)，本身并不是矢量。但是广义速度 \(v^{a} \equiv \dot{q}^{a}\) 却是个矢量。这是因为广义坐标的微分 \(dq^{a}\)（从而其导数）定义在某点的邻域，确切的说，是流形在某点附近的“线性化”——即所谓切空间（tangent space），是个线性空间。广义速度则是位形流形上每一点的切空间中的矢量——即所谓切矢量（tangent vector）。以圆周上运动的粒子为例，粒子的位形空间就是 1 维圆周。如图 A.2(a) 所示，随着时间演化，粒子从圆周上一点 \(p\) 光滑地移动到另外一点 \(p'\)。所谓 \(p\) 点的速度，可以用沿着圆周的切线方向的箭头代表，长度代表速度的大小。位置相同，可以有不同的速度。于是，给定 \(p\) 点所有速度的集合——速度空间，就对应 \(p\) 点的切线，也就是这一点的“切空间”。

(a) 

(b) 

(c) 

图 A.2: 圆周上运动粒子的切空间与切丛。

这里我们已经意识到一个关键问题，即粒子的位形空间对应圆周，但是粒子的速度空间却对应这一点的切线。把很多个点的速度空间——即每一点的切线——都画出来，即如图A.2(b)所示。但是这样画并不好，因为切线可以无限延长，这些切线“看起来”就会交叉在一起。但是，这种“看起来”交叉的问题，仅仅是因为我们将圆周和切线画在同一张平面上。而圆周和每一点的切线、以及不同的切线互相之间本来就是不同的空间（几何对象），所以，将它们画在同一个平面上并无道理。为了让不同点的切线不互相干扰，可以把切线“竖起来”，如图A.2(c)所示。这时，圆周就像每一点长了一根“纤维”，每一根纤维就代表这一点的切线。这种几何结构形象地被称作纤维丛（fiber bundle）。具体到位形空间和每一点的速度空间（切空间）的结合——速度相空间，即被称为切丛（tangent bundle）。对于这个具体的例子，可以想象1维圆周上粒子的切丛（速度相空间）的形状就是无限长的圆柱面。

和广义速度关系紧密的另一概念是广义动量。广义速度  \( \dot{q}^{a} \)  和广义动量  \( p_{a} \)  的指标一上一下，一个是逆变矢量，一个是协变矢量。两者正好可以 “收缩” 得到  \( \dot{q}^{a}p_{a} \)，即一个数（标量）。这种关系即被形象地称为 “对偶”。因此，数学上即将广义动量称为对偶矢量，或者余切矢量（cotangent vector）。所有广义动量的集合即动量空间，也被称作余切空间（cotangent space）。广义坐标与广义动量所构成的相空间即所谓

---

<!-- page 7 -->

余切丛（cotangent bundle）是下面是这些概念的小结：

<table><tr><td>物理概念</td><td>数学对象</td><td>符号</td></tr><tr><td>位形</td><td>点</td><td>\(q^{a}\)</td></tr><tr><td>位形空间</td><td>光滑流形</td><td>\(\{q^{a}\}\)</td></tr><tr><td>广义速度</td><td>切矢量（逆变矢量）</td><td>\(v^{a} \equiv \dot{q}^{a}\)</td></tr><tr><td>速度空间</td><td>切空间</td><td>\(\{v^{a}\}\)</td></tr><tr><td>速度相空间</td><td>切丛</td><td>\(\{q^{a}, v^{a}\}\)</td></tr><tr><td>广义动量</td><td>余切矢量（协变矢量）</td><td>\(p_{a} = \frac{\partial L}{\partial \dot{q}^{a}} \equiv \frac{\partial L}{\partial v^{a}}\)</td></tr><tr><td>动量空间</td><td>余切空间</td><td>\(\{p_{a}\}\)</td></tr><tr><td>相空间</td><td>余切丛</td><td>\(\{q^{a}, p_{a}\}\)</td></tr></table>

分析力学有两大形式，拉格朗日力学和哈密顿力学。其中拉格朗日力学是描述位形空间中的演化。在位形空间中，一种重要的几何结构即度规 \(g_{ab}\)，为2阶对称的张量场。数学上将配备有度规的流形称为黎曼流形（Riemannian manifild），因此位形空间是黎曼流形。哈密顿力学描述系统在相空间中的演化。相空间也是一种流形，但是我们没有在相空间中定义度规。相反，相空间中最重要的几何结构是反对称的辛矩阵 \(\omega_{\alpha\beta}\)。数学上将反对称的张量场称为所谓“形式”（form），因此数学上也将 \(\omega_{\alpha\beta}\) 称作“辛形式”（symplectic form）。配备了辛形式的流形称为辛流形（symplectic manifold），因此，相空间是辛流形。对于一般的黎曼流形，度规是坐标的函数。只有对于欧氏空间、闵氏时空等特殊情形，才存在直角坐标使得度规具有 \(\delta_{ab}\) 或 \(\eta_{\mu\nu}\) 的简单形式。但是对于辛流形，数学上可以证明（Darboux 定理），总存在合适的坐标 \(\{\xi^{\alpha}\}\)，使得作为2阶反对称张量场的辛形式 \(\omega_{\alpha\beta}\) 具有(14.9)的标准、或者说“正则”形式，相应的坐标 \(\{\xi^{\alpha}\}\) 也自然被称作“正则坐标”。相关概念可以对比总结如下：

<table><tr><td></td><td>拉格朗日力学</td><td>哈密顿力学</td></tr><tr><td>物理空间</td><td>位形空间</td><td>相空间</td></tr><tr><td>数学对象</td><td>位形流形</td><td>位形流形的余切丛</td></tr><tr><td>流形类型</td><td>黎曼流形</td><td>辛流形</td></tr><tr><td>几何结构</td><td>度规（对称）</td><td>辛形式（反对称）</td></tr><tr><td>标准坐标</td><td>直角坐标</td><td>正则坐标</td></tr></table>

## A.5 角速度矩阵与联络

正如流形在每一点附近都可以用线性化的切空间近似，时空中每一点都存在“局部”的惯性系。在数学上，这意味着时空中每一点都可以建立正交归一基 \(e_a = \{e_0, e_1, e_2, \cdots\} \equiv \{e_0, e_i\}\)，其中 \(e_0 \equiv e_t\) 代表时间方向，\(e_i\) 代表空间方向。正交归一意味着 \(\langle e_a, e_a \rangle = \eta_{ab}\)，这里 \(\eta_{ab}\) 即洛伦兹度规。在微分几何中，这套正交归一基被

---

<!-- page 8 -->

形象地称为“标架”（vielbein）。时空每一点的基矢可能不同，基矢随时空点移动的变化率、即对时空坐标的协变导数（covariant derivative）定义为

$$
\nabla_ {\mu} \boldsymbol {e} _ {a} = \omega_ {a \mu} ^ {b} \boldsymbol {e} _ {b}, \tag{A.31}
$$

这里 \(\omega_{a\mu}^{b}\) 即所谓联络（connection），其作用正是将不同时空点的基“联系”起来。对比(11.64)，可见角速度与联络有异曲同工之妙。具体来说，空间基矢 \(e_i\) 的时间导数 \(\nabla_t\) 为

$$
\nabla_ {t} \boldsymbol {e} _ {i} = \omega^ {b} _ {i t} \boldsymbol {e} _ {b} = \omega^ {j} _ {i t} \boldsymbol {e} _ {j} + \omega^ {t} _ {i t} \boldsymbol {e} _ {t}. \tag{A.32}
$$

在非相对论极限下，时空发生绝对的分离，因此时空混合部分为零， \(\omega_{it}^{t}\rightarrow 0\) ，而纯空间部分 \(\omega_{it}^{j}\to \Omega_{i}^{j}\) ，正对应角速度矩阵。

角速度矩阵的很多性质，联络都有非常相似的对应。例如，联络和正交归一基的关系为 \(\omega_{b\mu}^{a}\equiv e_{\nu}^{a}\nabla_{\mu}e_{b}^{\nu}\)，这个式子可以与角速度矩阵与转动矩阵的关系（11.67）类比。此外，（11.70）中的第二项是所谓张量变换关系，但是由于第一项的存在，导致角速度矩阵其实不是基变换下的张量（这也是为什么称其为角速度矩阵而非角速度张量的原因）。同样联络也不是正交归一基变换、即局域洛伦兹变换下的张量。

## A.6 雅可比恒等式的代数意义

泊松括号 [●,●] 有两个方法，一个方法从这个意义上说明括号可以按语法一种二元乘法（binary operation）。熟悉的加法和乘法都是二元乘法，且对于乘法语法 \(a,b \in \mathbb{C}\) 的加法都是乘法语法（asocialive），即 \(a + (b + c) = (a + b) + c\) 和 \(a \cdot bc) = (a \cdot bc)\)。在二元乘法意义上，不称泊松括号视为一种乘法，例如写成

$$
f \times g \equiv [f, g] = -[g, f] = -g \times f.
$$

但是，这个乘法是不满足结合律的。例如，雅可比恒等式（14.31）用乘法符号即 \(f \times (g \times h) + g \times (h \times f) + h \times (f \times g) = 0\)，即意味着

$$
f \times (g \times h) = - g \times (h \times f) - h \times (f \times g) \neq (f \times g) \times h.
$$

泊松括号并不是唯一一种不满足结合律的二元运算。可以证明，3维矢量的叉乘 \( u \times v \) 、以及两个同阶方阵的对易子（commutator） \( [A, B] = AB - BA \) 同样满足雅可比恒等式，因此它们作为二元运算都不满足结合律。泊松括号、3维矢量的叉乘、矩阵对易子之间的这种相似性是因为它们都构成“李代数”（见第11.3节）。所谓李代数即定义了双线性“乘法”（二元运算）的线性空间，且这种乘法满足反对称性和雅可比恒等式。