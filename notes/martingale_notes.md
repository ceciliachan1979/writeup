# Martingale 筆記

琴日放假,用咗嚟學 Martingale。

## 1. 基本知識

假設基本知識:sample space $\Omega$ of outcomes,events 係 measurable subsets。喺呢篇文, $\sigma$ -algebra 可以 mostly ignore。

**Random variable** 係 mapping from sample space to real number: $X:\Omega\to\mathbb{R}$ 。

> Random variable is not random, and is not a variable. ×3
>
> 重要嘅事情講三次。

**Expectation** 係 probability weighted average。

所以 expectation 咗之後,probability 係 0 嘅鬼 events 係睇唔到。如果有兩個 random variables,一個 map 隻鬼做 1,另一隻 map 隻鬼做 2,其它一模一樣,兩邊 expectation 完之後,係會變成一樣。

呢啲一樣嘅「嘢」我哋叫做 **almost sure equal**,佢哋只可以喺 measure zero 嘅 null set 上有 difference。

> 拿拿拿,almost sure equal 只可以 apply countable 次。理論上,一個點係 measure zero,如果 allow uncountable 次,成條 real number line 換晒都得⋯

## 2. Conditional expectation

最後溫 conditional expectation。重點係:

> Conditional expectation 係一個 random variable ×3
>
> 重要嘅事又講三次。

$E[X\mid Y]$ 係一個 function,由 $\omega$ map 去 $E[X\mid Y=Y(\omega)]$ ,所以 $E[X\mid Y]$ 其實係一個 composite function of outcome,所以係 random variable。

### Block picture(discrete sample space)

跟住睇 conditional expectation 係點計同點 interpret,呢個位 discrete sample space 會容易睇好多。

1. 想像個 sample space 每一點都 label 咗佢個 $Y$ 嘅 value,咁 sample space 就可以(up to rearrangement)變成一個一個 **block**,每個 block 嘅 $Y$ 都係一樣。
2. Zoom in 睇一個 block,想像將佢變成一個新嘅 sample space。咁做會有一個問題,就係 probability 唔 sum to one,但容易搞:全部 divide by $P(Y=y)$ 就得,因為 within block $P(Y=y)$ 係 constant。
3. 跟住照計 probability weighted average of $X$ 就得。
4. 計晒所有 blocks,就係成個 conditional expectation。

> **注**:呢個 block picture 只對 $Y$ discrete-valued 有效,continuous 嘅世界就冇咁簡單,要考慮 density。其中一個好有意思嘅 case 就係 $E[X\mid X]$ :呢個位 $(X,X)$ 冇 joint density,你冇辦法寫得一個 joint density "function" 可以做到 probability 只在 measure zero 嘅對角線上,但係 $E[X\mid X]=X$ ,好簡單。

### Filter 嘅 interpretation

$E[X\mid X]=X$ 俾到另一個有用嘅 interpretation:**filter**。

$E[X]$ 得一個數值,但 $E[X\mid X]$ 會有齊 $X$ 可以出到嘅 information。所以可以想像 conditional on 更多嘢,可以 reveal 更多 information,甚至全部。

### Tower property

講完 conditional expectation 嘅意義,依家講實際用佢嘅 tricks,呢個 formula 會用好多次!

$$
E\big[E[X\mid Y]\big]=E[X]
$$

用 block 就好容易理解:對每一個 block,入面係一個 normalized probability weighted average of $X$ ,然後外面又會乘返 probability of the block 再 average,咁同用原來 probability 嚟 average 係冇分別。

呢條 equation 嘅古惑位係,我哋會成日**由右推向左**,無中生有砌個 $Y$ 出嚟用。具體去到講 Martingale 嘅時候就會知道點解要咁做。

## 3. Martingale

用咗咁大段寫 background,依家落手 define Martingale。

一個 sequence of random variables $Z\_0,Z\_1,\dots,Z\_n$ 要係 Martingale,有以下條件:

- **Fair step**(最重要):

$$
E[Z_n\mid X_1,\dots,X_{n-1}]=Z_{n-1}
$$

- **Adapted**: $Z\_n$ 係由 $X\_1,\dots,X\_n$ 決定,即 $Z\_n=f(X\_1,\dots,X\_n)$ 。
- **Technical condition**: $E|Z_t|<\infty$ 。

## 4. Doob Martingale

一個常用嘅 Martingale 叫做 Doob Martingale,定義係:[^doob-integrability]

$$
Z_n=E[Y\mid X_1,\dots,X_n]
$$

其它 property 要求都明顯,檢查 fair step:

$$
\begin{aligned}
E[Z_n\mid X_1,\dots,X_{n-1}]
&=E\big[E[Y\mid X_1,\dots,X_n]\,\big|\,X_1,\dots,X_{n-1}\big]\\
&=E[Y\mid X_1,\dots,X_{n-1}]\\
&=Z_{n-1}
\end{aligned}
$$

用返之前 filter 個 idea,Doob 嘅 $Z\_t$ 每一步個 $E[Y\mid\cdots]$ 後面嗰段都會變長,變相其實就係將個 $Y$ 慢慢 expose 出嚟。如果 $n$ 步後 $X\_1,\dots,X\_n$ 可以計到 $Y$ ,咁到呢步個 $E[Y\mid X\_1,\dots,X\_n]$ 就已經係 $Y$ (如果兩邊都睇成 function of outcome)。

## 5. Increments

跟住落嚟我哋 define

$$
D_t=Z_t-Z_{t-1}
$$

咁做其實係用嚟做 telescope:[^doob-endpoints]

$$
\sum_{t=1}^n D_t=Z_n-Z_0=Y-E[Y]
$$

然後我哋 prove $D_t$ 嘅兩個正 property:**conditional zero mean** 同 **uncorrelated**。[^square-integrability]

### Conditional zero mean

$$
\begin{aligned}
E[D_t\mid X_1,\dots,X_{t-1}]
&=E[Z_t\mid X_1,\dots,X_{t-1}]-E[Z_{t-1}\mid X_1,\dots,X_{t-1}]\\
&=Z_{t-1}-Z_{t-1}\qquad\text{[前:fair step;後:adapted]}\\
&=0
\end{aligned}
$$

### Uncorrelated

WLOG $i<j$ :[^nested-tower]

$$
\begin{aligned}
E[D_iD_j]
&=E\big[E[D_iD_j\mid X_1,\dots,X_i]\big] &&\text{[無中生有]}\\
&=E\big[D_i\,E[D_j\mid X_1,\dots,X_i]\big]\\
&=E[D_i\times 0]\\
&=0
\end{aligned}
$$

所以我哋就將 $Y-E[Y]$ 寫成一個 sum of conditional zero mean, uncorrelated random variables。

## 6. Tail bound:Azuma 嘅證明

咁做有咩好處呢?我想做 **tail bound**,即係話,我想證當距離 mean 比較遠嘅時候個 probability 會細,ideally exponentially 咁細。

個 tactic 其實係同 Chernoff 一樣:用 exponential 將 sum 變成 product of positive,positive 可以用 Markov,Markov 出嚟嘅 expectation term 就無中生有個 history 出嚟,pull 晒舊史出去做 constant,淨係 bound 最後一個,再重覆做條尾。個證明係 Perplexity 寫，我做唔到咁仔細⋯

### 設定

簡寫 $\mathcal{F}\_{t}$ 代表 "知道 $X\_1,\dots,X\_t$ ",即 $E[\,\cdot\mid\mathcal{F}\_t]=E[\,\cdot\mid X\_1,\dots,X\_t]$ 。令

$$
S_t=D_1+\cdots+D_t=Z_t-Z_0
$$

假設每一步 $D\_t$ 有界:喺已知 $\mathcal{F}\_{t-1}$ 之後,存在一個由 $\mathcal{F}\_{t-1}$ 決定嘅 $a\_t$ ,令

$$
a_t\le D_t\le a_t+c_t
$$

其中 $c\_t$ 係常數(區間長度)。再加上之前證到嘅 $E[D\_t\mid\mathcal{F}\_{t-1}]=0$ 。

### Step 1:Hoeffding's lemma(conditional 版本)

**Lemma.** 若 $E[D\mid\mathcal{F}]=0$ 而且 $D\in[a,a+c]$ ( $a$ 由 $\mathcal{F}$ 決定),咁對任何 $\lambda$ :

$$
E\big[e^{\lambda D}\mid\mathcal{F}\big]\le e^{\lambda^2c^2/8}
$$

**證明.** 記 $b=a+c$ 。因為 $E[D\mid\mathcal F]=0$ 而 $D\in[a,b]$ ,所以 $a\le 0\le b$ 。

(i) **Chord bound。** $d\mapsto e^{\lambda d}$ 係 convex,所以喺 $[a,b]$ 上面,曲線喺連接兩端點嘅弦(chord)之下:

$$
e^{\lambda d}\le\frac{b-d}{c}\,e^{\lambda a}+\frac{d-a}{c}\,e^{\lambda b},\qquad d\in[a,b]
$$

(ii) 代入 $d=D$ ,兩邊取 $E[\cdot\mid\mathcal F]$ ,用 $E[D\mid\mathcal F]=0$ ( $a,b,c$ 都係 $\mathcal F$ -決定,可以當常數):

$$
E\big[e^{\lambda D}\mid\mathcal F\big]\le\frac{b}{c}\,e^{\lambda a}-\frac{a}{c}\,e^{\lambda b}
$$

(iii) 令 $p=-a/c\in[0,1]$ , $u=\lambda c$ 。咁 $b/c=1-p$ , $a\lambda=-pu$ , $\lambda b=(1-p)u$ ,右邊變成

$$
e^{-pu}\big(1-p+pe^{u}\big)=e^{\varphi(u)},\qquad \varphi(u)=-pu+\ln\!\big(1-p+pe^{u}\big)
$$

(iv) 睇 $\varphi$ : $\varphi(0)=0$ , $\varphi'(0)=-p+p=0$ ,而

$$
\varphi''(u)=q(1-q)\le\tfrac14,\qquad q=\frac{pe^u}{1-p+pe^u}\in[0,1]
$$

(v) Taylor 展開(含餘項): $\varphi(u)=\varphi(0)+\varphi'(0)u+\tfrac12\varphi''(\xi)u^2\le\tfrac{u^2}{8}$ 。所以右邊 $\le e^{u^2/8}=e^{\lambda^2c^2/8}$ 。 $\blacksquare$

註:呢度用嘅係 chord bound(convexity),唔係 Jensen。Jensen 俾嘅係下界,我哋要嘅係上界。

### Step 2:Chernoff / Markov

對任何 $\lambda>0$ ,因為 $x\mapsto e^{\lambda x}$ 係 positive 而且 increasing,用 Markov:

$$
P(S_n\ge t)=P\big(e^{\lambda S_n}\ge e^{\lambda t}\big)\le e^{-\lambda t}\,E\big[e^{\lambda S_n}\big]
$$

### Step 3:一層一層剝(無中生有 history)

$e^{\lambda S\_n}=e^{\lambda S\_{n-1}}\,e^{\lambda D\_n}$ 。而家要 bound 嘅係 $E[e^{\lambda S\_{n-1}}e^{\lambda D\_n}]$ 。呢度 deliberately 將 overall average 寫成 block averages 嘅 average(tower property,由右推向左),block 就係 $\mathcal{F}\_{n-1}$ :

$$
\begin{aligned}
E\big[e^{\lambda S_n}\big]
&=E\Big[E\big[e^{\lambda S_{n-1}}e^{\lambda D_n}\mid\mathcal{F}_{n-1}\big]\Big] &&\text{[tower:砌出 history]}\\
&=E\Big[e^{\lambda S_{n-1}}\,E\big[e^{\lambda D_n}\mid\mathcal{F}_{n-1}\big]\Big] &&\text{[$S_{n-1}$ 由 $\mathcal F_{n-1}$ 決定,拎出去]}\\
&\le E\Big[e^{\lambda S_{n-1}}\,e^{\lambda^2c_n^2/8}\Big] &&\text{[Hoeffding's lemma]}\\
&=e^{\lambda^2c_n^2/8}\,E\big[e^{\lambda S_{n-1}}\big]
\end{aligned}
$$

點解要砌 history:因為 lemma 要用到嘅 block 性質( $D\_n$ 喺每個 $\mathcal F\_{n-1}$ -block 上平均係 $0$ ,而且有界),只係喺 conditional 之下先成立;而 $e^{\lambda S\_{n-1}}$ 喺每個 block 上都係常數,所以可以安心拎出去。

### Step 4:重複

對 $E[e^{\lambda S\_{n-1}}]$ 做同樣嘅事(用 $\mathcal F\_{n-2}$ ),一路做到 $S\_0=0$ :

$$
E\big[e^{\lambda S_n}\big]\le\prod_{t=1}^n e^{\lambda^2c_t^2/8}=\exp\!\Big(\frac{\lambda^2}{8}\sum_{t=1}^n c_t^2\Big)
$$

### Step 5:揀 $\lambda$

記 $C=\sum\_t c\_t^2$ 。合併 Step 2 同 Step 4:

$$
P(S_n\ge t)\le\exp\!\Big(-\lambda t+\frac{\lambda^2C}{8}\Big)
$$

指數係 $\lambda$ 嘅 quadratic,喺 $\lambda=4t/C$ 取最小:

$$
-\frac{4t^2}{C}+\frac{16t^2}{8C}=-\frac{2t^2}{C}
$$

所以

$$
P(S_n\ge t)\le\exp\!\Big(-\frac{2t^2}{C}\Big)\qquad\blacksquare
$$

下尾:將 $D\_t$ 換成 $-D\_t$ (區間長度一樣,conditional mean 仍然係 $0$ ),同一個證明俾出同樣嘅 bound。兩邊加埋,union bound 多一個因子 $2$ 。

## 7. Azuma inequality(結果)

設 $Z\_0,\dots,Z\_n$ 係 martingale,而每一步 increment $D\_t=Z\_t-Z\_{t-1}$ 喺已知過去之後落喺長度 $c\_t$ 嘅區間。咁對任何 $t>0$ :

$$
P(Z_n-Z_0\ge t)\le\exp\!\Big(-\frac{2t^2}{\sum_{i=1}^n c_i^2}\Big)
$$

$$
P(Z_n-Z_0\le -t)\le\exp\!\Big(-\frac{2t^2}{\sum_{i=1}^n c_i^2}\Big)
$$

$$
P\big(|Z_n-Z_0|\ge t\big)\le2\exp\!\Big(-\frac{2t^2}{\sum_{i=1}^n c_i^2}\Big)
$$

(如果寫成 $|D\_t|\le d\_t$ ,區間長度 $c\_t=2d\_t$ ,bound 變 $\exp\!\big(-t^2/(2\sum d\_i^2)\big)$ 。)

## 8. Overall strategy

跳返出嚟,個 overall strategy 係咁:

- 我想 tail bound $Y-E[Y]$ 。
- 所以我設計一條 Martingale 出嚟慢慢 expose 佢。
- 如果我 argue 到 $D\_t=Z\_t-Z\_{t-1}=E[Y\mid\cdots]-E[Y\mid\cdots]$ 係有 bounds,即係話一步對最終結果嘅影響係有限,

就有辦法用 Azuma bound 條尾,你甚至唔需要知道 $E[Y]$ 係咩。

[^doob-integrability]: 呢度要先假設 `E|Y| < ∞`,咁先有 `E|Z_n| ≤ E|Y| < ∞`,即係 Doob Martingale 嘅 technical condition。

[^doob-endpoints]: 最後嗰個等號係用緊 Doob Martingale,而且一開始冇 information,所以 `Z_0=E[Y]`;去到第 `n` 步,`X_1,…,X_n` 已經可以計到 `Y`,所以 `Z_n=Y`(almost surely)。一般 martingale 只保證 telescope 到 `Z_n-Z_0`。

[^square-integrability]: Uncorrelated 呢段要加 square-integrability:`E[Z_t^2] < ∞`,咁 `E[D_iD_j]` 先保證存在。Doob 嘅 case 假設 `E[Y^2] < ∞` 就夠。後面 Azuma 嘅 bounded increments 證明唔需要額外假設 `Y` square-integrable。

[^nested-tower]: 呢度個 `0` 仲用咗 nested tower property:因為 `i<j`,知道 `X_1,…,X_i` 嘅 information 係包含喺知道 `X_1,…,X_{j-1}` 入面,所以 `E[D_j | X_1,…,X_i]=E[E[D_j | X_1,…,X_{j-1}] | X_1,…,X_i]=0`。
