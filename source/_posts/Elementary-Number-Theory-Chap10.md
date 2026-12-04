---
title: Elementary Number Theory-Chap10
date: 2026-11-23 15:53:34
updated: 2026-11-23 15:53:34
math: true
categories:
  - Elementary Number Theory
tags:
  - Elementary Number Theory
  - Quadratic Reciprocity
  - Jacobi Symbol
  - Pepin's Test
  - Solovay-Strassen
description: "Elementary Number Theory Notes (10): Quadratic Reciprocity, Jacobi Symbols and Applications"
---

上一章用 Legendre symbol 记录整数模奇素数是否为平方，并证明了关于 $-1$ 与 $2$ 的 supplementary laws。本章证明 quadratic reciprocity：它允许交换 Legendre symbol 的分子与分母，使计算像 Euclidean algorithm 一样不断缩小。随后把 Legendre symbol 推广为 Jacobi symbol，并讨论 Pépin's test、Euler-Jacobi primality test、local-global phenomenon 与 Paley's Hadamard construction。

<!-- more -->

## 1. Law of Quadratic Reciprocity

### 1.1 定理

**定理（Law of Quadratic Reciprocity）** 设 $p,q$ 是不同奇素数，则

$$
\boxed{
\left(\frac qp\right)\left(\frac pq\right)
=(-1)^{(p-1)(q-1)/4}.
}
$$

等价地，

$$
\left(\frac qp\right)=
\begin{cases}
\left(\dfrac pq\right),
&p\equiv1\pmod4\text{ 或 }q\equiv1\pmod4,\\[6pt]
-\left(\dfrac pq\right),
&p\equiv q\equiv3\pmod4.
\end{cases}
$$

也就是说，交换分子与分母通常不改变符号；只有当两个素数都模 $4$ 余 $3$ 时才改变符号。

### 1.2 Eisenstein's Form of Gauss's Lemma

**引理（Eisenstein's Form of Gauss's Lemma）** 设 $p$ 是奇素数，$a$ 是奇正整数且 $p\nmid a$，则

$$
\boxed{
\left(\frac ap\right)
=(-1)^{\displaystyle\sum_{j=1}^{(p-1)/2}
\left\lfloor\frac{aj}{p}\right\rfloor}.
}
$$

**证明** 令 $m=(p-1)/2$，并作 Euclidean division

$$
aj=ph_j+r_j,\qquad 0<r_j<p.
$$

记 $r_j>p/2$ 的个数为 $\mu$，把 $r_j$ 换成 least absolute residue

$$
s_j=
\begin{cases}
r_j,&r_j<p/2,\\
r_j-p,&r_j>p/2.
\end{cases}
$$

由 Gauss's lemma 的证明，$|s_1|,\ldots,|s_m|$ 是 $1,\ldots,m$ 的一个排列。模 $2$ 时正负号没有区别，所以

$$
\sum_{j=1}^m s_j\equiv\sum_{j=1}^m j\pmod2.
$$

恰在上述 $\mu$ 个位置有 $r_j=s_j+p$。又因 $a,p$ 都是奇数，

$$
\begin{aligned}
\sum_{j=1}^m h_j
&=\sum_{j=1}^m\frac{aj-r_j}{p}\\
&\equiv\sum_{j=1}^m j-\sum_{j=1}^m s_j-\mu\\
&\equiv\mu\pmod2.
\end{aligned}
$$

而 $h_j=\lfloor aj/p\rfloor$。Gauss's lemma 给出 $(a/p)=(-1)^\mu$，故结论成立。证毕。

这个 floor sum 记录 $a,2a,\ldots,ma$ 总共越过了多少条 $p$ 的整数倍；其奇偶性正是 $a$ 的 quadratic character。

### 1.3 格点证明

**证明 Quadratic Reciprocity** 令

$$
P=\left\{1,\ldots,\frac{p-1}{2}\right\},\qquad
Q=\left\{1,\ldots,\frac{q-1}{2}\right\}.
$$

直线 $qx=py$ 不经过 $P\times Q$ 中的格点，否则由 $p\mid qx$ 得 $p\mid x$，与 $1\le x<p$ 矛盾。

固定 $x\in P$，满足 $py<qx$ 的 $y\in Q$ 个数为 $\lfloor qx/p\rfloor$，因此

$$
\sum_{x=1}^{(p-1)/2}\left\lfloor\frac{qx}{p}\right\rfloor
=\#\{(x,y)\in P\times Q:py<qx\}.
$$

同理，

$$
\sum_{y=1}^{(q-1)/2}\left\lfloor\frac{py}{q}\right\rfloor
=\#\{(x,y)\in P\times Q:qx<py\}.
$$

两个区域恰好分割 $P\times Q$，故两和之和为

$$
|P\times Q|=\frac{(p-1)(q-1)}4.
$$

对两边分别应用 Eisenstein's lemma：

$$
\begin{aligned}
\left(\frac qp\right)\left(\frac pq\right)
&=(-1)^{
\sum_x\lfloor qx/p\rfloor+\sum_y\lfloor py/q\rfloor}\\
&=(-1)^{(p-1)(q-1)/4}.
\end{aligned}
$$

证毕。

#### 例：计算 $\left(\frac{11}{29}\right)$

因为 $29\equiv1\pmod4$，

$$
\left(\frac{11}{29}\right)
=\left(\frac{29}{11}\right)
=\left(\frac7{11}\right).
$$

又因 $7\equiv11\equiv3\pmod4$，

$$
\left(\frac7{11}\right)
=-\left(\frac{11}{7}\right)
=-\left(\frac47\right)
=-1.
$$

所以 $11$ 不是模 $29$ 的平方。

#### 例：什么时候 $3$ 是平方？

设 $p\ne3$ 为奇素数。结合 reciprocity、模 $3$ 的非零平方类以及 CRT，得到

$$
\boxed{
\left(\frac3p\right)=
\begin{cases}
1,&p\equiv1,11\pmod{12},\\
-1,&p\equiv5,7\pmod{12}.
\end{cases}
}
$$

因此

$$
\boxed{3\in Q_p\iff p\equiv\pm1\pmod{12}.}
$$

## 2. Pépin's Test for Fermat Numbers

Fermat number 定义为

$$
F_n=2^{2^n}+1.
$$

**定理（Pépin's Test）** 对 $n\ge1$，

$$
\boxed{
F_n\text{ 是素数}
\iff
3^{(F_n-1)/2}\equiv-1\pmod{F_n}.
}
$$

**证明** 当 $n\ge1$ 时 $F_n\equiv5\pmod{12}$。若 $F_n$ 为素数，上一节给出

$$
\left(\frac3{F_n}\right)=-1,
$$

再由 Euler's criterion 得到所需同余。

反过来假设同余成立，取任意素因子 $p\mid F_n$。约化到模 $p$ 后再平方：

$$
3^{F_n-1}\equiv1\pmod p,\qquad
3^{(F_n-1)/2}\not\equiv1\pmod p.
$$

因为

$$
F_n-1=2^{2^n}
$$

是 $2$ 的幂，$\operatorname{ord}_p(3)$ 整除它却不整除其一半，只能有

$$
\operatorname{ord}_p(3)=F_n-1.
$$

由 Lagrange's theorem，

$$
F_n-1\mid p-1,
$$

故 $p\ge F_n$。但 $p\mid F_n$，所以 $p=F_n$，从而 $F_n$ 为素数。证毕。

关键不只是 Fermat congruence，而是半指数给出 $-1$，它迫使元素阶达到 $F_n-1$，进而迫使任何素因子都不小于 $F_n$。

#### 例：$F_2=17$

$$
3^8\equiv13^2\equiv-1\pmod{17},
$$

所以 Pépin's test 判定 $17$ 为素数。

## 3. Jacobi Symbol

### 3.1 定义

设正奇数

$$
n=\prod_i p_i^{e_i}.
$$

**定义** 对 $a\in\mathbb Z$，Jacobi symbol 为

$$
\boxed{
\left(\frac an\right)
=\prod_i\left(\frac a{p_i}\right)^{e_i}.
}
$$

约定 $(a/1)=1$。当 $n$ 是素数时，这就是 Legendre symbol。

### 3.2 基本法则

**命题（Basic Laws for Jacobi Symbols）** 设 $m,n$ 是正奇数，$a,b\in\mathbb Z$。

1. 若 $a\equiv b\pmod n$，则 $(a/n)=(b/n)$。
2. 对分子、分母均有乘法性：

   $$
   \left(\frac{ab}{n}\right)
   =\left(\frac an\right)\left(\frac bn\right),
   \qquad
   \left(\frac a{mn}\right)
   =\left(\frac am\right)\left(\frac an\right).
   $$

3. Supplementary laws 为

   $$
   \boxed{
   \left(\frac{-1}{n}\right)=(-1)^{(n-1)/2},
   \qquad
   \left(\frac2n\right)=(-1)^{(n^2-1)/8}.
   }
   $$

4. 若 $\gcd(m,n)=1$，则

   $$
   \boxed{
   \left(\frac mn\right)\left(\frac nm\right)
   =(-1)^{(m-1)(n-1)/4}.
   }
   $$

**证明说明** 将 $m,n$ 分解成奇素数幂，前三条逐项使用 Legendre symbol 的对应法则即可。对第四条，写

$$
m=\prod_i p_i^{\alpha_i},\qquad
n=\prod_j q_j^{\beta_j}.
$$

则乘积拆成所有素数对：

$$
\left(\frac mn\right)\left(\frac nm\right)
=
\prod_{i,j}
\left[
\left(\frac{p_i}{q_j}\right)
\left(\frac{q_j}{p_i}\right)
\right]^{\alpha_i\beta_j}.
$$

逐对应用 quadratic reciprocity，再比较指数模 $2$，就得到 $(m-1)(n-1)/4$ 的符号。证毕。

### 3.3 Euclidean-Algorithm-Style Computation

虽然定义使用素因数分解，实际计算不需要分解分母：

1. 把分子模分母约化；
2. 提取 $2$ 的幂，使用 second supplementary law；
3. 对两个奇数使用 reciprocity 交换；
4. 重复，交换后分母严格变小。

因此 Jacobi symbol 可以高效计算，这一点对 primality testing 尤其重要。

### 3.4 值为 $1$ 不代表是平方

对合数 $n$，

$$
\left(\frac an\right)=1
$$

不保证 $a\in Q_n$。例如

$$
\left(\frac2{15}\right)
=\left(\frac23\right)\left(\frac25\right)
=(-1)(-1)=1,
$$

但 $2$ 模 $3$ 不是平方，所以不可能是模 $15$ 的平方。

正确的单向结论是

$$
a\in Q_n\Longrightarrow\left(\frac an\right)=1,
$$

以及

$$
\left(\frac an\right)=-1\Longrightarrow a\notin Q_n.
$$

值 $1$ 可能是所有局部符号均为 $1$，也可能是偶数个 $-1$ 相乘；后者造成了反例。

## 4. Euler-Jacobi Primality Test

### 4.1 Witness 与判别定理

对奇数 $n>1$ 和 $a\in U_n$，若

$$
a^{(n-1)/2}\not\equiv\left(\frac an\right)\pmod n,
$$

称 $a$ 为 Euler-Jacobi witness。

**定理（Euler-Jacobi Primality Test）** 奇数 $n>1$ 是素数，当且仅当对每个 $a\in U_n$，

$$
\boxed{
a^{(n-1)/2}\equiv\left(\frac an\right)\pmod n.
}
$$

**证明** 素数情形就是 Euler's criterion。反设 $n$ 为合数，记 $r=(n-1)/2$，证明必有 witness。

若 $n$ square-free，取不同素因子 $p,q\mid n$。由 CRT 选择 $a\in U_n$，使 $a$ 模 $p$ 为 quadratic nonresidue，并且模其余素因子均为 $1$。于是

$$
\left(\frac an\right)=-1,
$$

但 $a^r\equiv1\pmod q$，所以所需同余不成立。

若 $n$ 不是 square-free，存在 $p^e\mid n$，其中 $e\ge2$。由 CRT 选择

$$
a\equiv1+p^{e-1}\pmod{p^e},\qquad
a\equiv1\pmod{n/p^e}.
$$

$a$ 模每个素因子均为 $1$，所以 $(a/n)=1$。又因 $p\nmid n-1$，故 $p\nmid r$。Binomial theorem 给出

$$
a^r\equiv1+rp^{e-1}\not\equiv1\pmod{p^e}.
$$

因此 $a$ 也是 witness。两类合数都不能让所有基数通过，证毕。

### 4.2 Solovay-Strassen Bound

**推论（Solovay-Strassen Bound）** 若 $n>1$ 是奇合数，则至少一半的 $U_n$ 元素是 Euler-Jacobi witnesses。独立均匀选取 $k$ 个基数，全部通过的概率至多为

$$
\boxed{2^{-k}}.
$$

**证明** 通过检验的集合

$$
H=\left\{a\in U_n:
a^{(n-1)/2}\equiv\left(\frac an\right)\pmod n\right\}
$$

由幂映射和 Jacobi symbol 的乘法性构成 $U_n$ 的 subgroup。判别定理说明 $H\ne U_n$。由 Lagrange's theorem，真子群大小至多为 $\varphi(n)/2$，故一次误判概率至多为 $1/2$，独立重复 $k$ 次得到 $2^{-k}$。证毕。

与 Fermat test 不同，没有奇合数能对所有互素基数通过 Euler-Jacobi test。例如 Carmichael number

$$
561=3\cdot11\cdot17
$$

满足

$$
\left(\frac{188}{561}\right)=-1,
\qquad
188^{280}\equiv1\pmod{561},
$$

所以 $188$ 是 witness。

### 4.3 CRT 例题：模 $100$ 的平方

因为 $100=4\cdot25$，单位 $a$ 为平方当且仅当 $a\equiv1\pmod4$ 且 $a$ 是模 $25$ 的平方。由 CRT，

$$
\boxed{
Q_{100}=\{1,9,21,29,41,49,61,69,81,89\}.
}
$$

每个元素有四个平方根。例如 $x^2\equiv29\pmod{100}$ 的局部条件是

$$
x\equiv\pm1\pmod4,\qquad x\equiv\pm2\pmod{25},
$$

组合得

$$
\boxed{x\equiv23,27,73,77\pmod{100}}.
$$

## 5. Integral Roots 的 Local-Global 例子

令

$$
f(x)=(x^2-13)(x^2-17)(x^2-221).
$$

$f(x)=0$ 没有整数解，因为 $13,17,221$ 都不是完全平方数。然而：

$$
\boxed{
\text{对每个 }n\ge2,\text{ 都存在 }x\text{ 使 }f(x)\equiv0\pmod n.
}
$$

**证明** 由 CRT，只需处理 $n=p^e$。先设 $p\notin\{2,13,17\}$，记

$$
\alpha=\left(\frac{13}{p}\right),\qquad
\beta=\left(\frac{17}{p}\right).
$$

若 $\alpha=1$ 或 $\beta=1$，则 $13$ 或 $17$ 是模 $p$ 的平方；若 $\alpha=\beta=-1$，则

$$
\left(\frac{221}{p}\right)=\alpha\beta=1.
$$

所以三者至少有一个是模 $p$ 的非零平方。其根满足 $2x\not\equiv0\pmod p$，由 Hensel's lemma 唯一提升到模 $p^e$。

特殊素数也可处理：

- 模 $13$，$17\equiv4$；
- 模 $17$，$13\equiv8^2$；
- $17\equiv1\pmod8$，所以它是每个模 $2^e$ 的平方。

最后由 CRT 合并所有 prime-power solutions。证毕。

这说明“每个模数下可解”的 local information 不一定推出“存在整数精确解”的 global conclusion。

## 6. Paley's Hadamard Construction

### 6.1 Character Identities

Hadamard matrix 是元素为 $\pm1$ 且满足

$$
HH^{\mathsf T}=NI_N
$$

的 $N\times N$ 矩阵。设 $q$ 是奇素数，定义

$$
\chi(a)=\left(\frac aq\right),\qquad \chi(0)=0,
$$

并以 $\mathbb Z_q$ 标记行列：

$$
B=(\chi(i-j))_{i,j\in\mathbb Z_q}.
$$

关键 character identities 为

$$
\sum_{a\in\mathbb Z_q}\chi(a)=0,
$$

以及对 $b\ne0$，

$$
\sum_{a\in\mathbb Z_q}\chi(a)\chi(a+b)=-1.
$$

第一式来自 residues 与 nonresidues 数量相等。第二式利用 $\chi$ 的乘法性，并数二次曲线 $y^2=a(a+b)$ 的点，可得到相关和恒为 $-1$。

下面把第二式的计数补充完整。由于 $b\ne0$，令 $a=bt$，则

$$
\sum_a\chi(a)\chi(a+b)
=\sum_t\chi(t)\chi(t+1)
=\sum_t\chi(t(t+1)).
$$

设 $N$ 是有限域 $\mathbb F_q$ 上方程

$$
y^2=t(t+1)
$$

的解对 $(t,y)$ 数量。对固定的 $t$，平方根个数正好是

$$
1+\chi(t(t+1)),
$$

所以

$$
N=q+\sum_t\chi(t(t+1)).
$$

另一方面，把方程乘以 $4$ 并配方：

$$
(2t+1)^2-(2y)^2=1.
$$

令

$$
u=2t+1,\qquad v=2y.
$$

则

$$
(u-v)(u+v)=1.
$$

每取一个 $r\in\mathbb F_q^\times$，令

$$
u-v=r,\qquad u+v=r^{-1},
$$

便唯一确定一组 $u,v$，进而唯一确定 $t,y$。因此

$$
N=q-1.
$$

比较两个 $N$ 的表达式即得

$$
\sum_t\chi(t(t+1))=-1.
$$

它们推出

$$
\boxed{
BB^{\mathsf T}=qI_q-J_q,\qquad
B^{\mathsf T}=\chi(-1)B.
}
$$

令 $\varepsilon=\chi(-1)$，并定义

$$
C=
\begin{pmatrix}
0&\mathbf1^{\mathsf T}\\
\varepsilon\mathbf1&B
\end{pmatrix}.
$$

由 $B\mathbf1=0$ 和上式进行 block multiplication，得到

$$
\boxed{
CC^{\mathsf T}=qI_{q+1},\qquad
C^{\mathsf T}=\varepsilon C.
}
$$

### 6.2 两类构造

若 $q\equiv3\pmod4$，则 $\varepsilon=-1$，$C$ 为 skew-symmetric。令

$$
H=I_{q+1}+C.
$$

于是

$$
HH^{\mathsf T}
=(I+C)(I-C)
=I+CC^{\mathsf T}
=(q+1)I,
$$

所以得到阶 $q+1$ 的 Hadamard matrix。

若 $q\equiv1\pmod4$，则 $\varepsilon=1$，$C$ 为 symmetric。令

$$
H=
\begin{pmatrix}
I+C&C-I\\
C-I&-I-C
\end{pmatrix}.
$$

利用 $C^2=qI$ 验证

$$
HH^{\mathsf T}=2(q+1)I,
$$

得到阶 $2(q+1)$ 的 Hadamard matrix。这个构造把 quadratic character 转化为线性代数中的正交结构。

## 7. 小结

本章建立了以下工具链：

1. Eisenstein's lemma 把 Gauss's lemma 写成 floor sum；
2. 格点计数给出 quadratic reciprocity；
3. Reciprocity 使 Legendre symbol 可以递归缩小；
4. Pépin's test 用元素阶完整判定 Fermat number 的素性；
5. Jacobi symbol 保留乘法性、supplementary laws 与 reciprocity，但值 $1$ 不足以保证是平方；
6. Euler-Jacobi test 对奇合数至少有一半 bases 是 witnesses；
7. Quadratic characters 还可以解释 local-global phenomenon 并构造 Hadamard matrices。
