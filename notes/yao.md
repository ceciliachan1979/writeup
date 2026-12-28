# 用 Yao's principle 證明 string equality 嘅下界

熟悉，由自己從新寫一次開始。

做咗差唔多一年 lower bound，次次都俾 Claude caveat，你呢個只包括 deterministic 嘅 case，一個 randomized 嘅 solution 可能更好 ⋯ 呃，係咩？

要真正回答呢個問題，就要學 Yao's principle。大約睇咗兩個 examples，好似睇明咗，所以試吓寫，睇吓係咪真係明。呢啲 examples 純粹係捽個 mechanics，冇 interesting algorithm，冇 interesting lower bound，只係走流程。

即使係咁，都有一個 interesting 嘅 distribution construction。

---

## 問題

**問題**：兩條長度都係 $n$ 嘅 string，判斷係咪相等。（長度唔同一定唔等，冇乜好講。）

**模型**：機器一次只可以比較一對同 index 嘅字元。

**目標**：就算容許每個 input 有最多 $1/3$ 嘅錯誤概率（錯誤只來自演算法嘅隨機選擇，唔係來自 input），都要證明期望 cost 係 $\Omega(n)$。

---

## 我哋做緊乜？

用證 lower bound 嚟睇，今次我要證個 lower bound of worst case expected running time。

呢個位，聽落簡單，實際上，係最大嘅陷阱。尤其係好多書會 omit worst case 呢兩隻字！

任何時候，一個好重要嘅問題，都係呢個：「我哋做緊乜？」

- 講緊 lower bound，即係最細，掟一粒骰最細咪得個 1。
- 講緊 worst case，即係最大，掟一粒骰最大咪得個 6。
- 講緊 expected，即係平均，一粒骰平均值係 3.5，呢度又最細又最大又平均，想點？

呢個係好多 expositions 都唔會 emphasize 嘅位，但極其重要，冇呢個前提，你根本唔知自己做緊乜。

- 個 expected 係指，average across all random choices made by the algorithm。
- 個 worst case 係指，across all inputs，邊個可以整到上面個 expected value 最大。
- 個 lower bound 係指，有時個 worst case exact value 我唔知，但有冇一個數，或者 asymptotic，一定會比呢個 worst case exact value 細。

### 骰仔例子

單純掟骰仔嘅話，個 game 係買數字，上限係 100 蚊。買數字嘅話，買中一蚊賠五蚊（連本取回五蚊）。Cost 係 net cash flow。

Random 用 $n$ 蚊買數字嘅話，每個結果嘅 expected cost 都係：

$$
n - \left[0 \times \frac{5}{6} + \frac{1}{6} \times 5n\right] = \frac{n}{6}
$$

所以呢個 case 嘅 worst case cost 係 $100/6$。 $100/10 = 10$ 係 loose lower bound，因為佢細過或者等於 $100/6$。

> 為咗簡化，呢個 case 得一個 algorithm，唔係 best algorithm still requires ⋯

呢個位就可以睇到 randomize 其實係出古惑，佢證嘅 bound 唔係確定嘅。就呢個 game 嚟睇，你最細嘅 cost 係 $-400$，但證到 lower bound 10。唔小心睇嘅話，會 interpret 咗佢係最少要輸十蚊，但事實唔係，你可以嬴 400。個 bound 冇錯，個 bound 字會俾你保證嘅錯覺，但係 expected 會收埋一啲你見唔到嘅 cases。

---

## 數學符號

解釋完個 logical concept，依家可以用數學符號了，個 worst case expected time lower bound 要求嘅下面嗰個問號：

$$
\max_{\text{all inputs } x} \; \mathbb{E}_{\text{all random choices } r} \left[ \mathrm{cost}(r, x) \right] \;>\; ?
$$

我哋用 seed $r$ 代表個 algorithm 嘅所有 random choices。固定咗 $r$，同一個 input 就會有同一串 comparisons。

由於我哋只係得一個要求，就係 error rate $\le 1/3$，所以我哋就由 error rate 入手。Define $S(x, r) = 1$ or $0$； $S$，即係 succeed，代表緊 $x$ 呢個 input 同 $r$ 呢個 seed 最終係有定係冇 error。當然冇 error 係 1，有 error 係 0。

用符號寫，要求就係 for all inputs $x$：

$$
\mathbb{E}_{r}\left[ S(x, r) \right] \ge \frac{2}{3}
$$

---

## Yao 第一招：for all 變 average

這時候，終於到主角出場了，Yao's principle，第一招係將 for all 變做 average。

既然上面係 true for all input，咁 expected value 都會啱。

$$
\mathbb{E}_{x}\left[ \mathbb{E}_{r}\left[ S(x, r) \right] \right] \ge \frac{2}{3}
$$

之但係咁，input 係咩 distribution 呢？呢個就係有趣嘅位，理論上，咩 distribution 都得，但我哋要揀一個有用嘅。

呢題我哋揀呢一個 distribution：

| Probability | inputs |
|---|---|
| $\frac{1}{2}$  | `aa...aa, aa...aa` |
| $\frac{1}{2n}$ | `aa...aa, ba...aa` |
| $\frac{1}{2n}$ | `aa...aa, ab...aa` |
| ...            | `......., .......` |
| $\frac{1}{2n}$ | `aa...aa, aa...ba` |
| $\frac{1}{2n}$ | `aa...aa, aa...ab` |

> 即係左手邊永遠都係 $n$ 個 'a'，右手邊第一個 input 係一樣，其它 inputs 係逐個 'a' 變成 'b'。

呢個當然係一個經過精心設計嘅 distribution，個目的其實係將 cost 同 error link 埋。

---

## Yao 第二招：交換 expectation 次序

跟住落嚟就要用 Yao 嘅第二招，留意呢條式：

$$
\mathbb{E}_{x}\left[ \mathbb{E}_{r}\left[ S(x, r) \right] \right] \ge \frac{2}{3}
$$

當個 $x$ 固定咗之後，跟住唔同嘅 random seed $r$，有時 success 有時 fail。對於一個咁樣嘅 algorithm，你好難 prove 嘢，所以我哋掉轉個 order：

$$
\mathbb{E}_{r}\left[ \mathbb{E}_{x}\left[ S(x, r) \right] \right] \ge \frac{2}{3}
$$

外面暫時都係唔知點搞，但係當 $r$ fixed 之後，裡面就係 deterministic algorithm，有得 reason about 了。

---

## 固定 seed，分析 deterministic algorithm

假設對於 seed 12345 同埋一對相同嘅 input（`"a"*n`, `"a"*n`），佢只係比較咗頭五對 "a" 就 return 咗 true。咁樣，對於（`"aaaaaa..."`, `"aaaaab..."`）或者所有其它頭五對都 match 嘅 input，佢一樣都要 return true，因為佢見到嘅 inputs 係一樣，而 seed 都一樣。

咁頭五對唔一樣呢？唔知！當 return false 吧！呢個唔係確定嘅事實，所以我哋用一個新嘅 variable $T(x, r)$ 嚟代表佢，重點係 $T(x, r) \ge S(x, r)$。唔知 $S$ 係乜就 set $T$ 做 1 係實冇死。

假設對於 seed 12346 同埋一對相同嘅 input（`"a"*n`, `"a"*n`），佢只係比較咗頭五對 "a" 就 return 咗 false。Oh well，其實對於其它 inputs，我通通假設它都能神奇的回答正確答案好了。當然，我依然能夠保持 $T(x, r) \ge S(x, r)$。

對於 seed 12345（或者所有只讀五對（非指定頭五對）而又在相同情況下 return true）的情況：

$$
\mathbb{E}_{x}\left[ T(x, 12345) \right] = \frac{1}{2} + \frac{5}{2n}
$$

對於 seed 12346（或者所有只讀五對（非指定頭五對）而又在相同情況下 return false）的情況：

$$
\mathbb{E}_{x}\left[ T(x, 12346) \right] = n \cdot \frac{1}{2n} = \frac{1}{2}
$$

呢個就係點解我要 set 相同 input 個 probability 要 1/2 咁高嘅原因。因為咁樣我就可以 define：

$$
U(12347) = \frac{1}{2} + \frac{5}{2n} \;\ge\; \mathbb{E}_{x}\left[ T(x, 12347) \right]
$$

當然，前提係我知道 12347 compare 咗五對，但唔知 identical 嘅情況下佢 return true 定 false。

---

## 捽埋佢

咁自然就捽到：

$$
U(r) \;\ge\; \mathbb{E}_{x}\left[ T(x, r) \right] \;\ge\; \mathbb{E}_{x}\left[ S(x, r) \right]
$$

$$
\mathbb{E}_{r}\left[ U(r) \right] \;\ge\; \mathbb{E}_{r}\left[ \mathbb{E}_{x}\left[ S(x, r) \right] \right] \;\ge\; \frac{2}{3}
$$

$$
\begin{aligned}
\mathbb{E}_{r}\left[ \frac{1}{2} + \frac{\mathrm{cost}(r)}{2n} \right] &\ge \frac{2}{3} \\
\mathbb{E}_{r}\left[ \frac{1}{2} \right] + \frac{\mathbb{E}_{r}\left[ \mathrm{cost}(r) \right]}{2n} &\ge \frac{2}{3} \\
\frac{1}{2} + \frac{\mathbb{E}_{r}\left[ \mathrm{cost}(r) \right]}{2n} &\ge \frac{2}{3} \\
\frac{\mathbb{E}_{r}\left[ \mathrm{cost}(r) \right]}{2n} &\ge \frac{1}{6} \\
\mathbb{E}_{r}\left[ \mathrm{cost}(r) \right] &\ge \frac{n}{3}
\end{aligned}
$$

> 其中 $\mathrm{cost}(r)$ 係對於 seed $r$，`"a" * n`, `"a" * n` 呢對 inputs，會比較幾多個不同嘅 index。

唔經唔覺，做完喇！搵到一個 input 個 expected cost 至少係 $n/3$，咁對於 worst case input，雖然唔知係咩，但都一定係 $\Omega(n)$！
