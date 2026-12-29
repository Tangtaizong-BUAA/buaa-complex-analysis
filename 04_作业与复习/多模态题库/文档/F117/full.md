答案：
一、(1)C (2)A (3)B (4)D (5)A (6)D (7)B (8)A (9)A

二、1。 $aF(as + 1)$ 2。 $\frac{2}{s^3}$ 3。 $\frac{(s + 1)e^{-\alpha}}{(s + 1)^2 + \beta^2}$ 4。 $\frac{e^{-2s}}{s^2 + 1}$ 5. $eu(t - 5)$

$$
6. \frac {1}{a ^ {3}} (e ^ {a t} - \frac {a ^ {2} t ^ {2}}{2} - a t - 1) 7. \frac {1}{t} (1 + e ^ {- t} - 2 \cos t) 8. \frac {\pi}{2} 9. \left\{ \begin{array}{l l} 0, & t <   a \\ f (t - a), & t \geq a \end{array} \right.
$$

三、(1) L $[f(t)]=\int_{0}^{2}3e^{-st}dt-\int_{2}^{4}e^{-st}dt=\frac{1}{s}(e^{-4s}-4e^{-2s}+3)$

$$
[ [ f (t) ] = \frac {2}{s ^ {2} + 4} - 3 \frac {s}{s ^ {2} + 4} - 8 \frac {1}{s + 2} + \frac {2}{s} \tag {2}
$$

$$
[ f (t) ] = - \left[ \frac {s}{s ^ {2} + a ^ {2}} \right] ^ {\prime} = \frac {s ^ {2} - a ^ {2}}{(s ^ {2} + a ^ {2}) ^ {2}} \tag {3}
$$

(4) L $\left[\int_{0}^{t}\frac{e^{t}-\cos2t}{t}\mathrm{d}t\right]=\frac{1}{s}\mathrm{L}\quad\left[\frac{e^{t}-\cos2t}{t}\right]=\frac{1}{s}\int_{s}^{\infty}\mathrm{L}\quad\left[e^{t}-\cos2t\right]\mathrm{d}s$ $=\frac{1}{s}\int_{s}^{+\infty}\left(\frac{1}{s-1}-\frac{s}{s^{2}+4}\right)\mathrm{d}s=\frac{1}{s}\ln\frac{\sqrt{s^{2}+4}}{s-1}$

四（1）L $^{-1}\left[\frac{s+1}{s^{2}+4s+4}\right]=L$ $^{-1}\left[\frac{1}{(s+2)}-\frac{1}{(s+2)^{2}}\right]=e^{-2t}-te^{-2t}$

(2) 因为

$$
\mathrm{L} ^ {- 1} \left[ \frac {1}{s ^ {3} + 3 s ^ {2} + 2 s} \right] = \mathrm{L} ^ {- 1} \left[ \frac {1}{s (s + 2) (s + 1)} \right] = \operatorname{Re} s \left[ \frac {1}{s (s + 2) (s + 1)} e ^ {s t}, s = 0 \right] +
$$

$$
\operatorname{Re} s \left[ \frac {1}{s (s + 2) (s + 1)} e ^ {s t}, s = - 1 \right] + \operatorname{Re} s \left[ \frac {1}{s (s + 2) (s + 1)} e ^ {s t}, s = - 2 \right] = \frac {1}{2} \left[ 1 - 2 e ^ {- t} + e ^ {- 2 t} \right]
$$

(3) L $^{-1}\left[\frac{s^{2}}{(s+2)^{2}+4}\right]=L$ $^{-1}\left[1-\frac{4(s+2)}{(s+2)^{2}+4}\right]=\delta(t)-4e^{-2t}\cos2t$

$$
\begin{array}{r l} ^ {- 1} \left[ \frac {2 s ^ {2} e ^ {- s} - (s + 1) e ^ {- 2 s}}{s ^ {3}} \right] & = 2 L ^ {- 1} \left[ \frac {e ^ {- s}}{s} \right] - L ^ {- 1} \left[ \frac {e ^ {- 2 s}}{s ^ {2}} \right] - L ^ {- 1} \left[ \frac {e ^ {- 2 s}}{s ^ {3}} \right] \\ & = 2 u (t - 1) - (t - 2) u (t - 2) - \frac {1}{2} (t - 2) ^ {2} u (t - 2) \end{array}
$$

五、（1）因为L $[t\cos at]=-\left(\frac{s}{s^{2}+a^{2}}\right)^{\prime}=\frac{s^{2}-a^{2}}{(s^{2}+a^{2})^{2}}$

$$
\text {所以} \int_ {0} ^ {+ \infty} t e ^ {- 2 t} \cos a t d t = \frac {s ^ {2} - a ^ {2}}{\left(s ^ {2} + a ^ {2}\right) ^ {2}} \Bigg | _ {s = 2} = \frac {4 - a ^ {2}}{\left(4 + a ^ {2}\right) ^ {2}}
$$

$$
\int_ {0} ^ {+ \infty} \frac {\sin^ {2} t}{t ^ {2}} \mathrm{d} t = - \int_ {0} ^ {+ \infty} \sin^ {2} t (\frac {1}{t}) ^ {\prime} \mathrm{d} t = - \left. \frac {\sin^ {2} t}{t} \right| _ {0} ^ {+ \infty} + \int_ {0} ^ {+ \infty} \frac {\sin 2 t}{t} \mathrm{d} t = \int_ {s} ^ {\infty} \frac {2}{s ^ {2} + 4} \mathrm{d} s = \frac {\pi}{2}. \tag {2}
$$

(3) 因为L $[\sin (t - 2)u(t - 2)] = e^{-2s}\frac{1}{s^2 + 1}$ ，所以

$$
\int_ {0} ^ {+ \infty} \sin (t - 2) u (t - 2) e ^ {- t} d t = \frac {1}{2} e ^ {- 2}.
$$

六、(1) $f(t) = e^{2t}$

(2) 假设L $[f(t)] = F(s)$ , 对方程两边同时进行拉普拉斯变换, 有

$$
(s ^ {2} + 2 s + 1) F (s) - s - 2 = \frac {1}{s ^ {2} + 1}
$$

整理得

$$
F (s) = \frac {s + 2}{s ^ {2} + 2 s + 1} + \frac {1}{(s ^ {2} + 2 s + 1) (s ^ {2} + 1)}
$$

将上式右端的第一项写为

$$
\frac {s + 2}{s ^ {2} + 2 s + 1} = \frac {1}{s + 2} + \frac {1}{(s + 1) ^ {2}}
$$

$$
\mathrm{L} ^ {- 1} \left[ \frac {1}{s + 2} \right] = e ^ {- t} \quad \mathrm{L} ^ {- 1} \left[ \frac {1}{(s + 1) ^ {2}} \right] = \operatorname{Re} s \left[ \frac {1}{(s + 1) ^ {2}} e ^ {s t}, s = - 1 \right] = t e ^ {- t},
$$

可得 $\frac{s + 2}{s^2 + 2s + 1}$ 的拉普拉斯逆变换为

$$
f _ {1} (t) = e ^ {- t} + t e ^ {- t}
$$

将上式右端的第二项写为

$$
\frac {1}{(s ^ {2} + 2 s + 1) (s ^ {2} + 1)} = \frac {1}{2} \frac {1}{s + 1} + \frac {1}{2} \frac {1}{(s + 1) ^ {2}} - \frac {1}{2} \frac {s}{s ^ {2} + 1}
$$

其拉普拉斯逆变换为

$$
f _ {2} (t) = \frac {1}{2} e ^ {- t} + \frac {1}{2} t e ^ {- t} - \frac {1}{2} \cos t.
$$

因此，原方程的解为

$$
f (t) = \frac {3}{2} e ^ {- t} + \frac {3}{2} t e ^ {- t} - \frac {1}{2} \cos t.
$$

(3) 假设L $[f(t)] = F(s)$ ，对方程两边同时进行拉普拉斯变换，有

$$
- \frac {d}{d s} \left[ s ^ {2} Y (s) - s y (0) - y ^ {\prime} (0) \right] + \left[ s Y (s) - y (0) \right] - 4 \frac {d}{d s} Y (s) = 0
$$

从而

$$
(s ^ {2} + 4) \frac {d Y}{d s} + s Y (s) = 0
$$

即

$$
\frac {d Y}{d s} = - \frac {s d s}{s ^ {2} + 4}
$$

两边积分得 $\ln Y + \frac{1}{2}\ln (s^2 +4) = c$ 或 $Y(s) = \frac{c}{\sqrt{s^2 + 4}}$ ，取逆变换得 $y(t) = cJ_0(2t)$ .又 $y(0) = 3,$ 知 $y(0) = cJ_{0}(0) = c = 3$ ，所以方程的解为

$$
y (t) = 3 J _ {0} (2 t),
$$

其中 $J_{0}(x) = \sum_{k = 0}^{\infty}\frac{1}{k!}\frac{(-1)^{k}}{\Gamma(k + 1)} (\frac{x}{2})^{2k}.$

（4）假设L $[f(t)]=F(s)$ ，对方程两边同时进行拉普拉斯变换，有

$$
- \frac {d}{d s} \left[ s ^ {2} Y (s) - s y (0) - y ^ {\prime} (0) \right] + (1 - n) [ s Y (s) - y (0) ] + \frac {d}{d s} [ s Y (s) - y (0) ] + n Y (s) = \frac {1}{s ^ {2}} - \frac {1}{s}
$$

整理得

$$
\frac {d}{d s} Y (s) + \frac {n + 1}{s} Y (s) = \frac {1}{s ^ {3}}.
$$

这是一个一阶线性非齐次微分方程，这里

$$
P (s) = \frac {n + 1}{s}, \quad Q (s) = \frac {1}{s ^ {3}},
$$

所以

$$
\begin{array}{r l} Y (s) & = e ^ {\int P (s) d s} \left[ \int Q (s) e ^ {\int P (s) d s} + c \right] = \frac {1}{s ^ {n + 1}} \left[ \int \frac {1}{s ^ {3}} s ^ {n + 1} d s + c \right] \\ & = \frac {1}{s ^ {n + 1}} \left[ \frac {1}{n - 1} s ^ {n - 1} + c \right] = \frac {1}{(n - 1) s ^ {2}} + \frac {c}{s ^ {n + 1}} \end{array}
$$

所以方程的解为

$$
y (t) = \frac {t}{n - 1} + \frac {c}{n !} t ^ {n} = \frac {t}{n - 1} + c _ {1} t ^ {n}, \quad c _ {1} \text {为任意常数。}
$$

(5) 假设L $[y(t)] = Y(s)$ ，对方程两边同时进行拉普拉斯变换，有

$$
- \left[ s ^ {2} Y (s) - s y (0) - y ^ {\prime} (0) \right] ^ {\prime} - 2 \left[ s Y (s) - y (0) \right] ^ {\prime} - 2 \left[ s Y (s) - y (0) \right] - Y ^ {\prime} (s) - 2 Y (s) = 0
$$

所以

$$
Y ^ {\prime} (s) + \frac {4}{s + 1} Y (s) = \frac {3 y (0)}{(s + 1) ^ {2}}
$$

则

$$
Y (s) = \frac {y (0)}{s + 1} + \frac {c}{(s + 1) ^ {4}}
$$

求拉普拉斯逆变换得

$$
y (t) = y (\mathbf {0}) e ^ {- t} + c t ^ {3} e ^ {- t}
$$

又 $y(0) = 0$ ，所以 $y(t) = ct^3 e^{-t}$

(6) 假设L $[x(t)] = X(s)$ ，L $[y(t)] = Y(s)$ ，对方程两边同时进行拉普拉斯变换，有

$$
\left\{ \begin{array}{l} s ^ {2} X (s) - s x (0) - x ^ {\prime} (0) - X (s) - 2 [ s Y (s) - y (0) ] = \frac {1}{s - 1} \\ s X (s) - x (0) - \left[ s ^ {2} Y (s) - s y (0) - y ^ {\prime} (0) \right] - 2 Y (s) = \frac {2}{s ^ {3}} \end{array} \right.
$$

整理得

$$
\left\{ \begin{array}{l} X (s) = - \frac {3}{2} \frac {1}{s - 1} + \frac {2}{s ^ {2}} \\ Y (s) = - \frac {1}{2 (s - 1)} - \frac {1}{s ^ {3}} + \frac {3}{2 s} \end{array} \right.
$$

进行拉普拉斯逆变换，有

$$
\left\{ \begin{array}{l} x (t) = - \frac {3}{2} e ^ {t} + 2 t \\ y (t) = - \frac {1}{2} e ^ {t} - \frac {1}{2} t ^ {2} + \frac {3}{2} \end{array} . \right.
$$