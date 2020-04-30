Glicko-2 系统对每个玩家都有一个评分 $r$，评分偏差 $RD$，分数波动 $\sigma$。$\sigma$ 代表玩家评分的波动程度。发挥不稳定的玩家有更高的 $\sigma$（比如这个玩家相较之前的稳定发挥，突然打出了更好的成绩）；发挥稳定的玩家则为更低的 $\sigma$。同原来的 Glicko 系统一样，它能按区间的形式体现玩家的能力(而不只是评分)。为此，假设在 95% 置信区间内。$r-2\times{RD}$ 和 $r+2\times{RD}$ 分别作为区间中的下确界和上确界。比如说 $r$ 是1850 且 $RD$ 是 50，区间将为 1750~1950。说明这个玩家的真实水平在 1750 至 1950 之间（95% 置信区间）。当一个玩家的 $RD$ 很低，区间就显得狭小，我们就可以说这个玩家的实力在这么小的区间里（95%置信区间）。在计算区间大小时不使用 $\sigma$。

<u>公式</u>:

想要实现这个评分算法，我们为保证同时开始评级研究了从定级时期开始的游戏数据。在定级时期开始时玩家就有 $r$ 、 $RD$ 、 $\sigma$ 的属性。记录游戏结果，$r$、$RD$、$\sigma$  将在定级时期结束后计算（作为之后评分时期的参数）。 Glicko-2 系统需要足够数量的游戏局数支撑才能足够精准，少说也需要 10～15 局。至于具体是多少看你。

Glicko-2 的评分==scale==与原先的 Glicko 系统不同。但在两个==scale==间互转很简单。下面假设将原来的 Glicko ==scale==分数用公式转为 Glicko-2 ==scale==，最后再转换回 Glicko。

**Step 1.** 在定级时期开始时就给每个玩家 $r$ 和 $RD$ 。$\tau$ 作为系统中的常量要提前定好来限制 $\sigma$ 随时间的变化。 应当反复测试哪个值最能准确测算玩家水平，合理的取值在 0.3～1.2 间。小的 $\tau$ 取值防止了 $\sigma$ 的大幅变动，换句话说减少了受异常值的影响。如果要将 Glicko-2 用于数据很异常的游戏中，应将 $\tau$ 定的尽可能小，比如说 0.2。

(a) 如果一个玩家刚来（就是说初始值啊初始值），$r$、$RD$、$\sigma$ 分别定为 1500、350、0.06（$\sigma$ 随情况改变）。

(b) 其它情况使用最新的 $r$、$RD$、$\sigma$。

**Step 2.** 对于所有玩家，使用如下公式将 $r$、$RD$ 转入 Glicko-2 ==scale==：
$$
\mu=\frac{(r-1500)}{173.7178}\\
\phi=\frac{RD}{173.7178}
$$
$\sigma$ 不变。

我们现在想用 Glicko-2 中的 $\mu$、$\phi$、$\sigma$ 来重新表示玩家评分。然后他就去和 $m$ 个 $\mu$ 分别为 $\mu_{1},\ldots,\mu_{m}$，$\phi$ 分别为 $\phi_{1},\ldots,\phi_{m}$。统计每局结果分别为 $s_{1},\ldots,s_{n}$（胜、平、负分别 1、0.5、0）。不考虑对手的 $\sigma$ 影响。

**Step 3.** 整理游戏结果计算用于估计队伍或个人能力方差 $v$ 的值。
$$
v=\left[\sum^m_{j=1}g(\phi_j)^2E(\mu,\mu_j,\phi_j)[1-E(\mu,\mu_j,\phi_j)]\right]^{-1}
$$
其中
$$
g(\phi)=\frac{1}{\sqrt{1+\frac{3\phi^2}{\pi^2}}}\\
E(\mu,\mu_j,\phi_j)=\frac{1}{1+\exp[-g(\phi_j)(\mu-\mu_j)]}
$$
**Step 4.** 计算 $\Delta$ 的值，通过比较上个时期的评分和现在的游戏表现估计评分的增长。
$$
\Delta=v\sum^m_{j=1}g(\phi_j)[s_j-E(\mu,\mu_j,\phi_j)]
$$
$g()$ 和 $E()$ 解释同上。

**Step 5.** 创建另一个代表波动程度的新值 $\sigma'$。这个值要不断计算。

*注：这个反复的计算过程最近更新于 2012 年 2 月 22 日，并固定在这个版本。*

1. 设 $a=\ln(\sigma^2)$ 并声明
   $$
   f(x)=\frac{e^x(\Delta^2-\phi^2-v-e^x)}{2(\phi^2+v+e^x)^2}-\frac{x-a}{r^2}
   $$
   声明一个结束条件 $\varepsilon$。取 0.00001 就足够小了。
   
2. 运行一个循环算法。

   - Set $A=a=\ln(\sigma^2)$.

   - If $\Delta^2>\phi^2+v$, then set $B=\ln(\Delta^2-\phi^2-v)$.

     If $\Delta^2\leq\phi^2+v$, 进入以下循环：

     1. Let $k=1$

     2. `标记0`If $f(a-k\tau)<0$, then

        Set $k\leftarrow{k}+1$

        跳至`标记0`。

     and set $B=a-k\tau$. ==The values $A$ and $B$ are chosen to bracket $\ln(\sigma'^{2})$, and the remainder of the algorithm iteratively narrows this bracket.==

3. Let $f_A=f(A)$ and $f_B=f(B)$.

4. While $|B-A|>\varepsilon$，进入以下循环
   1. Let $C=A+\frac{(A-B)f_A}{f_B-f_A}$, and let $f_C=f(C)$.
   2. If $f_Cf_B<0$, then set $A\leftarrow{B}$ and $f_A\leftarrow{f_B}$;否则, just set $f_A\leftarrow{\frac{f_A}{2}}$.
   3. Set $B\leftarrow{C}$ and $f_B\leftarrow{f_C}$.
   4. Stop if $|B-A|\leq\varepsilon$。不満足则重复上面三个步骤。
5. Once $|B-A|\leq\varepsilon$, set

$$
\sigma'\leftarrow{e^\frac{A}{2}}
$$

<u>注释</u>：这个程序使用了 [Newton-Raphson](https://zh.wikipedia/org/wiki/%E7%89%9B%E9%A1%BF%E6%B3%95) 算法，结果比我想象的要不稳定。尽管这个函数优化的相当好（==one local maximum that was a global maximum continuous, differentiable,etc.==），由于初始值过低，该算法不巧地没有结束。==Attempts to improve the choice of a starting value did not result in any systematic method to salvage the algorithm, so I decided to start afresh to produce a consistently stable numerical procedure.==

新的算法基于 [Illinois algorithm](https://en.wikipedia.org/wiki/Regula_falsi#anc_Illinois_algorithm) ，是 *[regula falsi](https://zh.wikipedia.org/wiki/%E7%9B%88%E4%B8%8D%E8%B6%B3%E6%9C%AF)* 的一个变体（==false position==）算法。Illinois algorithm 就更稳定、可靠、精简。这个算法通过在一开始选择 $A$ 和 $B$ 就可限制 $\sigma'$ 的值。其它的算法表现也不错，比如 BFGS 算法（但编写就显得繁琐），或是 bisection 算法（但运行就很慢）。

关于上面的算法有一些==technical==注释：

- 当 $\Delta^2\leq\phi^2+v$，插入一个特殊规定==to bracket $\ln(\sigma'^2)$== 这个需要用 $k\tau$ 的倍数作为 $a=\ln(\sigma'^2)$ 式子左边的值 。根据我的测试，$k$ 几乎全取 1，2 都很少见了。
- 这个 Illinois algorithm 中最大的循环==to narrow the bracket around $\ln(\sigma'^2)$ is reasonably quick.==根据模拟分析，循环的中位数将==narrow the bracket==范围小于 $\varepsilon=0.00001$ 为 $5$，平均为 $5.6$，最大值为 $19$（共模拟 $10000$ 次）。

**Step 6.** 将评分偏差设为新的定级期值，$\phi^*$：
$$
\phi^*=\sqrt{\phi^2+\sigma'^2}
$$
**Step 7.** 将评分和 $RD$ 设为新的值，$\mu'$ 和 $\phi'$：
$$
\phi'=\frac{1}{\sqrt{\frac{1}{\phi^{*2}}+\frac{1}{v}}}\\
\mu'=\mu+\phi'^2\sum^m_{j=1}g(\phi_j)[s_j-E(\mu,\mu_j,\phi_j)]
$$
**Step 8.** 将评分和 $RD$  转回原本的==scale==：
$$
r'=173.7178\mu'+1500\\
RD'=173.7178\phi'
$$
如果一个玩家没有在评分期参加比赛，则只适用第 6 步。此时，这个玩家的评分和稳定性不变， $RD$ 增加为
$$
\phi'=\phi^*=\sqrt{\phi^2+\sigma^2}
$$
<u>计算示例</u>：

设 $\tau=0.5$ 以一个 $1500$ 分、$\sigma=0.06$ 的玩家为例，让他和 $1400$、$1550$、$1700$ 分的三个人打，赢了第一局输了后两局。他的评分偏差为 $200$ ，而对手们分别为 $30$、$100$、$300$。

转为 Glicko-2 的==scale==，这个玩家的分数和 $RD$ 就化为了 $0$ 和 $1.1513$。对手们的则化为了：

| $j$  | $\mu_j$   | $\phi_j$ | $g(\phi_j)$ | $E(\mu,\mu_j,\phi_j)$ | $s_j$ |
| ---- | --------- | -------- | ----------- | --------------------- | ----- |
| $1$  | $−0.5756$ | $0.1727$ | $0.9955$    | $0.639$               | $1$   |
| $2$  | $0.2878$  | $0.5756$ | $0.9531$    | $0.432$               | $0$   |
| $3$  | $1.1513$  | $1.7269$ | $0.7242$    | $0.303$               | $0$   |

然后计算
$$
\begin{aligned}v&=\left([(0.9955)^2(0.639)(1-0.639）+（0.9531）^2(0.432)(1-0.432)+(0.7242)^2(0.303)(1-0.303)]\right)^{-1}\\&=1.7785\end{aligned}
$$
然后
$$
\begin{aligned}\Delta&=1.7785(0.9955(1-0.639)+0.9531(0-0.432)+0.7242(0-0.303))\\&=-0.4834\end{aligned}
$$
算法的输入值即为 $A=a=\ln{(0.06^2)}=-5.62682$，（$k=1$）$B=a-k\tau=-5.62682-(1.0)(0.5)=-6.12682$，相应的计算值为$f_A=-0.00053567$、$f_B=1.999675$。下面的表格汇总了算法的各个阶段（循环次数为 0 即指初始值）：

| 循环次数 | $A$        | $B$        | $f_A$            | $f_B$            |
| -------- | ---------- | ---------- | ---------------- | ---------------- |
| $0$      | $−5.62682$ | $−6.12682$ | $−0.00053567$    | $1.999675$       |
| $1$      | $−5.62682$ | $−5.62696$ | $−0.00026784$    | $0.000000015238$ |
| $2$      | $−5.62696$ | $−5.62696$ | $0.000000015238$ | $0.000000015238$ |

算法结束时我们就得到了 $A=-5.62696$，于是 $\sigma'=e^{\frac{-5.62696}{2}}=0.0599$

$\phi^*$ 的值即为：
$$
\phi^*=\sqrt{1.1513^2+0.05999^2}=1.152862
$$
再得出值 $\phi'$、$\mu'$：
$$
\phi=\frac{1}{\sqrt{\frac{1}{1.1529^2}+\frac{1}{1.7785}}}=0.8722\\
\begin{aligned}
\mu'&=0+(0.8722)^2\times[0.9955(1-0.639)+0.9531(0-0.432)+0.7242(0-0.303)]\\&=0+0.7607(-0.272)\\&=-0.2069\end{aligned}
$$
最后，转回 Glicko ==scale==：
$$
\begin{aligned}r'&=-0.2069(173.7178)+1500=1464.06\\RD'&=0.8722(173.7178)=151.52\end{aligned}
$$
则 $\sigma'$ 为 $0.05999$。

注：这次的最终评分和 Glicko 没有太大差异，因为游戏结果中并没有任何==inconsistent performance==。