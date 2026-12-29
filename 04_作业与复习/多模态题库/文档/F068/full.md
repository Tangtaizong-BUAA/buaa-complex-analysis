## 第七章 Fourier变换

1

## **1.单项选择题**

$(1) 设f(t)=\delta (t-t_{0}),则F[f(t)]=( )$

$(A) 1 (B) 2\pi (C)e^{i\omega _{0}t} (D) e^{-i\omega _{0}t}$

$(2) 设f(t)=cos \omega _{0}t,则F[f(t)]=( )$

$\begin{array}{c}(A) \pi [\delta (\omega +\omega _{0})+\delta (\omega -\omega _{0})]\\(B)\pi [\delta (\omega +\omega _{0})-\delta (\omega -\omega _{0})]\\(C)\pi i[\delta (\omega +\omega _{0})-\delta (\omega -\omega _{0})]\\(D)\pi i[\delta (\omega +\omega _{0})+\delta (\omega -\omega _{0})]\end{array}$

2

$(3) 设F[f(t)]=F(\omega ),则F[(t-2)f(t)]=( )$

$\begin{array}{c}(A) F^{'}(\omega )-2F(\omega ) (B) -F^{'}(\omega )-2F(\omega )\\(C) iF^{'}(\omega )-2F(\omega ) (D) -iF^{'}(\omega )-2F(\omega )\end{array}$

$(4) 设F[f(t)]=F(\omega ),则F[f(1-t)]=( )$

$\begin{array}{c}(A) F(\omega )e^{-i\omega } (B) F(-\omega )e^{-i\omega }\\(C) F(\omega )e^{i\omega } (D) F(-\omega )e^{i\omega } \end{array}$

$(5) 设f(t)=\delta (2-t)+e^{i\omega _{0}t},则F[f(t)]=( )$

$\begin{array}{c}(A) e^{-2\omega i}+2\pi \delta (\omega -\omega _{0}) (B) e^{2\omega i}+2\pi \delta (\omega -\omega _{0})\\(C) e^{-2\omega i}+2\pi \delta (\omega +\omega _{0}) (D) e^{2\omega i}+2\pi \delta (\omega +\omega _{0})\end{array}$

3

$(6) 下列变换中不正确的是( )$

$\begin{array}{c}(A) F[u(t)]=\frac{1}{i\omega }+\pi \delta (\omega ) (B) F[1]=2\pi \delta (\omega )\\(C) F[2\delta (t)] =1 (D) F[sgn(t)]=\frac{2}{i\omega } \end{array}$

$\begin{array}{c}(7) 设F[f(t)]=F(\omega ),假如当t\rightarrow +\infty 时,\\g(t)=\int_{}^{}f(t)dt\rightarrow 0,则F[\int_{}^{}f(t)dt]=( )\end{array}$

$\begin{array}{c}(A) \frac{1}{2i\omega }F(\frac{\omega }{2}) (B)\frac{1}{i\omega }F(\frac{\omega }{2}) \\(C) \frac{1}{2i\omega }F(\omega ) (D)\frac{1}{i\omega }F(\omega ) \end{array}$

4

$(8) 设f(t)=te^{i\omega _{0}t},则F[f(t)]=( )$

$\begin{array}{c}(A) 2\pi \delta ^{'}(\omega -\omega _{0}) (B) 2\pi \delta ^{'}(\omega +\omega _{0})\\(C) 2\pi i\delta ^{'}(\omega +\omega _{0}) (D) 2\pi i\delta (\omega -\omega _{0})\end{array}$

$\begin{array}{c}(9) 函数f(t)的振幅频谱|F(\omega )|与相位频谱\phi (\omega )\\具有奇偶性,其中( )\end{array}$

$\begin{array}{c}(A) |F(\omega )|为奇函数,\phi (\omega )为偶函数\\(B)|F(\omega )|为偶函数,\phi (\omega )为奇函数\\(C)|F(\omega )|与\phi (\omega )均为偶函数\\(D)|F(\omega )|与\phi (\omega )均为奇函数\end{array}$

5

$\begin{array}{c}(10)设 F[f(t)]=F(\omega ),则下列公式中不正确的\\是( )\end{array}$

$\begin{array}{c}(A) F[f(t)*f(t)]=(F(\omega ))^{2}\\(B) F[(f(t))^{2}]=\frac{1}{2\pi }F(\omega )*F(\omega )\\(C) F[f(t)e^{\pm i\omega _{0}t}]=F(\omega \pm \omega _{0})\\(D) \int_{}^{}[f(t)]^{2}dt=\frac{1}{2\pi }\int_{}^{}|F(\omega )|^{2}d\omega \end{array}$

6

## **2.填空题**

$\begin{array}{c}(1)设a>0, f(t)=\left\{\right.\\\end{array}$

$(2)设f(t)=sin^{2}t,则F[f(t)]=\underline{ }.$

$(3)设F[f(t)]=\frac{3}{1+\omega ^{2}},则f(t)=\underline{ }.$

$(4)设f(t)=\left\{\right.$

7

$\begin{array}{c}(5)积分方程\int_{}^{}f(t)sin \omega tdt=\left\{\right.\\\end{array}$

$3 求函数f(t)=te^{-t^{2}}的Fourier变换,并推证$

$\int_{}^{}\omega e^{-\frac{1}{4\omega ^{2}}}sin \omega td\omega =2\sqrt{\pi }te^{-t^{2}}.$

8

**答案**

**1.单项选择题**

1. **D    (2) A   (3) C   (4) B   (5) A**

**(6) C     (7) B   (8) D   (9) B   (10) C**

**2.填空题**

$(1)f(t)=\frac{2a}{\pi }\int_{}^{}\frac{cos \omega t}{a^{2}+\omega ^{2}}d\omega$

$(2)\pi \delta (\omega )-\frac{\pi }{2}[\delta (\omega +2)+\delta (\omega -2)]$

$(3) \frac{3}{2}e^{-|t|} (4) (1-e^{-t})u(t) (5) \frac{2(1-cost)}{\pi t}$

9

$\begin{array}{c}3. 由钟型脉冲函数的Fourier变换知,\\ F[e^{-t^{2}}]=\sqrt{\pi }e^{-\frac{\omega ^{2}}{4}}.\\再由微分性质可得\end{array}$

$F[te^{-t^{2}}]=\frac{\sqrt{\pi }}{2i}\omega e^{-\frac{\omega ^{2}}{4}}.$

$注意到f(t)为奇函数$

$f[t]=\frac{1}{2\pi }\int_{}^{}F[f(t)]e^{i\omega t}d\omega$

$=\frac{1}{2\pi }\int_{}^{}\frac{\sqrt{\pi }}{2i}\omega e^{i\omega t}d\omega$

10

$=\frac{1}{4i\pi }\int_{}^{}\omega ]e^{-\frac{\omega ^{2}}{4}}\cdot isin \omega td\omega$

## **即有**

$\int_{}^{}\omega ]e^{-\frac{\omega ^{2}}{4}}\cdot isin \omega td\omega =2\sqrt{\pi }f(t)=2\sqrt{\pi }te^{-t^{2}}.$

**放映结束，按Esc退出.**

11