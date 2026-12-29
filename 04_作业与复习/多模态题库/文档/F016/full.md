# 2020—2021《复变函数与积分变换》期末试题勘误及答案解析

2023 年 12 月 30 日

## 1 试题勘误

1. 填空题.1: 此题的题干应该更改为：

对于映射 $\omega = \frac { 1 } { z }$ ，直线 x = 1 的像曲线为 (写出方程).

2. 填空题.3: 此题的题干应该更改为:

设 $f ( z ) = x ^ { 2 } + y ^ { 2 } + y - 2 - i x$ ，则 $f ^ { \prime } ( 0 ) =$

## 2 额外的背景知识补充

正确完成本套试题并不需要知道这里的任何知识点，但是对于这些知识点有一个大致的了解将会让你完全理解本套题目所有潜在的出题动机，从而更轻松地取得满分。

## 2.1 Morera(莫雷拉) 定理

此定理相当于在一个弱条件 (只要求 f(z) 在复平面上的某区域 D 内连续) 下 Cauchy 积分定理的逆定理。其叙述如下:

Theorem 1 (Morera 定理). 如果 f(z) 是定义在复平面上某开集 D 内的一个连续的复值函数，且对于D 内的任意分段光滑 (连续可微) 闭曲线 $\gamma ^ { 1 }$ ，都满足

$$
\oint_ {\gamma} f (z) \mathrm{d} z = 0
$$

则 f(z) 在区域 D 内解析。

这里概括引用 Wikipedia<sup>2</sup> 上给出的一个十分简单的证明思路如下:

Proof Sketch.

1. 不失一般性，我们认定 D 是单连通的，然后取定 D 中的一点 $z _ { \mathrm { 0 } }$ ，并针对 $\forall z \in D$ 定义如下函数:

$$
F (z) = \int_ {\gamma} f (\zeta) \mathrm{d} \zeta
$$

其中 $\gamma : [ 0 , 1 ] \to D$ 取定为满足 $\gamma ( 0 ) = z _ { 0 } , \ \gamma ( 1 ) = z$ 的分段光滑曲线.

2. 这里 Cauchy 积分定理保证了 F(z) 是 D 上良定义的单值函数，也即 F(z) 值与具体的积分路径无关.

3. 注意到 $\forall z , F ^ { \prime } ( z ) = f ( z )$ ，故 F(z) 是 D 内的全纯函数，故 f(z) 作为解析函数 F(z) 的导数，也在D 内解析.

■

## 2.2 反演

通过 $f ( z ) = { \frac { 1 } { z } }$ 执行的一种特殊的莫比乌斯变换<sup>3</sup>称为复反演。

$$
z = r e ^ {i \theta} \longrightarrow \frac {1}{z} = \frac {1}{r} e ^ {- i \theta} = \overline {{\frac {1}{r} e ^ {i \theta}}}
$$

这表明复反演是由相继的两个步骤所组成的:

1. 保持 z 的辐角不变，将其模值映射为原有值的倒数，即 $r e ^ { i \theta }  \frac { 1 } { r } e ^ { i \theta }$ . 这一步称为 几何反演，也就是一般意义上反演所指代的内容.

2. 对上述结果做复共轭，也即将其关于实轴对称: ${ \frac { 1 } { r } } e ^ { i \theta } \to { \frac { \overline { { { 1 } } } } { r } } e ^ { i \theta } = { \frac { 1 } { r } } e ^ { - i \theta }$

其中几何反演拥有如下两个惊人的性质:

• 对于任意不经过原点的直线 L，几何反演会将它映射为一个过原点的圆周.<sup>4</sup>

• 对于任意不经过原点的圆周 C，几何反演会将它映射为另一个不经过原点的圆周.<sup>5</sup>

并且这两个性质可以从几何上给出如下极为简洁的证明.[1]

对于直线的几何反演.

![](images/bc3a8795324b0a122d6db12ccfef78cd6a5d8ae607ee34687c4719f1244e2f46.jpg)  
图 1: 证明不过原点直线 L 反演性质的几何方法

<sup>5</sup>若 C 过原点，则由上一条的结论可知会被映射为一条不过原点的直线.

在图 1 中，我们需要证明随着点 b 的改变， $\angle \widetilde { \boldsymbol { a } } \widetilde { \boldsymbol { b } } \boldsymbol { q }$ 始终保持为 $9 0 ^ { \circ }$ . 从图中我们可以看到，由几何反演的定义可知

$$
[ q a ] [ q \widetilde {a} ] = [ q b ] [ \widetilde {q b} ] = 1
$$

故 $\triangle \ a b q$ 和 $\Delta \widetilde { b a q }$ 公共角的两条夹边对应成比例:

$$
\frac {[ q a ]}{[ \widetilde {q b} ]} = \frac {[ q b ]}{[ q \widetilde {a} ]}
$$

这表明两三角形相似，故足以保证 $\angle \widetilde { a } \widetilde { b } q = \angle q a b = 9 0 ^ { \circ }$

ee由此得证: 任意不经过原点的直线 L，几何反演会将它映射为一个过原点的圆周.

对于圆周的几何反演.

![](images/f4fa5ea38c1777de5755a226262c63e062002799eab41aa99671d1f8ac14bad3.jpg)  
图 2: 证明不过原点圆周 L 反演性质的几何方法

在图 2 中，我们需要证明随着点 c 的改变， $\angle \widetilde { a c b }$ 始终保持为 $9 0 ^ { \circ }$ . 从图中我们可以看到，由几何反演的定义可知

$$
[ q a ] [ q \widetilde {a} ] = [ q b ] [ \widetilde {q b} ] = [ q c ] [ q \widetilde {c} ] = 1
$$

故 $\Delta \ c b q$ 和 $\Delta \widetilde { b c q }$ 公共角的两条夹边对应成比例:

$$
\frac {[ q b ]}{[ q \widetilde {c} ]} = \frac {[ q c ]}{[ q \widetilde {b} ]}
$$

这表明两三角形相似，故足以保证图中的两黑角相等. 又因为 $\triangle \ c a q$ 和 $\triangle \ \widetilde { a c q }$ 公共角的两条夹边对应成比例:

$$
\frac {[ q a ]}{[ q \widetilde {c} ]} = \frac {[ q c ]}{[ q \widetilde {a} ]}
$$

e e这表明此对三角形也相似，足以保证图中两灰角相等. 从而由 灰角-黑角 $= 9 0 ^ { \circ }$ 可知 $\angle \widetilde { a c b } = 9 0 ^ { \circ }$

ee由此得证: 任意不经过原点的圆周 C，几何反演会将它映射为另一个不经过原点的圆周.

## 2.3 复积分与向量场——Polya(波利亚) 向量场

考虑如下复积分:

$$
\int_ {K} H (z) \mathrm{d} z
$$

取出曲线 K 上某固定点的局部，可以做如下展开 $H ( z ) = | H ( z ) | e ^ { i \beta }$ 和 $\mathrm { d } z = e ^ { i \alpha } \mathrm { d } s$ . 考虑到

$$
H (z) \mathrm{d} z = | H (z) | e ^ {i (\alpha + \beta)} \mathrm{d} s = | H (z) | e ^ {i (\alpha - (- \beta))} \mathrm{d} s
$$

我们可以将 $\theta = \alpha - \left( - \beta \right)$ 解释为 dz 与 $\overline { { H ( z ) } }$ 的辐角差，这一点如图 3 所示.

![](images/69a2869bb01a46ff5c2f99596447979418a8a134b7cd13ec4d9795a63a103c4b.jpg)  
图 3: Polya 向量场

这时由于

$$
H (z) \mathrm{d} z = | H (z) | e ^ {i \theta} \mathrm{d} s = | \overline {{H (z)}} | e ^ {i \theta} \mathrm{d} s = \left[ | \overline {{H (z)}} | \cos \theta + i | \overline {{H (z)}} | \sin \theta \right] \mathrm{d} s
$$

所以正如图中所示出的，若将 $\overline { { H ( z ) } }$ 视作向量，并记当前固定点处的单位切向量和单位法向量分别为 $T$ 和 N，则有:

$$
H (z) \mathrm{d} z = \left[ | \overline {{H (z)}} | \cos \theta + i | \overline {{H (z)}} | \sin \theta \right] \mathrm{d} s = \left[ | \overline {{H (z)}} | \cdot T + i | \overline {{H (z)}} | \cdot N \right] \mathrm{d} s
$$

注意到 $| \overline { { H ( z ) } } | \cdot T$ 和 $| \overline { { H ( z ) } } | \cdot N$ 恰好分别是该点处向量场 $\overline { { H ( z ) } }$ 的功和流量.

我们称由 $\overline { { H ( z ) } }$ 在复平面中绘制出的向量场为 $H ( z )$ 的 $P o l y a$ 向量场. 它使得复积分直接获得了一个非常直观的解释:

$$
\int_ {K} H (z) \mathrm{d} z = \mathcal {W} [ \overline {{H}}, K ] + i \mathcal {F} [ \overline {{H}}, K ]
$$

其中 $\mathcal { W } [ \overline { { H } } , K ]$ 和 ${ \mathcal { F } } [ { \overline { { H } } } , K ]$ 分别表示 $H ( z )$ 的波利亚向量场在曲线 K 上的总功和总流量.

## 3 需要回顾的要点

1. 一对特殊的傅里叶变换对:

$$
\left\{ \begin{array}{r c l} \delta (t - t _ {0}) & \Longleftrightarrow & e ^ {- i \omega t _ {0}} \\ e ^ {i \omega_ {0} t} & \Longleftrightarrow & 2 \pi \delta (\omega - \omega_ {0}) \end{array} \right.
$$

2. Laplace 变换的积分性质: 若 $f ( t ) \Longleftrightarrow F ( s )$ ，则:

$$
\int_ {0} ^ {t} f (\tau) \mathrm{d} \tau \Longleftrightarrow \frac {F (s)}{s}
$$

3. 如无说明，lnz 为一个多值函数. 例如 $\ln ( 1 + i ) = { \frac { \ln 2 } { 2 } } + i \left( { \frac { \pi } { 4 } } + 2 k \pi \right)$ ，而不是 ${ \frac { \ln 2 } { 2 } } + i \left( { \frac { \pi } { 4 } } \right)$

4. 注意 Fourier 积分对于第一类间断点的过渡. 例如，若 $t _ { 0 }$ 是实值函数 f(t) 的第一类间断点，则有:

$$
\frac {1}{2 \pi} \int_ {- \infty} ^ {+ \infty} F (\omega) e ^ {i \omega t _ {0}} \mathrm{d} \omega = \frac {f (t _ {0} ^ {-}) + f (t _ {0} ^ {+})}{2}
$$

## 4 试题答案与部分答案解析

## 4.1 第一大题

## 1 B

Proof Sketch.

$$
\left| \frac {a - b}{1 - \overline {{a}} b} \right| ^ {2} = \frac {(a - b) (\overline {{a}} - \overline {{b}})}{(1 - \overline {{a}} b) (1 - a \overline {{b}})} = \frac {| a | ^ {2} - a \overline {{b}} - \overline {{a}} b + | b | ^ {2}}{1 - a \overline {{b}} - \overline {{a}} b + | a | ^ {2} | b | ^ {2}}
$$

既然 $| a |$ 和 $| b |$ 中至少有一个为 1，那么上式必然为 1，从而得证.

## 2 D

Proof Sketch. 不难化简出如下结果:

$$
(x + 2) ^ {2} + y ^ {2} > 2
$$

此为一个圆的外部区域，显然是无界多连通区域.

## 3 D

Proof Sketch.

• 必要性的反例: 只需取 $f ( z ) ~ = ~ z$ , 然后取一个简单的积分曲线 C 为正向的如下矩形围道即可:$( 0 , - 1 ) - ( 1 , - 1 ) - ( 1 , 1 ) - ( 0 , 1 ) - ( 0 , - 1 )$ . 我们发现该矩形的上下两边会在积分过程中被抵消，但左右两边的积分值始终存在，故足以保证积分值不可能为 0:

$$
\oint_ {C} | f (z) | \mathrm{d} z \neq 0
$$

![](images/96c5a2c1dbd19a3c5ba162a0256415e0d232a752791650f0d96843a75c348207.jpg)

• 充分性的反例: 考虑首先令 $f ( z )$ 为一常数，比如 $f ( z ) = 1 , \forall z \in D$ . 然后随机取 D 中的有限个点，让它们对应的函数值为 1. 这时 $f ( z )$ 甚至不连续，更不可能解析，但是仍然满足 $| f ( z ) | = 1$ ，故其模值解析，所以仍满足条件 $\oint _ { C } | f ( z ) | \mathrm { d } z \neq 0$ . 这表明充分性不成立.

但值得注意的是，本题中如下条件: 对于任意简单闭曲线 C 的积分满足 $\oint _ { C } | f ( z ) | \mathrm { d } z \neq 0$ , 由前面介绍的 Morera 定理知，只要补充条件 $| f ( z ) |$ 连续，则立即可得 $| f ( z ) |$ 解析. 这暗示了 对任意简单闭曲线C 的积分都满足 $\oint _ { C } f ( z ) \mathrm { d } z \neq 0$ 是一个很强的条件。因此我们在构造上述充分性的反例时，也要尽可能避免使得 f(z) 满足连续条件.

4 D

Proof Sketch. 注意这里只有 2 次幂，留数也是 0.

5 B

Proof Sketch. 只有一个极点 $z = 0$ ，且其留数为 $- { \frac { 1 } { 2 } } .$ 但一正一反两围道将积分结果抵消，故总的积分结果为 0.

6 C C

Proof Sketch. 在区域 $| z | \leqslant \frac 1 2$ 内， $\ln ( 1 + z )$ 解析，故围道积分值为 0.

7 A

Proof Sketch.

$$
\operatorname{Res} \left\{\frac {e ^ {\xi}}{(\xi - z) ^ {3}} \right\} \bigg | _ {\xi = z} = \left. \frac {1}{2 !} \frac {\mathrm{d} ^ {2}}{\mathrm{d} \xi^ {2}} e ^ {\xi} \right| _ {\xi = z} = \frac {1}{2} e ^ {z}
$$

故

$$
f (z) = \oint_ {| \xi | = 4} \frac {e ^ {\xi}}{(\xi - z) ^ {3}} \mathrm{d} \xi = \left\{ \begin{array}{l l} 2 \pi i \left(\frac {1}{2} e ^ {z}\right) = \pi i e ^ {z}, & | z | <   4 \\ 0, & | z | > 4 \end{array} \right.
$$

故

$$
f ^ {\prime} (\pi i) = \pi i e ^ {\pi i} = - \pi i
$$

8 C

9 C

10 B

## 4.2 第二大题

1 $\left( x - { \frac { 1 } { 2 } } \right) ^ { 2 } + y ^ { 2 } = { \frac { 1 } { 4 } }$

Proof Sketch. 可以采用参数方程做，也就是说将直线 $x = 1$ 写作 $1 + i t , ( - \infty < t < \infty )$ . 这时

$$
\omega = \frac {1}{1 + i t} = \frac {1 - i t}{1 + t ^ {2}}
$$

即

$$
\left\{ \begin{array}{l} x = \frac {1}{1 + t ^ {2}} \\ y = \frac {- t}{1 + t ^ {2}} \end{array} \right.
$$

验证，可得:

$$
\left(x - \frac {1}{2}\right) ^ {2} + y ^ {2} = \frac {(1 - t ^ {2}) ^ {2}}{4 (1 + t ^ {2}) ^ {2}} + \frac {4 t ^ {2}}{4 (1 + t ^ {2}) ^ {2}} = \frac {(1 + t ^ {2}) ^ {2}}{4 (1 + t ^ {2}) ^ {2}} = \frac {1}{4}
$$

另外，注意到 $\omega = \frac { 1 } { z }$ 正是在执行前述的复反演，考虑到直线 $x = 1$ 关于实轴的对称性，像曲线必然也关于实轴对称，所以可以直接使用前述几何反演的结论，故像曲线一定是一个过原点的圆. 又知道其圆周必定过点 (1,0)，所以像曲线为一个圆心在点 $( \frac { 1 } { 2 } , 0 )$ 处，以 $\frac { 1 } { 2 }$ 为半径的圆. 直接得到答案.

2 $e ^ { ( \pi / 4 + 2 k \pi ) + i \ln 2 / 2 }$

3 i

Proof Sketch. 注意在 $z = 0$ 处 f(z) 满足 CR 方程，故其导数可以写为

$$
f ^ {\prime} (z) = u _ {x} + i v _ {x}
$$

或者

$$
f ^ {\prime} (z) = \frac {u _ {y} + i v _ {y}}{i}
$$

从而易得 $f ^ { \prime } ( 0 ) = - i .$

4 $2 ( x - 1 ) y + i ( 2 x + y ^ { 2 } + C )$

5 2πi

Proof Sketch. 可以直接计算如下:

$$
\oint_ {C} \overline {{z}} \mathrm{d} z = \int_ {0} ^ {- 2 \pi} e ^ {- i \theta} d e ^ {i \theta} = \int_ {0} ^ {- 2 \pi} e ^ {- i \theta} i e ^ {i \theta} d \theta = - 2 \pi i
$$

另外，考虑到在圆周 $| z | = 1$ 上， $\overline { { z } } = \frac { 1 } { \relax _ { \ / { q } } }$ ，故 z 的波利亚向量场与 $\frac { 1 } { \gamma }$ 的完全一致. 又由于该围道积分值仅仅取决于向量场在曲线 C 上的总流量和总功，仅与单位圆周附近的向量场有关，故可知

$$
\oint_ {C} \overline {{z}} \mathrm{d} z = \oint_ {C} \frac {1}{z} \mathrm{d} z = - 2 \pi i \times 1 = - 2 \pi i
$$

■

6 2πi $\left( - e ^ { \pi / 2 } + e ^ { - \pi / 2 } \right)$ 或者写作 $- 4 \pi i \sinh { \frac { \pi } { 2 } }$ Proof Sketch. 举例说明如何求出 $z = { \frac { \stackrel { \textstyle \sp { \subset } } { \pi } } { 2 } }$ 处的留数: 记 $t = z - { \frac { \pi } { 2 } }$ ，于是

$$
{\frac {e ^ {z}}{\cos z}} = {\frac {e ^ {t + \pi / 2}}{\cos (t + \pi / 2)}} = - e ^ {\pi / 2} {\frac {e ^ {t}}{\sin t}}
$$

这时容易看出，被积函数在 $t = 0$ ，也就是 $z = \frac { \pi } { 2 }$ 处应当有一个一阶极点，所以其留数为:

$$
\mathrm{Res} \left\{\frac {e ^ {z}}{\cos z} \right\} \bigg | _ {z = \pi / 2} = \left. \frac {(z - \pi / 2) e ^ {z}}{\cos z} \right| _ {z = \pi / 2} = - e ^ {\pi / 2} \frac {t e ^ {t}}{\sin t} \bigg | _ {t = 0} = - e ^ {\pi / 2}
$$

同理，

$$
\mathrm{Res} \left\{\frac {e ^ {z}}{\cos z} \right\} \bigg | _ {z = - \pi / 2} = e ^ {- \pi / 2}
$$

故

$$
\oint_ {| z | = 2} \frac {e ^ {z}}{\cos z} \mathrm{d} z = 2 \pi i \left(\operatorname{Res} \left\{\frac {e ^ {z}}{\cos z} \right\} \Bigg | _ {z = \pi / 2} + \operatorname{Res} \left\{\frac {e ^ {z}}{\cos z} \right\} \Bigg | _ {z = - \pi / 2}\right) = 2 \pi i \left(- e ^ {\pi / 2} + e ^ {- \pi / 2}\right)
$$

■

<sup>7</sup> |<sup>z</sup>| <sup><</sup> <sup>1</sup>

8 8

9 $2 \pi \delta ( \omega - 1 )$

10 $\cos ( t - 3 ) u ( t - 3 )$

## 4.3 第三大题

$$
\oint_ {| z | = r} \frac {e ^ {z}}{z (1 - z) ^ {2}} \mathrm{d} z = \left\{ \begin{array}{l l} 2 \pi i, & 0 <   r <   1 \\ 2 \pi i (1 + e), & r > 1 \end{array} \right.
$$

## 4.4 第四大题

$$
f (z) = \frac {1}{(z - 1) ^ {2} z} = \left\{ \begin{array}{l l} \sum_ {k = - 2} ^ {\infty} (z - 1) ^ {k}, & 0 <   | z - 1 | <   1 \\ \sum_ {k = - \infty} ^ {- 3} (z - 1) ^ {k}, & | z - 1 | > 1 \end{array} \right.
$$

Proof Sketch. 首先取 $t = z - 1$ ，于是

$$
f (z) = f (t + 1) = \frac {1}{t ^ {2} (t + 1)}
$$

• 在环域 $0 < | z - 1 | < 1$ 内的幂级数展开式: 这时考虑 $0 < | t | < 1 \colon$

$$
{\frac {1}{t ^ {2} (t + 1)}} = {\frac {1}{t ^ {2}}} {\frac {1}{1 + t}} = {\frac {1}{t ^ {2}}} (1 + t + t ^ {2} + \dots) = {\frac {1}{t ^ {2}}} \sum_ {k = 0} ^ {\infty} t ^ {k} = \sum_ {k = - 2} ^ {\infty} (z - 1) ^ {k}
$$

• 在环域 $| z - 1 | > 1$ 内的幂级数展开式: 这时考虑 $| t | > 1$ (也即 $0 < | 1 / t | < 1 )$

$$
{\frac {1}{t ^ {2} (t + 1)}} = {\frac {1}{t ^ {3}}} {\frac {1}{1 + 1 / t}} = {\frac {1}{t ^ {3}}} (1 + {\frac {1}{t}} + {\frac {1}{t ^ {2}}} + \dots) = {\frac {1}{t ^ {3}}} \sum_ {k = 0} ^ {\infty} \left({\frac {1}{t}}\right) ^ {k} = \sum_ {k = - \infty} ^ {- 3} (z - 1) ^ {k}
$$

■

## 4.5 第五大题

$$
\int_ {0} ^ {+ \infty} \frac {\cos \omega t + \omega \sin \omega t}{1 + \omega^ {2}} \mathrm{d} \omega = \left\{ \begin{array}{l l} \pi e ^ {- t}, & t > 0 \\ \frac {\pi}{2}, & t = 0 \\ 0, & t <   0 \end{array} \right.
$$

## 4.6 第六大题

$$
y (t) = \frac {1}{3} e ^ {- t} + 4 e ^ {t} - \frac {7}{3} e ^ {2 t}
$$

## 4.7 第七大题

Proof Sketch. 由于 $f ( z ) = u ( z ) + i v ( z )$ 在 D 内解析，故

$$
\left\{ \begin{array}{l l} u _ {x} = v _ {y} \\ u _ {y} = - v _ {x} \end{array} \right.
$$

• 充分性: 又由于 ${ \overline { { f ( z ) } } } = u ( z ) - i v ( z )$ 在 D 内解析，故

$$
\left\{ \begin{array}{l l} u _ {x} = - v _ {y} \\ u _ {y} = v _ {x} \end{array} \right.
$$

联立前一个 CR 方程可知，这时可得 $u _ { x } = u _ { y } = v _ { x } = v _ { y } = 0$ ，故 u(z) 和 v(z) 都是 D 内的常数，从而保证了 f(z) 为 D 内的常数. 于是充分性得证.

• 必要性: 既然 f(z) 为 D 内的常数，那么 f(z) 也是 D 内的常数，满足 CR 方程，所以 f(z) 也在区域 D 内解析.

## 参考文献

[1] Tristan Needham. Visual Complex Analysis. Clarendon Press, new ed edition edition, February 1999.

[2] 吴崇试，高春媛. 数学物理方法. 北京大学出版社, 第三版 edition, May 2019.