## 一、(每题3分，共30分)

A卷：1.C；2.D；3.D；4.A；5.B；6.C；7.C；8.B；9.B；10.B  
B卷：1.C；2.D；3.D；4.B；5A；6.C；7.C；8.B；9.B；10.B

## 二、填空题（每题3分，共27分）

A卷：1. $v = -1$ ；2. $e^{-(\frac{\pi}{4} + 2k\pi) + \frac{i}{2}\ln 2}$ 3. $i(e^{-1} + e) - 2$ ；4. $iz^2 +c$ ；5. $6\pi i$

6. $\frac{1}{12}\pi i$ ; 7. $|z| < 1$ ; 8. $\frac{1}{4} e^{-2|t|}$ ; 9. $\sin (t - 2)u(t - 2)$

B卷：1. $v = 1$ ；2. $i(e^{-1} + e) - 2$ 3. $e^{-(\frac{\pi}{4} + 2k\pi) + \frac{i}{2}\ln 2}$ ；4. $iz^2 + c$ ；5. $6\pi i$ ；6. $|z| < 1$ ；7. $\frac{1}{4!}$ ；8. $\frac{1}{4} e^{-2|t|}$ ；9. $\sin (t - 2)u(t - 2)$

三、（10分）计算积分 $\int_{c}\frac{\sin z}{z(i - z)^2}\mathrm{d}z$ ，其中 $c$ 为不经过0， $i$ 的简单闭曲线.

## 解 分四种情况讨论

1. 0, i 均不在曲线 c 内，由单连通区域柯西积分定理

$$
\oint_ {C} \frac {\sin z}{(i - z) ^ {2} z} d z = 0.
$$

2. 曲线 c 包含 0，不包含 i，则

$\oint_{C} \frac{\sin z}{(i - z)^{2}z} dz = \oint_{C} \frac{\frac{\sin z}{(z - i)^{2}}}{z} dz = 2\pi i \frac{\sin z}{(z - i)^{2}} \bigg|_{z=0} = 0$ \_\_\_\_ 3分

2. 曲线 c 不包含 0，只包含 i，则

$$
\oint_ {C} \frac {\sin z}{(i - z) ^ {2} z} d z = \oint_ {C} \frac {z}{(z - i) ^ {2}} d z = 2 \pi i \left(\frac {\sin z}{z}\right) ^ {\prime} \bigg | _ {z = i} = 2 \pi \cos i + 2 \pi i \sin i = 2 \pi e ^ {- 1} \tag {3分}
$$

4. 曲线 C 包含 0，也包含 i

分别以0，i为心做互不包含、互不相交小曲线 $C_1, C_2, C_1$ 只包含0， $C_2$ 只包含i，则

$$
\oint_ {C} \frac {\sin z}{(i - z) ^ {2} z} d z = \oint_ {C _ {1}} \frac {\sin z}{(i - z) ^ {2} z} d z + \oint_ {C _ {2}} \frac {\sin z}{(i - z) ^ {2} z} d z = 2 \pi e ^ {- 1}
$$

\_\_\_\_ 2 分

四、（8分）将 $f(z) = \frac{1}{(z + 1)(z - i)}$ 在适当的圆环域内展成以 $i$ 为心的幂级数。

解 适当地圆环域包括 $0 < |z - i| < \sqrt{2}; \sqrt{2} < |z - i| < \infty$

(1) $0 < |z - i| < \sqrt{2}$

$$
\begin{array}{r l} f (z) & = \frac {1}{(z + 1) (z - i)} = \frac {1}{z - i} \frac {1}{z - i + 1 + i} = \frac {1}{z - i} \frac {1}{1 + i} \frac {1}{1 + \frac {z - i}{1 + i}} \\ & = \frac {1}{z - i} \frac {1}{1 + i} \sum_ {n = 0} ^ {\infty} (- 1) ^ {n} \left(\frac {z - i}{1 + i}\right) ^ {n} = \sum_ {n = 0} ^ {\infty} (- 1) ^ {n} \frac {(z - i) ^ {n - 1}}{(1 + i) ^ {n + 1}} \quad \text {4分} \end{array}
$$

(2) $\sqrt{2} < |z - i| < \infty$

$$
f (z) = \frac {1}{(z + 1) (z - i)} = \frac {1}{z - i} \frac {1}{z - i + 1 + i} = \frac {1}{z - i} \frac {1}{z - i} \frac {1}{1 + \frac {1 + i}{z - i}} = \frac {1}{(z - i) ^ {2}} \sum_ {n = 0} ^ {\infty} (- 1) ^ {n} \left(\frac {1 + i}{z - i}\right) ^ {n}
$$

$$
= \sum_ {n = 0} ^ {\infty} (- 1) ^ {n} \frac {(1 + i) ^ {n}}{(z - i) ^ {n + 2}}
$$

五、（9分）求函数 $f(t) = \left\{ \begin{array}{ll}e^{\beta t}, & t < 0\\ 0, & t\geq 0 \end{array} \right.$ ， $\beta >0$ 的傅立叶变换和逆变换，并计算 $\int_0^{+\infty}\frac{\beta\cos\omega t - \omega\sin\omega t}{\beta^2 + \omega^2}\mathrm{d}\omega .$

解 傅立叶变换为

$$
F (\omega) = \int_ {- \infty} ^ {+ \infty} f (t) e ^ {- i \omega t} d t = \int_ {- \infty} ^ {0} e ^ {\beta t} e ^ {- i \omega t} d t = \frac {1}{\beta - i \omega} e ^ {(\beta - i \omega) t} \Bigg | _ {- \infty} ^ {0} = \frac {1}{\beta - i \omega}
$$

\_\_\_\_ 5 分

在连续点处，

$$
f (t) = \frac {1}{2 \pi} \int_ {- \infty} ^ {+ \infty} F (\omega) e ^ {i \omega t} d \omega = \frac {1}{2 \pi} \int_ {- \infty} ^ {+ \infty} \frac {1}{\beta - i \omega} e ^ {i \omega t} d \omega = \frac {1}{2 \pi} \int_ {- \infty} ^ {+ \infty} \frac {\beta + i \omega}{\beta^ {2} + \omega^ {2}} (\cos \omega t + i \sin \omega t) d \omega
$$

$$
= \frac {1}{2 \pi} \int_ {- \infty} ^ {+ \infty} \frac {\beta \cos \omega t - \omega \sin \omega t}{\beta^ {2} + \omega^ {2}} d \omega = \frac {1}{\pi} \int_ {0} ^ {+ \infty} \frac {\beta \cos \omega t - \omega \sin \omega t}{\beta^ {2} + \omega^ {2}} d \omega
$$

3分

因此 $\int_0^{+\infty}\frac{\beta\cos\omega t - \omega\sin\omega t}{\beta^2 + \omega^2}\mathrm{d}\omega = \left\{ \begin{array}{ll}\pi f(t), & t\neq 0\\ \frac{\pi}{2}, & t = 0 \end{array} \right.$ \_\_\_\_1分

六、（10 分）利用 Laplace 变换求微分方程组

$$
\left\{ \begin{array}{l} x ^ {\prime} (t) = 2 x (t) + y (t) \\ y ^ {\prime} (t) = - x (t) + 4 y (t) \end{array} \right.
$$

满足初始条件 $\left\{ \begin{array}{l} x(0) = 0 \\ y(0) = 1 \end{array} \right.$ 的解.

解 假设 $x(t)$ 的拉普拉斯变换为 $X(s)$ ， $y(t)$ 的拉普拉斯变换为 $Y(s)$ ，方程组两边同时进行拉普拉斯变换得

$$
\left\{ \begin{array}{l} s X (s) = 2 X (s) + Y (s) \\ s Y (s) - 1 = - X (s) + 4 Y (s) \end{array} \right.
$$

整理得

$$
\left\{ \begin{array}{l} X (s) = \frac {1}{(s - 3) ^ {2}} \\ Y (s) = \frac {s - 2}{(s - 3) ^ {2}} \end{array} \right.
$$

求拉普拉斯逆变换得

留数方法 $x(t) = \operatorname{Re}s[\frac{1}{(s - 3)^2} e^{st}, s = 3] = \lim_{s \to 3}(e^{st})'\bigg| = te^{3t}$

或卷积方法 $x(t) = e^{3t} * e^{3t} = te^{3t}$

$$
y (t) = \operatorname{Re} s \left[ \frac {s - 2}{(s - 3) ^ {2}} e ^ {s t}, s = 3 \right] = \lim _ {s \rightarrow 3} ((s - 2) e ^ {s t}) ^ {\prime} \mid = e ^ {3 t} + t e ^ {3 t}
$$

或 $Y(s) = \frac{s - 2}{(s - 3)^2} = \frac{1}{s - 3} +\frac{1}{(s - 3)^2}$ ，从而 $y(t) = e^{3t} + te^{3t}$ 4分

七、（6分）证明刘维尔定理：在有限复平面上有界且解析的函数是常值函数。

证明 设在复平面上存在 $M > 0$ ，使对所有 $z, |f(z)| \leq M$ 。设 $z_0$ 是复平面上任意一点， $R$ 为任意正整数， $|f(z)|$ 在 $C: |z - z_0| \leq R$ 上解析，由高阶导数公式及估值不等式

$$
\mid f ^ {\prime} \left(z _ {0}\right) \mid = \left| \frac {1}{2 \pi i} \int_ {| z - z _ {0} | = R} \frac {f (z)}{\left(z - z _ {0}\right) ^ {2}} \mathrm{d} z \right| \leq \frac {1}{2 \pi} \frac {M}{R ^ {2}} 2 \pi R = \frac {M}{R} \quad 4 \text {分}
$$

令 $R \to +\infty$ 得 $|f'(z_0)| = 0$ 。由 $z_0$ 的任意性， $f(z)$ 在复平面上恒为常数。\_\_\_\_2分