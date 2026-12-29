## 一、填空题

1. $z_{0} = 0$ 是函数 $f(z) = \frac{\cos z - 1}{z^{5}}$ 的 （说出类型，如果是极点，则要说明阶数）

2. $f(z)=x^{3}+3x^{2}yi-3xy^{2}-y^{3}i$ ，则 $f'(z)=$ \_\_\_\_

3. $\oint_{|z|=\frac{3}{2}}\frac{dz}{(z^{2}+1)(z^{2}+4)}=$ \_\_\_\_

4. $Re s[\frac{1}{z}\sin z,0]=$ \_\_\_\_

5. 函数 $w = \sin z$ 在 $z = \frac{\pi}{4}$ 处的转动角为 \_\_\_\_

6. 幂级数 $\sum_{n=0}^{\infty} (\cos in) z^n$ 的收敛半径为 $R =$ \_\_\_\_

7. $\int_{0}^{1}z\sin zdz=$ \_\_\_\_

8. 设 C 为包围原点在内的任一条简单正向封闭曲线，则 $\oint_{C}\frac{e^{\frac{1}{z}}}{z^{2}}dz=$ \_\_\_\_

9. 函数 $f(z) = \frac{z}{z^4 - 1}$ 在复平面上的所有有限奇点处留数的和为

三． $v=e^{px}\sin y$ 为调和函数，求 p 的值，并求出解析函数 $f(z)=u+iv$ 。

四．求 $f(z)=\frac{z}{(z-1)(z-2)}$ 在圆环域 $1<|z|<2$ 和 $1<|z-2|<+\infty$ 内的洛朗展开式。

五．计算积分 $\int_{-\infty}^{+\infty}\frac{2\cos x}{x^2 + 4x + 5} dx$ 。

六．设 $f(z)=\oint_{C}\frac{3\xi^{2}+7\xi+1}{\xi-z}d\xi$ ，其中 C 为圆周 $|z|=3$ 的正向，求 $f'(1+i)$ 。

七．求将带形区域 $\{z\mid0<\mathrm{Im}(z)<a\}$ 映射成单位圆的共形映射。

## 复变函数答案

1. 三级极点；2. $3z^{2}$ ；3. $\frac{1}{2}[\frac{1}{j(\omega - 2)} + \frac{1}{j(\omega + 2)} + \pi\delta(\omega - 2) + \pi\delta(\omega + 2)]$ ；

4. 0 ; 5. 0 ; 6. $\frac{1}{e}$ ; 7. $\frac{6s^2 - 2}{(s^2 + 1)^3}$ ; 8. 0;

9. 0 ;

三. 解: 1) 在 $1 < |z| < 2$

$$
f (z) = z \left(\frac {1}{z - 2} - \frac {1}{z - 1}\right) = z \left(- \frac {1}{2} \sum_ {n = 0} ^ {\infty} \left(\frac {z}{2}\right) ^ {n} - \frac {1}{z} \sum_ {n = 0} ^ {\infty} \left(\frac {1}{z}\right) ^ {n}\right) = - \sum_ {n = 0} ^ {\infty} \left(\frac {z ^ {n + 1}}{2 ^ {n + 1}} + \frac {1}{z ^ {n}}\right) - - - - - 4 \text {分}
$$

2）在 $1 < |z - 2| < \infty$

$$
f (z) = \frac {1}{z - 2} \left(1 + \frac {1}{z - 2 + 1}\right) = \frac {1}{z - 2} \left(1 + \frac {1}{(z - 2) \left(1 + \frac {1}{z - 2}\right)}\right) = \frac {1}{z - 2} + \sum_ {n = 0} ^ {\infty} (- 1) ^ {n} \frac {1}{(z - 2) ^ {n + 2}}
$$

四. 解: 被积函数分母最高次数比分子最高次数高二次, 且在实轴上无奇点, 在上半平面有一个一级极点 $-2+i$ ，故

$$
\int_ {- \infty} ^ {+ \infty} \frac {e ^ {i x}}{x ^ {2} + 4 x + 5} d x = 2 \pi i \operatorname{Re} s [ \frac {e ^ {i z}}{z ^ {2} + 4 z + 5}, - 2 + i ]
$$

$$
= 2 \pi i \lim _ {z \rightarrow - 2 + i} (z - (- 2 + i)) \frac {e ^ {i z}}{z ^ {2} + 4 z + 5} = \frac {\pi}{e} (\cos 2 - i \sin 2)
$$

故 $\int_{-\infty}^{+\infty}\frac{2\cos x}{x^2 + 4x + 5} dx = 2\mathrm{Re}\int_{-\infty}^{+\infty}\frac{e^{ix}}{x^2 + 4x + 5} dx = \frac{2\pi}{e}\cos 2$

五. 解: $f'(z) = \iint_{C} \frac{3\xi^2 + 7\xi + 1}{(\xi - z)^2} d\xi$

由于 $1+i$ 在 $|z|=3$ 所围的圆域内，故

$$
f ^ {\prime} (1 + i) = \oint_ {C} \frac {3 \xi^ {2} + 7 \xi + 1}{(\xi - (1 + i)) ^ {2}} d \xi = 2 \pi i (3 \xi^ {2} + 7 \xi + 1) ^ {\prime} | _ {\xi = 1 + i} = 2 \pi (- 6 + 1 3 i)
$$

六. 解: 利用指数函数映射的特点以及上半平面到单位圆的分式线性映射, 可以得到

$$
f (z) = e ^ {i \theta} \frac {e ^ {\frac {\pi}{a} z} - \lambda}{e ^ {\frac {\pi}{a} z} - \overline {{{\lambda}}}} \quad (\text {映射不唯一,写出任何一个都算对})
$$

七. 解:对方程两端做拉氏变换:

$$
s ^ {2} \dot {Y} (s) - s y (0) - y ^ {\prime} (0) + (s Y (s) - y (0)) - 3 Y (s) = \frac {3}{s + 1}
$$

代入初始条件, 得 $Y(s)=\frac{\frac{3}{s+1}+1}{s^{2}+2s-3}$ ----4 分

$$
= \frac {3}{(s + 1) (s + 3) (s - 1)} + \frac {1}{(s + 3) (s - 1)} = \frac {- \frac {3}{4}}{s + 1} + \frac {\frac {5}{8}}{s - 1} + \frac {\frac {1}{8}}{s + 3}
$$

故有 $y(t)=-\frac{3}{4}e^{-t}+\frac{5}{8}e^{t}+\frac{1}{8}e^{-3t}$ （用留数做也可以）