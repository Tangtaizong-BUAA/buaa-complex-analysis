## 一、选择题(每题3分，共30分)

1. B 2. A 3. A 4. B 5. C 6. B 7. D 8. C 9. B 10. B

## 二、填空题（每题3分，共30分）

1. 1 2. i 3. $e^{-(2k\pi - \frac{\pi}{3}) + i\ln 2} = e^{-(2k - \frac{1}{3})\pi}[\cos \ln 2 + i\sin \ln 2]$ 4. $2\pi \mathrm{i}$ 5. $-u$

6. $|z - \frac{\pi}{2}| < \frac{\pi}{2} 7$ . 1/24 8. $-\frac{\pi\mathbf{i}}{3}$ 9. $\left\{ \begin{array}{l} e^{-3t} - e^{-5t}, t \geq 0 \\ 0, t < 0 \end{array} \right.$ 10. $\sin (t - 1)u(t - 1)$

三、（10分）计算积分 $\int_{C} \frac{1}{z^3(z - 2)} \mathrm{d}z$ ，其中 $C$ 为不经过0,2的简单闭曲线。（下页留空，可答题）

解 分四种情况讨论

1. 0,2 均不在曲线 C 内，由单连通区域柯西积分定理 $\int_{C}\frac{1}{z^{3}(z-2)}dz=0$ \_\_\_\_ 2 分

2. 曲线 C 包含 0，不包含 2，则

$$
\int_ {C} \frac {1}{z ^ {3} (z - 2)} \mathrm{d} z = \int_ {C} \frac {\frac {1}{z - 2}}{z ^ {3}} \mathrm{d} z = \left. \frac {2 \pi i}{2 !} \left(\frac {1}{z - 2}\right) ^ {\prime \prime} \right| _ {z = 0} = \pi i \frac {2}{(z - 2) ^ {3}} \Bigg | _ {z = 0} = - \frac {\pi i}{4}
$$

\_\_\_\_ 3 分

2. 曲线 C 不包含 0，只包含 2，则

$$
\int_ {C} \frac {1}{z ^ {3} (z - 2)} \mathrm{d} z = \int_ {C} \frac {\frac {1}{z ^ {3}}}{z - 2} \mathrm{d} z = 2 \pi i \left(\frac {1}{z ^ {3}}\right) \Bigg | _ {z = 2} = \frac {\pi i}{4}
$$

3分

4. 曲线 C 包含 0，也包含 2

分别以0，2为心做互不包含、互不相交小曲线 $C_1, C_2$ ， $C_1$ 只包含0， $C_2$ 只包含2，则 $\int_{C} \frac{1}{z^3(z - 2)} \mathrm{d}z = \int_{C_1} \frac{1}{z^3(z - 2)} \mathrm{d}z + \int_{C_2} \frac{1}{z^3(z - 2)} \mathrm{d}z = -\frac{\pi i}{4} + \frac{\pi i}{4} = 0$ \_\_\_\_ 2分

四（8分）将 $f(z) = \frac{1}{(z - 2i)(z - i)}$ 在适当的圆环域内展成以 $\pmb{i}$ 为心的洛朗级数。

解 适当地圆环域包括 $0 < |z - i| < 1; 1 < |z - i| < 1$ \_\_\_\_2 分

(1) $0 < |z - i| < 1$

$$
f (z) = \frac {1}{(z - 2 i) (z - i)} = \frac {1}{z - i} \frac {1}{z - i - i} = \frac {1}{z - i} \frac {1}{- i} \frac {1}{1 - \frac {z - i}{i}}
$$

$= -\frac{1}{i}\frac{1}{z - i}\sum_{n = 0}^{\infty}\left(\frac{z - i}{i}\right)^{n} = -\sum_{n = 0}^{\infty}\frac{(z - i)^{n - 1}}{i^{n + 1}}$ 3分

(2) $1 < |z - i| < \infty$

$$
f (z) = \frac {1}{(z - 2 i) (z - i)} = \frac {1}{z - i} \frac {1}{z - i - i} = \frac {1}{z - i} \frac {1}{z - i} \frac {1}{1 - \frac {i}{z - i}} = \frac {1}{(z - i) ^ {2}} \sum_ {n = 0} ^ {\infty} \left(\frac {i}{z - i}\right) ^ {n}
$$

$$
= \sum_ {n = 0} ^ {\infty} \frac {(i) ^ {n}}{(z - i) ^ {n + 2}}
$$

3分

五、（8分）计算函数(1) $f(t)=t\delta(t-2)$ ; (2) $f(t)=e^{-2it}u(t)$ 的傅立叶变换.

解 (1) $\mathbf{F}(\omega) = \mathbf{F}[t\delta (t - 2)] = iF[\delta (t - 2)]' = i[e^{-2i\omega}]' = 2e^{-2i\omega}$

4分

$$
\mathrm{F} (\omega) = \mathrm{F} \left[ e ^ {- 2 i t} \cos t \right] = F [ \cos t ] \bigg | _ {\omega + 2} = \pi [ \delta (\omega + 1) + \delta (\omega - 1) ] \bigg | _ {\omega + 2} = \pi [ \delta (\omega + 3) + \delta (\omega + 1) ] \tag {2}
$$

4分

六、（8分）利用拉普拉斯变换求解微分方程组

$$
\left\{ \begin{array}{l l} x ^ {\prime} + y ^ {\prime} = 1 \\ x ^ {\prime} - y ^ {\prime} = 0 \end{array} \right. \quad x (0) = 1, y (0) = 0
$$

假设 $x(t)$ 的拉普拉斯变换为 $X(s)$ ， $y(t)$ 的拉普拉斯变换为 $Y(s)$ 方程组两边同时进行拉普拉斯变换得

$$
\left\{ \begin{array}{l} s X (s) - 1 + s Y (s) = \frac {1}{s} \\ s X (s) - 1 - s Y (s) = 0 \end{array} \right.
$$

4分

整理得

$$
X (s) = \frac {2 s + 1}{2 s ^ {2}}, \quad Y (s) = \frac {1}{2 s ^ {2}}
$$

2分

求拉普拉斯逆变换得 $x(t) = 1 + \frac{t}{2}, y(t) = \frac{t}{2}$

2分

七（6分）设曲线C为正向上半单位圆周，证明 $\left|\int_{C}\frac{e^{z}}{z}\mathrm{d}z\right| \leq \pi e$

证明：因为 $\left|\frac{e^z}{z}\right| = \frac{|e^z|}{|z|}\leq e$

2分

所有 $\left|\int_{C}\frac{e^{z}}{z}\mathbf{d}z\right|\leq \int_{C}\left|\frac{e^{z}}{z}\right|\mathbf{d}s\leq \pi e$

4分