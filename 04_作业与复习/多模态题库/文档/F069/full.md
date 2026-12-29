## 第八章 Laplace 变换

自测题

## 1. 单项选择题

(1) 设 $f(t) = e^{-t} u(t - 1)$ , 则 $L[f(t)] = (\quad)$ (A) $\frac{e^{-(s-1)}}{s-1}$ (B) $\frac{e^{-(s+1)}}{s+1}$ (C) $\frac{e^{-s}}{s-1}$ (D) $\frac{e^{-s}}{s+1}$

(2) 函数 $\delta(2 - t)$ 的 Laplace 变换 $L[\delta(2 - t)] = (\quad)$

(A) 等于1 (B) 等于 $e^{2s}$ (C) 等于 $e^{-2s}$ (D) 不存在

(3) 设 $f(t) = \sin \left( t - \frac{\pi}{3} \right)$ , 则 $L[f(t)] = (\quad)$ (A) $\frac{1 - \sqrt{3}s}{2(1 + s^2)}$ (B) $\frac{s - \sqrt{3}}{2(s^2 + 1)}$

## 复变函数

(C) $\frac{e^{-\frac{\pi}{3}s}}{1+s^{2}}$

(D) $\frac{s}{s^2 + 1} e^{-\frac{\pi}{3}s}$

(4) 设 $L[f(t)] = F(s)$ , 则 $L[\int_{0}^{t}(t - 2)e^{2t}f(t)\mathrm{d}t] = (\quad)$ (A) $-\frac{1}{s}[F'(s - 2) + 2F(s - 2)]$ (B) $-\frac{1}{s}[F'(s + 2) + 2F(s + 2)]$ (C) $\frac{1}{s}[F'(s - 2) - 2F(s - 2)]$ (D) $\frac{1}{s}[F'(s + 2) - 2F(s + 2)]$

复变函数

(5)设a,k,m均为正常数,则下列变换中,正确的是( )

(A) $L[e^{-at}\cos kt]=\frac{s-a}{(s-a)^{2}+k^{2}}$ (B) $L[e^{-at}\delta(t)]=1$ (C) $L[t^{m}e^{at}]=\frac{(m-1)!}{(s+a)^{m}}$ (D) $L[u(kt-m)]=\frac{1}{s}e^{-\frac{k}{m}s}$

## 复变函数

(6) 函数 $\frac{s^2}{s^2 + 1}$ 的 Laplace 逆变换 $L^{-1}[\frac{s^2}{s^2 + 1}] = (\quad)$ (A) $\delta(t) + \cos t$ (B) $\delta(t) - \cos t$ (C) $\delta(t) + \sin t$ (D) $\delta(t) - \sin t$

(7) 函数 $\frac{2e^{-s} - e^{-2s}}{s}$ 的 Laplace 逆变换 $L^{-1}\left[\frac{2e^{-s} - e^{-2s}}{s}\right]$ = ( )

(A) $u(t - 2) - 2u(t - 1)$ (B) $u(t - 1) - 2u(t - 2)$ (C) $2u(t - 1) - u(t - 2)$ (D) $2u(t - 2) - u(t - 1)$

复变函数

(8) 设 $\mathrm{L}[f(t)] = F(s)$ , 则下列公式中, 不正确的是 ( )  
(A) $f(t) = \frac{(-1)^n}{t^n} \mathrm{L}^{-1}[F^{(n)}(s)]$ (B) $f'(t) = \mathrm{L}^{-1}[sF(s)] - f(0)\delta(t)$ (C) $\int_{0}^{t} f(t) \mathrm{d}t = \mathrm{L}^{-1}[\frac{F(s)}{s}]$ (D) $e^{at} f(t) = \mathrm{L}^{-1}[F(s + a)]$

复变函数

(9)利用Laplace变换的性质,实积分 $\int_{0}^{\infty}te^{-at}\sin btdt(a > 0)$ 的值为( )
(A) $\frac{b^2 - a^2}{(a^2 + b^2)^2}$ (B) $\frac{a^2 - b^2}{(a^2 + b^2)^2}$ (C) $\frac{2ab}{(a^2 + b^2)^2}$ (D) $\frac{-2ab}{(a^2 + b^2)^2}$

2. 填空题

(1)设L[f(t)]=F(s),a>0,则L[e $^{-\frac{t}{a}}$ f( $\frac{t}{a}$ )]=

(2)设 $f(t)=\frac{2}{t}(1-\cos at)$ ，则L[f(t)]=\_\_\_\_.

(3)函数 $\frac{s + 1}{(s + 2)^4}$ 的Laplace逆变换 $\mathrm{L}^{-1}[\frac{s + 1}{(s + 2)^4} ]$ $=$ \_\_\_\_.

(4)函数 $\ln\frac{s^{2}+1}{s(s+1)}$ 的 Laplace 逆变换 $L^{-1}[\ln\frac{s^{2}+1}{s(s+1)}]$ = \_\_\_\_.

3求下列函数的Laplace变换：

(1) $f(t) = |\sin t|$ ; (2) $f(t) = e^{-5t} \int_{0}^{t} \frac{\sin 2t}{t} dt$ .

4求下列函数的Laplace逆变换：

(1) $F(s)=\frac{s^{3}+8s^{2}+26s+22}{s^{3}+7s^{2}+14s+8};$

(2) $F(s)=\frac{4a^{3}}{s^{4}+4a^{4}}(a>0).$

5 求解积分方程

$$
1 - 2 \sin t = y (t) + \int_ {0} ^ {t} e ^ {2 (t - \tau)} y (\tau) \mathrm{d} \tau .
$$

复变函数

6 求微分方程组

$$
\left\{ \begin{array}{l} x ^ {\prime \prime} (t) - x (t) - 2 y ^ {\prime} (t) = e ^ {t} \\ x ^ {\prime} (t) - y ^ {\prime \prime} (t) - 2 y (t) = t ^ {2} \end{array} \right.
$$

满足初始条件 $x(0) = -\frac{3}{2}, x'(0) = \frac{1}{2}, y(0) = 1,$ $y'(0) = -\frac{1}{2}$ 的解.

复变函数

## 答案

1. 单项选择题
(1) B (2) C (3) A (4) A (5) B
(6) B (7) D (8) C (9) D (10) C

2. 填空题
(1) $aF(as + 1)$ (2) $\ln\frac{s^{2} + a^{2}}{s^{2}}$ (3) $\frac{1}{2}t^{2}e^{-2t} - \frac{1}{6}t^{3}e^{-2t}$ (4) $\frac{1}{t}(1+e^{-t}-2\cos t)$

复变函数

3.(1)注意到 $f(t)$ 是以 $\pi$ 为周期的函数

$$
\begin{array}{r l} & {\mathrm{L} [ f (t) ] = \frac {1}{1 - e ^ {- \pi s}} \int_ {0} ^ {\pi} | \sin t | e ^ {- s t} \mathrm{d} t} \\ & {\qquad = \frac {1}{1 - e ^ {- \pi s}} \int_ {0} ^ {\pi} \sin t e ^ {- s t} \mathrm{d} t} \\ & {\qquad = \frac {1}{1 - e ^ {- \pi s}} [ \frac {e ^ {- s t}}{1 + s ^ {2}} (- s \sin t - \cos t) \Big | _ {t = 0} ^ {t = \pi}} \\ & {\qquad = \frac {1}{1 - e ^ {- \pi s}} \frac {e ^ {- \pi s} + 1}{1 + s ^ {2}}} \end{array}
$$

复变函数

(2)由积分性质

$$
\begin{array}{r l} & {\mathrm{L} [ \int_ {0} ^ {t} \frac {\sin 2 t}{t} \mathrm{d} t ] = \frac {1}{s} \mathrm{L} [ \frac {\sin 2 t}{t} ] = \frac {1}{s} \int_ {s} ^ {\infty} \mathrm{L} [ \sin 2 t ] \mathrm{d} s} \\ & {\qquad = \frac {1}{s} \int_ {s} ^ {\infty} \frac {2}{4 + s ^ {2}} \mathrm{d} s = \frac {1}{s} [ \arctan \frac {s}{2} ] \Big | _ {s} ^ {\infty}} \\ & {\qquad = \frac {1}{s} (\frac {\pi}{2} - \arctan \frac {s}{2}).} \end{array}
$$

复变函数

5. (1) 由

$F(s) = \frac{s^3 + 8s^2 + 26s + 22}{s^3 + 7s^2 + 14s + 8}\\ = 1 + \frac{s^2 + 12s + 14}{(s + 1)(s + 2)(s + 4)}\\ = 1 + \frac{1}{s + 1} +\frac{3}{s + 2} -\frac{3}{s + 4}$

则 $\mathrm{L}^{-1}[F(s)] = \delta (t) + e^{-t} + 3e^{-2t} - 3e^{-4t}$ .

(2)因 $s^{4}+4a^{4}$ 有4个根 $s_{k}=\sqrt{2}ae^{\frac{\pi+2k\pi}{4}}(k=0,1,2,3)$ ，则

$$
\mathrm{L} ^ {- 1} [ F (s) ] = \sum_ {k = 0} ^ {3} \operatorname{Re} \mathrm{s} [ \frac {4 a ^ {3} e ^ {s t}}{s ^ {4} + 4 a ^ {4}}, s _ {k} ] = \sum_ {k = 0} ^ {3} \frac {4 a ^ {3}}{4 s _ {k} ^ {3}} e ^ {s _ {k} t}
$$

$$
= \sin a t \cdot [ \frac {1}{2} (e ^ {a t} + e ^ {- a t}) ] - \cos a t \cdot [ \frac {1}{2} (e ^ {a t} - e ^ {- a t}) ].
$$

复变函数

6.方程两边同时取Laplace变换,并设 $L[y(t)]=Y(s)$ ,则

$$
\frac {1}{s} - \frac {2}{s ^ {2} + 1} = Y (s) + \frac {1}{s - 2} Y (s).
$$

即

$$
Y (s) = \frac {(s - 2) (s - 1)}{s \left(s ^ {2} + 1\right)} = \frac {2}{s} - \frac {s}{s ^ {2} + 1} - 3 \frac {1}{s ^ {2} + 1}.
$$

取Laplace逆变换得

$$
y (t) = 2 - \cos t - 3 \sin t.
$$

6.方程组中每个方程两边同时取Laplace变换,并设 $L[x(t)] = X(s), L[y(t)] = Y(s)$ ,则

$$
\left\{ \begin{array}{l} (s ^ {2} - 1) X (s) - 2 s X (s) - 2 (s Y (s) - 1) = \frac {1}{s - 1} \end{array} \right.
$$

$$
s X (s) - (s ^ {2} + 2) Y (s) = \frac {2}{s ^ {3}} - (1 + s)
$$

解之得

复变函数

$$
\left\{ \begin{array}{l} X (s) = - \frac {3}{2} \frac {1}{s - 1} + \frac {2}{s ^ {2}} \\ Y (s) = - \frac {1}{2} \frac {1}{s - 1} - \frac {1}{s ^ {3}} + \frac {3}{2} \frac {1}{s} \end{array} \right.
$$

取Laplace逆变换

$$
\left\{ \begin{array}{l} x (t) = - \frac {3}{2} e ^ {t} + 2 t \\ y (t) = - \frac {1}{2} e ^ {t} - \frac {1}{2} t ^ {2} + \frac {3}{2} \end{array} \right.
$$