七、（10分）利用拉普拉斯变换求解微积分方程组

$$
\left\{ \begin{array}{l} x ^ {\prime \prime} + 2 x ^ {\prime} + \int_ {0} ^ {t} y (\tau) d \tau = 0 \\ 4 x ^ {\prime \prime} - x ^ {\prime} + y = e ^ {- t} \end{array} , \quad x (0) = 0, x ^ {\prime} (0) = - 1 \right. 。
$$

$$
\begin{array}{r l} {\int_ {0} ^ {+ \infty} e ^ {- t} e ^ {- s t} d t} & {= \int_ {0} ^ {+ \infty} e ^ {- (s + 1) t} d t} \\ & {= - \frac {e ^ {(s + 1) t} | _ {0} ^ {+ \infty}}{s + 1}} \\ & {= \frac {1}{s + 1}} \end{array}
$$

$$
\begin{array}{r l} {\mathrm{解:}} & {s ^ {2} X (s) - s X (0) - x ^ {\prime} (0) + 2 (s X (s) - x (0)) + \frac {Y (s)}{s} = 0} \\ & {\mathrm{即} S ^ {2} X (s) + 1 + 2 S X (s) + \frac {Y (s)}{s} = 0} \\ & {(S ^ {2} + 2 s) X (s) + \frac {Y (s)}{s} + 1 = 0} \\ & {- [ S (S ^ {2} + 2 s) X (s) + s ] = Y (s)} \\ & {4 (S ^ {2} X (s) - s (0) - x ^ {\prime} (0)) - (6 X (s) - x (0)) + Y (s) = \frac {1}{s + 1}} \\ & {\mathrm{即} 4 (S ^ {2} X (s) + 1) - S X (s) + Y (s) = \frac {1}{s + 1}} \\ & {Y (s) = \frac {1}{s + 1} - 4 (S ^ {2} X (s) + 1) + s X (s)} \\ & {\frac {3 + 3 s - s ^ {2}}{s (s - 1) ^ {2} (s + 1)} = - s (S ^ {2} + 2 s) X (s) - s = \frac {1}{s + 1} - 4 S ^ {2} X (s) - 4 + s X (s)} \\ & {(s) = \frac {1}{S (s - 1) ^ {2}} [ 4 - s - \frac {1}{s + 1} ] X (s) [ S ^ {3} + 2 s ^ {2} - 4 S ^ {2} + s ] = 4 - s - \frac {1}{s + 1}} \\ & {X (s) [ S ^ {3} - 2 s ^ {2} + b ] = 4 - s - \frac {1}{s + 1} X (s) = \frac {1}{S (s + 3) (s + 1)} [ 4 - s - \frac {1}{s + 1}.} \end{array}
$$

八（6分）证明：若 $f(z)$ 在 $z$ 平面上解析，且 $\left|f(z)\right|$ 恒大于正常数 $M$ ，试证 $f(z)$ 为常值函

数.

$$
\begin{array}{r l} & {\frac {3 (s + 1) - s ^ {2}}{s (s - 1) ^ {2} (s + 1)}} \\ & {= \frac {B}{s (s - 1) ^ {2}} = \frac {s}{(s - 1) ^ {2} (s + 1)}} \\ & {= - 3 (\frac {1}{s (s - 1)} - \frac {1}{(s - 1) ^ {2}}) = \frac {s + 1 - 1}{(s - 1) ^ {2} (s + 1)} = - 3 (\frac {1}{s - 1} - \frac {1}{s} - \frac {1}{(s - 1) ^ {2}}) - (\frac {1}{(s - 1) ^ {2}} - \frac {1}{(s - 1) ^ {2} (s + 1)}} \\ & {= - 3 (\frac {1}{s - 1} - \frac {1}{s} - \frac {1}{(s - 1) ^ {2}}) - \frac {1}{(s - 1) ^ {2}} + \frac {1}{(s - 1) ^ {2} (s + 1)}} \\ & {= - 3 (\frac {1}{s - 1} - \frac {1}{s}) + 2 \cdot \frac {1}{(s - 1) ^ {2}} - \frac {1}{2} (\frac {1}{(s - 1) (s + 1)} - \frac {1}{(s - 1) ^ {2}})} \\ & {\quad \downarrow} \\ & {- 3 (e ^ {t} - 1) + 2 t - \frac {1}{2} (e ^ {t} - e ^ {- t} - t)} \\ & {= - \frac {7}{5} e ^ {t} + 2 t - \frac {1}{2} e ^ {- t} + 3 = - \frac {7}{5} e ^ {t} - \frac {1}{2} e ^ {- t} + \frac {5}{4} + 2.} \end{array}
$$