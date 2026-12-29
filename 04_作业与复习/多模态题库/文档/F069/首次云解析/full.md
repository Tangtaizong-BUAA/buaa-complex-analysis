## 第八章 Laplace变换

自测题

1

## **1.单项选择题**

$(1) 设f(t)=e^{-t}u(t-1),则L[f(t)]=( )$

$(A) \frac{e^{-(s-1)}}{s-1} (B)\frac{e^{-(s+1)}}{s+1} (C)\frac{e^{-s}}{s-1} (D) \frac{e^{-s}}{s+1}$

$(2) 函数\delta (2-t)的Laplace变换L[\delta (2-t)]=( )$

$(A) 等于1 (B)等于e^{2s} (C)等于e^{-2s} (D)不存在$

$(3) 设f(t)=sin(t-\frac{\pi }{3}),则L[f(t)]=( )$

$(A) \frac{1-\sqrt{3}s}{2(1+s^{2})} (B)\frac{s-\sqrt{3}}{2(s^{2}+1)}$

2

$(C)\frac{e^{-\frac{\pi }{3}s}}{1+s^{2}} (D) \frac{s}{s^{2}+1}e^{-\frac{\pi }{3}s}$

$(4) 设L[f(t)]=F(s),则L[\int_{}^{}(t-2)e^{2t}f(t)dt]=( )$

$\begin{array}{c}(A) -\frac{1}{s}[F^{'}(s-2)+2F(s-2)]\\(B) -\frac{1}{s}[F^{'}(s+2)+2F(s+2)]\\(C) \frac{1}{s}[F^{'}(s-2)-2F(s-2)]\\(D) \frac{1}{s}[F^{'}(s+2)-2F(s+2)]\end{array}$

3

$\begin{array}{c}(5) 设a,k,m均为正常数,则下列变换中,正确\\的是( )\end{array}$

$\begin{array}{c}(A) L[e^{-at}coskt]=\frac{s-a}{(s-a)^{2}+k^{2}}\\(B) L[e^{-at}\delta (t)]=1\\(C) L[t^{m}e^{at}]=\frac{(m-1)!}{(s+a)^{m}}\\(D) L[u(kt-m)]=\frac{1}{s}e^{-\frac{k}{m}s}\end{array}$

4

$(6) 函数\frac{s^{2}}{s^{2}+1}的Laplace逆变换L^{-1}[\frac{s^{2}}{s^{2}+1}]=( )$

$\begin{array}{c}(A) \delta (t)+cost (B) \delta (t)-cost\\(C) \delta (t)+sint (D) \delta (t)-sint\end{array}$

$\begin{array}{c}(7) 函数\frac{2e^{-s}-e^{-2s}}{s}的Laplace逆变换L^{-1}[\frac{2e^{-s}-e^{-2s}}{s}]\\( )\end{array}$

$\begin{array}{c}(A) u(t-2)-2u(t-1) (B) u(t-1)-2u(t-2)\\(C) 2u(t-1)-u(t-2) (D) 2u(t-2)-u(t-1)\end{array}$

5

$(8) 设L[f(t)]=F(s),则下列公式中,不正确的是( )$

$\begin{array}{c}(A) f(t)=\frac{(-1)^{n}}{t^{n}}L^{-1}[F^{(n)}(s)]\\(B) f^{'}(t)=L^{-1}[sF(s)]-f(0)\delta (t)\\(C) \int_{}^{}f(t)dt=L^{-1}[\frac{F(s)}{s}]\\(D) e^{at}f(t)=L^{-1}[F(s+a)]\end{array}$

6

$\begin{array}{c}(9)利用Laplace变换的性质,实积分\\\int_{}^{}te^{-at}sinbtdt(a>0)的值为( )\end{array}$

$\begin{array}{c}(A) \frac{b^{2}-a^{2}}{(a^{2}+b^{2})^{2}} (B)\frac{a^{2}-b^{2}}{(a^{2}+b^{2})^{2}}\\(C) \frac{2ab}{(a^{2}+b^{2})^{2}} (D) \frac{-2ab}{(a^{2}+b^{2})^{2}}\end{array}$

7

## **2.填空题**

$(1)设L[f(t)]=F(s),a>0,则L[e^{-\frac{t}{a}}f(\frac{t}{a})]=\underline{ }.$

$(2)设f(t)=\frac{2}{t}(1-cosat),则L[f(t)]=\underline{ }.$

$\begin{array}{c}(3)函数\frac{s+1}{(s+2)^{4}}的Laplace逆变换L^{-1}[\frac{s+1}{(s+2)^{4}}]\\\underline{ }.\end{array}$

$\begin{array}{c}(4)函数ln\frac{s^{2}+1}{s(s+1)}的Laplace逆变换L^{-1}[ln\frac{s^{2}+1}{s(s+1)}]\\\underline{ }.\end{array}$

8

$\begin{array}{c}3 求下列函数的Laplace变换:\\(1)f(t)=|sint|; (2)f(t)=e^{-5t}\int_{}^{}\frac{sin2t}{t}dt.\end{array}$

$\begin{array}{c}4 求下列函数的Laplace逆变换:\\(1)F(s)=\frac{s^{3}+8s^{2}+26s+22}{s^{3}+7s^{2}+14s+8}; \\(2)F(s)=\frac{4a^{3}}{s^{4}+4a^{4}}(a>0).\end{array}$

$\begin{array}{c}5 求解积分方程\\1-2sint=y(t)+\int_{}^{}e^{2(t-\tau )}y(\tau )d\tau .\end{array}$

9

$\begin{array}{c}6 求微分方程组\\ \left\{\right.\\\end{array}$

10

**答案**

**1.单项选择题**

1. **B    (2)C   (3) A   (4) A   (5) B**

**(6) B     (7) D   (8) C   (9) D   (10) C**

**2.填空题**

$(2)ln\frac{s^{2}+a^{2}}{s^{2}}$

$(1) aF(as+1)$

$(4)\frac{1}{t}(1+e^{-t}-2cost)$

$(3) \frac{1}{2}t^{2}e^{-2t}-\frac{1}{6}t^{3}e^{-2t}$

11

$\begin{array}{c}3.(1)注意到f(t)是以\pi 为周期的函数\\L[f(t)]=\frac{1}{1-e^{-\pi s}}\int_{}^{}|sint|e^{-st}dt\end{array}$

$=\frac{1}{1-e^{-\pi s}}\int_{}^{}sinte^{-st}dt$

$=\frac{1}{1-e^{-\pi s}}[\frac{e^{-st}}{1+s^{2}}(-ssint-cost]|_{t=0}^{t=\pi }$

$=\frac{1}{1-e^{-\pi s}}\frac{e^{-\pi s}+1}{1+s^{2}}$

12

$\begin{array}{c}(2)由积分性质\\L[\int_{}^{}\frac{sin2t}{t}dt]=\frac{1}{s}L[\frac{sin2t}{t}]=\frac{1}{s}\int_{}^{}L[sin2t]ds\\ =\frac{1}{s}\int_{}^{}\frac{2}{4+s^{2}}ds=\frac{1}{s}[arctan\frac{s}{2}]|_{s}^{\infty }\\ =\frac{1}{s}(\frac{\pi }{2}-arctan\frac{s}{2}).\end{array}$

## **.**

13

## **５．（１）由**

$\begin{array}{c}F(s)=\frac{s^{3}+8s^{2}+26s+22}{s^{3}+7s^{2}+14s+8}\\ =1+\frac{s^{2}+12s+14}{(s+1)(s+2)(s+4)}\\ =1+\frac{1}{s+1}+\frac{3}{s+2}-\frac{3}{s+4}\end{array}$

$则L^{-1}[F(s)]=\delta (t)+e^{-t}+3e^{-2t}-3e^{-4t}.$

14

$(2)因s^{4}+4a^{4}有4个根s_{k}=\sqrt{2}ae^{\frac{\pi +2k\pi }{4}}(k=0,1,2,3),则$

$L^{-1}[F(s)]=\sum_{k=0}^{3}Res[\frac{4a^{3}e^{st}}{s^{4}+4a^{4}},s_{k}]=\sum_{k=0}^{3}\frac{4a^{3}}{4s_{k}^{3}}e^{s_{k}t}$

$=sinat\cdot [\frac{1}{2}(e^{at}+e^{-at})]-cosat\cdot [\frac{1}{2}(e^{at}-e^{-at})].$

15

$\begin{array}{c}6.方程两边同时取Laplace变换,并设\\L[y(t)]=Y(s),则\\ \frac{1}{s}-\frac{2}{s^{2}+1}=Y(s)+\frac{1}{s-2}Y(s).\end{array}$

$\begin{array}{c}即\\ Y(s)=\frac{(s-2)(s-1)}{s(s^{2}+1)}=\frac{2}{s}-\frac{s}{s^{2}+1}-3\frac{1}{s^{2}+1}.\end{array}$

$\begin{array}{c}取Laplace逆变换得\\ y(t)=2-cost-3sint.\end{array}$

16

$\begin{array}{c}6.方程组中每个方程两边同时取Laplace变换,并设\\L[x(t)]=X(s),L[y(t)]=Y(s),则\end{array}$

$\left\{\right.$

17

$\begin{array}{c}解之得\\ \left\{\right.\\\end{array}$

$\begin{array}{c}取Laplace逆变换\\ \left\{\right.\\\end{array}$

## **放映结束，按Esc退出**

18