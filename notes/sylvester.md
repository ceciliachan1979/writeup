今日睇咗一個 matrix 叫做 Sylvester matrix，佢嘅 determinant 可以睇到兩條 polynomials 有冇 share 一個 root。

例如 $f = x^3 + 3x^2 - x - 3$ （ $m=3$ ）， $g = x^2 - 3x + 2$ （ $n=2$ ）：

$$
S=\begin{pmatrix}
1 & 3 & -1 & -3 & 0\\
0 & 1 & 3 & -1 & -3\\
1 & -3 & 2 & 0 & 0\\
0 & 1 & -3 & 2 & 0\\
0 & 0 & 1 & -3 & 2
\end{pmatrix}
$$

假設我有兩條 polynomial，我可以咁樣寫個 Sylvester matrix，上面兩行係第一條 polynomial 唔同嘅 shift，下面三行係另外一條，其它位補 0，唔難睇到個 pattern 點砌。

個有趣位係呢個 determinant 係 0 if and only if 呢兩條 polynomial 有 common root[^2]。

個 key idea 係想像啲 column ，由左到右，其實對應 $x^4,x^3,x^2,x^1,x^0$ 次方，所以第一個 row 其實係第一條 polynomial 乘一次 x，第四個 row 係第二條 polynomial 乘 x 一次咁。

`<=`

既然我哋知道有 root $r$，塞個 root 嘅 power 入去右手邊嘅一個 column vector 乘：

$$
S\begin{pmatrix}
r^4\\
r^3\\
r^2\\
r\\
1
\end{pmatrix}
=\begin{pmatrix}
rf(r)\\
f(r)\\
r^2g(r)\\
rg(r)\\
g(r)
\end{pmatrix}=0
$$

個 matrix 自然會 output 0，咁個 matrix 有 non-trivial $Ax = 0$ 自然係要 singular。

`=>`

個 determinant 係 0 即係話可以搵到左手邊一條 non-trivial row vector 乘埋係 0。當個 matrix 係長乘法咁睇，呢個其實係會得到 $af + bg = 0$ ，而且 $\deg(a) < 2$ ， $\deg(b) < 3$ ，如果 f 同 g 冇 common factor[^3]，咁 $f/g = -b/a$ [^1] 會矛盾，左手邊分母 degree 係 2，右手邊分母 degree 細過 2，pole 對唔上。[^4]


[^1]: 要先確保 `a ≠ 0`，`-b/a` 先有意義。若 `a = 0`，則 `bg = 0`，而 `g ≠ 0`，所以 `b = 0`，即 `(a, b)` 全為 0，同 row vector non-trivial 矛盾。所以 `a ≠ 0`。

[^2]: 呢度嘅 root 係喺 algebraically closed field（例如 ℂ）入面講，`r` 可以係 complex。同時假設 `f`、`g` 最高次係數（`x^3` 同 `x^2` 嘅係數）非零，否則 matrix 嘅 size 同 degree 就唔啱。

[^3]: 喺 algebraically closed field 度，「冇 common factor」同「冇 common root」等價，因為任何非常數 common factor 都會有 root。喺 ℝ 度就唔等價：兩條 polynomial 可以共有一個冇實根嘅不可約二次因式，咁 `det S = 0` 但冇 common real root。

[^4]: 呢度數 pole 要計埋 multiplicity。因為 `f` 同 `g` 冇 common factor，`f/g` 冇得約分，finite poles 嘅總 multiplicity 就係 `deg(g)=2`。右邊 `-b/a` 就算約分，finite poles 嘅總 multiplicity 都最多係 `deg(a)<2`，所以對唔上。