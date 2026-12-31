---
title: フーリエ級数展開導入
summary: 数学的厳密さよりも，工学向けの理解を優先
updated: 2026-12-31
---

※厳密な証明，収束条件は省く

## 1. フーリエ級数展開とは
時間とともに変化するある複雑な波 $f(t)$ (以降，合成波) は，単純な正弦波，または余弦波の1つの項で表せず，数式 (1) のように定数と複数の (一般的には無数の) 正弦波 ($\sin$) と余弦波 ($\cos$) の和で表されている (波同士を足し合わせる発想自体は **重ね合わせの原理** と同じ) ．<br>
フーリエ級数展開では，この合成波 $f(t)$ を解析対象とし，馴染み深い定数と綺麗な正弦波，余弦波の項に分けることを行う．ただし，角周波数 $\omega_n$ に何も条件を付けなければ分解の組み合わせは無数にあり得るため，数式 (1) はまだ条件を決める前の仮の形であることに注意．<br>

$$f(t) = a_0 + a_1\cos\omega_1t + b_1\sin\omega_1t + \cdots + a_n\cos\omega_nt + b_n\sin\omega_nt + \cdots \tag{1}$$

**※ $\omega_1,$ $\omega_2,$ $\cdots , \omega_n, \cdots$ 同士の関係は分からず，こんなにたくさんの項が必要かも今は分からないが，あくまで一例**<br>
定数項 $a_0$ は **定数関数 $1$ に係数 $a_0$ が掛かったもの ( $a_0 \cdot 1$ ) である．**

## 2. 高校の復習
フーリエ級数展開で用いる高校数学分野: 三角関数，ベクトル，微分，積分

### ベクトル
平面上のベクトル $\vec{p}$ は，一次独立な2つのベクトル $\vec{a}, \vec{b}$ でただ1通りに表される． 

$$
\vec{p} = s\vec{a} + t\vec{b} \quad (s, t \in \mathbb{R})
$$

このときの $\vec{a}, \vec{b}$ のようなベクトルを **基底ベクトル** という．直交する場合 (平面上なら $x$ 軸，$y$ 軸方向の $\vec{e}_x$，$\vec{e}_y$ など)， **直交基底** という．3次元なら3つ，$n$ 次元なら $n$ 個の一次独立なベクトルを使えば同様．

### 角周波数 $\omega$ とは
  振動数 $f$ の単位は $\text{回}/\mathrm{s}$ (または $\mathrm{Hz}$) ，角周波数 $\omega$ の単位は $\mathrm{rad/s}$．<br>
  ここで $f$ と $\omega$ の関係を見てみる．<br>
  $f=1$ は1秒間で1回振動することを意味する．<br>
  $\omega=1$ は1秒間で1ラジアン回転することを意味する．$\pi\ \mathrm{rad} = 180^\circ$ より，$1\ \mathrm{rad} = \frac{180^\circ}{\pi} \approx 57.3^\circ$．<br>
  つまり，1秒後に $f=1$ の波は1回振動するが，$\omega=1$ の波は $57.3^\circ$ しか回れておらず，1周できていない．<br>
  $\omega=1$ の波が1周するには，1秒で $\frac{180^\circ}{\pi} \approx 57.3^\circ$ 進むので，$2\pi$ 秒 ($\frac{180^\circ}{\pi} \times 2\pi = 360^\circ$) かかる．<br>
  つまり，$f=1$ (1秒で1周) に追いつくには，$\omega=1$ のときの $2\pi$ 倍の速さ ($\omega = 2\pi$) が必要になる．<br>
  同じ振動を表すのに $f$ は $1$ で済むところ，$\omega$ はその $2\pi$ 倍の数値 ($2\pi$) が要るため，$\omega = 2\pi f$ という比例関係が成り立つ．

## 3. 表記，計算のルール
数式 (1) が $\omega$ である必要はない． $f$ でもいいが，毎回 $2\pi$ が付いて面倒なうえ工学系は $\omega$ を使う傾向があるので，それに従う．<br>
ベクトル空間で平面上のベクトルが2つの基底を使って表せるように，関数空間で時間 $t$ の関数である合成波 $f(t)$ も基底を使って表したい． ⇒ ベクトル空間のノリを関数空間でも使いたい！

| | ベクトル空間 | 関数空間|
| --- | --- | --- |
| 基底 | ベクトル | 関数 |
| 内積 | 標準内積 ($\cdot$) | 対象区間における関数同士の積の積分 ($\int$) |

上の表は変更ルール．他はベクトル空間と一緒 (例えば異なる基底どうしが直交する $\Leftrightarrow$ 内積が $0$ とか)．

## 4. 直交性の利用
合成波 $f(t)$ の形を数式 (1) と予想した．しかし，合成波からどうやって各項に分解すればよいだろうか．<br>
ここで，直交性を利用する．関数空間における「直交する」とは，異なる関数どうしの内積が $0$ になる性質のことである．数式 (1) では $\omega_1, \ldots, \omega_n, \ldots$ に条件はなかったが， 合成波 $f(t)$ の **和の項を構成する定数関数 $1$・正弦波・余弦波に条件を課して直交基底とし** ，その級数を取ってみよう (条件がなければ $f(t)$ の表し方は無数にあり得るが，直交性を満たし過不足なく揃った基底を選ぶことで，合成波 $f(t)$ の表し方がただ一つになる．この唯一の組を求めて級数に表すのがフーリエ級数展開) ．

### 直交性のための条件
直交性の条件の導出は行わない．答えありきなものとして思っておこう．<br>
定数関数 $1$，正弦波，余弦波が互いに直交する条件は， **復元したい対象区間 (幅 $T$) の中に，和の項として用いる全ての正弦波，余弦波がちょうど整数回収まること** である．<br>
まず，合成波 $f(t)$ の周期性 (周期 $T$ ) を仮定して，1周期分だけを区間幅として見ることに注意．<br>
各波の1周期の長さは $\frac{2\pi}{\omega}$ なので，$\omega$ が大きいほど，周期は短くなる (反比例の関係)．<br>
このうち区間幅 $T$ の中にちょうど1回収まる角周波数を **基本角周波数** といい，$\omega_0 = \frac{2\pi}{T}$ とおく (有限時間の波形なら $f(t)$ の全長を $T$ とすることが多い)．<br>
直交性を満たすためには，たとえば $T$ の中に2回収まる波なら $\frac{T}{2} = \frac{2\pi}{\omega_2} \Leftrightarrow \omega_2 = \frac{4\pi}{T} = 2\omega_0$ のように， **$\omega$ が $\omega_0$ の正の整数倍** でなければならない．<br>
よって数式 (1) を書き換えると，

$$
\begin{aligned}
f(t) &= a_0 + a_1\cos\omega_0 t + b_1\sin\omega_0 t + a_2\cos2\omega_0 t + b_2\sin2\omega_0 t + \cdots + a_n\cos n\omega_0 t + b_n\sin n\omega_0 t + \cdots \\
&= a_0 + \sum_{n=1}^{\infty} (a_n\cos n\omega_0 t + b_n\sin n\omega_0 t)
\end{aligned} \tag{2}
$$
となる．角周波数に条件が加わったが，これで直交する基底関数同士の線形結合（係数倍の和）で書き直せた．下では本当にこれらの基底関数同士が直交するかを示してみる．

### 直交性の検算
**以降の $T$ は，復元する対象区間の幅 (周期 $T$) である (直前の $T$ と同じ) ．**<br>
**以降に出てくる角周波数は，基本角周波数 $\omega_0$ の正の整数倍であることに注意．** つまり， $\omega_0 = \frac{2\pi}{T}$，$\omega_n = n\omega_0$ が成り立つ．<br>
**積分範囲を $-\frac{T}{2} \le t \le \frac{T}{2}$ とする** (教科書の慣例に従う， $0 \le t \le T$ でも直交性を示せるのでこっちでも可) **．**

(i) $\sin \omega_1 t$ と $\cos \omega_1 t$ ( $\omega_1$ $= n\omega_0$，$n$ は正の整数)<br>
**ポイント：角周波数がどちらも同じ $\omega_1$**

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} \sin \omega_1 t \cos \omega_1 t \, dt
&= \frac{1}{2} \int_{-\frac{T}{2}}^{\frac{T}{2}} \sin 2\omega_1 t \, dt \\
&= \frac{1}{2} \left[ -\frac{1}{2\omega_1} \cos 2\omega_1 t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= -\frac{1}{4\omega_1} \left\{ \cos\left(2\omega_1 \cdot \frac{T}{2}\right) - \cos\left(-2\omega_1 \cdot \frac{T}{2}\right) \right\} \\
&= -\frac{1}{4\omega_1} \left\{ \cos\left(n\omega_0 T\right) - \cos\left(-n\omega_0 T\right) \right\} \\
&= -\frac{1}{4\omega_1} \left\{ \cos(2n\pi) - \cos(-2n\pi) \right\} = 0 \quad \text{(直交)}
\end{aligned}
$$

(ii) $\sin \omega_1 t$ と $\cos \omega_2 t$ ($\omega_1$ $= n\omega_0$，$\omega_2$ $= m\omega_0$，$n, m$ は正の整数)<br>
**ポイント：$\omega_1$ $\neq \omega_2 \Leftrightarrow n \neq m$**

※使う公式 (加法定理)：

$$
\begin{aligned}
\sin(\alpha + \beta) &= \sin\alpha\cos\beta + \cos\alpha\sin\beta \\
\sin(\alpha - \beta) &= \sin\alpha\cos\beta - \cos\alpha\sin\beta
\end{aligned}
$$

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} \sin \omega_1 t \cos \omega_2 t \, dt
&= \frac{1}{2} \int_{-\frac{T}{2}}^{\frac{T}{2}} \left\{ \sin(\omega_1 + \omega_2)t + \sin(\omega_1 - \omega_2)t \right\} \, dt \\
&= \frac{1}{2} \left[ -\frac{1}{\omega_1 + \omega_2} \cos(\omega_1 + \omega_2)t - \frac{1}{\omega_1 - \omega_2} \cos(\omega_1 - \omega_2)t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= 0 \quad \text{(直交)}
\end{aligned}
$$

(iii) $\sin \omega_1 t$ と $\sin \omega_2 t$ ($\omega_1$ $= n\omega_0$，$\omega_2$ $= m\omega_0$，$n, m$ は正の整数)<br>
**ポイント：$\omega_1$ $\neq \omega_2 \Leftrightarrow n \neq m$**

※使う公式 (加法定理)：

$$
\begin{aligned}
\cos(\alpha + \beta) &= \cos\alpha\cos\beta - \sin\alpha\sin\beta \\
\cos(\alpha - \beta) &= \cos\alpha\cos\beta + \sin\alpha\sin\beta
\end{aligned}
$$

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} \sin \omega_1 t \sin \omega_2 t \, dt
&= \frac{1}{2} \int_{-\frac{T}{2}}^{\frac{T}{2}} \left\{ \cos(\omega_1 - \omega_2)t - \cos(\omega_1 + \omega_2)t \right\} \, dt \\
&= \frac{1}{2} \left[ \frac{1}{\omega_1 - \omega_2} \sin(\omega_1 - \omega_2)t - \frac{1}{\omega_1 + \omega_2} \sin(\omega_1 + \omega_2)t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= \frac{1}{2} \left\{ \frac{1}{\omega_1 - \omega_2} \sin(\omega_1 - \omega_2) \cdot \frac{T}{2} - \frac{1}{\omega_1 + \omega_2} \sin(\omega_1 + \omega_2) \cdot \frac{T}{2} \right. \\
&\quad \left. - \frac{1}{\omega_1 - \omega_2} \sin(\omega_1 - \omega_2) \cdot \left(-\frac{T}{2}\right) + \frac{1}{\omega_1 + \omega_2} \sin(\omega_1 + \omega_2) \cdot \left(-\frac{T}{2}\right) \right\} \\
&= \frac{1}{\omega_1 - \omega_2} \sin(\omega_1 - \omega_2) \cdot \frac{T}{2} - \frac{1}{\omega_1 + \omega_2} \sin(\omega_1 + \omega_2) \cdot \frac{T}{2} \\
&= \frac{1}{\omega_1 - \omega_2} \sin(n-m)\omega_0 \cdot \frac{T}{2} - \frac{1}{\omega_1 + \omega_2} \sin(n+m)\omega_0 \cdot \frac{T}{2} \\
&= \frac{1}{\omega_1 - \omega_2} \sin(n-m) \cdot \frac{2\pi}{T} \cdot \frac{T}{2} - \frac{1}{\omega_1 + \omega_2} \sin(n+m) \cdot \frac{2\pi}{T} \cdot \frac{T}{2} \\
&= \frac{1}{\omega_1 - \omega_2} \sin(n-m)\pi - \frac{1}{\omega_1 + \omega_2} \sin(n+m)\pi = 0 \quad \text{(直交)}
\end{aligned}
$$

(iv) $\cos \omega_1 t$ と $\cos \omega_2 t$ ($\omega_1$ $= n\omega_0$，$\omega_2$ $= m\omega_0$，$n, m$ は正の整数)<br>
**ポイント：$\omega_1$ $\neq \omega_2 \Leftrightarrow n \neq m$**

※ (iii) と同じ加法定理を使用

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} \cos \omega_1 t \cos \omega_2 t \, dt
&= \frac{1}{2} \int_{-\frac{T}{2}}^{\frac{T}{2}} \left\{ \cos(\omega_1 + \omega_2)t + \cos(\omega_1 - \omega_2)t \right\} \, dt \\
&= \frac{1}{2} \left[ \frac{1}{\omega_1 + \omega_2} \sin(\omega_1 + \omega_2)t + \frac{1}{\omega_1 - \omega_2} \sin(\omega_1 - \omega_2)t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= \frac{1}{2} \left\{ \frac{1}{\omega_1 + \omega_2} \sin(n+m)\omega_0 \cdot \frac{T}{2} + \frac{1}{\omega_1 - \omega_2} \sin(n-m)\omega_0 \cdot \frac{T}{2} \right. \\
&\quad \left. - \frac{1}{\omega_1 + \omega_2} \sin(n+m)\omega_0 \cdot \left(-\frac{T}{2}\right) - \frac{1}{\omega_1 - \omega_2} \sin(n-m)\omega_0 \cdot \left(-\frac{T}{2}\right) \right\} \\
&= \frac{1}{\omega_1 + \omega_2} \sin(n+m) \cdot \frac{2\pi}{T} \cdot \frac{T}{2} + \frac{1}{\omega_1 - \omega_2} \sin(n-m) \cdot \frac{2\pi}{T} \cdot \frac{T}{2} \\
&= \frac{1}{\omega_1 + \omega_2} \sin(n+m)\pi + \frac{1}{\omega_1 - \omega_2} \sin(n-m)\pi \\
&= 0 \quad \text{(直交)}
\end{aligned}
$$

(v) 定数関数 $1$ と $\sin \omega_1 t$ ($\omega_1$ $= n\omega_0$，$n$ は正の整数)<br>
**ポイント：定数関数 $1$ と正弦波**

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} 1 \cdot \sin \omega_1 t \, dt
&= - \left[ \frac{1}{\omega_1} \cos \omega_1 t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= 0 \quad \text{(直交)}
\end{aligned}
$$

(vi) 定数関数 $1$ と $\cos \omega_1 t$ ($\omega_1$ $= n\omega_0$，$n$ は正の整数)<br>
**ポイント：定数関数 $1$ と余弦波**

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} 1 \cdot \cos \omega_1 t \, dt
&=  \left[ \frac{1}{\omega_1} \sin \omega_1 t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= \frac{1}{\omega_1} \left\{ \sin\left(n\omega_0 \cdot \frac{T}{2}\right) - \sin\left(n\omega_0 \cdot \left(-\frac{T}{2}\right)\right) \right\} \\
&= \frac{1}{\omega_1} \left\{ \sin\left(n \cdot \frac{2\pi}{T} \cdot \frac{T}{2}\right) - \sin\left(n \cdot \frac{2\pi}{T} \cdot \left(-\frac{T}{2}\right)\right) \right\} \\
&= \frac{1}{\omega_1} \left\{ \sin n\pi + \sin n\pi \right\} \\
&= 0 \quad \text{(直交)}
\end{aligned}
$$

(vii) $\sin \omega_1 t$ と $\sin \omega_1 t$ ($\omega_1$ $= n\omega_0$，$n$ は正の整数)<br>
**ポイント：角周波数がどちらも同じ $\omega_1$**

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} \sin \omega_1 t \cdot \sin \omega_1 t \, dt
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} \sin^2 \omega_1 t \, dt = \int_{-\frac{T}{2}}^{\frac{T}{2}} \frac{1 - \cos 2\omega_1 t}{2} \, dt \\
&= \frac{1}{2} \int_{-\frac{T}{2}}^{\frac{T}{2}} (1 - \cos 2\omega_1 t) \, dt \\
&= \frac{1}{2} \left[ t - \frac{1}{2\omega_1} \sin 2\omega_1 t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= \frac{T}{2} - \frac{1}{4\omega_1} \left[ \sin 2n\omega_0 t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= \frac{T}{2} - \frac{1}{4\omega_1} \left\{ \sin\left(2n \cdot \frac{2\pi}{T} \cdot \frac{T}{2}\right) - \sin\left(2n \cdot \frac{2\pi}{T} \cdot \left(-\frac{T}{2}\right)\right) \right\} \\
&= \frac{T}{2} - \frac{1}{4\omega_1} \left\{ \sin 2n\pi + \sin 2n\pi \right\} \\
&= \frac{T}{2} \quad \text{(直交ではない)}
\end{aligned}
$$

(viii) $\cos \omega_1 t$ と $\cos \omega_1 t$ ($\omega_1$ $= n\omega_0$，$n$ は正の整数)<br>
**ポイント：角周波数がどちらも同じ $\omega_1$**

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} \cos \omega_1 t \cos \omega_1 t \, dt
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} \cos^2 \omega_1 t \, dt \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} \frac{1 + \cos 2\omega_1 t}{2} \, dt \\
&= \frac{1}{2} \int_{-\frac{T}{2}}^{\frac{T}{2}} (1 + \cos 2\omega_1 t) \, dt \\
&= \frac{1}{2} \left[ t + \frac{1}{2\omega_1} \sin 2\omega_1 t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= \frac{T}{2} + \frac{1}{4\omega_1} \left[ \sin 2n\omega_0 t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= \frac{T}{2} \quad \text{(直交ではない)}
\end{aligned}
$$

※ $\sin 2n\omega_0 t$ の定積分の部分は (vii) と同じく $0$ になる．

(ix) 定数関数 $1$ と定数関数 $1$
$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} 1 \cdot 1\, dt &= \left[ t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= T \quad \text{(直交ではない)}
\end{aligned}
$$

## 5. フーリエ級数展開の形
4より，以下のことが示せた．

| | $\sin$ 同士 | $\cos$ 同士 | $\sin$ と $\cos$ |
| --- | --- | --- | --- |
| 角周波数が同じ | 直交しない | 直交しない | **直交する** |
| 角周波数が異なる | **直交する** | **直交する** | **直交する** |

定数関数 $1$ は，全ての $\sin$，$\cos$ と直交する．<br>
**⇒ 定数関数 $1$ ，および $\sin$ と $\cos$ (同じ角周波数の $\sin$ 同士・$\cos$ 同士を除く) は互いに直交するので，直交基底として用いることができる．**<br>
以上より，数式 (2) に現れる各関数 ($1$，$\cos n\omega_0 t$，$\sin n\omega_0 t$) は，互いに直交する基底であることが示せた．<br>
この直交する基底のみで表現するために課した条件を改めて書くと， **基底となる $\sin$，$\cos$ の角周波数は，基本角周波数 $\omega_0$ の正の整数倍に制限される．つまり，合成波 $f(t)$ の周期性を仮定し，その周期 $T$ の中にちょうど整数回収まるような波のみに制限される．**<br>

では，なぜ条件を付けてまで直交性にこだわるのだろうか？それは，数式 (2) における各項の係数 $a_0$ $,$ $a_1$ $,$ $\ldots, a_n$, $\ldots, b_1$ $,$ $\ldots, b_n, \ldots$ をとてもお手軽に求められるからだ (次の6で実際に求めてみる)．前述の通り，本来時間軸上のある合成波 $f(t)$ を定数と三角関数の和に分解するには無数の組がある．しかし，周期 $T$ を決めて直交性を満たし過不足なく揃った基底を選ぶことで，係数はただ一つの組に決まる．これが数式 (2) の形であり，基底が直交し合うため，係数が簡単に求められるということだ．

## 6. 係数の導出
直交基底のみで表された数式 (2) における，係数 $a_0, a_1, \ldots, a_n, \ldots, b_1, \ldots, b_n, \ldots$ を求める．ここでは，定数項 $a_0$ を特別扱いする方法で行う．<br>
方法は，ほしい係数の基底との内積をとり，直交性によって他の項がすべて $0$ になることを利用する．

### 定数項 $a_0$
数式 (2) において，基底である定数関数 $1$ は全ての三角関数と直交する．合成波 $f(t)$ と $1$ との内積をとると，

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} 1 \cdot f(t) \, dt
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} \left( a_0 + a_1\cos\omega_0 t + b_1\sin\omega_0 t + \cdots + a_n\cos n\omega_0 t + b_n\sin n\omega_0 t + \cdots \right) \, dt \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} a_0 \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} a_1\cos\omega_0 t \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} b_1\sin\omega_0 t \, dt \\
&\quad + \cdots + \int_{-\frac{T}{2}}^{\frac{T}{2}} a_n\cos n\omega_0 t \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} b_n\sin n\omega_0 t \, dt + \cdots \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} a_0 \, dt \quad \text{(直交性により，他の項の内積は } 0 \text{ になる)} \\
&= a_0 \left[ t \right]_{-\frac{T}{2}}^{\frac{T}{2}} \\
&= T a_0
\end{aligned}
$$

が導かれ，$a_0$ について整理すると，

$$
a_0 = \frac{1}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t) \, dt \tag{3}
$$

が得られる．

### $\cos n\omega_0 t$ 項の係数 $a_n$ ($n$ は正の整数)
数式 (2) において，$\cos n\omega_0 t$ は自身以外のすべての基底 ($1$ や他の三角関数) と直交する．合成波 $f(t)$ と $\cos n\omega_0 t$ との内積をとると，

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\cos n\omega_0 t \, dt
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} \left( a_0 + a_1\cos\omega_0 t + b_1\sin\omega_0 t + \cdots + a_n\cos n\omega_0 t + b_n\sin n\omega_0 t + \cdots \right)\cos n\omega_0 t \, dt \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} a_0\cos n\omega_0 t \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} a_1\cos\omega_0 t\cos n\omega_0 t \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} b_1\sin\omega_0 t\cos n\omega_0 t \, dt \\
&\quad + \cdots + \int_{-\frac{T}{2}}^{\frac{T}{2}} a_n\cos^2 n\omega_0 t \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} b_n\sin n\omega_0 t\cos n\omega_0 t \, dt + \cdots \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} a_n\cos^2 n\omega_0 t \, dt \quad \text{(直交性により，他の項の内積は } 0 \text{ になる)} \\
&= a_n \int_{-\frac{T}{2}}^{\frac{T}{2}} \cos^2 n\omega_0 t \, dt \\
&= \frac{T}{2} a_n \quad \text{(4の(viii)より)}
\end{aligned}
$$

が導かれ，$a_n$ について整理すると，

$$
a_n = \frac{2}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\cos n\omega_0 t \, dt \tag{4}
$$

が得られる．

### $\sin n\omega_0 t$ 項の係数 $b_n$ ($n$ は正の整数)
数式 (2) において，$\sin n\omega_0 t$ は自身以外のすべての基底 ($1$ や他の三角関数) と直交する．合成波 $f(t)$ と $\sin n\omega_0 t$ との内積をとると，

$$
\begin{aligned}
\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\sin n\omega_0 t \, dt
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} \left( a_0 + a_1\cos\omega_0 t + b_1\sin\omega_0 t + \cdots + a_n\cos n\omega_0 t + b_n\sin n\omega_0 t + \cdots \right)\sin n\omega_0 t \, dt \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} a_0\sin n\omega_0 t \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} a_1\cos\omega_0 t\sin n\omega_0 t \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} b_1\sin\omega_0 t\sin n\omega_0 t \, dt \\
&\quad + \cdots + \int_{-\frac{T}{2}}^{\frac{T}{2}} a_n\cos n\omega_0 t\sin n\omega_0 t \, dt + \int_{-\frac{T}{2}}^{\frac{T}{2}} b_n\sin^2 n\omega_0 t \, dt + \cdots \\
&= \int_{-\frac{T}{2}}^{\frac{T}{2}} b_n\sin^2 n\omega_0 t \, dt \quad \text{(直交性により，他の項の内積は } 0 \text{ になる)} \\
&= b_n \int_{-\frac{T}{2}}^{\frac{T}{2}} \sin^2 n\omega_0 t \, dt \\
&= \frac{T}{2} b_n \quad \text{(4の(vii)より)}
\end{aligned}
$$

が導かれ，$b_n$ について整理すると，

$$
b_n = \frac{2}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\sin n\omega_0 t \, dt \tag{5}
$$

が得られる．

## 7. フーリエ級数展開のまとめ
以上より，合成波 $f(t)$ のフーリエ級数展開の式は導かれた．なぜ教科書のフーリエ級数展開の式がこのようになっていたかを最後にもう一度まとめる．<br>
まず条件から．

- **対象とする波：** 有限の対象区間 (幅 $T$) で定義された合成波 $f(t)$ (もともと周期関数ならその周期 $T$ をそのまま用いる)．
- **用いる基底：** その対象区間で互いに直交する関数同士．具体的には，定数関数 $1$ と，角周波数 $\omega$ が基本角周波数 $\omega_0$ ($\omega_0 = \frac{2\pi}{T}$) の正の整数倍となる三角関数のみ．

この条件を満たす基底を選ぶことで，合成波 $f(t)$ の級数展開はただ一つに定まり，それを求めるのがフーリエ級数展開である．<br>
式は数式 (2)〜(5) より，

$$
\begin{aligned}
f(t) &= a_0 + a_1\cos\omega_0 t + b_1\sin\omega_0 t + a_2\cos 2\omega_0 t + b_2\sin 2\omega_0 t + \cdots + a_n\cos n\omega_0 t + b_n\sin n\omega_0 t + \cdots \\
     &= a_0 + \sum_{n=1}^{\infty} (a_n\cos n\omega_0 t + b_n\sin n\omega_0 t)
\end{aligned} \tag{6}
$$

ただし，

$$
a_0 = \frac{1}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t) \, dt, \quad a_n = \frac{2}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\cos n\omega_0 t \, dt, \quad b_n = \frac{2}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\sin n\omega_0 t \, dt \quad (n \ge 1) \tag{7}
$$

となる．

## 8. おまけ
### 定数項について
数式 (6)，(7) は定数項を特別扱いする形式で求めたが，数式 (7) の $a_n$ の右辺に形式的に $n = 0$ を代入すると，

$$
\begin{aligned}
a_0' &= \frac{2}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)\cos (0 \cdot \omega_0 t) \, dt \\
     &= \frac{2}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t) \, dt \\
     &= 2a_0 \quad \text{(数式 (3) より)}
\end{aligned}
$$

となる．つまり，数式 (6) の定数項 $a_0$ を $\frac{a_0'}{2}$ と書き換えれば，$a_0'$ も $a_n$ の式に $n = 0$ を代入するだけで求まる ($a_n$ の条件を $n \ge 0$ にまとめられる) ため，定数項を特別扱いせずに表せる．

### 関数の偶関数化，奇関数化
有限区間 ($0 \le t \le L$ など) で定義された合成波 $f(t)$ を，周期 $2L$ として偶関数または奇関数になるように拡張する (イメージは $y$ 軸対称で偶関数化，原点対称で奇関数化) ことで，級数展開に使う基底を $\sin$ (奇関数) か $\cos$ (偶関数 + 定数) のみにできる．ただし，求まるのは拡張後の関数に対する級数展開であるため，元の $f(t)$ として使うときは変数 $t$ (時間) の範囲を拡張前の区間に制限することを忘れずに．

### 係数 $a_n$ が付いた $\cos ^{2}$ の積分が $0$ にならない理由
数式 (4)，(5) の導出で「係数 $a_n$ も定数なのだから，三角関数と直交して $0$ になるのでは？」と疑問に思うかもしれない．しかし，これは次の2つの見方のどちらで考えても矛盾なく説明できる．<br>
1つ目は **係数は基底ではなくただのスカラー倍** という見方である．内積は2つの関数どうしの演算であり，ここで行っているのは関数 $a_n \cos n\omega_0 t$ と関数 $\cos n\omega_0 t$ の内積である．ベクトル空間で $$(a_n \vec{e}_y) \cdot \vec{e}_y = a_n (\vec{e}_y \cdot \vec{e}_y)$$ と係数を外にくくり出せるのと同様に，$a_n$ は積分の外に出るだけで直交の相手にはならない (定数項 $a_0$ が三角関数と直交したのは，$a_0$ ではなく基底である定数関数 $1$ が三角関数と直交したため)．<br>
2つ目は，掛け算の区切り方を変えて **定数関数 $a_n$ と関数 $\cos^2 n\omega_0 t$ の内積** と見る見方である．この場合でも，$$\cos^2 n\omega_0 t = \frac{1 + \cos 2n\omega_0 t}{2}$$ のように2乗すると定数成分 $\frac{1}{2}$ が現れるため，定数関数 $a_n$ とは直交せず $\frac{T}{2} a_n$ が生き残る (同様に $\sin^2 n\omega_0 t$ も定数成分 $\frac{1}{2}$ を持つ)．一方で，角周波数が異なる $\cos \omega_1 t$ $\cos \omega_2 t$ は積和の公式で純粋な $\cos$ の和になり定数成分が出ないため，定数関数と直交して $0$ になる．<br>
このように，どの組み合わせで見ても結果は必ず一致する．

### なぜ「周期性を仮定している」と言われるのか
フーリエ級数展開では，ある有限の対象区間 (幅 $T$) における合成波 $f(t)$ を復元するために，その区間で直交する基底 ($1$，$\cos n\omega_0 t$，$\sin n\omega_0 t$) だけを集めて足し合わせている．<br>
しかし，部品として集めた波はすべて周期 $T$ ごとに同じ形を繰り返す波 (厳密には周期 $\frac{T}{n}$ の波と定数関数 $1$) なので，これらを足し合わせた級数和も，**対象区間の外側に視野を広げると同じ波形が周期 $T$ で延々と複製された形になる**．<br>
つまり「対象区間の中だけ見れば元の $f(t)$ をそのまま復元できているが，数式全体としては $f(t)$ が周期 $T$ で繰り返すものとして扱っている」ことになる．これが，フーリエ級数展開で「周期 $T$ の周期性を仮定している」と言われる理由である (複素フーリエ級数展開も同じ)．