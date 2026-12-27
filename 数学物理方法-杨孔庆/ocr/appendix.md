<!-- PDF p.402 -->

## 附录：分离变量法

## 一、三类场方程的分量 \(v(t,\pmb {r})\equiv T(t)u(\pmb {r})\)

## 二、空间方程在直角坐标中的变量分离

---

<!-- PDF p.403 -->

三、空间方程在球坐标系中的变量分离 \(u = R(r)\theta(9)\Phi(\varphi)\)

---

<!-- PDF p.404 -->

四、拉普拉斯方程在柱坐标系中的变量分离 \(u = R(\rho)\Phi (\varphi)Z(z)\)

## 五、各种本征函数族的正交性及模方

1. 直角坐标系中的本征函数 \(\left\{\cos \frac{n\pi}{l} x, \sin \frac{n\pi}{l} x\right\}\)

正交性

$$
\left. \begin{array}{l} \int_ {0} ^ {1} \sin \frac {n \pi}{l} x \cos \frac {k \pi}{l} x \mathrm{d} x = 0 \\ \int_ {0} ^ {1} \cos \frac {n \pi}{l} x \cos \frac {k \pi}{l} x \mathrm{d} x = 0 \end{array} \right\} n \neq k
$$

$$
\int_ {0} ^ {1} \cos \frac {n \pi}{l} x \cdot \sin \frac {k \pi}{l} x \mathrm{d} x = 0, \quad n = k \text {或} n \neq k,
$$

---

<!-- PDF p.405 -->

模方

$$
[ N n ] ^ {2} = \int_ {0} ^ {1} \left[ \cos \frac {n \pi}{l} x \right] ^ {2} \mathrm{d} x = \left\{ \begin{array}{l l} l, & n = 0 \\ \frac {l}{2}, & n \geqslant 1 \end{array} \right.
$$

$$
[ N n ] ^ {2} = - \int_ {0} ^ {1} \left[ \sin \frac {n \pi}{l} x \right] ^ {2} \mathrm{d} x = \frac {l}{2}, n \geqslant 1.
$$

2. 球坐标柱坐标系中 \(\Phi(\varphi)\) 的本征函数 \(\cos m\varphi, \sin m\varphi\)

正交性

$$
\left. \begin{array}{l} \int_ {0} ^ {2 \pi} \sin m \varphi \sin m \varphi \mathrm{d} \varphi = 0 \\ \int_ {0} ^ {2 \pi} \cos m \varphi \cos m \varphi \mathrm{d} \varphi = 0 \end{array} \right\} m \neq k
$$

\(\int_{0}^{2\pi}\cos m\varphi \sin m\varphi \mathrm{d}\varphi = 0,m = k\) 或 \(m\neq k\)

模方 \([Nm]^{2} = \int_{0}^{2\pi}[\cos m\varphi]^{2}\mathrm{d}\varphi = \left\{\begin{array}{ll}2\pi, & m = 0\\ \pi, & m \geqslant 1\end{array}\right.\)

$$
\left[ N m \right] ^ {2} = \int_ {0} ^ {2 \pi} \left[ \sin m \varphi \right] ^ {2} \mathrm{d} \varphi = \pi , m \geqslant 1.
$$

3. 球坐标中 \(\theta(\theta)\) 的本征函数 \(P_{1}^{m}(\cos \theta)\)

正交性 \(\int_{-1}^{1}\mathrm{P}_{l}^{m}(x)\mathrm{P}_{k}^{m}(x)dx = 0,l\neq k,x = \cos \theta\)

$$
\int_ {- 1} ^ {1} \mathrm{P} _ {l} (x) \mathrm{P} _ {l} (x) \mathrm{d} x = 0, l \neq k, m = 0,
$$

模方 \([N_l^m ]^2 = \int_{-1}^{1}\left[\mathrm{P}_l^m (x)\right]^2\mathrm{d}x = \frac{(l + m)!}{(l - m)!}\frac{2}{2l + 1}\)

$$
\left[ N _ {t} \right] ^ {2} = \int_ {- 1} ^ {1} \left[ P _ {t} (x) \right] ^ {2} \mathrm{d} x = \frac {2}{2 l + 1}.
$$

4. 柱坐标 \(R(\rho)\) 的本征函数 \(\operatorname{Im}(\omega\rho)\)

正交性 \(\int_0^b\mathrm{Im}(\omega_n\rho)\mathrm{Im}(\omega_k\rho)\rho \mathrm{d}\rho = 0,n\neq k\)

模方 \(\left[N_{m}^{n}\right]^{2} = \int \left[\mathrm{J}_{m}(\omega_{n}\rho)\right]^{2}\rho \mathrm{d}\rho = \frac{b^{2}}{2}\left[\mathrm{J}^{\prime}\omega_{n}\rho\right]^{2} + \frac{b^{2}}{2}\left(1 - \frac{m^{2}}{\left(\omega_{n}b\right)^{2}}\right)\left[\mathrm{J}_{m}(\omega_{n}b)\right]^{2}\)

5. 球坐标系中 \(R(r)\) 的本征函数 \(j_{1}(K_{n})\)

正交性 \(\int_0^b j_l(K_n r)j_l(K_m r)r^2\mathrm{d}r = 0,n\neq m\)

模方 \(\left[N_l^m\right]^2 = \int_0^b \left[j_l(K_m r)\right]^2 r^2 \mathrm{d}r = \frac{\pi}{2K_m} \int_0^b \left[j_{l + \frac{1}{2}}(K_m r)\right]^2 r \mathrm{d}r\)

## 六、分离变量法运用的条件

1. 方程中不出现交叉导数，如 \(u_{ii}, u_{xx}\) 之类，因而波动方程 \(u_{ii} = a^2 \nabla^2 u\)，扩散

---

<!-- PDF p.406 -->

方程 \(u_{t} = a^{2} \nabla^{2} u\)，稳定场方程 \(\nabla^{2} u = 0\)，Schrödinger 方程 \(i \frac{h}{2\pi} \frac{\partial \varphi}{\partial t} = \left[ -\frac{\left(\frac{h}{2\pi}\right)}{2m} \nabla^{2} + V(r) \right] \varphi\)，Helmhotz \(\nabla^{2} u + k^{2} u = 0\).

均可以在直角坐标、球坐标、柱坐标中分离变量

2. 边界条件也能分离变量，这就要求问题的边界面与一个或几个坐标面相合。

## 七、分离变量法的解的特点

1. 在有界空间，本征值取分立值，本征函数构成分立谱，通解是本征函数的线性叠加.

2. 在无界空间，本征值取连续值，本征函数构成连续谱，通解是本征函数的积分.
