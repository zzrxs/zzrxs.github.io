---
title: Root-finding of Nonlinear Equations
date: 2026-12-02 15:56:07
updated: 2026-12-02
math: true
categories:
  - Numerical Analysis
tags:
  - Numerical Analysis
  - Root-finding of Equations
  - Bisection Method
  - Fixed-Point Iteration
  - Newton’s Method
  - Secant Method
  - Müller’s Method
description: Numerical Analysis Course Notes (5-Root-finding for nonlinear equations:the bisection method, fixed-point iteration, Aitken acceleration, Newton’s method, the secant method and Müller’s method, with derivations of their convergence conditions and error estimates.)
---

给定函数 $f(x)$，本章讨论怎样数值求解非线性方程

$$
f(x)=0.
$$

我们不仅要得到一个近似数，还要回答三个更重要的问题：算法是否一定收敛、收敛速度有多快，以及当前近似值离真根还有多远。

<!-- more -->

## 1. 方程求根的基本概念

### 1.1 根、零点与有根区间

若 $f(x^*)=0$，则称 $x^*$ 是方程 $f(x)=0$ 的**根**，也称为函数 $f$ 的**零点**。

若 $f\in C[a,b]$ 且 $f(a)f(b)<0$，那么由介值定理，至少存在一个 $x^*\in(a,b)$ 使 $f(x^*)=0$。这时称 $[a,b]$ 为一个**有根区间**。

这里有两点必须注意：

1. 端点异号只能保证“至少有一个根”，不能保证根唯一；
2. 连续性不可缺少。若函数在区间内有间断点，端点异号也可能只是跨过了一个竖直渐近线，例如 $f(x)=1/x$ 在 $[-1,1]$ 上端点异号，但区间内没有零点。

### 1.2 单根与重根

若 $f(x^*)=0$ 且 $f'(x^*)\ne0$，则称 $x^*$ 为**单根**。

若存在整数 $m\ge2$，使

$$
f(x^*)=f'(x^*)=\cdots=f^{(m-1)}(x^*)=0,
\qquad f^{(m)}(x^*)\ne0,
$$

则称 $x^*$ 为 $m$ 重根。等价地，局部可以写成

$$
f(x)=(x-x^*)^m g(x),\qquad g(x^*)\ne0.
$$

偶数重根两侧的函数值通常不变号，所以仅靠异号区间会漏掉偶数重根。例如 $f(x)=(x-1)^2$ 在根 $x=1$ 两侧均非负。

### 1.3 方法的发展脉络

方程求根有很长的发展历史：古巴比伦泥板已记录平方根和立方根计算；《九章算术》系统记载开方术与方程术；花拉子米整理了一、二次方程的代数解法；南宋秦九韶的正负开方术能逐步求高次多项式的正根；文艺复兴时期出现三、四次方程的根式解；近代 Newton、Raphson 与 Simpson 推进了切线迭代；现代又发展出 Muller 法、Brent 法等插值与混合算法。

## 2. 二分法

二分法的核心思想是：始终保留一个有根区间，并反复把区间长度减半。

### 2.1 算法过程

假设 $f\in C[a_0,b_0]$，且 $f(a_0)f(b_0)<0$。第 $k$ 次二分时，令

$$
x_k=a_k+\frac{b_k-a_k}{2}.
$$

为了避免在浮点数范围很大时计算 $(a_k+b_k)/2$ 发生溢出，程序中更推荐上面的写法。

- 若 $f(x_k)=0$，则已找到精确根；
- 若 $f(a_k)f(x_k)<0$，保留 $[a_k,x_k]$；
- 否则保留 $[x_k,b_k]$。

于是得到新的有根区间 $[a_{k+1},b_{k+1}]$，并始终保持 $f(a_k)f(b_k)<0$。

### 2.2 收敛性与误差上界

每次二分后区间长度减半，因此经过 $k$ 次二分后

$$
b_k-a_k=\frac{b_0-a_0}{2^k}.
$$

取中点 $x_k=(a_k+b_k)/2$ 作为根的近似。由于真根 $x^*$ 位于 $[a_k,b_k]$ 内，根到中点的最大距离不超过半个区间长度：

$$
\boxed{|x_k-x^*|\le\frac{b_k-a_k}{2}
=\frac{b_0-a_0}{2^{k+1}}}.
$$

右端随 $k\to\infty$ 趋于 0，所以二分法必然收敛。这是一个不依赖真根的**先验误差上界**。

若要求 $|x_k-x^*|\le\varepsilon$，只需

$$
\frac{b_0-a_0}{2^{k+1}}\le\varepsilon.
$$

因此理论上至多需要

$$
\boxed{N=\max\left\{0,
\left\lceil\log_2\frac{b_0-a_0}{2\varepsilon}\right\rceil
\right\}}
$$

次二分。

### 2.3 常用停止准则

设当前近似为 $x_k$，常见判据有：

1. 绝对步长判据 $|x_k-x_{k-1}|<\varepsilon$；
2. 相对步长判据

   $$
   \frac{|x_k-x_{k-1}|}{\max\{1,|x_k|\}}<\varepsilon_r;
   $$

3. 残差判据 $|f(x_k)|<\varepsilon_f$；
4. 对二分法最可靠的区间判据 $(b_k-a_k)/2<\varepsilon$。

仅凭残差很小并不总能说明根误差很小。若在相关区间内有 $|f'(x)|\ge m>0$，由中值定理才可推出

$$
|x_k-x^*|\le\frac{|f(x_k)|}{m}.
$$

当导数很小、曲线非常平缓时，残差虽小，根误差仍可能很大，这就是“假收敛”。

### 2.4 较稳健的实现

```python
def bisection(f, a, b, tol=1e-12, max_iter=1000):
    fa, fb = f(a), f(b)
    if fa == 0:
        return a
    if fb == 0:
        return b
    if fa * fb > 0:
        raise ValueError("区间端点必须异号")

    for _ in range(max_iter):
        c = a + (b - a) / 2
        if c == a or c == b:  # 浮点精度已无法生成新中点
            return c

        fc = f(c)
        if fc == 0 or (b - a) / 2 <= tol:
            return c

        if fa * fc < 0:
            b, fb = c, fc
        else:
            a, fa = c, fc

    raise RuntimeError("达到最大迭代次数仍未收敛")
```

这个实现缓存了端点函数值，并使用区间宽度作为可靠的误差控制。

### 2.5 二分法的局限

- 偶数重根不一定引起符号变化；
- 函数不连续时，端点异号不保证存在零点；
- 误差上界每次只缩小为原来的 $1/2$，属于线性收敛；
- 当函数求值非常昂贵时，线性收敛的代价可能较高。

## 3. 不动点迭代法

### 3.1 从求根转化为不动点

把 $f(x)=0$ 等价改写为

$$
x=\varphi(x).
$$

满足 $x^*=\varphi(x^*)$ 的点称为 $\varphi$ 的**不动点**。从初值 $x_0$ 出发构造

$$
\boxed{x_k=\varphi(x_{k-1}),\qquad k=1,2,\ldots}
$$

若 $\{x_k\}$ 收敛到 $x^*$，且 $\varphi$ 连续，则

$$
x^*=\lim_{k\to\infty}x_k
=\lim_{k\to\infty}\varphi(x_{k-1})
=\varphi(x^*).
$$

所以极限就是原方程的根。同一方程可以有很多种不动点形式，但并非每一种都收敛。

### 3.2 例：$x^3-x-1=0$ 的两种迭代

方程在 $x_0=1.5$ 附近有一实根，约为 $1.324717957$。

第一种改写：

$$
x=x^3-1,
\qquad x_k=x_{k-1}^3-1.
$$

从 $x_0=1.5$ 出发：

$$
x_1=2.375,\qquad x_2\approx12.396,\qquad
x_3\approx1904.003,
$$

数列迅速发散。此时 $\varphi'(x)=3x^2$，在根附近绝对值远大于 1，误差被放大。

第二种改写：

$$
x=\sqrt[3]{x+1},
\qquad x_k=\sqrt[3]{x_{k-1}+1}.
$$

从同一初值出发：

$$
1.5\to1.357\to1.331\to1.326\to1.325\to\cdots,
$$

迭代收敛。这次

$$
\varphi'(x)=\frac1{3(x+1)^{2/3}},
$$

在根附近满足 $|\varphi'(x)|<1$，误差被压缩。

### 3.3 压缩映射定理

**定理（充分条件）**：若 $\varphi$ 满足

1. 自映射条件：$\varphi:[a,b]\to[a,b]$；
2. 压缩条件：存在 $0<L<1$，使任意 $x\in[a,b]$ 都有 $|\varphi'(x)|\le L<1$，

则 $x=\varphi(x)$ 在 $[a,b]$ 内有唯一不动点 $x^*$，并且对任意 $x_0\in[a,b]$，迭代都收敛到 $x^*$。

#### 收敛性证明

由于 $x^*=\varphi(x^*)$，由 Lagrange 中值定理，存在位于 $x_{k-1}$ 和 $x^*$ 之间的 $\xi_k$，使

$$
x_k-x^*=\varphi'(\xi_k)(x_{k-1}-x^*).
$$

所以

$$
|x_k-x^*|\le L|x_{k-1}-x^*|
\le\cdots\le L^k|x_0-x^*|\to0.
$$

自映射条件保证所有迭代点始终留在可使用 $|\varphi'|\le L$ 的区间内。

若存在两个不动点 $x^*,y^*$，则

$$
|x^*-y^*|=|\varphi(x^*)-\varphi(y^*)|
\le L|x^*-y^*|.
$$

由于 $L<1$，只能有 $x^*=y^*$，所以不动点唯一。

### 3.4 先验误差估计

先有

$$
|x_{k+1}-x_k|
=|\varphi(x_k)-\varphi(x_{k-1})|
\le L^k|x_1-x_0|.
$$

对任意正整数 $p$，

$$
\begin{aligned}
|x_{k+p}-x_k|
&\le\sum_{j=0}^{p-1}|x_{k+j+1}-x_{k+j}|\\
&\le(L^k+L^{k+1}+\cdots+L^{k+p-1})|x_1-x_0|\\
&=L^k\frac{1-L^p}{1-L}|x_1-x_0|.
\end{aligned}
$$

令 $p\to\infty$，得到

$$
\boxed{|x_k-x^*|\le\frac{L^k}{1-L}|x_1-x_0|}.
$$

### 3.5 后验误差估计

从当前步长出发，同理可得

$$
\boxed{|x_k-x^*|\le\frac{L}{1-L}|x_k-x_{k-1}|}.
$$

等价地，若已计算出 $x_{k+1}$，则

$$
\boxed{|x_k-x^*|\le\frac1{1-L}|x_{k+1}-x_k|}.
$$

它可用于决定迭代何时终止。

### 3.6 局部收敛性

若存在根 $x^*$ 的邻域 $R=\{x:|x-x^*|\le\delta\}$，使任意 $x_0\in R$ 产生的迭代都收敛到 $x^*$，则称迭代在 $x^*$ 附近**局部收敛**。

若 $x^*=\varphi(x^*)$，$\varphi'$ 在 $x^*$ 邻域连续，且 $|\varphi'(x^*)|<1$，则迭代在某个邻域局部收敛。因为可选取足够小的 $R$ 和 $L<1$，使 $|\varphi'(x)|\le L$。于是

$$
|\varphi(x)-x^*|
=|\varphi(x)-\varphi(x^*)|
\le L|x-x^*|<\delta,
$$

所以 $\varphi(R)\subset R$，再应用压缩映射定理即可。

## 4. 不动点迭代例题：$x=e^{-x}$

求 $x=e^{-x}$ 在 $x_0=0.5$ 附近的根，要求绝对误差不超过 $10^{-5}$。

### 4.1 确定收敛区间

取 $\varphi(x)=e^{-x}$。在 $x=0.5$ 附近以 $0.1$ 为步长搜索：

$$
0.5<e^{-0.5}\approx0.60653,
\qquad 0.61>e^{-0.61}\approx0.54335.
$$

所以根位于 $(0.5,0.61)$，而且

$$
\varphi([0.5,0.61])=[e^{-0.61},e^{-0.5}]
\approx[0.54335,0.60653]\subset[0.5,0.61].
$$

此外

$$
|\varphi'(x)|=e^{-x}\le e^{-0.5}<0.61=:L<1.
$$

为什么不用更窄的 $[0.5,0.6]$？因为 $\varphi(0.5)=e^{-0.5}\approx0.60653>0.6$，故它不满足自映射条件。

### 4.2 迭代过程与误差验证

使用 $x_k=e^{-x_{k-1}}$，前几步为

$$
\begin{aligned}
x_0&=0.5,&x_1&=0.60653066,&x_2&=0.54523921,\\
x_3&=0.57970310,&x_4&=0.56006463,&x_5&=0.57117215.
\end{aligned}
$$

迭代值在根两侧交替逼近。课件继续计算得到

$$
x_{18}=0.56714076,quad x_{19}=0.56714473,quad
x_{20}=0.56714247.
$$

用后验估计验证 $x_{19}$：

$$
|x^*-x_{19}|
\le\frac1{1-L}|x_{20}-x_{19}|
\approx5.79\times10^{-6}<10^{-5}.
$$

因此 $x_{19}$ 已满足精度要求。真实根约为

$$
x^*\approx0.5671432904.
$$

## 5. 松弛迭代与逆函数求值

若希望计算 $t=f^{-1}(x)$，等价于求解 $f(t)-x=0$。引入非零松弛系数 $\lambda$，构造

$$
\varphi(t)=t-\lambda[f(t)-x],
$$

并迭代

$$
t_k=t_{k-1}-\lambda[f(t_{k-1})-x].
$$

不动点满足 $f(t^*)=x$。局部导数为

$$
\varphi'(t^*)=1-\lambda f'(t^*),
$$

因此应选 $\lambda$ 使 $|1-\lambda f'(t^*)|<1$。合适的松弛系数可提高收敛速度，选择不当则可能导致发散。

## 6. 已知收缩因子时的迭代加速

假设 $x_1=\varphi(x_0)$，且根附近 $\varphi'(x)\approx Q$。由中值定理

$$
x_1-x^*\approx Q(x_0-x^*).
$$

整理得到

$$
\boxed{x^*\approx\frac{x_1-Qx_0}{1-Q}
=x_1+\frac{Q}{1-Q}(x_1-x_0)}.
$$

据此构造

$$
\begin{cases}
\bar x_k=\varphi(x_{k-1}),\\[1mm]
x_k=\bar x_k+\dfrac{Q}{1-Q}(\bar x_k-x_{k-1}).
\end{cases}
$$

### 6.1 例：加速求解 $x=e^{-x}$

在 $[0.5,0.61]$ 上可粗略取 $Q\approx-0.61$。从 $x_0=0.5$ 出发得到

$$
x_1=0.56616811,\qquad
x_2=0.56711750,\qquad
x_3=0.56714261.
$$

此时

$$
f(x_3)=x_3-e^{-x_3}\approx-1.07\times10^{-6}.
$$

由于 $f'(x)=1+e^{-x}>1$，中值定理给出 $|x_3-x^*|<|f(x_3)|<10^{-5}$，故 3 步即可满足要求。缺点是实际中难以预先准确估计 $Q$。

## 7. Aitken $\Delta^2$ 加速

Aitken 方法用连续三次迭代值自动消去未知的线性误差比 $Q$。

### 7.1 公式推导

从 $x_{k-1}$ 出发作两次普通校正：

$$
\bar x_k=\varphi(x_{k-1}),
\qquad \widetilde x_k=\varphi(\bar x_k).
$$

假设误差近似按固定比例缩小：

$$
\bar x_k-x^*\approx Q(x_{k-1}-x^*),
\qquad
\widetilde x_k-x^*\approx Q(\bar x_k-x^*).
$$

消去 $Q$：

$$
(\bar x_k-x^*)^2
\approx(x_{k-1}-x^*)(\widetilde x_k-x^*).
$$

解出 $x^*$ 并整理：

$$
\boxed{x_k=\widetilde x_k-
\frac{(\widetilde x_k-\bar x_k)^2}
{x_{k-1}-2\bar x_k+\widetilde x_k}}.
$$

分母过小时会放大舍入误差，程序中必须检测。

### 7.2 例：Aitken 加速求解 $x=e^{-x}$

令 $\bar x_k=e^{-x_{k-1}}$、$\widetilde x_k=e^{-\bar x_k}$。从 $x_0=0.5$ 出发：

$$
x_1=0.5676239,\qquad x_2=0.5671433.
$$

此时

$$
x_2-e^{-x_2}\approx2\times10^{-8}.
$$

又因 $f'(x)>1$，根误差小于残差，所以两步即可满足 $10^{-5}$ 的要求。

### 7.3 Aitken 能否挽救发散迭代

Aitken 的推导依赖 $e_{k+1}\approx Qe_k$。当序列只是线性发散且 $Q\ne1$ 时，它有时也能消去主要误差项；但不能保证把任意发散迭代变为收敛迭代。

对于 $x_k=x_{k-1}^3-1$，误差没有稳定的线性比例，迭代值会快速爆炸，Aitken 也会数值不稳定，因此不适用。

## 8. Newton 法

Newton 法又称切线法。它利用当前点的函数值和导数，用切线的零点作为新的近似根。

### 8.1 由 Taylor 展开推导 Newton 公式

设当前近似为 $x_k$。在 $x_k$ 处作一阶 Taylor 展开：

$$
f(x)=f(x_k)+f'(x_k)(x-x_k)
+\frac{f''(\xi)}{2}(x-x_k)^2.
$$

若 $x_k$ 已靠近根，忽略二阶余项，并令线性近似为零：

$$
f(x_k)+f'(x_k)(x-x_k)=0.
$$

解得

$$
x=x_k-\frac{f(x_k)}{f'(x_k)}.
$$

于是 Newton 迭代公式为

$$
\boxed{
x_{k+1}=x_k-\frac{f(x_k)}{f'(x_k)},
\qquad k=0,1,2,\ldots
}.
$$

几何上，在 $(x_k,f(x_k))$ 处作曲线 $y=f(x)$ 的切线

$$
y=f(x_k)+f'(x_k)(x-x_k),
$$

其与 $x$ 轴的交点正是 $x_{k+1}$。

### 8.2 从加速迭代理解 Newton 法

对方程 $f(x)=0$，先构造简单的不动点形式

$$
\widehat\varphi(x)=x+f(x).
$$

上一节的加速公式可写成

$$
x_k=x_{k-1}+\frac{1}{1-Q}f(x_{k-1}).
$$

而

$$
Q\approx\widehat\varphi'(x)=1+f'(x),
$$

所以 $1-Q\approx-f'(x)$。代入便得到

$$
x_k=x_{k-1}-\frac{f(x_{k-1})}{f'(x_{k-1})}.
$$

因此 Newton 法也可看成对简单迭代进行局部线性加速的结果。

### 8.3 算法与停止条件

1. 选择初值 $x_0$；
2. 计算 $f(x_k)$ 和 $f'(x_k)$；
3. 若 $f'(x_k)$ 为零或过小，算法不能安全前进；
4. 计算 $x_{k+1}=x_k-f(x_k)/f'(x_k)$；
5. 检查绝对步长、相对步长和残差；否则继续迭代。

实际中应同时设置最大迭代次数，防止震荡或发散时陷入无限循环。

```python
def newton(f, df, x, tol=1e-12, max_iter=50):
    for _ in range(max_iter):
        fx, dfx = f(x), df(x)
        if abs(dfx) <= 1e-15 * max(1.0, abs(fx)):
            raise ZeroDivisionError("导数为零或过小")

        x_new = x - fx / dfx
        if abs(x_new - x) <= tol * max(1.0, abs(x_new)):
            return x_new
        x = x_new

    raise RuntimeError("Newton 法未在指定步数内收敛")
```

## 9. Newton 法例题

### 9.1 求解 $x=e^{-x}$

将方程写成

$$
f(x)=x-e^{-x}=0,
\qquad f'(x)=1+e^{-x}.
$$

Newton 公式为

$$
\begin{aligned}
x_k
&=x_{k-1}-\frac{x_{k-1}-e^{-x_{k-1}}}
{1+e^{-x_{k-1}}}.
\end{aligned}
$$

从 $x_0=0.5$ 出发：

$$
x_1=0.5663110,\qquad
x_2=0.5671432,\qquad
x_3=0.5671433.
$$

此时残差约为

$$
|x_3-e^{-x_3}|\approx2\times10^{-8}.
$$

因为 $f'(x)=1+e^{-x}>1$，由中值定理

$$
|x_3-x^*|
=\frac{|f(x_3)-f(x^*)|}{|f'(\xi)|}
<|f(x_3)|<10^{-5}.
$$

所以 3 次迭代已满足要求。

### 9.2 计算 $\sqrt2$

把问题转化为

$$
f(x)=x^2-2=0,
\qquad f'(x)=2x.
$$

Newton 公式为

$$
\begin{aligned}
x_k
&=x_{k-1}-\frac{x_{k-1}^2-2}{2x_{k-1}}\\
&=\frac12\left(x_{k-1}+\frac2{x_{k-1}}\right).
\end{aligned}
$$

这正是古典的 Babylonian 开方法。从 $x_0=1$ 出发：

$$
1
\to1.5
\to1.4166666667
\to1.4142156863
\to1.4142135624.
$$

最后

$$
x_4^2-2\approx4.51\times10^{-12}<10^{-6}.
$$

在区间 $[1,2]$ 上有 $f'(x)=2x>1$，故根误差小于残差，$x_4$ 已满足精度要求。

### 9.3 计算器例子

对

$$
f(x)=x^5+x-1,
\qquad f'(x)=5x^4+1,
$$

Newton 公式为

$$
x_{k+1}=x_k-\frac{x_k^5+x_k-1}{5x_k^4+1}.
$$

从 $x_0=0.5$ 出发，课件中的计算器依次得到

$$
0.857142857143,\quad
0.770682194734,\quad
0.755282953106,\quad
0.754877935492,\quad
0.754877666247.
$$

最后的残差约为

$$
(0.754877666247)^5+0.754877666247-1
\approx8.06\times10^{-13}.
$$

这个例子直观展示了 Newton 法在单根附近的快速收敛。

## 10. 迭代的收敛阶

### 10.1 定义

设 $x_k\to x^*$，误差为

$$
e_k=x_k-x^*.
$$

若存在 $p\ge1$ 和非零常数 $C$，使

$$
\boxed{
\lim_{k\to\infty}
\frac{|e_{k+1}|}{|e_k|^p}=C
},
$$

则称迭代具有 **$p$ 阶收敛性**。

- $p=1$ 且 $0<C<1$：线性收敛；
- $1<p<2$：超线性收敛；
- $p=2$：平方收敛；
- $p=3$：三阶收敛。

二分法的误差上界每次乘 $1/2$，属于线性收敛。

### 10.2 由迭代函数导数判断收敛阶

设

$$
x_{k+1}=\varphi(x_k),\qquad x^*=\varphi(x^*).
$$

若 $\varphi$ 在根附近具有 $p$ 阶连续导数，并满足

$$
\varphi'(x^*)=\varphi''(x^*)=\cdots
=\varphi^{(p-1)}(x^*)=0,
\qquad
\varphi^{(p)}(x^*)\ne0,
$$

则迭代在根附近为 $p$ 阶收敛。

证明：在 $x^*$ 处作 Taylor 展开，存在 $\xi_k$ 位于 $x_k$ 和 $x^*$ 之间，使

$$
\varphi(x_k)
=\varphi(x^*)
+\frac{\varphi^{(p)}(\xi_k)}{p!}(x_k-x^*)^p.
$$

利用 $\varphi(x_k)=x_{k+1}$、$\varphi(x^*)=x^*$，得到

$$
e_{k+1}=\frac{\varphi^{(p)}(\xi_k)}{p!}e_k^p.
$$

令 $k\to\infty$：

$$
\lim_{k\to\infty}\frac{e_{k+1}}{e_k^p}
=\frac{\varphi^{(p)}(x^*)}{p!}\ne0.
$$

### 10.3 Newton 法为什么平方收敛

Newton 迭代函数为

$$
\varphi(x)=x-\frac{f(x)}{f'(x)}.
$$

求导：

$$
\begin{aligned}
\varphi'(x)
&=1-\frac{[f'(x)]^2-f(x)f''(x)}{[f'(x)]^2}\\
&=\frac{f(x)f''(x)}{[f'(x)]^2}.
\end{aligned}
$$

若 $x^*$ 是单根，则 $f(x^*)=0$、$f'(x^*)\ne0$，所以

$$
\varphi'(x^*)=0.
$$

因此 Newton 法在单根附近至少二阶收敛。进一步可由 Taylor 展开得到精确的主误差关系：

$$
\boxed{
e_{k+1}
=\frac{f''(x^*)}{2f'(x^*)}e_k^2+O(e_k^3)
}.
$$

若 $f''(x^*)\ne0$，通常恰好是平方收敛。平方收敛意味着进入渐近收敛区后，每迭代一次，有效数字位数大致翻倍。

## 11. Newton 法的局限与改进

### 11.1 可能失败的情形

Newton 法对函数性质和初值敏感，以下情况可能导致失败：

1. $f'(x_k)=0$ 或非常小，Newton 步会变得极大；
2. 初值离目标根较远，切线交点可能跳到别的吸引域、发生震荡、进入周期或发散；
3. 函数在根附近不够光滑，Taylor 余项无法有效控制；
4. 根为重根时，标准 Newton 法会退化为线性收敛。

### 11.2 重根时的误差退化

若 $x^*$ 是 $m$ 重根，写成

$$
f(x)=(x-x^*)^m g(x),\qquad g(x^*)\ne0.
$$

则

$$
f'(x)=m(x-x^*)^{m-1}g(x)
+(x-x^*)^m g'(x).
$$

令 $e_k=x_k-x^*$。Newton 步满足

$$
\frac{f(x_k)}{f'(x_k)}
=\frac{e_k g(x_k)}{m g(x_k)+e_k g'(x_k)}
=\frac1m e_k+O(e_k^2).
$$

所以

$$
\boxed{
e_{k+1}=\left(1-\frac1m\right)e_k+O(e_k^2)
}.
$$

这说明标准 Newton 法在重根处只剩线性收敛。

若重数 $m$ 已知，可用修正 Newton 法

$$
\boxed{x_{k+1}=x_k-m\frac{f(x_k)}{f'(x_k)}}
$$

恢复平方收敛。若重数未知，可对 $u(x)=f(x)/f'(x)$ 使用 Newton 法，得到

$$
\boxed{
x_{k+1}=x_k-
\frac{f(x_k)f'(x_k)}{[f'(x_k)]^2-f(x_k)f''(x_k)}
}.
$$

### 11.3 Newton 下山法（阻尼 Newton 法）

标准 Newton 候选点为

$$
\bar x_{k+1}=x_k-\frac{f(x_k)}{f'(x_k)}.
$$

为了防止一步走得太远，引入下山因子 $\lambda\in(0,1]$：

$$
\boxed{
x_{k+1}=\lambda\bar x_{k+1}+(1-\lambda)x_k
=x_k-\lambda\frac{f(x_k)}{f'(x_k)}
}.
$$

从 $\lambda=1$ 开始尝试；若

$$
|f(x_{k+1})|\ge|f(x_k)|,
$$

就逐次缩小 $\lambda$，例如令 $\lambda\leftarrow\lambda/2$，直到残差下降。这样利用下山策略增强全局稳定性，进入根附近后再恢复完整 Newton 步以保留快速收敛。

## 12. 弦截法（割线法）

Newton 法需要计算导数。若导数难求，可以用最近两个点的差商代替 $f'(x_k)$：

$$
f'(x_k)\approx
\frac{f(x_k)-f(x_{k-1})}{x_k-x_{k-1}}
=f[x_{k-1},x_k].
$$

代入 Newton 公式，得到弦截法：

$$
\boxed{
x_{k+1}
=x_k-
\frac{f(x_k)(x_k-x_{k-1})}
{f(x_k)-f(x_{k-1})}
=x_k-\frac{f(x_k)}{f[x_{k-1},x_k]}
}.
$$

### 12.1 从线性插值推导

用 $(x_{k-1},f(x_{k-1}))$ 和 $(x_k,f(x_k))$ 作一次插值：

$$
p_1(x)=f(x_k)+f[x_{k-1},x_k](x-x_k).
$$

令 $p_1(x)=0$，其零点就是上面的 $x_{k+1}$。几何上，它是两点连成的弦与 $x$ 轴的交点。

### 12.2 算法步骤与稳定性

1. 给出两个初值 $x_0,x_1$ 并计算函数值；
2. 用弦截公式计算 $x_2$；
3. 丢弃更旧的点，用 $x_1,x_2$ 继续；
4. 用步长、相对步长或残差判断是否终止。

若 $f(x_k)-f(x_{k-1})$ 很小，割线斜率接近零，下一步可能非常大。因此程序中要检测分母，并设置最大迭代次数。

```python
def secant(f, x0, x1, tol=1e-12, max_iter=100):
    f0, f1 = f(x0), f(x1)
    for _ in range(max_iter):
        denominator = f1 - f0
        if abs(denominator) <= 1e-15 * max(1.0, abs(f0), abs(f1)):
            raise ZeroDivisionError("割线斜率过小")

        x2 = x1 - f1 * (x1 - x0) / denominator
        if abs(x2 - x1) <= tol * max(1.0, abs(x2)):
            return x2

        x0, x1 = x1, x2
        f0, f1 = f1, f(x1)

    raise RuntimeError("弦截法未在指定步数内收敛")
```

### 12.3 收敛阶

对足够光滑的函数和单根，可以推导出渐近误差关系

$$
e_{k+1}\approx C e_ke_{k-1}.
$$

若假设方法为 $p$ 阶，即 $|e_k|\approx A|e_{k-1}|^p$，则一方面

$$
|e_{k+1}|\approx A|e_k|^p,
$$

另一方面

$$
|e_{k+1}|\approx |C|,|e_k|,|e_{k-1}|
\approx \widetilde C |e_{k-1}|^{p+1}.
$$

比较幂次得

$$
p^2=p+1.
$$

取大于 1 的根：

$$
\boxed{p=\frac{1+\sqrt5}{2}\approx1.618}.
$$

所以弦截法比线性收敛快，但比 Newton 法的平方收敛慢。它每步只需一次新的函数求值，且不需要导数，实际效率常常很有竞争力。

## 13. 抛物线法（Muller 法）

弦截法用两个点作一次插值；Muller 法使用三个点作二次插值，再以抛物线靠近当前点的零点作为下一次近似。

### 13.1 二次插值多项式

使用三个点 $x_{k-2},x_{k-1},x_k$，Newton 形式的二次插值多项式为

$$
\begin{aligned}
p_2(x)
=&\ f(x_k)+f[x_{k-1},x_k](x-x_k)\\
&+f[x_{k-2},x_{k-1},x_k]
(x-x_{k-1})(x-x_k).
\end{aligned}
$$

令

$$
a=f[x_{k-2},x_{k-1},x_k],
$$

$$
b=f[x_{k-1},x_k]+a(x_k-x_{k-1}),
$$

并令 $h=x-x_k$。因为

$$
x-x_{k-1}=h+x_k-x_{k-1},
$$

所以

$$
p_2(x_k+h)=f(x_k)+bh+ah^2.
$$

### 13.2 求抛物线的零点

令 $p_2(x_k+h)=0$，由求根公式

$$
h=\frac{-b\pm\sqrt{b^2-4af(x_k)}}{2a}.
$$

为避免两个相近数相减造成有效数字损失，把公式有理化：

$$
h=-\frac{2f(x_k)}
{b\pm\sqrt{b^2-4af(x_k)}}.
$$

选择使分母绝对值较大的符号，即

$$
d=
\begin{cases}
b+\sqrt{b^2-4af(x_k)},&
|b+\sqrt{\cdot}|\ge|b-\sqrt{\cdot}|,\\
b-\sqrt{b^2-4af(x_k)},&\text{否则},
\end{cases}
$$

再令

$$
\boxed{x_{k+1}=x_k-\frac{2f(x_k)}{d}}.
$$

这与“选择两个零点中更接近 $x_k$ 的一个”相对应。

课件把 $b$ 记作 $\omega$，因此公式也写成

$$
\boxed{
x_{k+1}=x_k-
\frac{2f(x_k)}
{\omega\pm\sqrt{\omega^2-4f(x_k)f[x_{k-2},x_{k-1},x_k]}}
},
$$

其中

$$
\omega=f[x_{k-1},x_k]
+f[x_{k-2},x_{k-1},x_k](x_k-x_{k-1}).
$$

与 Newton 法和弦截法不同，判别式可能为负。若允许复数运算，Muller 法可从实初值继续进入复平面，因此也能寻找复根。

### 13.3 收敛阶

在单根附近，若 $f$ 足够光滑，Muller 法具有超线性收敛性。其收敛阶是方程

$$
p^3=p^2+p+1
$$

的大于 1 的实根：

$$
\boxed{p\approx1.839286755}.
$$

课件将其近似记为 $1.84$。它比弦截法快，但通常仍慢于 Newton 法；优点是不需要导数，并且可以自然处理复根。

## 14. 各方法的对比

| 方法 | 初始信息 | 是否需要导数 | 典型局部收敛阶 | 主要优点 | 主要缺点 |
| --- | --- | ---: | ---: | --- | --- |
| 二分法 | 异号区间 | 否 | $1$，因子约 $1/2$ | 稳健且有严格误差界 | 收敛慢，漏掉偶数重根 |
| 不动点迭代 | 一个初值和合适的 $\varphi$ | 视构造而定 | 通常为 $1$ | 形式简单，理论清晰 | 收敛高度依赖迭代函数 |
| Aitken 加速 | 一个初值 | 否 | 可提高线性迭代 | 不需预估 $Q$ | 分母可能很小，不能挽救任意发散序列 |
| Newton 法 | 一个较好初值 | 是 | $2$（单根） | 收敛很快 | 对初值、导数和光滑性敏感 |
| 阻尼 Newton | 一个初值 | 是 | 根附近仍可为 $2$ | 比标准 Newton 更稳健 | 每步可能多次计算函数值 |
| 弦截法 | 两个初值 | 否 | $(1+\sqrt5)/2\approx1.618$ | 每步仅一次新函数求值 | 不保证保留有根区间 |
| Muller 法 | 三个初值 | 否 | 约 $1.84$ | 较快且可求复根 | 公式更复杂，需处理复数与消去误差 |

实际求根时，常使用**混合策略**：先用二分法把根可靠地限制在小区间内，再切换到 Newton 法或弦截法提高速度。这样兼顾全局稳健性和局部快速收敛。
