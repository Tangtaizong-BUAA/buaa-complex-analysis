- **(每题3分，共30分)**

**A 卷： 1．C；2．D； 3．D；4．A； 5. B;  6.C ;7. C; 8. B;  9.B;  10. B**

**B卷：1．C；2．D； 3．D；4．B；5 A;  6.C ;7. C;  8. B;  9.B;  10. B**

- **填空题（每题3分，共27分）**

**A卷：1．** $v=-1$ **<text style="bold">；** 2. </text> $e^{-(\frac{\pi }{4}+2k\pi )+\frac{i}{2}ln2}$  **3.** $i(e^{-1}+e)-2$ **<text style="bold">；** 4. </text> $iz^{2}+c$ **<text style="bold">；** 5.  </text> $6\pi i$ **；**

**6.** $\frac{1}{12}\pi i$ **；7.** $|z|<1$ **； 8．** $\frac{1}{4}e^{-2|t|}$ **； 9.** $sin(t-2)u(t-2)$

**B卷：1．** $v=1$ **；2.** $i(e^{-1}+e)-2$  **3.** $e^{-(\frac{\pi }{4}+2k\pi )+\frac{i}{2}ln2}$ **；4.** $iz^{2}+c$ **；5.**  $6\pi i$ **；6.** $|z|<1$ **；7.** $\frac{1}{4!}$ **；8．** $\frac{1}{4}e^{-2|t|}$ **； 9.** $sin(t-2)u(t-2)$

**三、（10分）计算积分** $\int_{c}^{}\frac{sinz}{z(i-z)^{2}}dz,$  **其中** $c$ **为不经过** $0,i$ **的简单闭曲线.**

**解 分四种情况讨论**

1．_ $0,i$ 均不在曲线&lt;text_style="bold,italic"&gt;c &lt;/text&gt;<strong>内，由单连通区域柯西积分定理</strong>

$\oint_{C}^{}\frac{sinz}{(i-z)^{2}z}dz=0.$ ________________                   <strong>2分</strong>

**2．曲线c 包含0，不包含i，则**

$\oint_{C}^{}\frac{sinz}{(i-z)^{2}z}dz=\oint_{}^{}\frac{\frac{sinz}{(z-i)^{2}}}{z}dz=2\pi i\frac{sinz}{(z-i)^{2}}|_{z=0}=0$ ________________ <strong>3分</strong>

**2．曲线c不包含0，只包含i，则**

$$
\oint_{C}^{}\frac{sinz}{(i-z)^{2}z}dz=\oint_{}^{}\frac{\frac{sinz}{z}}{(z-i)^{2}}dz=2\pi i(\frac{sinz}{z})^{'}|_{z=i}=2\pi cosi+2\pi isini=2\pi e^{-1}
$$

___________________________   <strong>3分</strong>

**4．曲线C 包含0，也包含i**

**分别以0<text style="bold">，** i为心做互不包含、互不相交小曲线</text> $C_{1}, C_{2}$ **，** $C_{1}$ 只包含0**，** $C_{2}$ 只包含i**，** 则

$$
\oint_{C}^{}\frac{sinz}{(i-z)^{2}z}dz=\oint_{C_{1}}^{}\frac{sinz}{(i-z)^{2}z}dz+\oint_{C_{2}}^{}\frac{sinz}{(i-z)^{2}z}dz=2\pi e^{-1}
$$

______________________ <strong>2分</strong>

**四、（8分）将** $f(z)=\frac{1}{(z+1)(z-i)}$ **在适当的圆环域内展成以** $i$ **为心的幂级数。**

**解 适当地圆环域包括** $0<|z-i|<\sqrt{2}; \sqrt{2}< |z-i|<\infty$

（1） $0<|z-i|<\sqrt{2}$

$f(z)=\frac{1}{(z+1)(z-i)}=\frac{1}{z-i}\frac{1}{z-i+1+i}=\frac{1}{z-i}\frac{1}{1+i}\frac{1}{1+\frac{z-i}{1+i}}$  $=\frac{1}{z-i}\frac{1}{1+i}\sum_{n=0}^{\infty }(-1)^{n}\left(\frac{z-i}{1+i}\right)^{n}=\sum_{n=0}^{\infty }(-1)^{n}\frac{\left(z-i\right)^{n-1}}{\left(1+i\right)^{n+1}}$ _______________   <strong>4分</strong>

**（2）** $\sqrt{2}< |z-i|<\infty$

$$
f(z)=\frac{1}{(z+1)(z-i)}=\frac{1}{z-i}\frac{1}{z-i+1+i}=\frac{1}{z-i}\frac{1}{z-i}\frac{1}{1+\frac{1+i}{z-i}}=\frac{1}{(z-i)^{2}}\sum_{n=0}^{\infty }(-1)^{n}\left(\frac{1+i}{z-i}\right)^{n}
$$

$=\sum_{n=0}^{\infty }(-1)^{n}\frac{\left(1+i\right)^{n}}{\left(z-i\right)^{n+2}}$ _______________                      <strong>4分</strong>

**五、（9分）求函数** $f(t)=\left\{\right.$ **的傅立叶变换和逆变换， 并计算** $\int_{}^{}\frac{\beta cos\omega t-\omega sin\omega t}{\beta ^{2}+\omega ^{2}}d\omega$ **.**

**解 傅立叶变换为**

$$
F(\omega )=\int_{}^{}f(t)e^{-i\omega t}dt=\int_{}^{}e^{\beta t}e^{-i\omega t}dt=\frac{1}{\beta -i\omega }e^{(\beta -i\omega )t}|_{-\infty }^{0}=\frac{1}{\beta -i\omega }
$$

_____________________ <strong>5分</strong>

**在连续点处，**

$$
=\frac{1}{2\pi }\int_{}^{}\frac{\beta cos\omega t-\omega sin\omega t}{\beta ^{2}+\omega ^{2}}d\omega =\frac{1}{\pi }\int_{}^{}\frac{\beta cos\omega t-\omega sin\omega t}{\beta ^{2}+\omega ^{2}}d\omegaf(t)=\frac{1}{2\pi }\int_{}^{}F(\omega )e^{i\omega t}d\omega =\frac{1}{2\pi }\int_{}^{}\frac{1}{\beta -i\omega }e^{i\omega t}d\omega =\frac{1}{2\pi }\int_{}^{}\frac{\beta +i\omega }{\beta ^{2}+\omega ^{2}}(cos\omega t+isin\omega t)d\omega
$$

_____________________<strong>3分</strong>

<strong>因此</strong> $\int_{}^{}\frac{\beta cos\omega t-\omega sin\omega t}{\beta ^{2}+\omega ^{2}}d\omega =\left\{\right.$ <strong>。</strong> _____________________<strong>1分</strong>

**六、（10分）利用Laplace变换求微分方程组**

$$
\left\{\right.
$$

**满足初始条件** $\left\{\right.$ **的解.**

**解  假设** $x(t)$ **<text style="bold">的拉普拉斯变换为**</text> $X(s)$ **，** $y(t)$ **<text style="bold">的拉普拉斯变换为**</text> $Y(s)$ **，** 方程组两边同时进行拉普拉斯变换得

$$
\left\{\right.
$$

**整理得**

$\left\{\right.$ _____________________                     <strong>6分</strong>

**求拉普拉斯逆变换得**

**留数方法** $x(t)=Res[\frac{1}{(s-3)^{2}}e^{st},s=3]=\lim_{s\to 3}(e^{st})^{'}|=te^{3t}$

**或卷积方法** $x(t)=e^{3t}*e^{3t}=te^{3t}$

$$
y(t)=Res[\frac{s-2}{(s-3)^{2}}e^{st},s=3]=\lim_{s\to 3}((s-2)e^{st})^{'}|=e^{3t}+te^{3t}
$$

**或** $Y(s)=\frac{s-2}{(s-3)^{2}}=\frac{1}{s-3}+\frac{1}{(s-3)^{2}}$ **，从而** $y(t)=e^{3t}+te^{3t}$

_____________________<strong>4分</strong>

**七、（6分）证明刘维尔定理： 在有限复平面上有界且解析的函数是常值函数。**

**证明 设在复平面上存在** $M>0,$ **使对所有** $z, |f(z)|\leq M$ **. 设** $z_{0}$ **是复平面上任意一点，R**

**为任意正整数，** $|f(z)|$ **在** $C:|z-z_{0}|\leq R$ **上解析，由高阶导数公式及估值不等式**

$|f^{'}(z_{0})|=\left|\frac{1}{2\pi i}\int_{}^{}\frac{f(z)}{(z-z_{0})^{2}}dz\right|\leq \frac{1}{2\pi }\frac{M}{R^{2}}2\pi R=\frac{M}{R}$ ___________<strong>4分</strong>

<strong>令</strong> $R\rightarrow +\infty$ <strong>得</strong> $|f^{'}(z_{0})|=0$ <strong>. 由</strong> $z_{0}$ <strong>的任意性，</strong> $f(z)$ <strong>在复平面上恒为常数.</strong>_______<strong>2分</strong>