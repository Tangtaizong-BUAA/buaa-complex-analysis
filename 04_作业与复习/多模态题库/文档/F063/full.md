1. 若 $u = u\left( {{x}^{2} + {y}^{2}}\right)$ ,试求解析函数 $f\left( z\right)  = u + {i}_{0}$

解：设 $z=x+iy=r(\cos\theta+i\sin\theta)$ ， $f'(z)=u(r,\theta)+iv(r,\theta)$ 。则由已知条件可得 $u=u(r^{2})$ 与变量 $\theta$ 无关。

解析 在点 $\Leftrightarrow u, u$ 在 $(r, \theta)$ 点可微且满足极坐标下 C-R 方程： $\left\{\begin{array}{l}\frac{\partial u}{\partial r}=\frac{1}{r}\frac{\partial v}{\partial \theta}\\ \frac{\partial v}{\partial r}=-\frac{1}{r}\frac{\partial u}{\partial \theta}=0\end{array}\right.$ (参考课本 2.3 带末)

由C-R方程,可得: $\frac{\partial O}{\partial r}=0$ 且 $\frac{\partial U}{\partial \theta}=r\frac{\partial u}{\partial r}=2r^{2}u'(r^{2})$ . 由此可推得:

$$
v (r, \theta) = 2 r ^ {2} u ^ {\prime} (r ^ {2}) \theta + C (r),
$$

故： $\frac{\partial v}{\partial r}=4r^{3}u''(r^{2})\theta+4ru'(r^{2})\theta+c'(r)=0$ 对 $\angle AOB=-\pi<\theta\leq\pi$ 及 r>0 成立。

这意味着： $\left\{\begin{array}{l}c'(r)=0\\r^{2}u''(r^{2})+u'(r^{2})=0\end{array}\right.\Rightarrow\left\{\begin{array}{l}c(r)=c_{1},\\u'(r^{2})=\frac{c_{2}}{r^{2}}\end{array}\right.\Rightarrow u(r^{2})=2c_{2}\ln r+c_{3}$

$$
f (z) = u (r ^ {2}) + i u (r, \theta) = 2 c _ {2} l _ {n} r + c _ {3} + i [ 2 r ^ {2} \frac {c _ {2}}{r ^ {2}} \theta + c _ {1} ]
$$

$$
C _ {1}, C _ {2}, C _ {3}
$$

四、证明： $1.\left| {{e}^{2} - 1}\right|  \leq  {e}^{\left| z\right| } - 1 \leq  \left| {z\right| {e}^{\left| z\right| }\left( {\left| z\right|  <  + \infty }\right) ;$ $2.\left( {3 - e}\right) \left| z\right|  \leq  \left| {{e}^{2} - 1}\right|  \leq  \left( {e - 1}\right) \left| z\right| \;\left( {\left| z\right|  \leq  1}\right)$

证：1. 首先，由微分中值定理，可得： $e^{|z|}-1=e^{5}|z|\leq e^{|z|}|z|$ ，其中 $\xi\in(0,|z|)$ 其次，由于对 $|z|<+\infty$ ， $e^{z}=1+\frac{z}{11}+\frac{z^{2}}{2!}+\frac{z^{3}}{3!}+\cdots$ ，故：

$$
\vert e ^ {z} - 1 \vert = \left| \frac {\infty}{n - 1} \frac {z ^ {n}}{n !} \right| \leq \frac {\infty}{n - 1} \frac {| z | ^ {n}}{n !} = e ^ {| z |} - 1.
$$

2. 同1中左端不等式的证明，由 $e^{z}$ 的Taylor展式，可得：对 $|z|\leq1$

$$
\vert e ^ {z} - 1 \vert = \vert \sum_ {n = 1} ^ {\infty} \frac {z ^ {n}}{n !} \vert \leq (\sum_ {n = 1} ^ {\infty} \frac {1}{n !}) | z \vert = (e - 1) | z |
$$

同时， $\left| {{e}^{z} - 1}\right|  = \left| {\frac{\infty }{n = 1}\frac{z^n}{n!}}\right|  \geq  \left| z\right|  \cdot  \left| {1 + \sum \limits_{{n = 2}}^{\infty }\frac{{z}^{n - 1}}{n!}}\right|  \geq  \left| z\right| \left( {1 - \sum \limits_{{n = 2}}^{\infty }\frac{1}{n!}}\right)  = \left| z\right| \left( {1 - \left( {e - 2}\right) }\right)$ $\geq  \left( {3 - e}\right) \left| z\right| .$