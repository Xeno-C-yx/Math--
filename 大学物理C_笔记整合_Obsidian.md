---
title: 大学物理 C｜题库笔记整合与公式推导
course: 大学物理 C
type: 复习笔记
source: 大学物理C_三份题库考点整理_优化排版.pdf
tags:
  - 大学物理C
  - 物理复习
  - 力学
  - 振动与波动
  - 热学
  - 电磁学
  - 波动光学
created: 2026-06-28
---

# 大学物理 C｜题库笔记整合与公式推导

> [!note] 使用说明
> 这份笔记按照你原 PDF 中**被划线、圈出、手写补充较多**的地方重新整合。重点不是单纯罗列公式，而是解释：  
> 1. 公式从哪里来；  
> 2. 什么时候能用；  
> 3. 题目中看到什么关键词要立刻触发什么方法；  
> 4. 哪些地方最容易因为正负号、方向、条件而丢分。

---

# 0. 总原则：不要只背公式，要知道公式从哪里来

计算题建议先固定成六步：

1. 写研究对象：质点、系统、气体、导体、光路，还是某一点。
2. 写坐标与正方向：尤其是动量、冲量、圆周运动、波动、磁场方向题。
3. 先列符号式：不要一上来直接代数值。
4. 判断适用条件：守恒量、准静态、绝热、等温、外力矩是否为零、是否有半波损失。
5. 代入数据并带单位：最后一行必须有单位；矢量题必须写方向。
6. 检查物理意义：正负号、方向、数量级是否合理。

> [!important] 核心意识
> 大学物理 C 的题通常不是难在公式复杂，而是难在：
> - 对象没选清楚；
> - 方向没写清楚；
> - 守恒条件没判断；
> - 物理量符号混用。

例如：
- 热学中 $n$ 常表示物质的量，单位 mol；
- 气体动理论中 $n_0=N/V$ 表示分子数密度；
- 电学中 $U$ 有时表示电势差；
- 热学中 $U$ 表示内能。

为了避免混乱，电势最好写成 $V$ 或 $\varphi$。

---

# 1. 力学

## 1.1 运动学：$v=s/t$ 不是万能公式

你在页边写了类似：

$$
v=\frac{s}{t},\qquad a=\frac{v}{t}\sim \frac{s}{t^2}.
$$

这类式子只能作为**匀速、匀变速或量纲估算**，正式题目要从定义出发。

若给位置矢量：

$$
\vec r(t)=x(t)\vec i+y(t)\vec j+z(t)\vec k,
$$

则速度为：

$$
\vec v(t)=\frac{d\vec r}{dt}
=x'(t)\vec i+y'(t)\vec j+z'(t)\vec k.
$$

加速度为：

$$
\vec a(t)=\frac{d\vec v}{dt}
=\frac{d^2\vec r}{dt^2}
=x''(t)\vec i+y''(t)\vec j+z''(t)\vec k.
$$

速度大小为：

$$
|\vec v|=\sqrt{v_x^2+v_y^2+v_z^2}.
$$

> [!warning] 易错点
> 速度大小不能把分量直接相加。  
> 错误写法：
> $$
> |\vec v|=v_x+v_y+v_z.
> $$
> 正确写法：
> $$
> |\vec v|=\sqrt{v_x^2+v_y^2+v_z^2}.
> $$

---

### 轨迹方程：本质是消去参数

若给：

$$
x=f(t),\qquad y=g(t),
$$

求轨迹时要把 $t$ 消去。

例如：

$$
x=2t,\qquad y=t^2.
$$

由第一式得：

$$
t=\frac{x}{2}.
$$

代入第二式：

$$
y=\left(\frac{x}{2}\right)^2=\frac{x^2}{4}.
$$

所以轨迹是抛物线。

---

### 平均速度：注意“第几秒内”

第 $2$ 秒内，指的是从 $t=1$ 到 $t=2$，不是从 $t=0$ 到 $t=2$。

因此：

$$
\bar v=\frac{x(2)-x(1)}{2-1}.
$$

不是：

$$
\bar v=\frac{x(2)-x(0)}{2}.
$$

---

## 1.2 圆周运动：切向管快慢，法向管拐弯

基本定义：

$$
\omega=\frac{d\theta}{dt},\qquad 
\alpha=\frac{d\omega}{dt}.
$$

线速度与角速度关系：

$$
v=R\omega.
$$

切向加速度：

$$
a_\tau=R\alpha=\frac{dv}{dt}.
$$

法向加速度：

$$
a_n=R\omega^2=\frac{v^2}{R}.
$$

> [!important] 概念核心
> - 切向加速度 $a_\tau$ 改变速度大小；
> - 法向加速度 $a_n$ 改变速度方向。

所以即使速率不变，只要在圆周上运动，也有：

$$
a_n=\frac{v^2}{R}.
$$

总加速度大小：

$$
a=\sqrt{a_\tau^2+a_n^2}.
$$

---

### 夹角题：看角是相对切线还是相对半径

如果角 $\varphi$ 是加速度与半径方向的夹角：

$$
\tan\varphi=\frac{a_\tau}{a_n}.
$$

如果角 $\varphi$ 是加速度与切线方向的夹角：

$$
\tan\varphi=\frac{a_n}{a_\tau}.
$$

> [!warning] 易错点
> 不要死背 $\tan\varphi=a_\tau/a_n$。  
> 先画出 $a_\tau$ 和 $a_n$ 的方向，再看题目问的角是相对谁。

---

## 1.3 冲量、动量与碰撞

你在笔记里写了：

$$
Ft=\Delta p.
$$

更一般地应该写成：

$$
\vec I=\int \vec F\,dt=\Delta \vec p.
$$

如果力恒定，才有：

$$
\vec I=\vec F\Delta t.
$$

---

### 动量守恒的真正条件

动量守恒不是看到“碰撞”就直接用，而是要判断：

$$
\sum \vec I_{\text{外}}=0.
$$

如果某一方向外力冲量可以忽略，则这一方向动量守恒。

例如水平方向：

$$
m_1v_{1x}+m_2v_{2x}
=
m_1v'_{1x}+m_2v'_{2x}.
$$

但竖直方向可能不守恒，因为重力、支持力可能有明显冲量。

> [!note] 考场写法
> “由于碰撞时间极短，水平方向外力冲量可忽略，所以水平方向动量守恒。”

---

### 完全非弹性碰撞

完全非弹性碰撞的特点是：碰后两物体有共同速度 $v$。

动量守恒：

$$
m_1v_1+m_2v_2=(m_1+m_2)v.
$$

于是：

$$
v=\frac{m_1v_1+m_2v_2}{m_1+m_2}.
$$

机械能通常损失：

$$
\Delta E_k=E_{k,\text{后}}-E_{k,\text{前}}<0.
$$

损失的机械能转化为内能、形变能、声能等。

---

## 1.4 角动量守恒

角动量守恒的条件是合外力矩为零：

$$
\vec M_{\text{外}}=\frac{d\vec L}{dt}=0.
$$

因此：

$$
\vec L=\text{常量}.
$$

对质点绕固定点运动，如果速度垂直半径：

$$
L=mrv=mr^2\omega.
$$

所以：

$$
mr^2\omega=\text{常量}.
$$

> [!example] 典型情境
> - 人坐转椅收手；
> - 星体在中心力场中运动；
> - 质点受到始终指向圆心的力。

半径变小，则角速度变大：

$$
r\downarrow\quad\Rightarrow\quad \omega\uparrow.
$$

---

## 1.5 功与能：力随位置变时一定积分

功的定义是：

$$
W=\int \vec F\cdot d\vec r.
$$

这说明功是力沿路径的空间积累。

如果力恒定，且力与位移夹角为 $\theta$，才有：

$$
W=Fs\cos\theta.
$$

---

### 弹簧势能推导

弹簧力：

$$
F=-kx.
$$

外力缓慢拉伸弹簧时，外力大小为 $kx$。从 $0$ 拉到 $x$ 做功：

$$
W_{\text{外}}=\int_0^x kx\,dx=\frac12kx^2.
$$

这部分功储存在弹簧中，成为弹性势能：

$$
E_p=\frac12kx^2.
$$

保守力做功等于势能减少：

$$
W_{\text{保}}=-\Delta E_p.
$$

---

### 能量方程统一写法

如果存在非保守力做功：

$$
E_{\text{初}}+W_{\text{非保}}=E_{\text{末}}.
$$

如果只有重力、弹力等保守力做功：

$$
E_{k1}+E_{p1}=E_{k2}+E_{p2}.
$$

如果使用动能定理：

$$
W_{\text{合}}=\Delta E_k.
$$

> [!warning] 易错点
> 摩擦力做功通常为负：
> $$
> W_f=-fs.
> $$
> 但如果题目问“克服摩擦力做功”，通常取正值：
> $$
> W_{\text{克服摩擦}}=fs.
> $$

---

# 2. 振动与波动

## 2.1 简谐振动：位移、速度、加速度三者相位不同

标准式：

$$
x=A\cos(\omega t+\varphi).
$$

速度：

$$
v=\frac{dx}{dt}
=-A\omega\sin(\omega t+\varphi).
$$

加速度：

$$
a=\frac{dv}{dt}
=-A\omega^2\cos(\omega t+\varphi).
$$

因为：

$$
x=A\cos(\omega t+\varphi),
$$

所以：

$$
a=-\omega^2x.
$$

> [!important] 概念核心
> 简谐振动的加速度总是指向平衡位置，并与位移方向相反。

---

### 最大速度与最大加速度

速度最大值：

$$
v_{\max}=A\omega.
$$

加速度最大值：

$$
a_{\max}=A\omega^2.
$$

位置关系：

| 位置 | 位移 | 速度 | 加速度 |
|---|---:|---:|---:|
| 平衡位置 | $0$ | 最大 | $0$ |
| 端点 | $\pm A$ | $0$ | 最大 |

---

### 弹簧振子

角频率：

$$
\omega=\sqrt{\frac{k}{m}}.
$$

周期：

$$
T=2\pi\sqrt{\frac{m}{k}}.
$$

总能量：

$$
E=\frac12kA^2=\frac12m\omega^2A^2.
$$

> [!note] 关键理解
> 简谐振动总能量只和振幅有关，振幅越大，总能量越大。

---

## 2.2 波动方程：固定 $x$ 看振动，固定 $t$ 看波形

沿 $+x$ 方向传播：

$$
y=A\cos\left[\omega\left(t-\frac{x}{u}\right)+\varphi_0\right].
$$

也可以写成：

$$
y=A\cos(\omega t-kx+\varphi_0).
$$

其中：

$$
k=\frac{2\pi}{\lambda},\qquad 
u=\lambda f=\frac{\omega}{k}.
$$

沿 $-x$ 方向传播：

$$
y=A\cos\left[\omega\left(t+\frac{x}{u}\right)+\varphi_0\right],
$$

即：

$$
y=A\cos(\omega t+kx+\varphi_0).
$$

> [!important] 方向判断
> $$
> +x\text{ 传播：}\omega t-kx
> $$
> $$
> -x\text{ 传播：}\omega t+kx
> $$

---

### 相位差

同一波上两点相距 $\Delta x$：

$$
\Delta\varphi=\frac{2\pi}{\lambda}\Delta x.
$$

若问“落后多少时间”：

$$
\Delta\varphi=\omega\Delta t.
$$

所以：

$$
\Delta t=\frac{\Delta\varphi}{\omega}.
$$

---

### 波峰与波谷条件

波函数：

$$
y=A\cos(\omega t-kx+\varphi_0).
$$

波峰条件：

$$
\omega t-kx+\varphi_0=2m\pi.
$$

波谷条件：

$$
\omega t-kx+\varphi_0=(2m+1)\pi.
$$

---

## 2.3 同频振动合成：本质是相量相加

设：

$$
y_1=A_1\cos(\omega t+\varphi_1),
$$

$$
y_2=A_2\cos(\omega t+\varphi_2).
$$

合振动：

$$
y=A\cos(\omega t+\varphi).
$$

合振幅公式：

$$
A^2=A_1^2+A_2^2+2A_1A_2\cos(\varphi_2-\varphi_1).
$$

合初相：

$$
\tan\varphi=
\frac{A_1\sin\varphi_1+A_2\sin\varphi_2}
{A_1\cos\varphi_1+A_2\cos\varphi_2}.
$$

同相：

$$
\Delta\varphi=2m\pi,\qquad A=A_1+A_2.
$$

反相：

$$
\Delta\varphi=(2m+1)\pi,\qquad A=|A_1-A_2|.
$$

机械波干涉条件：

$$
\boxed{\text{频率相同、振动方向相同、相位差恒定。}}
$$

---

## 2.4 驻波：振幅变成位置的函数

两列等幅、同频、反向传播的波：

$$
y_1=A\cos(\omega t-kx),
$$

$$
y_2=A\cos(\omega t+kx).
$$

叠加：

$$
y=y_1+y_2=2A\cos kx\cos\omega t.
$$

这里：

$$
2A|\cos kx|
$$

是位置 $x$ 处的振幅。

波腹条件：

$$
|\cos kx|=1.
$$

波节条件：

$$
\cos kx=0.
$$

相邻波腹间距：

$$
\frac{\lambda}{2}.
$$

相邻波节间距：

$$
\frac{\lambda}{2}.
$$

波节到相邻波腹的距离：

$$
\frac{\lambda}{4}.
$$

---

# 3. 热学

## 3.1 理想气体状态方程：宏观式与微观式

理想气体状态方程：

$$
pV=nRT=NkT.
$$

其中：

$$
n=\frac{N}{N_A}
$$

是物质的量。

玻尔兹曼常数：

$$
k=\frac{R}{N_A}.
$$

所以：

$$
pV=\frac{N}{N_A}RT=NkT.
$$

两边除以 $V$：

$$
p=\frac{N}{V}kT.
$$

令：

$$
n_0=\frac{N}{V},
$$

则：

$$
p=n_0kT.
$$

> [!warning] 符号辨析
> - $n$：物质的量，单位 mol；
> - $n_0$：分子数密度，单位 $\mathrm{m^{-3}}$；
> - $N$：分子总数。

---

## 3.2 温度与分子平均平动动能

气体动理论给出：

$$
p=\frac23 n_0\overline{\varepsilon_k}.
$$

又有：

$$
p=n_0kT.
$$

所以：

$$
n_0kT=\frac23 n_0\overline{\varepsilon_k}.
$$

约去 $n_0$：

$$
\overline{\varepsilon_k}=\frac32kT.
$$

> [!important] 物理意义
> 温度反映分子的平均平动动能。温度越高，分子无规则热运动越剧烈。

---

## 3.3 自由度与内能

每个自由度平均能量：

$$
\frac12kT.
$$

若一个分子有 $i$ 个自由度，则一个分子的平均能量：

$$
\frac{i}{2}kT.
$$

$N$ 个分子总内能：

$$
U=N\cdot \frac{i}{2}kT.
$$

因为：

$$
Nk=nR,
$$

所以：

$$
U=\frac{i}{2}nRT.
$$

温度变化时：

$$
\Delta U=\frac{i}{2}nR\Delta T.
$$

常见自由度：

| 气体类型 | 自由度 $i$ |
|---|---:|
| 单原子分子 | $3$ |
| 刚性双原子分子 | $5$ |
| 刚性多原子分子 | $6$ |

> [!note] 关键理解
> 理想气体内能只与温度有关，与体积、压强变化路径无关。

---

## 3.4 热力学第一定律

第一定律：

$$
Q=\Delta U+W.
$$

这里的约定是：

$$
W=\text{系统对外做功}.
$$

因此：
- 气体膨胀：$W>0$；
- 气体压缩：$W<0$；
- 吸热：$Q>0$；
- 放热：$Q<0$。

---

### 等体过程

体积不变：

$$
W=0.
$$

所以：

$$
Q=\Delta U.
$$

---

### 等压过程

压强不变：

$$
W=p\Delta V.
$$

又因为：

$$
p\Delta V=nR\Delta T,
$$

所以：

$$
W=nR\Delta T.
$$

热量：

$$
Q=\Delta U+W=nC_p\Delta T.
$$

---

### 等温过程

温度不变：

$$
\Delta U=0.
$$

所以：

$$
Q=W.
$$

理想气体等温膨胀做功：

$$
W=nRT\ln\frac{V_2}{V_1}.
$$

因此：

$$
Q=nRT\ln\frac{V_2}{V_1}.
$$

如果 $V_2>V_1$，则 $\ln(V_2/V_1)>0$，吸热。  
如果 $V_2<V_1$，则 $\ln(V_2/V_1)<0$，放热。

---

### 绝热过程

绝热：

$$
Q=0.
$$

所以：

$$
W=-\Delta U.
$$

准静态绝热还满足：

$$
pV^\gamma=\text{常量},
$$

$$
TV^{\gamma-1}=\text{常量}.
$$

---

### 循环过程

循环过程回到初态：

$$
\Delta U=0.
$$

因此：

$$
Q_{\text{净}}=W_{\text{净}}.
$$

在 $p-V$ 图中，循环过程净功等于闭合曲线围成的面积。

---

## 3.5 第二定律、卡诺热机与制冷机

热机效率：

$$
\eta=\frac{W}{Q_1}=1-\frac{Q_2}{Q_1}.
$$

卡诺热机效率：

$$
\eta=1-\frac{T_2}{T_1}.
$$

> [!warning] 温度必须使用 K
> 不能直接用摄氏温度代入卡诺公式。

制冷机的制冷系数：

$$
\varepsilon=\frac{Q_2}{W}.
$$

卡诺制冷机：

$$
\varepsilon=\frac{T_2}{T_1-T_2}.
$$

> [!note] 区分热机与制冷机
> - 热机：看吸收的热量中有多少转化为功；
> - 制冷机：看花一个单位功能搬走多少热。

---

# 4. 静电场

## 4.1 库仑定律、电场与电势

库仑常数：

$$
k=\frac{1}{4\pi\varepsilon_0}.
$$

点电荷电场：

$$
\vec E=k\frac{q}{r^2}\hat r
=\frac{1}{4\pi\varepsilon_0}\frac{q}{r^2}\hat r.
$$

多个点电荷电场：

$$
\vec E=\sum_i \vec E_i.
$$

> [!important] 电场是矢量
> 电场叠加时必须考虑方向，不能直接代数相加。

点电荷电势：

$$
V=k\frac{q}{r}.
$$

多个点电荷电势：

$$
V=\sum_i k\frac{q_i}{r_i}.
$$

> [!note] 电势是标量
> 电势叠加可以直接代数相加。

---

## 4.2 连续带电体

线电荷：

$$
dq=\lambda dl.
$$

面电荷：

$$
dq=\sigma dS.
$$

体电荷：

$$
dq=\rho dV.
$$

电势微元：

$$
dV=k\frac{dq}{r}.
$$

因此：

$$
V=\int k\frac{dq}{r}.
$$

电场微元：

$$
d\vec E=k\frac{dq}{r^2}\hat r.
$$

因此：

$$
\vec E=\int k\frac{dq}{r^2}\hat r.
$$

> [!warning] 易错点
> 电势是标量积分；电场是矢量积分。  
> 对称分量往往会抵消，只保留目标方向上的分量。

---

## 4.3 高斯定理

高斯定理：

$$
\oint \vec E\cdot d\vec S=\frac{q_{\text{内}}}{\varepsilon_0}.
$$

这个式子永远成立，但只有高度对称时才适合用来求 $E$。

常见对称性：

| 对称性 | 高斯面 | 通量表达 |
|---|---|---|
| 球对称 | 球面 | $E\cdot 4\pi r^2$ |
| 柱对称 | 同轴圆柱面 | $E\cdot 2\pi rL$ |
| 无限大平面 | 柱形盒 | $2ES$ |

---

### 球对称

$$
E\cdot 4\pi r^2=\frac{q_{\text{内}}}{\varepsilon_0}.
$$

所以：

$$
E=\frac{q_{\text{内}}}{4\pi\varepsilon_0r^2}.
$$

---

### 无限大均匀带电平面

选柱形盒：

$$
2ES=\frac{\sigma S}{\varepsilon_0}.
$$

所以：

$$
E=\frac{\sigma}{2\varepsilon_0}.
$$

---

### 导体表面外侧

导体表面外侧：

$$
E=\frac{\sigma}{\varepsilon_0}.
$$

导体内部静电平衡：

$$
E=0.
$$

导体是等势体，净电荷分布在表面。

---

## 4.4 电势差与电场的关系

标准写法：

$$
V_b-V_a=-\int_a^b \vec E\cdot d\vec l.
$$

也可写成：

$$
V_a-V_b=\int_a^b \vec E\cdot d\vec l.
$$

电场力做功：

$$
W_{a\to b}=q(V_a-V_b).
$$

> [!note] 理解
> 正电荷从高电势到低电势，电场力做正功；从低电势到高电势，电场力做负功。

---

## 4.5 电容器

电容定义：

$$
C=\frac{Q}{U}.
$$

平行板电容器：

$$
C=\frac{\varepsilon S}{d}.
$$

串联电容：

$$
\frac1C=\frac1{C_1}+\frac1{C_2}.
$$

并联电容：

$$
C=C_1+C_2.
$$

> [!important] 记忆逻辑
> - 串联：电荷相同，电压分配；
> - 并联：电压相同，电荷分配。

---

# 5. 稳恒磁场

## 5.1 安培环路定理

安培环路定理：

$$
\oint \vec B\cdot d\vec l=\mu_0 I_{\text{内}}.
$$

无限长直导线：

$$
B\cdot 2\pi r=\mu_0I.
$$

所以：

$$
B=\frac{\mu_0I}{2\pi r}.
$$

方向用右手螺旋定则。

---

### 长直螺线管

长直螺线管内部：

$$
B=\mu_0 n I.
$$

其中 $n$ 是单位长度匝数。

---

### 均匀载流圆柱导体

导体内部 $r<R$：

$$
I_{\text{内}}=I\frac{r^2}{R^2}.
$$

安培环路：

$$
B\cdot 2\pi r=\mu_0 I\frac{r^2}{R^2}.
$$

所以：

$$
B=\frac{\mu_0Ir}{2\pi R^2}.
$$

导体外部 $r>R$：

$$
B=\frac{\mu_0I}{2\pi r}.
$$

---

## 5.2 毕奥-萨伐尔定律与圆弧电流

圆弧电流在圆心处的磁场：

$$
B=\frac{\mu_0I\theta}{4\pi R}.
$$

其中 $\theta$ 必须用弧度。

半圆：

$$
\theta=\pi,\qquad B=\frac{\mu_0I}{4R}.
$$

整圆：

$$
\theta=2\pi,\qquad B=\frac{\mu_0I}{2R}.
$$

---

### 径向段为什么对圆心磁场为零？

毕奥-萨伐尔定律中：

$$
d\vec B\propto d\vec l\times \hat r.
$$

若电流元是径向的，则：

$$
d\vec l\parallel \hat r.
$$

所以：

$$
d\vec l\times \hat r=0.
$$

因此径向段对圆心的磁场为零。

---

### 有限长直导线

有限长直导线常用公式：

$$
B=\frac{\mu_0I}{4\pi a}(\sin\theta_1+\sin\theta_2).
$$

无限长直导线是特殊情况：

$$
\theta_1=\theta_2=90^\circ.
$$

所以：

$$
B=\frac{\mu_0I}{2\pi a}.
$$

---

## 5.3 洛伦兹力与带电粒子圆周运动

洛伦兹力：

$$
\vec F=q\vec v\times \vec B.
$$

大小：

$$
F=|q|vB\sin\theta.
$$

若粒子垂直进入匀强磁场：

$$
F=|q|vB.
$$

它提供向心力：

$$
|q|vB=\frac{mv^2}{R}.
$$

所以：

$$
R=\frac{mv}{|q|B}.
$$

周期：

$$
T=\frac{2\pi R}{v}
=\frac{2\pi m}{|q|B}.
$$

> [!important] 关键结论
> 带电粒子在匀强磁场中做圆周运动的周期与速度无关。

如果粒子经过电压 $U$ 加速：

$$
qU=\frac12mv^2.
$$

所以：

$$
v=\sqrt{\frac{2qU}{m}}.
$$

代入半径公式：

$$
R=\frac{m}{|q|B}\sqrt{\frac{2qU}{m}}.
$$

---

## 5.4 磁矩、力矩与载流线圈

载流线圈磁矩：

$$
\vec p_m=NIS\vec n.
$$

其中：
- $N$ 是匝数；
- $I$ 是电流；
- $S$ 是线圈面积；
- $\vec n$ 是面法向。

匀强磁场中线圈受力矩：

$$
\vec M=\vec p_m\times \vec B.
$$

大小：

$$
M=NISB\sin\theta.
$$

最大力矩：

$$
M_{\max}=NISB.
$$

如果题目给最大力矩反求磁场：

$$
B=\frac{M_{\max}}{NIS}.
$$

---

## 5.5 磁通量与载流导线受力

磁通量：

$$
\Phi=\int \vec B\cdot d\vec S.
$$

匀强磁场：

$$
\Phi=BS\cos\theta.
$$

> [!warning] 易错点
> 如果磁场不均匀，不能直接用 $BS$，必须积分。

载流导线受力：

$$
d\vec F=I\,d\vec l\times \vec B.
$$

直导线在匀强磁场中：

$$
\vec F=I\vec L\times \vec B.
$$

大小：

$$
F=ILB\sin\theta.
$$

---

# 6. 波动光学

## 6.1 杨氏双缝：条纹间距公式来自光程差

双缝光程差：

$$
\delta=d\sin\theta.
$$

小角度近似：

$$
\sin\theta\approx\tan\theta\approx \frac{x}{D}.
$$

所以：

$$
\delta\approx d\frac{x}{D}.
$$

明纹条件：

$$
\delta=k\lambda.
$$

因此：

$$
d\frac{x_k}{D}=k\lambda.
$$

解得：

$$
x_k=\frac{kD\lambda}{d}.
$$

相邻明纹间距：

$$
\Delta x=x_{k+1}-x_k=\frac{D\lambda}{d}.
$$

反求波长：

$$
\lambda=\frac{\Delta x\,d}{D}.
$$

---

## 6.2 介质中的波长

光在介质中频率不变，速度变为：

$$
v=\frac{c}{n}.
$$

因为：

$$
v=\lambda f,
$$

频率 $f$ 不变，所以波长变为：

$$
\lambda'=\frac{\lambda_0}{n}.
$$

因此：

$$
\lambda_{\text{介质}}=\frac{\lambda_0}{n}.
$$

---

## 6.3 薄膜干涉：先判断半波损失

垂直入射薄膜时，两束反射光的几何光程差：

$$
2ne.
$$

但是反射时可能出现半波损失：

| 情况 | 是否半波损失 |
|---|---|
| 从疏介质反射到密介质 | 有 |
| 从密介质反射到疏介质 | 无 |

若两束反射光只有一次半波损失，总光程差相当于多出：

$$
\frac{\lambda}{2}.
$$

反射光增强条件变为：

$$
2ne=\left(k+\frac12\right)\lambda.
$$

反射光减弱条件：

$$
2ne=k\lambda.
$$

若没有半波损失或有两次半波损失，则条件反过来：

反射增强：

$$
2ne=k\lambda.
$$

反射减弱：

$$
2ne=\left(k+\frac12\right)\lambda.
$$

> [!important] 薄膜题第一步
> 先判断半波损失次数，再写明暗条件。不要死背“明纹是什么，暗纹是什么”。

---

## 6.4 劈尖与牛顿环

劈尖相邻明纹或暗纹对应厚度差：

$$
\Delta e=\frac{\lambda}{2n}.
$$

若劈尖角为 $\alpha$，厚度近似：

$$
e=x\alpha.
$$

所以条纹间距：

$$
\Delta x=\frac{\lambda}{2n\alpha}.
$$

---

### 牛顿环

空气膜厚度近似：

$$
e=\frac{r^2}{2R}.
$$

反射光中通常中心暗，因为有一次半波损失。

暗纹条件：

$$
2e=k\lambda.
$$

代入：

$$
2\cdot \frac{r^2}{2R}=k\lambda.
$$

所以：

$$
r_k^2=kR\lambda.
$$

明纹条件：

$$
2e=\left(k+\frac12\right)\lambda.
$$

所以：

$$
r_k^2=\left(k+\frac12\right)R\lambda.
$$

---

## 6.5 单缝衍射：暗纹公式比明纹公式可靠

单缝暗纹条件：

$$
a\sin\theta=k\lambda,\qquad k=1,2,3,\dots
$$

小角度下：

$$
\sin\theta\approx \frac{x}{D}.
$$

所以暗纹位置：

$$
x_k=\frac{kD\lambda}{a}.
$$

中央明纹宽度是从左侧一级暗纹到右侧一级暗纹：

$$
\Delta x_0=2\frac{D\lambda}{a}.
$$

> [!note] 半波带法理解
> 把缝宽 $a$ 分成若干半波带。若半波带数为偶数，相邻半波带两两抵消，形成暗纹；若为奇数，会剩下一带，形成较弱明纹。

---

## 6.6 偏振与马吕斯定律

自然光通过第一片偏振片后：

$$
I=\frac{I_0}{2}.
$$

再通过第二片偏振片：

$$
I=I_{\text{入}}\cos^2\theta.
$$

所以自然光依次通过两片偏振片，且两片偏振方向夹角为 $\theta$ 时：

$$
I=\frac{I_0}{2}\cos^2\theta.
$$

如果有多片偏振片，每过一片乘一次对应的 $\cos^2\theta$。

---

### 布儒斯特角

布儒斯特定律：

$$
\tan i_B=\frac{n_2}{n_1}.
$$

当入射角为布儒斯特角时，反射光完全偏振，并且反射光与折射光互相垂直：

$$
i_B+r=90^\circ.
$$

---

# 7. 考场触发表

| 关键词 | 立刻想到 |
|---|---|
| 运动方程 | $\vec v=d\vec r/dt,\ \vec a=d\vec v/dt$ |
| 轨迹方程 | 消去参数 $t$ |
| 第 $n$ 秒内 | 从 $t=n-1$ 到 $t=n$ |
| 圆周运动 | $a_\tau=R\alpha,\ a_n=v^2/R$ |
| 总加速度 | $a=\sqrt{a_\tau^2+a_n^2}$ |
| 碰撞、穿透 | 先判方向，再用动量守恒 |
| 冲量 | $\vec I=\int\vec F\,dt=\Delta\vec p$ |
| 角动量守恒 | 合外力矩为零 |
| 变力做功 | $W=\int\vec F\cdot d\vec r$ |
| 弹簧 | $E_p=\frac12kx^2$ |
| 机械能守恒 | 只有保守力做功或非保守力做功为零 |
| 简谐振动 | $a=-\omega^2x$ |
| 弹簧振子 | $\omega=\sqrt{k/m}$ |
| 简谐能量 | $E=\frac12kA^2$ |
| 波沿 $+x$ | $\omega t-kx$ |
| 波沿 $-x$ | $\omega t+kx$ |
| 相位差 | $\Delta\varphi=2\pi\Delta x/\lambda$ |
| 驻波 | 振幅是空间位置函数 |
| 理想气体 | $pV=nRT=NkT$ |
| 分子数密度 | $p=n_0kT$ |
| 平均平动动能 | $\overline{\varepsilon_k}=\frac32kT$ |
| 理想气体内能 | $U=\frac{i}{2}nRT$ |
| 热力学第一定律 | $Q=\Delta U+W$ |
| 等温过程 | $\Delta U=0,\ Q=W$ |
| 绝热过程 | $Q=0,\ W=-\Delta U$ |
| 卡诺热机 | $\eta=1-T_2/T_1$ |
| 卡诺制冷机 | $\varepsilon=T_2/(T_1-T_2)$ |
| 高斯定理 | $\oint\vec E\cdot d\vec S=q_{\text{内}}/\varepsilon_0$ |
| 点电荷电势 | $V=kq/r$ |
| 连续带电体 | 先写 $dq$ |
| 导体静电平衡 | 内部 $E=0$，导体等势 |
| 电容 | $C=Q/U$ |
| 安培环路 | $\oint\vec B\cdot d\vec l=\mu_0I_{\text{内}}$ |
| 长直导线磁场 | $B=\mu_0I/(2\pi r)$ |
| 螺线管 | $B=\mu_0nI$ |
| 圆弧电流 | $B=\mu_0I\theta/(4\pi R)$ |
| 洛伦兹力 | $\vec F=q\vec v\times\vec B$ |
| 磁场圆周运动 | $R=mv/(|q|B)$ |
| 磁通量 | $\Phi=BS\cos\theta$ |
| 双缝 | $\Delta x=D\lambda/d$ |
| 介质波长 | $\lambda'=\lambda_0/n$ |
| 薄膜干涉 | 先判半波损失，再列 $2ne$ |
| 劈尖 | $\Delta x=\lambda/(2n\alpha)$ |
| 牛顿环暗纹 | $r_k^2=kR\lambda$ |
| 单缝暗纹 | $a\sin\theta=k\lambda$ |
| 中央明纹宽度 | $2D\lambda/a$ |
| 偏振 | 自然光先变 $I_0/2$ |
| 马吕斯定律 | $I=I_0\cos^2\theta$ |

---

# 8. 最容易丢分的点

> [!danger] 高频失误清单
> 1. 矢量题只写大小，不写方向。
> 2. “第 2 秒内”误当成 $0$ 到 $2$ 秒。
> 3. 圆周运动漏写法向加速度。
> 4. 动量守恒没有说明外力冲量为零。
> 5. 完全非弹性碰撞误以为机械能守恒。
> 6. 变力做功不用积分。
> 7. 简谐振动只用 $\cos\varphi=x_0/A$，忘记用 $v_0$ 判断象限。
> 8. 波动方程传播方向写反。
> 9. 相位差漏掉 $2\pi$。
> 10. 热学温度没有转成 K。
> 11. 热力学第一定律中 $W$ 的正负号混乱。
> 12. 卡诺热机和制冷机公式混用。
> 13. 高斯定理不判断对称性就乱用。
> 14. 电场和电势混淆：电场是矢量，电势是标量。
> 15. 磁场方向不写“垂直纸面向里/向外”。
> 16. 圆弧磁场中角度 $\theta$ 忘记用弧度。
> 17. 薄膜干涉不判断半波损失。
> 18. 自然光通过偏振片忘记先除以 $2$。

---

# 9. 一句话总复习

> [!summary]
> 力学看对象和守恒条件；振动波动看相位；热学看过程类型和正负号；静电场看对称性与标量/矢量；磁场看右手定则与分区域；光学看光程差、半波损失和小角近似。
