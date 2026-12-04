---
title: Signals and Systems Chapter-5
date: 2026-11-28 15:52:42
updated: 2026-11-28
math: true
categories:
  - Signals and Systems
tags:
  - Signal Processing
  - Discrete-Time Fourier Transform
  - Discrete-Time Signals
  - LTI Systems
  - Frequency Response
description: Signals and Systems Course Notes (Chapter-5)
index_img: /img/PeriodicComplexExponentialSignals.png
---

## 5. DISCRETE-TIME FOURIER TRANSFORM

### 5.0 Introduction

#### 5.0.1 Frequency-Domain Analysis of LTI Systems

::: {.bi-pair}
::: {.bi-en lang="en"}
The central strategy for analyzing an LTI system is to represent the input as a linear combination of elementary signals,
:::
::: {.bi-zh lang="zh-CN"}
分析 LTI 系统的核心策略，是把输入表示为基本信号的线性组合：
:::
:::

$$
x=\sum_k a_k\phi_k.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
If the response to each $\phi_k$ is the simple signal $\psi_k$, linearity gives
:::
::: {.bi-zh lang="zh-CN"}
若每个 $\phi_k$ 的响应都是简单信号 $\psi_k$，则由线性性可得
:::
:::

$$
\phi_k\longrightarrow\psi_k
\quad\Longrightarrow\quad
x=\sum_k a_k\phi_k\longrightarrow y=\sum_k a_k\psi_k.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Shifted impulses lead to convolution in the time domain. The broader exponential families are $e^{st}$ and $e^{j\omega t}$ in continuous time, and $z^n$ and $e^{j\omega n}$ in discrete time. Complex exponentials lead to Fourier analysis because they are eigenfunctions of every LTI system:
:::
::: {.bi-zh lang="zh-CN"}
移位冲激在时域中导出卷积。更广义的指数信号族包括连续时间中的 $e^{st}$ 与 $e^{j\omega t}$，以及离散时间中的 $z^n$ 与 $e^{j\omega n}$。复指数导出傅里叶分析，因为它们是所有 LTI 系统的特征函数：
:::
:::

$$
e^{j\omega n}\longrightarrow H(e^{j\omega})e^{j\omega n},
\qquad
H(e^{j\omega})=\sum_{n=-\infty}^{\infty}h[n]e^{-j\omega n}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The scalar $H(e^{j\omega})$ is the frequency response: it describes the magnitude and phase change applied to the component at frequency $\omega$. The development of the DT Fourier transform closely parallels the CT case, but discrete-time complex exponentials introduce an essential $2\pi$ periodicity.
:::
::: {.bi-zh lang="zh-CN"}
标量 $H(e^{j\omega})$ 是频率响应，它描述系统对频率 $\omega$ 分量施加的幅度和相位变化。DT 傅里叶变换的推导与 CT 情形高度平行，但离散时间复指数会引入本质性的 $2\pi$ 周期性。
:::
:::

#### 5.0.2 Review of CTFT and DTFS

::: {.bi-pair}
::: {.bi-en lang="en"}
The CT Fourier transform is obtained by periodically extending an aperiodic signal and letting the period tend to infinity:
:::
::: {.bi-zh lang="zh-CN"}
连续时间傅里叶变换可以通过周期延拓非周期信号，再令周期趋于无穷而得到：
:::
:::

$$
X(j\omega)=\int_{-\infty}^{\infty}x(t)e^{-j\omega t}dt,
\qquad
x(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}X(j\omega)e^{j\omega t}d\omega.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The same construction begins from the DT Fourier series. If $x_N[n]$ has fundamental period $N$ and $\omega_0=2\pi/N$,
:::
::: {.bi-zh lang="zh-CN"}
离散时间情形从 DT 傅里叶级数出发。若 $x_N[n]$ 的基波周期为 $N$，且 $\omega_0=2\pi/N$，则
:::
:::

$$
x_N[n]=\sum_{k\in\langle N\rangle}a_ke^{jk\omega_0n},
\qquad
a_k=\frac{1}{N}\sum_{n\in\langle N\rangle}x_N[n]e^{-jk\omega_0n}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Here $\langle N\rangle$ denotes any set of $N$ consecutive integers. Only $N$ distinct DT harmonics exist because $e^{j(\omega+2\pi)n}=e^{j\omega n}$.
:::
::: {.bi-zh lang="zh-CN"}
这里 $\langle N\rangle$ 表示任意 $N$ 个连续整数。由于 $e^{j(\omega+2\pi)n}=e^{j\omega n}$，DT 情形只有 $N$ 个不同的谐波。
:::
:::

### 5.1 DT Fourier Transform

#### 5.1.1 Periodic-Extension Derivation

::: {.bi-pair}
::: {.bi-en lang="en"}
Let an aperiodic finite-duration sequence satisfy
:::
::: {.bi-zh lang="zh-CN"}
设一个非周期有限时长序列满足
:::
:::

$$
\operatorname{supp}x\subseteq[N_1,N_2].
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Choose $N>N_2-N_1+1$ and construct its period-$N$ extension
:::
::: {.bi-zh lang="zh-CN"}
选择 $N>N_2-N_1+1$，并构造周期为 $N$ 的延拓
:::
:::

$$
x_N[n]=\sum_{r=-\infty}^{\infty}x[n+rN].
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Over one period, $x_N[n]$ equals the original sequence. Its DTFS coefficients are
:::
::: {.bi-zh lang="zh-CN"}
在一个周期内，$x_N[n]$ 与原序列相同。其 DTFS 系数为
:::
:::

$$
\begin{aligned}
a_k
&=\frac1N\sum_{n\in\langle N\rangle}x_N[n]e^{-jk\omega_0n}\\
&=\frac1N\sum_{n=N_1}^{N_2}x[n]e^{-jk\omega_0n}
=\frac1N X(e^{jk\omega_0}),
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
where the continuous-frequency envelope is defined by
:::
::: {.bi-zh lang="zh-CN"}
其中，连续频率包络定义为
:::
:::

$$
\boxed{X(e^{j\omega})=\sum_{n=-\infty}^{\infty}x[n]e^{-j\omega n}}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Therefore $Na_k$ samples $X(e^{j\omega})$ at $\omega=k\omega_0$. Increasing $N$ spreads the repetitions farther apart in time and makes the frequency samples denser. As $N\to\infty$, $\omega_0=2\pi/N\to0$, and the samples approach the complete envelope.
:::
::: {.bi-zh lang="zh-CN"}
因此，$Na_k$ 是 $X(e^{j\omega})$ 在 $\omega=k\omega_0$ 处的采样。增大 $N$ 会使时域重复副本相距更远，同时使频域采样更加密集。当 $N\to\infty$ 时，$\omega_0=2\pi/N\to0$，这些采样趋于完整包络。
:::
:::

::: {.bi-pair}
::: {.bi-en lang="en"}
Substitute $a_k=X(e^{jk\omega_0})/N$ into the DTFS synthesis equation:
:::
::: {.bi-zh lang="zh-CN"}
把 $a_k=X(e^{jk\omega_0})/N$ 代入 DTFS 综合方程：
:::
:::

$$
\begin{aligned}
x_N[n]
&=\sum_{k\in\langle N\rangle}\frac1N
X(e^{jk\omega_0})e^{jk\omega_0n}\\
&=\frac1{2\pi}\sum_{k\in\langle N\rangle}
X(e^{jk\omega_0})e^{jk\omega_0n}\omega_0.
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
In the limit, this Riemann sum becomes an integral over one frequency interval of length $2\pi$:
:::
::: {.bi-zh lang="zh-CN"}
取极限后，该黎曼和成为长度为 $2\pi$ 的一个频率区间上的积分：
:::
:::

$$
\boxed{x[n]=\frac1{2\pi}\int_{\omega_1}^{\omega_1+2\pi}
X(e^{j\omega})e^{j\omega n}d\omega}.
$$

#### 5.1.2 DTFT Pair and Its Distinctive Features

$$
\boxed{
X(e^{j\omega})=\mathcal F\{x[n]\}
=\sum_{n=-\infty}^{\infty}x[n]e^{-j\omega n}
}
\qquad\text{(analysis)}
$$

$$
\boxed{
x[n]=\mathcal F^{-1}\{X(e^{j\omega})\}
=\frac1{2\pi}\int_{\omega_1}^{\omega_1+2\pi}
X(e^{j\omega})e^{j\omega n}d\omega
}
\qquad\text{(synthesis)}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The spectrum is continuous in $\omega$ but periodic:
:::
::: {.bi-zh lang="zh-CN"}
该频谱关于 $\omega$ 连续，但具有周期性：
:::
:::

$$
\boxed{X(e^{j(\omega+2\pi)})=X(e^{j\omega})}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
This follows directly from $e^{-j(\omega+2\pi)n}=e^{-j\omega n}$. Consequently, the inverse transform integrates over any interval of length $2\pi$, because that interval contains all distinct DT complex exponentials. The component $e^{j\omega n}$ has infinitesimal amplitude $X(e^{j\omega})d\omega/(2\pi)$.
:::
::: {.bi-zh lang="zh-CN"}
这直接来自 $e^{-j(\omega+2\pi)n}=e^{-j\omega n}$。因此，逆变换可以在任意长度为 $2\pi$ 的区间上积分，因为该区间已经包含全部不同的 DT 复指数。分量 $e^{j\omega n}$ 的无穷小幅度为 $X(e^{j\omega})d\omega/(2\pi)$。
:::
:::

::: {.bi-pair}
::: {.bi-en lang="en"}
Unlike the CTFT, the two domains are not symmetric: $x[n]$ is a discrete aperiodic sequence, while $X(e^{j\omega})$ is a continuous periodic function. This difference explains why the synthesis interval is finite and why ordinary CTFT duality does not hold inside the DTFT pair.
:::
::: {.bi-zh lang="zh-CN"}
与 CTFT 不同，两个域并不对称：$x[n]$ 是离散非周期序列，而 $X(e^{j\omega})$ 是连续周期函数。这解释了为什么综合积分区间有限，也解释了普通 CTFT 对偶性为何不能直接用于 DTFT 内部。
:::
:::

#### 5.1.3 High and Low DT Frequencies

::: {.bi-pair}
::: {.bi-en lang="en"}
Because frequencies differing by $2\pi$ are identical, low frequencies lie near $2k\pi$ and high frequencies lie near $(2k+1)\pi$:
:::
::: {.bi-zh lang="zh-CN"}
由于相差 $2\pi$ 的频率完全相同，低频位于 $2k\pi$ 附近，高频位于 $(2k+1)\pi$ 附近：
:::
:::

$$
\text{low frequency: }\omega\approx2k\pi,
\qquad
\text{high frequency: }\omega\approx(2k+1)\pi.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
At $\omega=0$ or $2\pi$, the samples vary slowly or remain constant. At $\omega=\pi$, $e^{j\pi n}=(-1)^n$ alternates at the greatest possible rate. For a period-$N$ signal, the $N$ distinct frequencies are equally spaced on the unit circle: points near $1=e^{j0}$ are low frequency and points near $-1=e^{j\pi}$ are high frequency. Accordingly, a slowly varying sequence has spectral concentration near even multiples of $\pi$, while a rapidly alternating sequence concentrates near odd multiples.
:::
::: {.bi-zh lang="zh-CN"}
在 $\omega=0$ 或 $2\pi$ 处，样本变化缓慢或保持常数；在 $\omega=\pi$ 处，$e^{j\pi n}=(-1)^n$ 以可能的最快速率交替。对周期为 $N$ 的信号，$N$ 个不同频率在单位圆上等间隔分布：靠近 $1=e^{j0}$ 的点属于低频，靠近 $-1=e^{j\pi}$ 的点属于高频。因此，缓慢变化序列的频谱集中在 $\pi$ 的偶数倍附近，而快速交替序列集中在奇数倍附近。
:::
:::

#### 5.1.4 Convergence

::: {.bi-pair}
::: {.bi-en lang="en"}
The DTFT analysis sum converges under either of two common sufficient conditions:
:::
::: {.bi-zh lang="zh-CN"}
DTFT 分析求和在以下两个常用充分条件之一成立时收敛：
:::
:::

$$
\sum_{n=-\infty}^{\infty}|x[n]|<\infty
\qquad\text{(absolute summability)}
$$

or

$$
\sum_{n=-\infty}^{\infty}|x[n]|^2<\infty
\qquad\text{(finite energy)}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Absolute summability gives ordinary uniform control of the series. Finite energy gives the transform in the mean-square sense. The synthesis integral is taken over a finite $2\pi$ interval, so it generally introduces no additional infinite-range convergence issue.
:::
::: {.bi-zh lang="zh-CN"}
绝对可和为级数提供通常意义下的收敛控制；有限能量则在均方意义下给出变换。综合积分只在有限的 $2\pi$ 区间上进行，因此通常不会额外引入无限区间的收敛问题。
:::
:::

#### 5.1.5 Unit Impulse and DC Signal

$$
\boxed{\delta[n]\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}1}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Only the $n=0$ term survives in the analysis sum. Conversely, a constant sequence has a periodic impulse-train spectrum:
:::
::: {.bi-zh lang="zh-CN"}
分析求和中只有 $n=0$ 项保留下来。反过来，常数序列具有周期冲激序列频谱：
:::
:::

$$
\boxed{
1\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
2\pi\sum_{\ell=-\infty}^{\infty}\delta(\omega-2\pi\ell)
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
To verify it, choose $[-\pi,\pi]$ as the inverse-transform interval. Only the impulse at zero lies inside:
:::
::: {.bi-zh lang="zh-CN"}
验证时选择 $[-\pi,\pi]$ 作为逆变换区间，其中只有零点处的冲激：
:::
:::

$$
\frac1{2\pi}\int_{-\pi}^{\pi}
2\pi\delta(\omega)e^{j\omega n}d\omega=1.
$$

#### 5.1.6 One-Sided Decaying Exponential

::: {.bi-pair}
::: {.bi-en lang="en"}
For $x[n]=a^nu[n]$ with $|a|<1$,
:::
::: {.bi-zh lang="zh-CN"}
对于 $x[n]=a^nu[n]$，其中 $|a|<1$，
:::
:::

$$
\begin{aligned}
X(e^{j\omega})
&=\sum_{n=0}^{\infty}a^ne^{-j\omega n}\\
&=\sum_{n=0}^{\infty}(ae^{-j\omega})^n\\
&=\boxed{\frac1{1-ae^{-j\omega}}}.
\end{aligned}
$$

$$
|X(e^{j\omega})|
=\frac1{\sqrt{1-2a\cos\omega+a^2}},
\qquad
\arg X(e^{j\omega})
=-\tan^{-1}\left(\frac{a\sin\omega}{1-a\cos\omega}\right).
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
For $a=0.5$, the magnitude is largest at $\omega=0$, so the sequence is low-frequency dominated. For $a=-0.5$, the largest magnitude moves to $\omega=\pi$. Indeed,
:::
::: {.bi-zh lang="zh-CN"}
当 $a=0.5$ 时，幅度在 $\omega=0$ 处最大，因此序列以低频为主。当 $a=-0.5$ 时，最大幅度移动到 $\omega=\pi$。事实上，
:::
:::

$$
(-0.5)^nu[n]=(-1)^n(0.5)^nu[n],
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
so multiplication by $(-1)^n=e^{j\pi n}$ shifts the spectrum by $\pi$.
:::
::: {.bi-zh lang="zh-CN"}
因此，乘以 $(-1)^n=e^{j\pi n}$ 会把频谱平移 $\pi$。
:::
:::

#### 5.1.7 Two-Sided Decaying Exponential

::: {.bi-pair}
::: {.bi-en lang="en"}
For $x[n]=a^{|n|}$ with $|a|<1$, split the sum into negative and nonnegative indices:
:::
::: {.bi-zh lang="zh-CN"}
对于 $x[n]=a^{|n|}$，其中 $|a|<1$，把求和分成负下标和非负下标两部分：
:::
:::

$$
\begin{aligned}
X(e^{j\omega})
&=\sum_{n=-\infty}^{-1}a^{-n}e^{-j\omega n}
+\sum_{n=0}^{\infty}a^ne^{-j\omega n}\\
&=\frac{ae^{j\omega}}{1-ae^{j\omega}}
+\frac1{1-ae^{-j\omega}}\\
&=\boxed{\frac{1-a^2}{1-2a\cos\omega+a^2}}.
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The sequence is real and even, so its spectrum is also real and even. Positive $a$ concentrates energy near zero; negative $a$ produces alternating samples and shifts the concentration toward $\pi$.
:::
::: {.bi-zh lang="zh-CN"}
该序列为实偶序列，因此频谱也是实偶函数。正的 $a$ 使能量集中在零频附近；负的 $a$ 使样本交替，并把频谱集中区域移向 $\pi$。
:::
:::

#### 5.1.8 Rectangular Pulse

::: {.bi-pair}
::: {.bi-en lang="en"}
Let
:::
::: {.bi-zh lang="zh-CN"}
令
:::
:::

$$
x[n]=u[n+N_1]-u[n-N_1-1]
=
\begin{cases}
1,&-N_1\le n\le N_1,\\
0,&\text{otherwise}.
\end{cases}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Using the finite geometric-series formula,
:::
::: {.bi-zh lang="zh-CN"}
使用有限几何级数公式，
:::
:::

$$
\begin{aligned}
X(e^{j\omega})
&=\sum_{n=-N_1}^{N_1}e^{-j\omega n}\\
&=e^{j\omega N_1}
\frac{1-e^{-j\omega(2N_1+1)}}{1-e^{-j\omega}}\\
&=\boxed{\frac{\sin\left((2N_1+1)\omega/2\right)}
{\sin(\omega/2)}}.
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
At $\omega=2\pi k$, evaluate by continuity to obtain $X=2N_1+1$, equal to the number of nonzero samples. The displayed spectrum repeats every $2\pi$.
:::
::: {.bi-zh lang="zh-CN"}
在 $\omega=2\pi k$ 处应按连续延拓求值，得到 $X=2N_1+1$，等于非零样本数。该频谱每隔 $2\pi$ 重复。
:::
:::

#### 5.1.9 Ideal Lowpass Transform Pair

$$
\boxed{
\frac{\sin(Wn)}{\pi n}
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
\begin{cases}
1,&2k\pi-W\le\omega\le2k\pi+W,\\
0,&2k\pi+W<\omega<(2k+2)\pi-W,
\end{cases}
}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
where $0<W<\pi$ and the $n=0$ value is defined by the limit $W/\pi$. Over the principal interval $[-\pi,\pi]$, this is a unit-height rectangle on $[-W,W]$; DTFT periodicity repeats it every $2\pi$. Direct synthesis gives, for $n\ne0$,
:::
::: {.bi-zh lang="zh-CN"}
其中 $0<W<\pi$，且 $n=0$ 处按极限定义为 $W/\pi$。在主值区间 $[-\pi,\pi]$ 上，它是 $[-W,W]$ 内高度为一的矩形；DTFT 周期性使其每隔 $2\pi$ 重复。直接作逆变换，对 $n\ne0$ 有
:::
:::

$$
\frac1{2\pi}\int_{-W}^{W}e^{j\omega n}d\omega
=\frac{e^{jWn}-e^{-jWn}}{2\pi jn}
=\frac{\sin(Wn)}{\pi n}.
$$

### 5.2 DTFT of Periodic Signals

#### 5.2.1 Complex Exponential

::: {.bi-pair}
::: {.bi-en lang="en"}
The fundamental periodic-signal transform pair is
:::
::: {.bi-zh lang="zh-CN"}
周期信号最基本的变换对是
:::
:::

$$
\boxed{
e^{j\omega_0n}
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
2\pi\sum_{\ell=-\infty}^{\infty}
\delta(\omega-\omega_0-2\pi\ell)
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The spectrum has equal-area impulses at $\omega_0,\omega_0\pm2\pi,\omega_0\pm4\pi,\ldots$. If $\omega_0\in[-\pi,\pi)$, inverse transformation over $[-\pi,\pi]$ contains one impulse:
:::
::: {.bi-zh lang="zh-CN"}
频谱在 $\omega_0,\omega_0\pm2\pi,\omega_0\pm4\pi,\ldots$ 处具有等面积冲激。若 $\omega_0\in[-\pi,\pi)$，则在 $[-\pi,\pi]$ 上作逆变换时只包含一个冲激：
:::
:::

$$
\frac1{2\pi}\int_{-\pi}^{\pi}
2\pi\delta(\omega-\omega_0)e^{j\omega n}d\omega
=e^{j\omega_0n}.
$$

#### 5.2.2 General Periodic Sequence

::: {.bi-pair}
::: {.bi-en lang="en"}
Let a period-$N$ sequence have DTFS representation
:::
::: {.bi-zh lang="zh-CN"}
设周期为 $N$ 的序列具有 DTFS 表示
:::
:::

$$
x_N[n]=\sum_{k=0}^{N-1}a_ke^{jk\omega_0n},
\qquad \omega_0=\frac{2\pi}{N}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Transform each exponential and use the periodicity $a_{k+\ell N}=a_k$:
:::
::: {.bi-zh lang="zh-CN"}
分别变换每个复指数，并使用 $a_{k+\ell N}=a_k$ 的周期性：
:::
:::

$$
\begin{aligned}
X_N(e^{j\omega})
&=2\pi\sum_{k=0}^{N-1}a_k
\sum_{\ell=-\infty}^{\infty}
\delta(\omega-k\omega_0-2\pi\ell)\\
&=2\pi\sum_{k=0}^{N-1}\sum_{\ell=-\infty}^{\infty}
a_{k+\ell N}\delta(\omega-(k+\ell N)\omega_0)\\
&=\boxed{2\pi\sum_{m=-\infty}^{\infty}
a_m\delta(\omega-m\omega_0)}.
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Thus a periodic DT sequence has a $2\pi$-periodic impulse spectrum. Within any $2\pi$ interval there are $N$ harmonic impulses, and the impulse at $k\omega_0$ has area $2\pi a_k$.
:::
::: {.bi-zh lang="zh-CN"}
因此，周期 DT 序列具有 $2\pi$ 周期冲激频谱。任意 $2\pi$ 区间内有 $N$ 个谐波冲激，位于 $k\omega_0$ 处的冲激面积为 $2\pi a_k$。
:::
:::

::: {.bi-pair}
::: {.bi-en lang="en"}
The result is also verified directly by inverse transformation. Choose the interval $[-\pi/N,\,2\pi-\pi/N]$, which contains the impulses for $k=0,\ldots,N-1$:
:::
::: {.bi-zh lang="zh-CN"}
也可以通过逆变换直接验证。选择区间 $[-\pi/N,\,2\pi-\pi/N]$，其中包含 $k=0,\ldots,N-1$ 对应的冲激：
:::
:::

$$
\begin{aligned}
\frac1{2\pi}\int_{-\pi/N}^{2\pi-\pi/N}
X_N(e^{j\omega})e^{j\omega n}d\omega
&=\sum_{k=0}^{N-1}a_ke^{jk\omega_0n}\\
&=x_N[n].
\end{aligned}
$$

#### 5.2.3 Sinusoid

::: {.bi-pair}
::: {.bi-en lang="en"}
Use Euler's identity:
:::
::: {.bi-zh lang="zh-CN"}
使用 Euler 恒等式：
:::
:::

$$
x[n]=\cos(\omega_0n+\phi)
=\frac{e^{j\phi}}{2}e^{j\omega_0n}
+\frac{e^{-j\phi}}{2}e^{-j\omega_0n}.
$$

$$
\boxed{
X(e^{j\omega})
=\pi\sum_{\ell=-\infty}^{\infty}
\left[
e^{j\phi}\delta(\omega-\omega_0-2\pi\ell)
+e^{-j\phi}\delta(\omega+\omega_0-2\pi\ell)
\right]
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The positive-frequency impulse train has phase $\phi$ and the negative-frequency train has phase $-\phi$. Both repeat every $2\pi$.
:::
::: {.bi-zh lang="zh-CN"}
正频率冲激序列的相位为 $\phi$，负频率冲激序列的相位为 $-\phi$；二者都以 $2\pi$ 为周期重复。
:::
:::

#### 5.2.4 Periodic Impulse Train

::: {.bi-pair}
::: {.bi-en lang="en"}
For
:::
::: {.bi-zh lang="zh-CN"}
对于
:::
:::

$$
x[n]=\sum_{r=-\infty}^{\infty}\delta[n-rN],
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
the DTFS coefficients are $a_k=1/N$. Hence
:::
::: {.bi-zh lang="zh-CN"}
其 DTFS 系数为 $a_k=1/N$，因此
:::
:::

$$
\boxed{
\sum_{r=-\infty}^{\infty}\delta[n-rN]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
\frac{2\pi}{N}\sum_{k=-\infty}^{\infty}
\delta\left(\omega-k\frac{2\pi}{N}\right)
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
A period-$N$ impulse train in time therefore produces a frequency-domain impulse train spaced by $2\pi/N$, with impulse area $2\pi/N$.
:::
::: {.bi-zh lang="zh-CN"}
因此，时域中周期为 $N$ 的冲激序列会产生频域间隔为 $2\pi/N$、每个冲激面积为 $2\pi/N$ 的冲激序列。
:::
:::

### 5.3 Properties of the DTFT

#### 5.3.1 Periodicity and Linearity

$$
\boxed{X(e^{j(\omega+2\pi)})=X(e^{j\omega})}.
$$

$$
ax[n]+by[n]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
aX(e^{j\omega})+bY(e^{j\omega}).
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Periodicity is a special DT property caused by the frequency periodicity of $e^{j\omega n}$. Linearity follows immediately by distributing the analysis sum across the linear combination.
:::
::: {.bi-zh lang="zh-CN"}
周期性是由 $e^{j\omega n}$ 关于频率的周期性引起的 DT 特有性质。线性性则由分析求和对线性组合的分配律直接得到。
:::
:::

#### 5.3.2 Time and Frequency Shifts

$$
\boxed{
x[n-n_0]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
e^{-j\omega n_0}X(e^{j\omega})
}.
$$

$$
\boxed{
e^{j\omega_0n}x[n]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
X(e^{j(\omega-\omega_0)})
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
A time shift leaves the magnitude unchanged and adds the linear phase $-\omega n_0$. Modulation by $e^{j\omega_0n}$ shifts the spectrum by $\omega_0$, with the result understood modulo $2\pi$.
:::
::: {.bi-zh lang="zh-CN"}
时间移位不改变幅度，只增加线性相位 $-\omega n_0$。乘以 $e^{j\omega_0n}$ 会把频谱平移 $\omega_0$，且结果按模 $2\pi$ 理解。
:::
:::

##### Highpass Filtering Implemented with a Lowpass Filter

::: {.bi-pair}
::: {.bi-en lang="en"}
Shifting a DT lowpass response by $\pi$ converts it into a highpass response:
:::
::: {.bi-zh lang="zh-CN"}
把 DT 低通响应平移 $\pi$ 会得到高通响应：
:::
:::

$$
H_{\mathrm{hp}}(e^{j\omega})
=H_{\mathrm{lp}}(e^{j(\omega-\pi)})
\quad\Longleftrightarrow\quad
h_{\mathrm{hp}}[n]=e^{j\pi n}h_{\mathrm{lp}}[n]
=(-1)^nh_{\mathrm{lp}}[n].
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
If the unit-gain lowpass cutoff is $\omega_c$, the shifted highpass cutoff is $\pi-\omega_c$ within the principal frequency interval.
:::
::: {.bi-zh lang="zh-CN"}
若单位增益低通的截止频率为 $\omega_c$，则在主值频率区间内，移位后高通的截止频率为 $\pi-\omega_c$。
:::
:::

::: {.bi-pair}
::: {.bi-en lang="en"}
Therefore highpass filtering can be implemented with a fixed lowpass filter in three steps:

1. Modulate the input: $x_1[n]=(-1)^nx[n]$, exchanging low and high frequencies.
2. Lowpass filter: $y_1[n]=x_1[n]*h_{\mathrm{lp}}[n]$.
3. Modulate back: $y[n]=(-1)^ny_1[n]$.

The output equals $x[n]*h_{\mathrm{hp}}[n]$.
:::
::: {.bi-zh lang="zh-CN"}
因此，可以用固定低通滤波器按三个步骤实现高通滤波：

1. 调制输入：$x_1[n]=(-1)^nx[n]$，交换低频与高频。
2. 低通滤波：$y_1[n]=x_1[n]*h_{\mathrm{lp}}[n]$。
3. 反向调制：$y[n]=(-1)^ny_1[n]$。

所得输出等于 $x[n]*h_{\mathrm{hp}}[n]$。
:::
:::

#### 5.3.3 Time Reversal, Conjugation, and Symmetry

$$
x[-n]\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}X(e^{-j\omega}),
$$

$$
x^*[n]\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}X^*(e^{-j\omega}).
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
For example, the conjugation property follows from
:::
::: {.bi-zh lang="zh-CN"}
例如，共轭性质可由下式得到：
:::
:::

$$
\begin{aligned}
\mathcal F\{x^*[n]\}
&=\sum_nx^*[n]e^{-j\omega n}\\
&=\left(\sum_nx[n]e^{j\omega n}\right)^*
=X^*(e^{-j\omega}).
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The main symmetry consequences are:
:::
::: {.bi-zh lang="zh-CN"}
主要对称性结论为：
:::
:::

$$
x[n]\text{ real}
\quad\Longleftrightarrow\quad
X(e^{-j\omega})=X^*(e^{j\omega}),
$$

$$
x[n]\text{ even}\Longleftrightarrow X(e^{j\omega})\text{ even},
\qquad
x[n]\text{ odd}\Longleftrightarrow X(e^{j\omega})\text{ odd}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Thus a real-even sequence has a real-even spectrum, while a real-odd sequence has a purely imaginary odd spectrum. The pair $a^{|n|}\leftrightarrow(1-a^2)/(1-2a\cos\omega+a^2)$ illustrates the real-even case.
:::
::: {.bi-zh lang="zh-CN"}
因此，实偶序列具有实偶频谱，而实奇序列具有纯虚奇频谱。变换对 $a^{|n|}\leftrightarrow(1-a^2)/(1-2a\cos\omega+a^2)$ 正是实偶情形的例子。
:::
:::

#### 5.3.4 First Difference and Accumulation

::: {.bi-pair}
::: {.bi-en lang="en"}
Linearity and time shifting give the backward-difference property:
:::
::: {.bi-zh lang="zh-CN"}
由线性性与时间移位性质可得后向差分性质：
:::
:::

$$
\boxed{
x[n]-x[n-1]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
(1-e^{-j\omega})X(e^{j\omega})
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The inverse operation is the running sum
:::
::: {.bi-zh lang="zh-CN"}
逆运算是运行和
:::
:::

$$
y[n]=\sum_{m=-\infty}^{n}x[m].
$$

$$
\boxed{
Y(e^{j\omega})
=\frac{X(e^{j\omega})}{1-e^{-j\omega}}
+\pi X(e^{j0})
\sum_{k=-\infty}^{\infty}\delta(\omega-2\pi k)
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The quotient is determined by the difference equation $y[n]-y[n-1]=x[n]$. Differencing loses a DC component, so the impulse train restores the constant level. The running sum approaches $X(e^{j0})$ as $n\to\infty$; its midpoint DC value is $X(e^{j0})/2$, which produces the coefficient $\pi X(e^{j0})$.
:::
::: {.bi-zh lang="zh-CN"}
商项由差分方程 $y[n]-y[n-1]=x[n]$ 决定。差分会丢失直流分量，因此冲激序列用于恢复常数电平。运行和在 $n\to\infty$ 时趋于 $X(e^{j0})$，其中点直流值为 $X(e^{j0})/2$，从而产生系数 $\pi X(e^{j0})$。
:::
:::

::: {.bi-pair}
::: {.bi-en lang="en"}
Since $u[n]=\sum_{m=-\infty}^{n}\delta[m]$ and $\delta[n]\leftrightarrow1$,
:::
::: {.bi-zh lang="zh-CN"}
由于 $u[n]=\sum_{m=-\infty}^{n}\delta[m]$ 且 $\delta[n]\leftrightarrow1$，
:::
:::

$$
\boxed{
u[n]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
\frac1{1-e^{-j\omega}}
+\pi\sum_{k=-\infty}^{\infty}\delta(\omega-2\pi k)
}.
$$

#### 5.3.5 Time Expansion

::: {.bi-pair}
::: {.bi-en lang="en"}
The CT scaling expression $x(at)$ has no direct DT counterpart: $x[an]$ is undefined for noninteger $a$, and for integer $a>1$ it discards samples. A valid DT expansion by a positive integer $k$ inserts $k-1$ zeros:
:::
::: {.bi-zh lang="zh-CN"}
CT 缩放表达式 $x(at)$ 在 DT 中没有直接对应：非整数 $a$ 会使 $x[an]$ 无定义，而整数 $a>1$ 又会丢弃样本。有效的 DT 整数 $k$ 倍扩展是在相邻样本间插入 $k-1$ 个零：
:::
:::

$$
x_{(k)}[n]=
\begin{cases}
x[n/k],&n\text{ is a multiple of }k,\\
0,&\text{otherwise}.
\end{cases}
$$

$$
\boxed{
x_{(k)}[n]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
X(e^{jk\omega})
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Proof: only $n=k\ell$ contributes,
:::
::: {.bi-zh lang="zh-CN"}
证明：只有 $n=k\ell$ 的项有贡献，
:::
:::

$$
\sum_nx_{(k)}[n]e^{-j\omega n}
=\sum_{\ell=-\infty}^{\infty}x[\ell]e^{-jk\omega\ell}
=X(e^{jk\omega}).
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Time expansion compresses each spectral feature by $k$. Since $X(e^{j\omega})$ is $2\pi$-periodic, $X(e^{jk\omega})$ has period $2\pi/k$ and therefore displays $k$ compressed copies in a principal $2\pi$ interval. The lecture example shows the original sequence, its factors-$2$ and $3$ zero-inserted expansions, and the corresponding two and three compressed spectral repetitions.
:::
::: {.bi-zh lang="zh-CN"}
时间扩展会把每个频谱特征压缩 $k$ 倍。由于 $X(e^{j\omega})$ 以 $2\pi$ 为周期，$X(e^{jk\omega})$ 的周期变为 $2\pi/k$，因此在一个主值 $2\pi$ 区间内出现 $k$ 个压缩副本。课件例图分别展示了原序列、插零后的二倍与三倍扩展，以及对应的两个和三个压缩频谱重复。
:::
:::

#### 5.3.6 Differentiation in Frequency

$$
\boxed{
nx[n]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
j\frac{dX(e^{j\omega})}{d\omega}
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Differentiate the analysis equation term by term:
:::
::: {.bi-zh lang="zh-CN"}
对分析方程逐项求导：
:::
:::

$$
\begin{aligned}
\frac{dX(e^{j\omega})}{d\omega}
&=\frac{d}{d\omega}
\sum_{n=-\infty}^{\infty}x[n]e^{-j\omega n}\\
&=-j\sum_{n=-\infty}^{\infty}nx[n]e^{-j\omega n}.
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Multiplication by $n$ in time therefore differentiates the spectrum and multiplies it by $j$. Repeated multiplication by $n^r$ corresponds to $j^r$ times the $r$th frequency derivative, whenever the differentiated series is well defined.
:::
::: {.bi-zh lang="zh-CN"}
因此，时域乘以 $n$ 对应频谱求导并乘以 $j$。只要求导后的级数有定义，时域乘以 $n^r$ 就对应频域的 $r$ 阶导数乘以 $j^r$。
:::
:::

#### 5.3.7 Parseval's Relation

$$
\boxed{
\sum_{n=-\infty}^{\infty}|x[n]|^2
=\frac1{2\pi}\int_{\omega_1}^{\omega_1+2\pi}
|X(e^{j\omega})|^2d\omega
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The left side is total signal energy. The quantity $|X(e^{j\omega})|^2$ is the energy-density spectrum with respect to angular frequency. If ordinary frequency is $f=\omega/(2\pi)$, then $d\omega/(2\pi)=df$.
:::
::: {.bi-zh lang="zh-CN"}
左侧是信号总能量。$|X(e^{j\omega})|^2$ 是关于角频率的能量密度谱。若普通频率为 $f=\omega/(2\pi)$，则 $d\omega/(2\pi)=df$。
:::
:::

::: {.bi-pair}
::: {.bi-en lang="en"}
To prove the relation, substitute the inverse transform of $x^*[n]$:
:::
::: {.bi-zh lang="zh-CN"}
证明时，把 $x^*[n]$ 的逆变换代入：
:::
:::

$$
\begin{aligned}
\sum_n|x[n]|^2
&=\sum_nx[n]x^*[n]\\
&=\sum_nx[n]\left[
\frac1{2\pi}\int_{2\pi}
X(e^{j\omega})e^{j\omega n}d\omega
\right]^*\\
&=\frac1{2\pi}\int_{2\pi}
X^*(e^{j\omega})
\left[\sum_nx[n]e^{-j\omega n}\right]d\omega\\
&=\frac1{2\pi}\int_{2\pi}|X(e^{j\omega})|^2d\omega.
\end{aligned}
$$

### 5.4 Convolution Property

#### 5.4.1 Time Convolution Becomes Frequency Multiplication

$$
\boxed{
y[n]=x[n]*h[n]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
Y(e^{j\omega})=X(e^{j\omega})H(e^{j\omega})
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Starting from the definition of convolution,
:::
::: {.bi-zh lang="zh-CN"}
从卷积定义出发，
:::
:::

$$
\begin{aligned}
Y(e^{j\omega})
&=\sum_n\left[\sum_kx[k]h[n-k]\right]e^{-j\omega n}\\
&=\sum_kx[k]\sum_nh[n-k]e^{-j\omega n}.
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Let $m=n-k$. Then
:::
::: {.bi-zh lang="zh-CN"}
令 $m=n-k$，则
:::
:::

$$
\begin{aligned}
\sum_nh[n-k]e^{-j\omega n}
&=e^{-j\omega k}\sum_mh[m]e^{-j\omega m}\\
&=e^{-j\omega k}H(e^{j\omega}),
\end{aligned}
$$

$$
Y(e^{j\omega})
=H(e^{j\omega})\sum_kx[k]e^{-j\omega k}
=H(e^{j\omega})X(e^{j\omega}).
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The property is valid whenever the involved sums and transforms are well defined. It is the transform-domain counterpart of DT convolution and is analogous to the CTFT convolution property; structurally, it is also dual to the multiplication property of the CT Fourier series.
:::
::: {.bi-zh lang="zh-CN"}
只要相关求和与变换有定义，该性质就成立。它是 DT 卷积在变换域中的对应关系，与 CTFT 卷积性质类似；从结构上看，它还与 CT 傅里叶级数的乘法性质互为对偶。
:::
:::

#### 5.4.2 Frequency Response of an LTI System

::: {.bi-pair}
::: {.bi-en lang="en"}
An LTI system is completely characterized in time by $h[n]$ and, when its DTFT exists, completely characterized in frequency by
:::
::: {.bi-zh lang="zh-CN"}
LTI 系统在时域中由 $h[n]$ 完整表征；当其 DTFT 存在时，在频域中由下式完整表征：
:::
:::

$$
\boxed{H(e^{j\omega})=\mathcal F\{h[n]\}}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
A sufficient condition is BIBO stability,
:::
::: {.bi-zh lang="zh-CN"}
一个充分条件是 BIBO 稳定性：
:::
:::

$$
\sum_{n=-\infty}^{\infty}|h[n]|<\infty.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Generalized transforms also permit systems such as the accumulator $h[n]=u[n]$. Instead of directly evaluating $x*h$, one may use
:::
::: {.bi-zh lang="zh-CN"}
广义变换还允许处理累加器 $h[n]=u[n]$ 等系统。与其直接计算 $x*h$，可以使用
:::
:::

$$
Y(e^{j\omega})=X(e^{j\omega})H(e^{j\omega}),
\qquad
H(e^{j\omega})=\frac{Y(e^{j\omega})}{X(e^{j\omega})}
\quad(X\ne0).
$$

$$
H(e^{j\omega})=|H(e^{j\omega})|e^{j\angle H(e^{j\omega})}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
At each frequency, $|H|$ supplies the amplitude gain and $\angle H$ supplies the phase shift. This is why the frequency response provides a simple and insightful system description.
:::
::: {.bi-zh lang="zh-CN"}
在每个频率处，$|H|$ 给出幅度增益，$\angle H$ 给出相位移动。因此，频率响应能够以简单而直观的方式描述系统。
:::
:::

### 5.5 Multiplication Property

$$
\boxed{
x[n]y[n]
\mathrel{\overset{\mathrm{DTFT}}{\longleftrightarrow}}
\frac1{2\pi}
\left[X(e^{j\omega})\circledast_{2\pi}Y(e^{j\omega})\right]
}
$$

$$
\boxed{
\mathcal F\{x[n]y[n]\}
=\frac1{2\pi}
\int_{\omega_1}^{\omega_1+2\pi}
X(e^{j\theta})Y(e^{j(\omega-\theta)})d\theta
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Because both spectra are $2\pi$-periodic, the frequency-domain operation is periodic convolution over any interval of length $2\pi$, denoted by $\circledast_{2\pi}$. The factor $1/(2\pi)$ comes from the inverse-transform normalization.
:::
::: {.bi-zh lang="zh-CN"}
由于两个频谱都以 $2\pi$ 为周期，频域运算是在任意长度为 $2\pi$ 的区间上进行的周期卷积，记作 $\circledast_{2\pi}$。因子 $1/(2\pi)$ 来自逆变换的归一化。
:::
:::

::: {.bi-pair}
::: {.bi-en lang="en"}
Proof: insert the inverse transform of $x[n]$ into the transform of the product:
:::
::: {.bi-zh lang="zh-CN"}
证明：把 $x[n]$ 的逆变换代入乘积的变换：
:::
:::

$$
\begin{aligned}
\mathcal F\{x[n]y[n]\}
&=\sum_n
\left[\frac1{2\pi}\int_{2\pi}
X(e^{j\theta})e^{j\theta n}d\theta\right]
y[n]e^{-j\omega n}\\
&=\frac1{2\pi}\int_{2\pi}X(e^{j\theta})
\left[\sum_ny[n]e^{-j(\omega-\theta)n}\right]d\theta\\
&=\frac1{2\pi}\int_{2\pi}
X(e^{j\theta})Y(e^{j(\omega-\theta)})d\theta.
\end{aligned}
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Thus convolution in time corresponds to multiplication in frequency, whereas multiplication in time corresponds to periodic convolution in frequency.
:::
::: {.bi-zh lang="zh-CN"}
因此，时域卷积对应频域相乘，而时域相乘对应频域周期卷积。
:::
:::

### 5.6 Duality in Fourier Analysis

#### 5.6.1 Review of CTFT Duality

::: {.bi-pair}
::: {.bi-en lang="en"}
For the CTFT, both variables are continuous and the analysis and synthesis equations have the same form apart from the sign and the factor $1/(2\pi)$. Consequently,
:::
::: {.bi-zh lang="zh-CN"}
对于 CTFT，两个变量都是连续的，分析与综合方程除了指数符号和因子 $1/(2\pi)$ 外具有相同形式。因此，
:::
:::

$$
\boxed{
x(t)\mathrel{\overset{\mathrm{CTFT}}{\longleftrightarrow}}X(j\omega)
\quad\Longrightarrow\quad
X(t)\mathrel{\overset{\mathrm{CTFT}}{\longleftrightarrow}}2\pi x(-\omega)
}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
One way to see the variable exchange is to begin with
:::
::: {.bi-zh lang="zh-CN"}
观察这种变量交换的一种方法，是从下式出发：
:::
:::

$$
f(r)=\int_{-\infty}^{\infty}g(\tau)e^{-jr\tau}d\tau.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
Setting $\tau=t$ and $r=\omega$ gives $g(t)\leftrightarrow f(\omega)$. Reinterpreting $\tau=-\omega$ and $r=t$, and then matching the inverse-transform normalization, gives $f(t)\leftrightarrow2\pi g(-\omega)$.
:::
::: {.bi-zh lang="zh-CN"}
令 $\tau=t$、$r=\omega$，得到 $g(t)\leftrightarrow f(\omega)$。再把变量重新解释为 $\tau=-\omega$、$r=t$，并匹配逆变换的归一化因子，即得到 $f(t)\leftrightarrow2\pi g(-\omega)$。
:::
:::

::: {.bi-pair}
::: {.bi-en lang="en"}
For example,
:::
::: {.bi-zh lang="zh-CN"}
例如，
:::
:::

$$
u(t+a)-u(t-a)
\mathrel{\overset{\mathrm{CTFT}}{\longleftrightarrow}}
\frac{2\sin(a\omega)}{\omega}
$$

implies

$$
\frac{2\sin(at)}{t}
\mathrel{\overset{\mathrm{CTFT}}{\longleftrightarrow}}
2\pi[u(\omega+a)-u(\omega-a)].
$$

#### 5.6.2 Why DTFT Has No Internal Time-Frequency Duality

::: {.bi-pair}
::: {.bi-en lang="en"}
No directly analogous duality exists between the DTFT analysis and synthesis equations. The time-domain object is a discrete aperiodic sequence, but the frequency-domain object is a continuous periodic function. Exchanging their variables would change the mathematical type of the signal.
:::
::: {.bi-zh lang="zh-CN"}
DTFT 的分析与综合方程之间不存在直接类似的内部对偶性。时域对象是离散非周期序列，而频域对象是连续周期函数；交换二者变量会改变信号的数学类型。
:::
:::

#### 5.6.3 Duality Between DTFT and CTFS

::: {.bi-pair}
::: {.bi-en lang="en"}
The appropriate duality is instead between the DTFT and the continuous-time Fourier series:
:::
::: {.bi-zh lang="zh-CN"}
合适的对偶关系存在于 DTFT 与连续时间傅里叶级数之间：
:::
:::

| Representation | Original domain | Transform domain |
| --- | --- | --- |
| DTFT | discrete, generally aperiodic sequence | continuous, $2\pi$-periodic function |
| CTFS | continuous periodic function | discrete, generally aperiodic coefficient sequence |

::: {.bi-pair}
::: {.bi-en lang="en"}
Compare the pairs
:::
::: {.bi-zh lang="zh-CN"}
比较下列两组方程：
:::
:::

$$
X(e^{j\omega})=\sum_{n=-\infty}^{\infty}x[n]e^{-j\omega n},
\qquad
x[n]=\frac1{2\pi}\int_{2\pi}X(e^{j\omega})e^{j\omega n}d\omega,
$$

$$
x(t)=\sum_{k=-\infty}^{\infty}a_ke^{jk\omega_0t},
\qquad
a_k=\frac1T\int_Tx(t)e^{-jk\omega_0t}dt,
\qquad \omega_0=\frac{2\pi}{T}.
$$

::: {.bi-pair}
::: {.bi-en lang="en"}
The DTFT spectrum is itself a continuous periodic function and can therefore be viewed through a CT Fourier-series representation whose coefficients are, up to normalization and an index reversal depending on the chosen sign convention, the original sequence samples. Conversely, a CT periodic signal has a discrete coefficient sequence. This discrete/continuous and aperiodic/periodic exchange is the true duality highlighted by the lecture.
:::
::: {.bi-zh lang="zh-CN"}
DTFT 频谱本身就是连续周期函数，因此可以用 CT 傅里叶级数表示；其系数在归一化后，并根据所选指数符号约定可能再进行下标反转，就对应原序列样本。反过来，CT 周期信号具有离散系数序列。这种“离散/连续”与“非周期/周期”的交换，才是课件强调的真正对偶关系。
:::
:::

### 5.7 Scope Note on Difference-Equation Systems

::: {.bi-pair}
::: {.bi-en lang="en"}
The opening agenda labels “Systems Characterized by Linear Constant-Coefficient Difference Equation” as Section 5.6; the later agenda inserts duality as Section 5.6 and renumbers the difference-equation topic as Section 5.7. In the supplied Lecture 15 deck, the lecture ends after the DTFT–CTFS duality discussion and contains no slides deriving the difference-equation frequency response. Therefore, no additional formulas are introduced here beyond the LTI frequency-response framework in Section 5.4.
:::
::: {.bi-zh lang="zh-CN"}
开篇目录把“由线性常系数差分方程描述的系统”标为第 5.6 节；后续目录插入“对偶性”作为第 5.6 节，并把差分方程主题顺延为第 5.7 节。然而，所提供的 Lecture 15 在讨论 DTFT–CTFS 对偶性后即结束，没有包含推导差分方程频率响应的幻灯片。因此，本节不额外引入课件中未出现的公式，只保留第 5.4 节已经建立的 LTI 频率响应框架。
:::
:::

### 5.8 Chapter Summary

::: {.bi-pair}
::: {.bi-en lang="en"}
- The DTFT represents an aperiodic sequence using a continuum of DT complex exponentials over one $2\pi$ frequency interval.
- A DTFT is continuous in frequency and periodic with period $2\pi$.
- Frequencies near $2k\pi$ are low; frequencies near $(2k+1)\pi$ are high.
- Periodic DT signals have periodic impulse spectra whose areas are determined by their DTFS coefficients.
- Time shifting produces linear phase, modulation shifts frequency, and multiplication by $(-1)^n$ exchanges low and high frequencies.
- Differencing multiplies the spectrum by $1-e^{-j\omega}$; accumulation divides by this factor and restores the DC impulse train.
- Zero-insertion time expansion compresses and repeats the spectrum.
- Parseval's relation expresses conservation of signal energy.
- Time convolution becomes frequency multiplication, and time multiplication becomes $2\pi$-periodic frequency convolution.
- DTFT is not internally self-dual; its natural dual partner is the CT Fourier series.
:::
::: {.bi-zh lang="zh-CN"}
- DTFT 在一个 $2\pi$ 频率区间内使用连续分布的 DT 复指数表示非周期序列。
- DTFT 关于频率连续，并以 $2\pi$ 为周期。
- $2k\pi$ 附近是低频，$(2k+1)\pi$ 附近是高频。
- 周期 DT 信号具有周期冲激频谱，各冲激面积由 DTFS 系数决定。
- 时间移位产生线性相位，调制产生频移，乘以 $(-1)^n$ 会交换低频与高频。
- 差分把频谱乘以 $1-e^{-j\omega}$；累加除以该因子并恢复直流冲激序列。
- 插零时间扩展会压缩并重复频谱。
- Parseval 关系表达信号能量守恒。
- 时域卷积对应频域相乘，时域相乘对应频域 $2\pi$ 周期卷积。
- DTFT 内部不具有自对偶性，其自然对偶对象是 CT 傅里叶级数。
:::
:::
