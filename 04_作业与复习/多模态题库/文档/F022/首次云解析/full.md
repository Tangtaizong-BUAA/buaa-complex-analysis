## 一、（每题 3 分，共 30 分）

<table><tr><td>题号</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>答案</td><td>C</td><td>B</td><td>C</td><td>B</td><td>D</td><td>B</td><td>D</td><td>B</td><td>D</td><td>B</td></tr></table>

## 二、（12 分，每题 4 分）

（ 1 ） $f ( z ) = a y ^ { 3 } - 3 x ^ { 2 } y + \mathrm { i } ( x ^ { 3 } + b x y ^ { 2 } )$ 在整个复平面解析，令 $u = a y ^ { 3 } -$ $3 x ^ { 2 } y , v = x ^ { 3 } + b x y ^ { 2 }$ ，则对于任意的�和�，

$$
\frac {\partial u}{\partial x} = \frac {\partial v}{\partial y}, - 6 x y = 2 b x y\tag{1 分}
$$

$$
{\frac {\partial u}{\partial y}} = - {\frac {\partial v}{\partial x}}, 3 a y ^ {2} - 3 x ^ {2} = - 3 x ^ {2} - b y ^ {2}\tag{1 分}
$$

上述两个式子对于任意的�和�都成立，则 � = 1 ,� = −3

（2 分）

（2）设 $\begin{array} { r } { \cdot z _ { 0 } = a + b \mathrm { i } , \forall \mathrm { a r g } ( z _ { 0 } + 2 ) = \frac { \pi } { 3 } , \frac { b } { a + 2 } = \tan \frac { \pi } { 3 } = \sqrt { 3 } , } \end{array}$

（1 分）

由 $\begin{array} { r } { \arg ( z _ { 0 } - 2 ) = \frac { 5 \pi } { 6 } , } \end{array}$ ，得 $\begin{array} { r } { \frac { b } { a - 2 } = \tan \frac { 5 \pi } { 6 } = - \frac { \sqrt { 3 } } { 3 } } \end{array}$

（1 分）

求得 $\mathbf { \nabla } \cdot a = - 1 , b = \sqrt { 3 } , z _ { 0 } = - 1 + \sqrt { 3 } \mathbf { i }$

（2 分）

（3）由 $z ^ { 1 0 0 } = ( z - \mathrm { i } ) ^ { 1 0 0 }$ ，得

$$
\left(\frac {z - \mathrm{i}}{z}\right) ^ {1 0 0} = 1, z \neq 0\tag{1 分}
$$

即

$$
1 - \frac {\mathrm{i}}{z} = \mathrm{e} ^ {\frac {2 k \pi}{1 0 0} \mathrm{i}}, k = 0, 1, 2, \dots , 9 9\tag{2 分}
$$

若� = 0, 则 $\textstyle { \left| { \frac { \mathrm { i } } { z } } = 0 \right. }$ ，无意义. 故原方程的解为

$$
z = \frac {\mathrm{i}}{1 - \mathrm{e} ^ {\frac {k \pi}{5 0} \mathrm{i}}} = \frac {\sin^ {\frac {k \pi}{5 0}}}{2 (1 - \cos \frac {k \pi}{5 0})} + \frac {\mathrm{i}}{2}, k = 1, 2, \dots , 9 9\tag{1 分}
$$

## 三、（每题 5分，共 15分）

（1）注意到� = 1和� = −1在曲线C 的内部，则

$$
\begin{array}{c} I = \int_ {C} \frac {\mathrm{e} ^ {z}}{(z - 1) (z + 1)} \mathrm{d} z = 2 \pi \mathrm{i} \left[ \frac {\mathrm{e} ^ {z}}{z + 1} | _ {z = 1} + \frac {\mathrm{e} ^ {z}}{z - 1} | _ {z = - 1} \right] \\ = \pi \mathrm{i} (\mathrm{e} - \mathrm{e} ^ {- 1}) \end{array}\tag{3 分}
$$

（2 分）

（2）注意到� = 0在曲线C 的内部，� = 4在曲线C 的外部，

$$
I = \int_ {C} \frac {\mathrm{e} ^ {z}}{z ^ {2} (z - 4)} \mathrm{d} z = 2 \pi \mathrm{i} \left(\frac {\mathrm{e} ^ {z}}{z - 4}\right) ^ {\prime} \Big | _ {Z = 0}\tag{3 分}
$$

$$
= - \frac {5}{8} \pi \mathrm{i}\tag{2 分}
$$

（3）求 $\begin{array} { r } { \mathsf { R e s } \left( \frac { \mathsf { s i n } \ z } { z ^ { 2 } ( 1 - \mathsf e ^ { z } ) } , 0 \right) } \end{array}$

方法一：注意到z = 0是函数 $\displaystyle \cdot \frac { \sin { z } } { z ^ { 2 } ( 1 - \mathrm { e } ^ { z } ) }$ 的二级极点，则

（1 分）

$$
\mathrm{Res} \left(\frac {\sin z}{z ^ {2} (1 - \mathrm{e} ^ {z})}, 0\right) = \lim _ {z \to 0} \frac {\mathrm{d}}{\mathrm{d} z} \left(z ^ {2} \frac {\sin z}{z ^ {2} (1 - \mathrm{e} ^ {z})}\right)\tag{2 分}
$$

$$
= \lim _ {z \to 0} \frac {\cos z (1 - e ^ {z}) + \sin z e ^ {z}}{(1 - e ^ {z}) ^ {2}} = \frac {1}{2}\tag{2 分}
$$

方法二：直接计算�

$$
\frac {\sin z}{z ^ {2} (1 - \mathrm{e} ^ {z})} = \frac {\sum_ {n = 0} ^ {+ \infty} \frac {z ^ {2 n + 1}}{(2 n + 1) !}}{z ^ {2} \left(1 - \sum_ {n = 0} ^ {+ \infty} \frac {z ^ {n}}{n !}\right)} = - \frac {\sum_ {n = 1} ^ {+ \infty} \frac {z ^ {2 n}}{(2 n + 1) !}}{z ^ {2} \left(\sum_ {n = 1} ^ {+ \infty} \frac {z ^ {n - 1}}{n !}\right)}
$$

（2 分）

$$
= - \frac {1}{z ^ {2}} \left(1 - \frac {z ^ {2}}{3 !} + \frac {z ^ {4}}{5 !} - \dots\right) \left[ 1 - \left(\frac {z}{2} + \frac {z ^ {2}}{3 !} + \dots\right) + \left(\frac {z}{2} + \frac {z ^ {2}}{3 !} + \dots\right) ^ {2} + \dots \right]\tag{2 分}
$$

$$
c _ {- 1} = \frac {1}{2}\tag{1 分}
$$

四、（1）求 $\begin{array} { r } { F ( z ) = \int _ { 0 } ^ { z } e ^ { \zeta ^ { 2 } } \mathrm { d } \zeta } \end{array}$ 在� = 0处的泰勒展式.

$$
F (z) = \int_ {0} ^ {z} e ^ {\zeta^ {2}} \mathrm{d} \zeta = \int_ {0} ^ {z} \sum_ {n = 0} ^ {+ \infty} \frac {(\zeta^ {2}) ^ {n}}{n !} \mathrm{d} \zeta\tag{3 分}
$$

$$
= \sum_ {n = 0} ^ {+ \infty} \int_ {0} ^ {z} \frac {\zeta^ {2 n}}{n !} \mathrm{d} \zeta\tag{1 分}
$$

$$
= \sum_ {n = 0} ^ {+ \infty} \frac {z ^ {2 n + 1}}{n ! (2 n + 1)}\tag{1 分}
$$

（2）

1） $0 < | z - 1 | < 1$

$$
{\frac {1}{z ^ {2}}} = - \left({\frac {1}{z}}\right) ^ {\prime} = - \left({\frac {1}{1 + (z - 1)}}\right) ^ {\prime}\tag{2 分}
$$

$$
= - (\sum_ {n = 0} ^ {+ \infty} (- 1) ^ {n} (z - 1) ^ {n}) ^ {\prime} = \sum_ {n = 1} ^ {+ \infty} (- 1) ^ {n + 1} n (z - 1) ^ {n - 1}\tag{2 分}
$$

$$
f (z) = \frac {1}{z ^ {2} (z - 1)} = \sum_ {n = 1} ^ {+ \infty} (- 1) ^ {n + 1} n (z - 1) ^ {n - 2}\tag{1 分}
$$

2）当|�| > 1时， $\left| { \frac { 1 } { z } } \right| < 1$

（1 分）

$$
f (z) = \frac {1}{z ^ {2} (z - 1)} = \frac {1}{z ^ {3} \left(1 - \frac {1}{z}\right)}\tag{2 分}
$$

$$
= \frac {1}{z ^ {3}} \sum_ {n = 0} ^ {+ \infty} \frac {1}{z ^ {n}} = \sum_ {n = 0} ^ {+ \infty} \frac {1}{z ^ {n + 3}}\tag{2 分}
$$

五、（1）若 $f ( t ) = \delta ( 3 - t ) + \mathtt { s g n } ( t )$ ，计算ℱ[�(�)].

解： $\mathcal { F } [ f ( t ) ] = \mathcal { F } [ \delta ( 3 - t ) ] + \mathcal { F } [ s \mathrm { g n } ( t ) ]$

$$
\mathcal {F} [ \delta (3 - t) ] = \int_ {- \infty} ^ {+ \infty} \delta (3 - t) \mathrm{e} ^ {- \mathrm{i} \omega t} \mathrm{d} t = \int_ {- \infty} ^ {+ \infty} \delta (l) \mathrm{e} ^ {- \mathrm{i} \omega (3 - l)} \mathrm{d} l (l = 3 - t)
$$

$$
= \mathrm{e} ^ {- 3 \omega \mathrm{i}}\tag{3 分}
$$

$$
\mathcal {F} [ \mathrm{sgn} (t) ] = \mathcal {F} [ 2 u (t) - 1 ] = 2 \mathcal {F} [ 2 u (t) ] - \mathcal {F} [ 1 ] = 2 \left(\frac {1}{\mathrm{i} \omega} + \pi \delta (\omega)\right) - 2 \pi \delta (\omega) = \frac {2}{\mathrm{i} \omega}\tag{1 分}
$$

$$
\mathcal {F} [ f (t) ] = \mathrm{e} ^ {- 3 \omega \mathrm{i}} + \frac {2}{\mathrm{i} \omega}\tag{1 分}
$$

（2）已知 $\begin{array} { r } { | F ( s ) = \frac { 1 } { ( s ^ { 2 } + 4 ) ^ { 2 } } } \end{array}$ ，求其拉氏逆变换.

方法一：利用卷积方法

解：注意到 $\begin{array} { r } { F ( s ) = \frac { 1 } { ( s ^ { 2 } + 4 ) ^ { 2 } } = \frac { 1 } { 2 } \frac { 2 } { ( s ^ { 2 } + 4 ) } \cdot \frac { 1 } { 2 } \frac { 2 } { ( s ^ { 2 } + 4 ) } , } \end{array}$ ，而 $\begin{array} { r } { \mathcal { L } ^ { - 1 } \left[ \frac { 2 } { s ^ { 2 } + 4 } \right] = \sin 2 t } \end{array}$ ，由卷积性质，

$$
\mathcal {L} ^ {- 1} \left[ \frac {1}{(s ^ {2} + 4) ^ {2}} \right] = \left(\frac {1}{2} \sin 2 t\right) * \left(\frac {1}{2} \sin 2 t\right)\tag{2 分}
$$

$$
= \frac {1}{4} \int_ {0} ^ {t} \sin 2 \tau \sin 2 (t - \tau) \mathrm{d} \tau\tag{2 分}
$$

$$
= \frac {\sin 2 t}{1 6} - \frac {t \cos 2 t}{8}\tag{1 分}
$$

方法二：利用留数方法

� = 2i和� = −2i分别是 $\frac { 1 } { ( s ^ { 2 } + 4 ) ^ { 2 } }$ 的二级极点，则

$$
\mathcal {L} ^ {- 1} \left[ \frac {1}{(s ^ {2} + 4) ^ {2}} \right] = \operatorname{Res} \left(\frac {1}{(s ^ {2} + 4) ^ {2}} \mathrm{e} ^ {s t}, 2 \mathrm{i}\right) + \operatorname{Res} \left(\frac {1}{(s ^ {2} + 4) ^ {2}} \mathrm{e} ^ {s t}, - 2 \mathrm{i}\right)
$$

$$
\mathrm{Res} \left(\frac {1}{(s ^ {2} + 4) ^ {2}} \mathrm{e} ^ {s t}, 2 \mathrm{i}\right) = \lim _ {s \to 2 \mathrm{i}} \frac {\mathrm{d}}{\mathrm{d} s} \left[ (s - 2 \mathrm{i}) ^ {2} \frac {1}{(s ^ {2} + 4) ^ {2}} \mathrm{e} ^ {s t} \right] = \frac {- 2 t \mathrm{e} ^ {2 \mathrm{i} t} - \mathrm{i} \mathrm{e} ^ {2 \mathrm{i} t}}{3 2}\tag{2 分}
$$

$$
\mathrm{Res} \left(\frac {1}{(s ^ {2} + 4) ^ {2}} \mathrm{e} ^ {s t}, - 2 \mathrm{i}\right) = \lim _ {s \to - 2 \mathrm{i}} \frac {\mathrm{d}}{\mathrm{d} s} \left[ (s + 2 \mathrm{i}) ^ {2} \frac {1}{(s ^ {2} + 4) ^ {2}} \mathrm{e} ^ {s t} \right] = \frac {- 2 t \mathrm{e} ^ {- 2 \mathrm{i} t} + \mathrm{i} \mathrm{e} ^ {- 2 i t}}{3 2}\tag{2 分}
$$

$$
\mathcal {L} ^ {- 1} \left[ \frac {1}{(s ^ {2} + 4) ^ {2}} \right] = \frac {\sin 2 t}{1 6} - \frac {t \cos 2 t}{8}\tag{1 分}
$$

六、（8 分）求函数 $\mathbf { \mathcal { f } } ( t ) = \operatorname { e } ^ { - | t | } \mathbf { \cos } t$ 傅立叶变换， 并证明积分

$$
\int_ {0} ^ {+ \infty} \frac {\omega^ {2} + 2}{\omega^ {4} + 4} \cos (\omega t) \mathrm{d} \omega = \frac {\pi}{2} \mathrm{e} ^ {- | t |} \cos t
$$

解：计算�(�)的傅立叶变换，有

$$
F (\omega) = \mathcal {F} [ f (t) ] = \int_ {- \infty} ^ {+ \infty} \mathrm{e} ^ {- | t |} \cos t \mathrm{e} ^ {- \mathrm{i} \omega t} \mathrm{d} t = \frac {1}{2} \int_ {- \infty} ^ {+ \infty} \mathrm{e} ^ {- | t |} \bigl (\mathrm{e} ^ {\mathrm{i} t} + \mathrm{e} ^ {- \mathrm{i} t} \bigr) \mathrm{e} ^ {- \mathrm{i} \omega t} \mathrm{d} t
$$

$$
\begin{array}{r l} & = \frac {1}{2} \int_ {0} ^ {+ \infty} \left(\mathrm{e} ^ {(- 1 + \mathrm{i} (1 - \omega)) t} + \mathrm{e} ^ {(- 1 - \mathrm{i} (1 + \omega)) t}\right) \mathrm{d} t + \frac {1}{2} \int_ {- \infty} ^ {0} \left(\mathrm{e} ^ {(1 + \mathrm{i} (1 - \omega)) t} + \mathrm{e} ^ {(1 - \mathrm{i} (1 + \omega)) t}\right) \mathrm{d} t \\ & = \frac {1}{2} \int_ {0} ^ {+ \infty} \left(\mathrm{e} ^ {(- 1 + \mathrm{i} (1 - \omega)) t} + \mathrm{e} ^ {(- 1 - \mathrm{i} (1 + \omega)) t}\right) \mathrm{d} t \\ & \qquad + \frac {1}{2} \int_ {0} ^ {+ \infty} \left(\mathrm{e} ^ {- (1 + \mathrm{i} (1 - \omega)) t} + \mathrm{e} ^ {- (1 - \mathrm{i} (1 + \omega)) t}\right) \mathrm{d} t \\ & = \frac {1}{2} \left(\frac {1}{1 - \mathrm{i} (1 - \omega)} + \frac {1}{1 + \mathrm{i} (1 + \omega)}\right) + \frac {1}{2} \left(\frac {1}{1 + \mathrm{i} (1 - \omega)} + \frac {1}{1 - \mathrm{i} (1 + \omega)}\right) \\ & = \frac {2 \omega^ {2} + 4}{\omega^ {4} + 4} \end{array} \tag {5分}
$$

计算�(�)的傅立叶逆变换，有

$$
f (t) = \frac {1}{2 \pi} \int_ {- \infty} ^ {+ \infty} \frac {2 \omega^ {2} + 4}{\omega^ {4} + 4} \mathrm{e} ^ {\mathrm{i} \omega t} \mathrm{d} \omega = \frac {1}{\pi} \int_ {- \infty} ^ {+ \infty} \frac {\omega^ {2} + 2}{\omega^ {4} + 4} (\cos \omega t + \mathrm{i} \sin \omega t) \mathrm{d} \omega\tag{2 分}
$$

注意到 $\frac { \omega ^ { 2 } + 2 } { \omega ^ { 4 } + 4 } \cos { \omega t }$ 为偶函数， $\frac { \omega ^ { 2 } + 2 } { \omega ^ { 4 } + 4 }$ sin��为奇函数，则

$$
f (t) = \frac {1}{\pi} \int_ {- \infty} ^ {+ \infty} \frac {2 \omega^ {2} + 4}{\omega^ {4} + 4} \cos \omega t \mathrm{d} \omega
$$

即

$$
\int_ {0} ^ {+ \infty} \frac {\omega^ {2} + 2}{\omega^ {2} + 4} \cos (\omega t) \mathrm{d} \omega = \frac {\pi}{2} \mathrm{e} ^ {- | t |} \cos t\tag{1 分}
$$

七、（10 分）利用 Laplace变换求解下述方程组的解，

$$
\left\{ \begin{array}{l l} x ^ {\prime} + x - y = \mathrm{e} ^ {t}, \\ 3 x + y ^ {\prime} - 2 y = 2 \mathrm{e} ^ {t}, \end{array} \right. x (0) = y (0) = 1.
$$

解：对上述方程两端做 Laplace变换，可得

$$
\left\{ \begin{array}{l} s X (s) - 1 + X (s) - Y (s) = \frac {1}{s - 1}, \\ 3 X (s) + s Y (s) - 1 - 2 Y (s) = \frac {2}{s - 1}, \end{array} \right.\tag{5 分}
$$

可求得

$$
\left\{ \begin{array}{l} (s + 1) X (s) - Y (s) = \frac {s}{s - 1}, \\ 3 X (s) + (s - 2) Y (s) = \frac {s + 1}{s - 1}, \end{array} \right.
$$

$$
\mathrm{解得} X (s) = Y (s) = {\frac {1}{s - 1}}.\tag{3 分}
$$

求其拉普拉斯逆变换，得 $x ( t ) = y ( t ) = \mathbf { e } ^ { t }$

（2 分）