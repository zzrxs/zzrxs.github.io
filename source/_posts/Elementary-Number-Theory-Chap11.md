---
title: Elementary Number Theory-Chap11
date: 2026-12-01 15:53:38
updated: 2026-12-01 15:53:38
math: true
categories:
  - Elementary Number Theory
tags:
  - Elementary Number Theory
  - Arithmetic Function
  - Perfect Number
  - Divisor Sum
  - Dirichlet Convolution
description: "Elementary Number Theory Notes (11): Arithmetic Functions, Perfect Numbers and Dirichlet Convolution"
---

本章开始系统研究定义在正整数上的 arithmetic functions。Prime factorization 使 multiplicative functions 完全由 prime powers 上的值决定；divisor sums 则自然引出 perfect numbers。最后引入 Dirichlet convolution，它把许多数论恒等式组织成一个代数结构，并为后续 Möbius inversion 做准备。

<!-- more -->

## 1. Arithmetic Functions

### 1.1 Multiplicative Functions

**定义** Arithmetic function 是一个函数

$$
f:\mathbb N\longrightarrow\mathbb C.
$$

它称为 **multiplicative**，若

$$
f(1)=1
$$

且当 $\gcd(m,n)=1$ 时，

$$
\boxed{f(mn)=f(m)f(n).}
$$

若这个等式对所有正整数 $m,n$ 都成立，则称 $f$ 为 **completely multiplicative**。

两者的区别在于：multiplicative 只要求互素输入之间可拆分，而 completely multiplicative 不需要互素条件。

**命题** Multiplicative function 完全由它在 prime powers 上的值决定。

**证明** 若

$$
n=\prod_{i=1}^r p_i^{e_i},
$$

各个 $p_i^{e_i}$ 两两互素。反复使用 multiplicativity：

$$
\boxed{
f(n)=\prod_{i=1}^r f(p_i^{e_i}).
}
$$

所以知道每个 $f(p^e)$ 就知道全部 $f(n)$。证毕。

#### 例

对 $k\ge0$，定义

$$
\operatorname{Id}_k(n)=n^k.
$$

因为

$$
(mn)^k=m^kn^k,
$$

它是 completely multiplicative。

常值函数

$$
\mathbf1(n)=1
$$

也是 completely multiplicative。定义

$$
\varepsilon(n)=
\begin{cases}
1,&n=1,\\
0,&n>1,
\end{cases}
$$

则 $\varepsilon$ 同样 completely multiplicative。这个函数后来会成为 Dirichlet convolution 的 identity。

### 1.2 Additive Functions

**定义** Arithmetic function $A$ 称为 additive，若 $\gcd(m,n)=1$ 时

$$
A(mn)=A(m)+A(n).
$$

若等式对所有 $m,n$ 成立，则称为 completely additive。

记

$$
\omega(n)=n\text{ 的不同素因数个数},
$$

以及

$$
\Omega(n)=n\text{ 的素因数总数，按重数计算}.
$$

例如

$$
72=2^3\cdot3^2,
$$

所以

$$
\omega(72)=2,\qquad \Omega(72)=5.
$$

$\omega$ 是 additive，因为只有互素数的素因数集合不会重叠；$\Omega$ 是 completely additive，因为乘法总会使素因数重数相加。

由此定义 Liouville's function：

$$
\boxed{\lambda(n)=(-1)^{\Omega(n)}.}
$$

由于 $\Omega(mn)=\Omega(m)+\Omega(n)$，

$$
\lambda(mn)
=(-1)^{\Omega(m)+\Omega(n)}
=\lambda(m)\lambda(n),
$$

所以 $\lambda$ 是 completely multiplicative。

## 2. Divisor Sums

### 2.1 定义

对 $k\ge0$，定义

$$
\boxed{
\sigma_k(n)=\sum_{d\mid n}d^k.
}
$$

特别地，

$$
\tau(n)=\sigma_0(n)
$$

表示正因数个数，而

$$
\sigma(n)=\sigma_1(n)
$$

表示所有正因数之和。

例如 $12$ 的正因数为 $1,2,3,4,6,12$，所以

$$
\tau(12)=6,\qquad \sigma(12)=28.
$$

### 2.2 Divisor-Sum Function 的乘法性

**命题** 对每个 $k\ge0$，$\sigma_k$ 都是 multiplicative。

**证明** 设 $\gcd(m,n)=1$。每个 $mn$ 的正因数 $d$ 都能唯一写成

$$
d=d_1d_2,
\qquad
d_1\mid m,\quad d_2\mid n.
$$

唯一性来自 $m,n$ 的素因数集合互不相交。因此

$$
\begin{aligned}
\sigma_k(mn)
&=\sum_{d\mid mn}d^k\\
&=\sum_{d_1\mid m}\sum_{d_2\mid n}(d_1d_2)^k\\
&=\left(\sum_{d_1\mid m}d_1^k\right)
  \left(\sum_{d_2\mid n}d_2^k\right)\\
&=\sigma_k(m)\sigma_k(n).
\end{aligned}
$$

又有 $\sigma_k(1)=1$，故它是 multiplicative。证毕。

注意它通常不是 completely multiplicative。例如

$$
\tau(2)\tau(2)=4,
\qquad
\tau(4)=3.
$$

### 2.3 Prime Factorization Formula

**推论** 若

$$
n=\prod_{i=1}^r p_i^{e_i},
$$

则

$$
\boxed{
\tau(n)=\prod_{i=1}^r(e_i+1).
}
$$

对 $k\ge1$，

$$
\boxed{
\sigma_k(n)
=\prod_{i=1}^r
\frac{p_i^{k(e_i+1)}-1}{p_i^k-1}.
}
$$

特别地，

$$
\boxed{
\sigma(n)
=\prod_{i=1}^r
\frac{p_i^{e_i+1}-1}{p_i-1}.
}
$$

**证明** $p^e$ 的正因数是

$$
1,p,p^2,\ldots,p^e,
$$

所以

$$
\tau(p^e)=e+1
$$

且

$$
\sigma_k(p^e)
=1+p^k+\cdots+p^{ek}
=\frac{p^{k(e+1)}-1}{p^k-1}.
$$

再由 multiplicativity 将各 prime-power factors 相乘。证毕。

#### 例：计算 $\tau(360)$ 与 $\sigma(360)$

$$
360=2^3\cdot3^2\cdot5.
$$

因此

$$
\tau(360)=(3+1)(2+1)(1+1)=24.
$$

又有

$$
\begin{aligned}
\sigma(360)
&=(1+2+4+8)(1+3+9)(1+5)\\
&=15\cdot13\cdot6\\
&=1170.
\end{aligned}
$$

### 2.4 Dedekind's Psi Function

定义 multiplicative function $\psi$，使

$$
\psi(p^e)=p^{e-1}(p+1).
$$

对

$$
n=\prod_{p\mid n}p^{e_p},
$$

有

$$
\begin{aligned}
\psi(n)
&=\prod_{p\mid n}p^{e_p-1}(p+1)\\
&=\prod_{p\mid n}p^{e_p}\left(1+\frac1p\right)\\
&=\boxed{
n\prod_{p\mid n}\left(1+\frac1p\right).
}
\end{aligned}
$$

这与 Euler totient formula

$$
\varphi(n)=n\prod_{p\mid n}\left(1-\frac1p\right)
$$

形式上非常相似。

## 3. Perfect Numbers

### 3.1 定义

**定义** 正整数 $n$ 称为 perfect number，若它等于所有 proper positive divisors 之和。

因为 $\sigma(n)$ 还包含 $n$ 本身，所以等价条件是

$$
\boxed{\sigma(n)=2n.}
$$

最早的例子为

$$
6,\quad28,\quad496,\quad8128.
$$

例如

$$
1+2+3=6
$$

且

$$
1+2+4+7+14=28.
$$

### 3.2 Euclid-Euler Theorem

**定理（Euclid-Euler Theorem）** 正偶数 $n$ 是 perfect number，当且仅当

$$
\boxed{
n=2^{p-1}(2^p-1),
}
$$

其中 $2^p-1$ 为素数。此时 $p$ 本身也必为素数。

形如 $2^p-1$ 的素数称为 Mersenne prime。

#### 充分性

设

$$
M=2^p-1
$$

为素数。因为 $M$ 是奇数，

$$
\gcd(2^{p-1},M)=1.
$$

由 $\sigma$ 的 multiplicativity，

$$
\begin{aligned}
\sigma(2^{p-1}M)
&=\sigma(2^{p-1})\sigma(M)\\
&=(1+2+\cdots+2^{p-1})(1+M)\\
&=(2^p-1)2^p\\
&=2\cdot2^{p-1}(2^p-1).
\end{aligned}
$$

因此 $2^{p-1}(2^p-1)$ 是 perfect number。

#### 必要性

设 $n$ 为偶 perfect number，写成

$$
n=2^sm,
\qquad
s\ge1,\quad m\text{ 为奇数}.
$$

因为 $\gcd(2^s,m)=1$，

$$
\sigma(n)=\sigma(2^s)\sigma(m)
=(2^{s+1}-1)\sigma(m).
$$

又因 $n$ perfect，

$$
(2^{s+1}-1)\sigma(m)
=2n
=2^{s+1}m.
$$

由于

$$
\gcd(2^{s+1}-1,2^{s+1})=1,
$$

可知

$$
2^{s+1}-1\mid m.
$$

写

$$
m=(2^{s+1}-1)r.
$$

代回上式得到

$$
\sigma(m)=2^{s+1}r.
$$

另一方面，$m$ 与 $r$ 都是 $m$ 的正因数，并且

$$
m+r=(2^{s+1}-1)r+r=2^{s+1}r=\sigma(m).
$$

这说明 $m$ 的全部正因数之和已经只由 $r$ 和 $m$ 两项组成，不能还有其他正因数。特别地 $1\mid m$，所以必须有 $r=1$。于是

$$
m=2^{s+1}-1
$$

为素数。令 $p=s+1$，得到

$$
n=2^{p-1}(2^p-1).
$$

最后，如果 $p=ab$ 是合数，其中 $a,b>1$，则

$$
2^p-1=(2^a)^b-1
$$

可被 $2^a-1$ 整除，不可能为素数。因此 $p$ 必为素数。证毕。

#### 例

- $p=2$：$2^2-1=3$，得到 $2^1\cdot3=6$；
- $p=3$：$2^3-1=7$，得到 $2^2\cdot7=28$；
- $p=5$：$2^5-1=31$，得到 $2^4\cdot31=496$；
- $p=7$：$2^7-1=127$，得到 $2^6\cdot127=8128$。

注意 $p$ 为素数只是 $2^p-1$ 为素数的必要条件，不是充分条件。例如

$$
2^{11}-1=2047=23\cdot89.
$$

### 3.3 Odd Perfect Numbers

目前仍不知道 odd perfect number 是否存在。若存在，它必须满足非常苛刻的结构。

**Euler's Necessary Condition** 若 $n$ 是 odd perfect number，则

$$
\boxed{
n=p^a m^2,
\qquad
p\equiv a\equiv1\pmod4,
\qquad
\gcd(p,m)=1,
}
$$

其中 $p$ 为素数。

其直观来源如下。对奇素数幂，

$$
\sigma(p^e)=1+p+\cdots+p^e
$$

的奇偶性与 $e+1$ 相同，因为每一项都是奇数。因此 $\sigma(p^e)$ 为偶数当且仅当 $e$ 为奇数。

若 $n$ 为奇 perfect number，

$$
\sigma(n)=2n
$$

恰含一个因子 $2$。由 $\sigma$ 的乘法性，prime-power factors 中必须恰有一个具有偶数的 divisor sum，因此恰有一个素因数的指数为奇数，其余指数均为偶数。这给出 $n=p^a m^2$。进一步分析模 $4$ 可得 $p\equiv a\equiv1\pmod4$。

具体地说，$\sigma(p^a)$ 必须恰好被 $2$ 整除而不能被 $4$ 整除。若 $p\equiv3\pmod4$，把和式两项一组：

$$
\sigma(p^a)
=(1+p)+(p^2+p^3)+\cdots+(p^{a-1}+p^a).
$$

由于 $a$ 为奇数，每一组都被 $4$ 整除，于是整个和被 $4$ 整除，矛盾。因此

$$
p\equiv1\pmod4.
$$

此时每一组模 $4$ 都等于 $2$。共有 $(a+1)/2$ 组，而总和模 $4$ 必须等于 $2$，所以 $(a+1)/2$ 为奇数，即

$$
a\equiv1\pmod4.
$$

讲义还给出 Pomerance 的 heuristic：由

$$
\sigma(p^a)\sigma(m^2)=2p^am^2
$$

以及 $\gcd(p,\sigma(p^a))=1$，可推出

$$
p^a\mid\sigma(m^2).
$$

固定 $m$ 后，$p^a$ 的可能选择很少，而剩余的 perfectness congruence 大致像模 $m^2$ 的随机条件，预计满足概率约为 $1/m^2$。这暗示 odd perfect numbers 即使存在也应极其稀少。但相关量并非真正随机，所以这不是证明。

## 4. Dirichlet Convolution

### 4.1 定义与基本例子

**定义** 对 arithmetic functions $f,g$，其 Dirichlet convolution 定义为

$$
\boxed{
(f*g)(n)
=\sum_{d\mid n}f(d)g(n/d)
=\sum_{ab=n}f(a)g(b).
}
$$

它把“对因数求和”编码成函数的乘法。

对常值函数 $\mathbf1$，

$$
(f*\mathbf1)(n)=\sum_{d\mid n}f(d).
$$

因此

$$
\boxed{\sigma_k=\operatorname{Id}_k*\mathbf1.}
$$

前面证明过的恒等式

$$
\sum_{d\mid n}\varphi(d)=n
$$

可以简写为

$$
\boxed{\varphi*\mathbf1=\operatorname{Id}_1.}
$$

### 4.2 交换律、结合律与 Identity

**引理** Dirichlet convolution 满足

$$
f*g=g*f,
$$

$$
(f*g)*h=f*(g*h),
$$

并且 $\varepsilon$ 是 identity：

$$
f*\varepsilon=f.
$$

**证明** 交换律来自把因子分解 $ab=n$ 换成 $ba=n$。

对结合律，

$$
\begin{aligned}
((f*g)*h)(n)
&=\sum_{dc=n}(f*g)(d)h(c)\\
&=\sum_{abc=n}f(a)g(b)h(c)\\
&=\sum_{ae=n}f(a)(g*h)(e)\\
&=(f*(g*h))(n).
\end{aligned}
$$

最后，

$$
(f*\varepsilon)(n)
=\sum_{d\mid n}f(d)\varepsilon(n/d).
$$

只有 $n/d=1$，即 $d=n$ 时 $\varepsilon(n/d)$ 非零，所以和等于 $f(n)$。证毕。

因此 arithmetic functions 在 pointwise addition 与 Dirichlet convolution 下构成 commutative ring。

### 4.3 Dirichlet Inverse

**引理（Dirichlet Inverses）** Arithmetic function $f$ 存在 Dirichlet inverse，当且仅当

$$
f(1)\ne0.
$$

此时 inverse $g=f^{-1}$ 唯一，并由下列递推确定：

$$
\boxed{
g(1)=\frac1{f(1)}
}
$$

且对 $n>1$，

$$
\boxed{
g(n)
=-\frac1{f(1)}
\sum_{\substack{d\mid n\\d<n}}
g(d)f(n/d).
}
$$

**证明** 若 $f*g=\varepsilon$，在 $n=1$ 处有

$$
f(1)g(1)=1,
$$

所以 $f(1)\ne0$。

反过来设 $f(1)\ne0$，按上式定义 $g$。当 $n=1$ 时，

$$
(g*f)(1)=1.
$$

当 $n>1$ 时，把 convolution 中 $d=n$ 的项分离：

$$
\begin{aligned}
(g*f)(n)
&=g(n)f(1)
+\sum_{\substack{d\mid n\\d<n}}g(d)f(n/d)\\
&=0.
\end{aligned}
$$

所以 $g*f=\varepsilon$，由交换律也有 $f*g=\varepsilon$。递推式对任何 inverse 都是被强制的，因此 inverse 唯一。证毕。

令

$$
G=\{f:\mathbb N\to\mathbb C:f(1)\ne0\}.
$$

**定理** $G$ 在 Dirichlet convolution 下构成 abelian group，identity 为 $\varepsilon$。

**证明** 若 $f,g\in G$，则

$$
(f*g)(1)=f(1)g(1)\ne0,
$$

故封闭。结合律、交换律与 identity 已证明，而上一引理为每个元素提供 inverse。证毕。

#### 例：递推求一个 inverse

取 $f=\mathbf1$，设 $v=\mathbf1^{-1}$。有

$$
v(1)=1.
$$

对素数 $p$，

$$
v(p)=-(v(1)\mathbf1(p))=-1.
$$

对 $p^2$，

$$
v(p^2)=-(v(1)+v(p))=0.
$$

同理 $v(p^e)=0$ 对 $e\ge2$。对不同素数 $p_1,\ldots,p_r$，

$$
v(p_1\cdots p_r)=(-1)^r.
$$

这正是后续将命名的 Möbius function。

## 5. Multiplicativity 与 Convolution

### 5.1 Convolution 保持 Multiplicativity

**定理** 若 $f,g$ 都是 multiplicative，则 $f*g$ 也是 multiplicative。

**证明** 设 $\gcd(m,n)=1$。每个 $mn$ 的因数可唯一写成 $ab$，其中 $a\mid m,b\mid n$。并且

$$
\gcd(a,b)=1,\qquad
\gcd(m/a,n/b)=1.
$$

所以

$$
\begin{aligned}
(f*g)(mn)
&=\sum_{a\mid m}\sum_{b\mid n}
f(ab)g\left(\frac ma\frac nb\right)\\
&=\sum_{a\mid m}\sum_{b\mid n}
f(a)f(b)g(m/a)g(n/b)\\
&=\left(\sum_{a\mid m}f(a)g(m/a)\right)
  \left(\sum_{b\mid n}f(b)g(n/b)\right)\\
&=(f*g)(m)(f*g)(n).
\end{aligned}
$$

而 $(f*g)(1)=1$，所以 $f*g$ multiplicative。证毕。

这也给出了 $\sigma_k$ 乘法性的第二个证明：

$$
\sigma_k=\operatorname{Id}_k*\mathbf1,
$$

右边两个函数都 completely multiplicative，因此当然 multiplicative。

### 5.2 Inverse 也保持 Multiplicativity

**引理** 若 $f$ multiplicative，则 $f^{-1}$ 也 multiplicative。

**证明** 令 $g=f^{-1}$。先在每个 prime power 上规定

$$
h(p^e)=g(p^e),
$$

再通过

$$
h\left(\prod p_i^{e_i}\right)
=\prod h(p_i^{e_i})
$$

把 $h$ 延拓成 multiplicative function。

由上一节，$f*h$ multiplicative。对任意 prime power $p^e$，

$$
\begin{aligned}
(f*h)(p^e)
&=\sum_{j=0}^e f(p^j)h(p^{e-j})\\
&=\sum_{j=0}^e f(p^j)g(p^{e-j})\\
&=\varepsilon(p^e).
\end{aligned}
$$

两个 multiplicative functions $f*h$ 与 $\varepsilon$ 在所有 prime powers 上相同，因此处处相同。故 $h$ 是 $f$ 的 Dirichlet inverse。由唯一性 $h=g$，所以 $g$ multiplicative。证毕。

**推论** 所有 multiplicative arithmetic functions 在 Dirichlet convolution 下构成 $G$ 的 abelian subgroup。

### 5.3 Divisor Sum 的逆向判断

**推论** 设

$$
F(n)=\sum_{d\mid n}g(d).
$$

则 $F$ multiplicative 当且仅当 $g$ multiplicative。

**证明** 该关系可写成

$$
F=g*\mathbf1.
$$

若 $g$ multiplicative，convolution theorem 说明 $F$ multiplicative。

反过来，

$$
g=F*\mathbf1^{-1}.
$$

$\mathbf1$ multiplicative，所以其 inverse 也 multiplicative；若 $F$ multiplicative，则右边 convolution 仍 multiplicative。证毕。

这个结论表达了一个重要原则：对因数求和不会破坏 multiplicative structure，而且可以通过与 $\mathbf1^{-1}$ convolution 把原函数恢复出来。这正是 Möbius inversion 的雏形。

## 6. 小结

本章的主要结构如下：

1. Multiplicative function 由 prime powers 上的值完全决定；
2. $\omega$ additive，$\Omega$ completely additive，而 $\lambda(n)=(-1)^{\Omega(n)}$ completely multiplicative；
3. Divisor-sum functions 满足

   $$
   \sigma_k(n)=\prod_{p^e\parallel n}
   \frac{p^{k(e+1)}-1}{p^k-1};
   $$

4. Euclid-Euler theorem 完全分类 even perfect numbers：

   $$
   n=2^{p-1}(2^p-1);
   $$

5. Odd perfect number 是否存在仍未知，但若存在必须满足 Euler's necessary form $p^am^2$；
6. Dirichlet convolution

   $$
   (f*g)(n)=\sum_{d\mid n}f(d)g(n/d)
   $$

   具有交换律、结合律与 identity $\varepsilon$；
7. $f$ 存在 Dirichlet inverse 当且仅当 $f(1)\ne0$；
8. Convolution 与取 inverse 都保持 multiplicativity；
9. $\mathbf1^{-1}$ 的取值已经显现 Möbius function，下一步将由此建立 Möbius inversion。
