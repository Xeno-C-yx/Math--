# 数学分析·第15章：Fourier 级数——题目与详细解答

> 来源：第15章末尾 1 段作业视频和 2 段习题视频。

## 一、判断题

### 1. $1,\cos x,\sin x,\ldots$ 在 $[0,\pi]$ 上是否构成正交系

不构成。例如

$$\int_0^\pi1\cdot\sin x\,dx=2\ne0.$$

三角函数系的标准正交区间应取长度为 $2\pi$ 的完整周期区间（如 $[-\pi,\pi]$）。

### 2. 可积且绝对可积的 $2\pi$ 周期函数，其 Fourier 系数是否趋于零

是。这是 Riemann–Lebesgue 引理：

$$\boxed{a_n\to0,quad b_n\to0}.$$

### 3. 若 $f$ 在 $[a,b]$ 上可积且绝对可积，判断

$$\lim_{n\to\infty}\int_a^bf(x)(\cos nx+\sin nx)dx.$$

由 Riemann–Lebesgue 引理，两项都趋于零，故极限为 $\boxed0$。

## 二、选择题

### 4. $x^2$ 在 $(-\pi,\pi)$ 上的 Fourier 级数

$x^2$ 为偶函数，$b_n=0$。计算

$$\frac{a_0}{2}=\frac1\pi\int_0^\pi x^2dx=\frac{\pi^2}{3},$$

$$a_n=\frac2\pi\int_0^\pi x^2\cos nxdx=\frac{4(-1)^n}{n^2}.$$

所以

$$\boxed{x^2=\frac{\pi^2}{3}+4\sum_{n=1}^\infty\frac{(-1)^n}{n^2}\cos nx}.$$

### 5. 三角波的余弦级数

视频图像对应的偶三角波只有奇次余弦项。其展开为

$$\boxed{f(x)=\frac4\pi\sum_{n=1}^\infty
\frac{\cos(2n-1)x}{(2n-1)^2}}.$$

在 $x=0$ 处，右端等于 $\frac4\pi\cdot\frac{\pi^2}{8}=\pi/2$，与图像峰值吻合。

## 三、典型 Fourier 展开

### 6. $f(x)=x$，$x\in[-\pi,\pi]$

$f$ 为奇函数，$a_0=a_n=0$。分部积分：

$$b_n=\frac2\pi\int_0^\pi x\sin nxdx=\frac{2(-1)^{n+1}}n.$$

故

$$\boxed{x=2\sum_{n=1}^\infty\frac{(-1)^{n+1}}n\sin nx},\qquad -\pi<x<\pi.$$

### 7. 两段常数函数

设

$$f(x)=\begin{cases}c_1,&-\pi<x<0,\\c_2,&0<x<\pi.
\end{cases}$$

则

$$a_0=c_1+c_2,qquad a_n=0,$$

$$b_n=\frac{c_2-c_1}{\pi n}\bigl(1-(-1)^n\bigr).$$

所以只有奇次正弦项：

$$\boxed{f(x)\sim\frac{c_1+c_2}{2}
+\frac{2(c_2-c_1)}\pi\sum_{k=1}^\infty\frac{\sin(2k-1)x}{2k-1}}.$$

在跳跃点取左右极限的平均值。

### 8. $f(x)=|x|$，$x\in[-\pi,\pi]$

$f$ 为偶函数：

$$\frac{a_0}{2}=\frac\pi2,qquad
a_n=\frac2\pi\int_0^\pi x\cos nxdx
=\frac{2}{\pi n^2}\bigl((-1)^n-1\bigr).$$

故

$$\boxed{|x|=\frac\pi2-rac4\pi\sum_{k=1}^\infty
\frac{\cos(2k-1)x}{(2k-1)^2}}.$$

### 9. $f(x)=\dfrac{\pi^2-x^2}{2}$，$x\in[-\pi,\pi]$

为偶函数。由第4题 $x^2$ 的展开直接得到

$$\boxed{\frac{\pi^2-x^2}{2}
=\frac{\pi^2}{3}+2\sum_{n=1}^\infty\frac{(-1)^{n+1}}{n^2}\cos nx}.$$

### 10. $f(x)=x+1$ 在 $[0,\pi]$ 上展开为余弦级数

作偶延拓，得到 $|x|+1$。系数为

$$\frac{a_0}{2}=1+\frac\pi2,$$

$$a_n=\frac2\pi\int_0^\pi(x+1)\cos nxdx
=\frac{2}{\pi n^2}\bigl((-1)^n-1\bigr).$$

因此

$$\boxed{x+1=1+\frac\pi2-rac4\pi\sum_{k=1}^\infty
\frac{\cos(2k-1)x}{(2k-1)^2}},\quad0<x<\pi.$$

### 11. 半区间为 $t$、半区间为 $0$ 的函数

设

$$f(t)=\begin{cases}t,&-\pi\le t<0,\\0,&0\le t<\pi.
\end{cases}$$

则

$$\frac{a_0}{2}=-\frac\pi4,$$

$$a_n=\frac{1-(-1)^n}{\pi n^2},qquad
b_n=\frac{(-1)^{n+1}}n.$$

所以

$$\boxed{f(x)\sim-\frac\pi4+
\sum_{n=1}^\infty\left[
\frac{1-(-1)^n}{\pi n^2}\cos nx+
\frac{(-1)^{n+1}}n\sin nx\right]}.$$

### 12. 矩形波

设 $2\pi$ 周期函数在一周期内为

$$f(x)=\begin{cases}-\pi/4,&-\pi\le x<0,\\0,&x=0,\\\pi/4,&0<x<\pi.
\end{cases}$$

$f$ 为奇函数，$a_0=a_n=0$，

$$b_n=\frac2\pi\int_0^\pi\frac\pi4\sin nxdx
=\frac{1-(-1)^n}{2n}.$$

故

$$\boxed{f(x)\sim\sum_{k=1}^\infty\frac{\sin(2k-1)x}{2k-1}}.$$

## 四、收敛点的取值规则

若周期延拓后的函数在 $x_0$ 处满足 Dirichlet 条件，则 Fourier 级数收敛到

$$\boxed{\frac{f(x_0^-)+f(x_0^+)}2}.$$

因此：连续点收敛到函数值；跳跃点收敛到左右极限平均值；端点要先按周期延拓寻找左右极限。

## 视频索引

1. 作业讲解（13:50）
2. 习题讲解1（23:12）
3. 习题讲解2（17:55）
