---
title: フーリエ変換
summary: 工学系向けのフーリエ変換
updated: 2026-12-30
---

※厳密な証明，収束条件は省く

## 1. 周期性の仮定を排除
今までのフーリエ級数展開は，有限の対象区間 $[-\frac{T}{2}, \frac{T}{2}]$ を直交基底で復元するために周期 $T$ の波だけを集めていた．そのため視野を広げると同じ波形が周期 $T$ で複製される形 (周期性の仮定) になっていたが，現実の信号には一度きりのパルス波や時間とともに減衰する波など，周期性を仮定できない合成波も多い．このような非周期の合成波を扱うために用いるのが **フーリエ変換** である．<br>
フーリエ変換では周期 $T$ を無限大 ($T \to \infty$) に飛ばして考えるため，扱う角周波数 $\omega$ は基本角周波数 $\omega_0$ の整数倍というとびとびの値ではなく，連続的な値になる．そのため和 ($\sum$) による級数展開は行わず，積分 ($\int$) によって波を合成・分解する．<br>
一見すると別物に見えるが，**「ほしい角周波数 $\omega$ に対応する $e^{i\omega t}$ と内積をとり，その成分の重み (係数) を取り出す」** という本質は複素フーリエ級数展開とまったく同じである．まずは複素フーリエ級数の式で $T \to \infty$ を考えることで，フーリエ変換の式を導いてみる．

## 2. 複素フーリエ級数展開に $T \to \infty$
複素フーリエ級数の式は

$$
\begin{aligned}
f(t) &= \cdots + c_{-n}e^{-in\omega_0 t} + \cdots + c_{-1}e^{-i\omega_0 t} + c_0 e^{0} + c_1 e^{i\omega_0 t} + \cdots + c_n e^{in\omega_0 t} + \cdots \\
     &= \sum_{n=-\infty}^{\infty} c_n e^{in\omega_0 t}
\end{aligned} \tag{1}
$$

ただし，

$$
c_n = \frac{1}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(t)e^{-in\omega_0 t} \, dt \quad \text{(} n \text{ は全ての整数)} \tag{2}
$$

であった．これは周期 $T$ を仮定しており，基本角周波数は $\omega_0 = \frac{2\pi}{T}$ である．

ここから周期の仮定を外すために $T \to \infty$ を考えたい．しかし，数式 (2) 単体で $T \to \infty$ をとると，先頭の $\frac{1}{T}$ によって $c_n \to 0$ に潰れてしまう．そこでまず，数式 (2) を数式 (1) に代入して1つの式にまとめる (積分の変数 $t$ が外の $e^{in\omega_0 t}$ の $t$ と被らないよう，積分の中だけ $\tau$ に書き換えている)．

$$
f(t) = \sum_{n=-\infty}^{\infty} \left( \frac{1}{T}\int_{-\frac{T}{2}}^{\frac{T}{2}} f(\tau)e^{-in\omega_0 \tau} \, d\tau \right) e^{in\omega_0 t}
$$

次に，$\omega_0$ は数式 (1) に並ぶ隣り合う角周波数どうしの「間隔 (刻み幅)」なので，この間隔を $\Delta\omega = \omega_0$ とおく．すると $\Delta\omega = \frac{2\pi}{T}$ より $\frac{1}{T} = \frac{\Delta\omega}{2\pi}$ となるため，式の中の $\frac{1}{T}$ と $\omega_0$ をすべて $\Delta\omega$ で書き換えられる．

$$
f(t) = \frac{1}{2\pi} \sum_{n=-\infty}^{\infty} \left( \int_{-\frac{T}{2}}^{\frac{T}{2}} f(\tau)e^{-i(n\Delta\omega)\tau} \, d\tau \right) e^{i(n\Delta\omega)t} \, \Delta\omega
$$

ここで $t$ を固定して見ると，積分と $e^{i(n\Delta\omega)t}$ の積は「$n\Delta\omega$ の関数」になっているので，これをまとめて $g(n\Delta\omega)$ とおくと，

$$
f(t) = \frac{1}{2\pi} \sum_{n=-\infty}^{\infty} g(n\Delta\omega) \, \Delta\omega
$$

という形になる．この形にして初めて $T \to \infty$ をとってみよう．すると刻み幅 $\Delta\omega$ は

$$
\lim_{T \to \infty} \Delta\omega = \lim_{T \to \infty} \frac{2\pi}{T} = 0
$$

と限りなく $0$ に近づく．高校数学の **区分求積法**

$$
\lim_{N \to \infty} \sum_{k=1}^{N} g\!\left(k \cdot \frac{1}{N}\right) \frac{1}{N} = \int_{0}^{1} g(x) \, dx
$$

と同じ構造であり，幅 $\Delta\omega$ の短冊を位置 $n\Delta\omega$ ごとに $-\infty$ から $\infty$ まで足し合わせているため，$\Delta\omega \to 0$ の極限では **総和 $\sum$ と $n\Delta\omega$ と $\Delta\omega$ が丸ごとセットで積分 $\int_{-\infty}^{\infty} g(\omega) \, d\omega$ に置き換わる** (同時に $g$ の内側にある積分範囲 $[-\frac{T}{2}, \frac{T}{2}]$ も $(-\infty, \infty)$ に広がる)．つまり，とびとびだった角周波数の隙間が埋まり，連続的な変数 $\omega$ の積分になる．

$$
f(t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} g(\omega) \, d\omega
$$

こうして $g(\omega)$ を元の形に戻すと，

$$
f(t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} \left( \int_{-\infty}^{\infty} f(\tau)e^{-i\omega\tau} \, d\tau \right) e^{i\omega t} \, d\omega \tag{3}
$$

が得られる．カッコの中の積分は角周波数 $\omega$ の関数になっているので，これを $F(\omega)$ とおくと (積分変数はダミーなので $\tau$ を $t$ に戻してよい)，数式 (3) は次の2つの式に分けられる．

$$
F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-i\omega t} \, dt \tag{4}
$$

$$
f(t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} F(\omega)e^{i\omega t} \, d\omega \tag{5}
$$

数式 (4) が **フーリエ変換** (時間領域 $f(t)$ → 周波数領域 $F(\omega)$ への分解)，数式 (5) が **逆フーリエ変換** (周波数領域 $F(\omega)$ → 時間領域 $f(t)$ への合成) である．

## 3. フーリエ変換の式が意味すること
複素フーリエ級数の周期性の仮定を排除 ($T \to \infty$) したことで，フーリエ変換の式が導かれた (数式 (4))．角周波数 $\omega$ が連続変数に変わったことに注意．しかし，数式 (4) は結局のところ何を計算している式なのだろうか？

数式 (4) をもう一度じっくり見てみよう．

$$
F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-i\omega t} \, dt = \int_{-\infty}^{\infty} f(t)\overline{e^{i\omega t}} \, dt
$$

今までたくさん見てきた形そのままになっている．複素フーリエ級数展開の言葉に翻訳すると，これは **「合成波 $f(t)$ と，取り出したい角周波数 $\omega$ の波 $e^{i\omega t}$ の内積をとっている」** ということに他ならない．

ここで「フーリエ級数のときは $-\frac{T}{2}$ から $\frac{T}{2}$ までしか積分していなかったのに，なぜ今回は $-\infty$ から $\infty$ なのか？」と思うかもしれない．実は，関数空間の内積は「一定区間限定」ではなく，**今考えている対象区間全体での積の積分**である．

* **複素フーリエ級数：** 対象区間 $[-\frac{T}{2}, \frac{T}{2}]$ の波を復元するために，その区間で直交する周期 $T$ の波 ($e^{in\omega_0 t}$) だけを集めて内積をとっていた．その結果，視野を外側へ広げると同じ波形が周期 $T$ で複製された形になっていた．
* **フーリエ変換：** 復元する対象区間そのものを全区間 $(-\infty, \infty)$ に広げた ($T \to \infty$) ことで，外側のコピーを無限遠へ追い出し，非周期な波 $f(t)$ 全体に対して内積をとっている．

つまり，フーリエ変換 $F(\omega)$ がやっていることは，級数展開で係数 $c_n$ を求めたときとまったく同じであり，**連続的な角周波数 $\omega$ それぞれについて「$f(t)$ の中に $e^{i\omega t}$ の成分がどれくらい含まれているか (重み)」を内積で取り出している** のである．