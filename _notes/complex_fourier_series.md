---
title: 複素フーリエ級数展開
summary: フーリエ級数展開に複素数の導入
updated: 2026-12-30
---

※厳密な証明，収束条件は省く

## 1. 複素数の導入
時間とともに変化する複雑な波 $f(t)$ は，周期性を仮定しフーリエ級数展開することによって

$$
\begin{aligned}
f(t) &= a_0 + a_1\cos\omega_0 t + b_1\sin\omega_0 t + a_2\cos 2\omega_0 t + b_2\sin 2\omega_0 t + \cdots + a_n\cos n\omega_0 t + b_n\sin n\omega_0 t + \cdots \\
     &= a_0 + \sum_{n=1}^{\infty} (a_n\cos n\omega_0 t + b_n\sin n\omega_0 t)
\end{aligned} \tag{1}
$$

ただし，

$$
a_0 = \frac{1}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t) \, dt, \quad a_n = \frac{2}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\cos n\omega_0 t \, dt, \quad b_n = \frac{2}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\sin n\omega_0 t \, dt \quad (n \ge 1)
$$

という形に分解することができる．しかし，この長ったらしい級数和をもっと短く別の方法で書けるのではないだろうか？<br>
ここで **オイラーの公式**を使う．オイラーの公式とは，
$$
e^{i\theta} = \cos\theta + i\sin\theta \tag{2}
$$
である．このように，複素数を使うことで，$\cos$ と $\sin$ を $e$ の指数関数に書き換えて1つにまとめられるため，この性質を利用する．<br>
つまり，今までの実フーリエ級数にひと手間加える (複素関数空間へ拡張する) ことで，$\cos, \sin$ を $e$ を用いて表そうと試みる．複素数を導入することは複雑でデメリットに思うかもしれないが， $e$ の指数関数には **積分しても微分しても関数の形 ($e$) が変わらない** という圧倒的な利点がある．

## 2. 拡張の方針
折角，直交基底を用いた級数和として，実フーリエ級数 (数式 (1)) を得たのでこれを利用したい．つまり，イメージとしては，合成波 $f(t)$ の級数展開として，ただ一つの項の組である数式 (1) を複素関数空間に拡張して扱うだけなので，全く新しい複素関数空間用の基底をゼロから求めるわけではないことに注意．<br>
実関数空間と複素関数空間で異なることを以下に記す．<br>
今，関数 $f(t)$ と $g(t)$ が定義されているとする．この2つの関数の内積は， 

| | 実関数空間 | 複素関数空間 |
| --- | --- | --- |
| 内積 | 対象区間における積の積分 ($\int f(t)g(t) \, dt$) | 対象区間における $f(t)$ と **$g(t)$ の複素共役 $\overline{g(t)}$** の積の積分 ($\int f(t)\overline{g(t)} \, dt$) |

となる． (同じ関数同士の内積が $\int f(t)\overline{f(t)}\, dt = \int |f(t)|^2\, dt \ge 0$ と必ず0以上の実数になるようにするためらしい．複素数の大きさと同じ．)

## 3. 複素数へ拡張
オイラーの公式 (数式 (2)) から，

$$
e^{-i\theta} = \cos(-\theta) + i\sin(-\theta) = \cos\theta - i\sin\theta
$$

も導かれ，この式と数式 (2) を連立して解くと，

$$
\cos\theta = \frac{e^{i\theta} + e^{-i\theta}}{2}, \quad \sin\theta = \frac{e^{i\theta} - e^{-i\theta}}{2i}
$$

が求められる．この式から，**偏角 $\theta$ の $\cos\theta$，$\sin\theta$ を表すには，$e^{i\theta}$ と $e^{-i\theta}$ の2つの基底がいること** が分かる．これを数式 (1) にそのまま当てはめると，

$$
\begin{aligned}
f(t) &= a_0 + a_1\cos\omega_0 t + b_1\sin\omega_0 t + \cdots + a_n\cos n\omega_0 t + b_n\sin n\omega_0 t + \cdots \\
     &= a_0 + a_1\left(\frac{e^{i\omega_0 t} + e^{-i\omega_0 t}}{2}\right) + b_1\left(\frac{e^{i\omega_0 t} - e^{-i\omega_0 t}}{2i}\right) + \cdots + a_n\left(\frac{e^{in\omega_0 t} + e^{-in\omega_0 t}}{2}\right) + b_n\left(\frac{e^{in\omega_0 t} - e^{-in\omega_0 t}}{2i}\right) + \cdots \\
     &= \cdots + \left(\frac{a_n}{2} - \frac{b_n}{2i}\right)e^{-in\omega_0 t} + \cdots + \left(\frac{a_1}{2} - \frac{b_1}{2i}\right)e^{-i\omega_0 t} + a_0 + \left(\frac{a_1}{2} + \frac{b_1}{2i}\right)e^{i\omega_0 t} + \cdots + \left(\frac{a_n}{2} + \frac{b_n}{2i}\right)e^{in\omega_0 t} + \cdots \\
     &= \cdots + \left(\frac{a_n + ib_n}{2}\right)e^{-in\omega_0 t} + \cdots + \left(\frac{a_1 + ib_1}{2}\right)e^{-i\omega_0 t} + a_0 e^{0} + \left(\frac{a_1 - ib_1}{2}\right)e^{i\omega_0 t} + \cdots + \left(\frac{a_n - ib_n}{2}\right)e^{in\omega_0 t} + \cdots
\end{aligned}
$$

となる ($\frac{1}{i} = -i$ を用いて分母の $i$ を整理し，定数項は $e^{0} = 1$ を補った)．見栄えが相当悪いので，係数を $c_n$ と改めて書き直すと，

$$
\begin{aligned}
f(t) &= \cdots + c_{-n}e^{-in\omega_0 t} + \cdots + c_{-1}e^{-i\omega_0 t} + c_0 e^{0} + c_1 e^{i\omega_0 t} + \cdots + c_n e^{in\omega_0 t} + \cdots \\
     &= \sum_{n=-\infty}^{\infty} c_n e^{in\omega_0 t}
\end{aligned} \tag{3}
$$

ただし，

$$
c_0 = a_0, \quad c_n = \frac{a_n - ib_n}{2}, \quad c_{-n} = \frac{a_n + ib_n}{2} \quad (n \ge 1) \tag{4}
$$

となる．

## 4. 複素フーリエ級数の基底は直交するの？
数式 (1) の実フーリエ級数の基底は，定数関数 $1$，角周波数 $\omega$ が基本角周波数 $\omega_0$ の正の整数倍に制限された三角関数 $\cos$ と $\sin$ のみで構成されており，自身以外の基底とは直交していた．複素数に拡張して数式 (3) のようにコンパクトに表せたが，基底 $e^{in\omega_0 t}$ は基底 $e^{im\omega_0 t}$ ($m \neq n$) と直交し，自分自身 ($m = n$) とは直交ではないのだろうか？<br>
計算の前に前提を確認しておこう．数式 (3) は実フーリエ級数をそのまま拡張したものなので，周期 $T$ と基本角周波数 $\omega_0 = \frac{2\pi}{T}$ の関係はそのまま引き継がれている．さらに，定数関数 $1$ が $n = 0$ に，各三角関数が $e^{\pm in\omega_0 t}$ に分かれたことで，実フーリエ級数で課していた「角周波数が $\omega_0$ の正の整数倍 (＋定数)」という制約は，複素フーリエ級数では **「$n$ が負や $0$ も含めた整数全体 ($\omega_0$ の整数倍)」** という形でそのまま効いている．<br>
積分範囲はこれまでと同じく $-\frac{T}{2} \le t \le \frac{T}{2}$ とし，複素関数における内積は片方の関数の複素共役をとって計算することに注意 (オイラーの公式より $\overline{e^{i\theta}} = e^{-i\theta}$ である)．

(i) $e^{in\omega_0 t}$ と $e^{im\omega_0 t}$ ($n, m$ は整数，$m \neq n$)<br>
**ポイント：指数関数のまま積分でき，実フーリエ級数のときのような場合分けが一切いらない**

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} e^{in\omega_0 t} \overline{e^{im\omega_0 t}} \, dt
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} e^{in\omega_0 t} e^{-im\omega_0 t} \, dt \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} e^{i(n-m)\omega_0 t} \, dt \\
&= \left[ \frac{1}{i(n-m)\omega_0} e^{i(n-m)\omega_0 t} \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= \frac{1}{i(n-m)\omega_0} \left\{ e^{i(n-m)\omega_0 \cdot \frac{T}{2}} - e^{-i(n-m)\omega_0 \cdot \frac{T}{2}} \right\} \\
&= \frac{1}{i(n-m)\omega_0} \left\{ e^{i(n-m) \cdot \frac{2\pi}{T} \cdot \frac{T}{2}} - e^{-i(n-m) \cdot \frac{2\pi}{T} \cdot \frac{T}{2}} \right\} \\
&= \frac{1}{i(n-m)\omega_0} \left\{ e^{i(n-m)\pi} - e^{-i(n-m)\pi} \right\} \\
&= \frac{1}{i(n-m)\omega_0} \cdot 2i\sin(n-m)\pi \\
&= \frac{2}{(n-m)\omega_0} \sin(n-m)\pi = 0 \quad \text{(直交)}
\end{aligned}
$$

※ $e^{i\theta} - e^{-i\theta} = 2i\sin\theta$ (数式 (2) より) を用いた．また $n - m$ は $0$ でない整数なので分母は $0$ にならず，$\sin(n-m)\pi = 0$ となる．

(ii) $e^{in\omega_0 t}$ と $e^{im\omega_0 t}$ ($n, m$ は整数，$m = n$)<br>
**ポイント：$n = 0$ (定数関数 $1$) も含めてすべて同じ計算になる**

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} e^{in\omega_0 t} \overline{e^{in\omega_0 t}} \, dt
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} e^{in\omega_0 t} e^{-in\omega_0 t} \, dt \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} e^{0} \, dt \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} 1 \, dt \\
&= \left[ t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= T \quad \text{(直交ではない)}
\end{aligned}
$$

(i) と (ii) から，数式 (3) の基底も自分自身以外と直交することが示せた．直交性を利用することで，実フーリエ級数の時と同じく，簡単に係数を求めることが出来る (嬉しい)．

## 5. 係数の導出
数式 (4) のように実フーリエ級数の係数から求めることもできるが，手間であるうえにこれからは最初のアプローチが複素数から始まることがほとんど．そのため，数式 (4) のやり方は実用的ではない．ここで数式 (3) の基底が直交していることを活かし，内積が $0$ になる性質から係数を直接求めていく．

### $e^{in\omega_0 t}$ 項の係数 $c_n$ ($n$ は全ての整数)
数式 (3) において，$e^{in\omega_0 t}$ は自身以外のすべての基底と直交する．合成波 $f(t)$ と $e^{in\omega_0 t}$ との内積をとると (複素関数の内積なので，共役である $\overline{e^{in\omega_0 t}}$ すなわち $e^{-in\omega_0 t}$ を掛ける)，

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\overline{e^{in\omega_0 t}} \, dt
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} f(t) e^{-in\omega_0 t} \, dt \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} \left( \cdots + c_{-1}e^{-i\omega_0 t} + c_0 e^{0} + c_1 e^{i\omega_0 t} + \cdots + c_n e^{in\omega_0 t} + \cdots \right) e^{-in\omega_0 t} \, dt \\
&= \cdots + \int_{-\frac{T}{2}}^{\frac{T}{2}} c_{-1}e^{-i\omega_0 t} e^{-in\omega_0 t} \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} c_0 e^{0} e^{-in\omega_0 t} \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} c_1 e^{i\omega_0 t} e^{-in\omega_0 t} \, dt \\
&\quad + \cdots + \int_{-\frac{T}{2}}^{\frac{T}{2}} c_n e^{in\omega_0 t} e^{-in\omega_0 t} \, dt + \cdots \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} c_n e^{in\omega_0 t} e^{-in\omega_0 t} \, dt \quad \text{(直交性により，他の項の内積は } 0 \text{ になる)} \\
&= c_n \int_{-\frac{T}{2}}^{\frac{T}{2}} e^{in\omega_0 t} e^{-in\omega_0 t} \, dt \\
&= T c_n \quad \text{(4の(ii)より)}
\end{aligned}
$$

が導かれ，$c_n$ について整理すると，

$$
c_n = \frac{1}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)e^{-in\omega_0 t} \, dt \tag{5}
$$

が得られる．

## 6. まとめ
以上である．実フーリエ級数では場合分けも多く，計算も面倒だったが，複素数に拡張すると場合分けもなくなり，計算も減る．加えて $e$ の指数関数に三角関数を置き換えられることで，積分の計算もとても楽になった．複素数に拡張することに抵抗があるかもしれないが，そのデメリットを吹き飛ばすくらいのリターンが返ってくる．以降のフーリエ変換関連は全て複素数を使うため，よく理解しておきたいところ．<br>
実フーリエ級数のときと同じく，対象区間 $[-\frac{T}{2}, \frac{T}{2}]$ を直交基底で復元するために周期 $T$ の波だけを集めている点に注意 (外側に視野を広げると同じ波形が周期 $T$ で複製される＝**合成波 $f(t)$ の周期性を仮定**していることになる)．そのため現れる $\omega$ は全て，基本角周波数 $\omega_0$ $(\omega_0 = \frac{2\pi}{T})$ の整数倍のみとなる．最後にまとめると，

$$
\begin{aligned}
f(t) &= \cdots + c_{-n}e^{-in\omega_0 t} + \cdots + c_{-1}e^{-i\omega_0 t} + c_0 e^{0} + c_1 e^{i\omega_0 t} + \cdots + c_n e^{in\omega_0 t} + \cdots \\
     &= \sum_{n=-\infty}^{\infty} c_n e^{in\omega_0 t}
\end{aligned}
$$

ただし，

$$
c_n = \frac{1}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)e^{-in\omega_0 t} \, dt \quad \text{(} n \text{ は全ての整数)}
$$