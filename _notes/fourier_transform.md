---
title: フーリエ変換
summary: 工学系向けのフーリエ変換
updated: 2026-12-31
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

次に，$\omega_0$ は数式 (1) に並ぶ隣り合う角周波数どうしの「間隔 (刻み幅)」なので，この間隔を $\Delta\omega = \omega_0$ とおく．すると $\Delta\omega = \frac{2\pi}{T}$ より $\frac{1}{T} = \frac{\Delta\omega}{2\pi}$ となるため，式の中の $\frac{1}{T}$ と $\omega_0$ をすべて $\Delta\omega$ の式で書き換えられる．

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

今までたくさん見てきた形そのままになっている．関数空間の内積は「対象区間全体での積の積分」だったことを思い出せば，対象区間が $[-\frac{T}{2}, \frac{T}{2}]$ から全区間 $(-\infty, \infty)$ に広がっただけで，やっていることは複素フーリエ級数展開で係数 $c_n$ を求めたときとまったく同じである．<br>
つまり，フーリエ変換 $F(\omega)$ は **連続的な角周波数 $\omega$ それぞれについて，$f(t)$ と $e^{i\omega t}$ の内積をとり，「$f(t)$ の中に $e^{i\omega t}$ の成分がどれくらい含まれているか (重み)」を取り出している** のだ．

## 4. 連続の角周波数 $\omega$ でも直交するのか
複素フーリエ級数展開では，$e^{in\omega_0 t}$ と $e^{im\omega_0 t}$ ($n \neq m$) の内積が $0$ になる (直交する) ことを利用して，欲しい係数 $c_n$ だけを取り出していた．では，角周波数 $\omega$ が連続変数になったフーリエ変換でも，異なる角周波数どうしは直交しているのだろうか？

実際に全区間 $(-\infty, \infty)$ で $e^{i\omega t}$ と $e^{i\omega' t}$ の内積を計算しようとすると，$\omega = \omega'$ のときは発散 ($\infty$) し，$\omega \neq \omega'$ のときは振動し続けて通常の積分では値が定まらない．そこで登場するのが **デルタ関数** $\delta(x)$ である．

デルタ関数とは，次のような性質を持つ特殊な関数 (厳密には超関数) である．

$$
\delta(x) = \begin{cases} \infty & (x = 0) \\ 0 & (x \neq 0) \end{cases}, \qquad \int_{-\infty}^{\infty} \delta(x) \, dx = 1
$$

幅が $0$ なのに面積が $1$ になるように，$x = 0$ の1点だけで無限に尖った「針」をイメージすると分かりやすい．この性質により，任意の関数 $f(x)$ を掛けて積分すると，$x = x_0$ の値だけをピンポイントで抜き出すことができる．

$$
\int_{-\infty}^{\infty} f(x)\delta(x - x_0) \, dx = f(x_0) \tag{6}
$$

数式 (6) の $f(x)$ に $e^{-ikx}$， $x_0$ に $0$ を入れてみると，

$$
\begin{aligned}
\int_{-\infty}^{\infty} e^{-ikx} \delta(x) \, dx &= e^{-ik\cdot 0}\\
&= 1
\end{aligned} \tag{7}
$$

が導かれる．数式 (7) は， **デルタ関数のフーリエ変換 (数式 (4) 参照)** であるから，逆フーリエ変換が可能であり，数式 (5) より，

$$
\begin{aligned}
\delta(x) &= \frac{1}{2\pi} \int_{-\infty}^{\infty} \left( \int_{-\infty}^{\infty} e^{-ik\tau} \delta(\tau) \, d\tau \right) e^{ikx} \, dk \\
&= \frac{1}{2\pi} \int_{-\infty}^{\infty} 1 \cdot e^{ikx} \, dk \\
&= \frac{1}{2\pi} \int_{-\infty}^{\infty} e^{ikx} \, dk
\end{aligned} \tag{8}
$$

という式が導かれ， $x = \omega - \omega'$，$k = t$ を代入すると，数式 (8) は

$$
\delta(\omega - \omega') = \frac{1}{2\pi} \int_{-\infty}^{\infty} e^{i(\omega - \omega')t} \, dt \tag{9}
$$

が得られる．

この数式 (9) を使って，角周波数 $\omega$ が連続な場合でも直交することを示すことができ，両辺に $2\pi$ を掛けて整理すると，

$$
\begin{aligned}
\int_{-\infty}^{\infty} e^{i\omega t}\overline{e^{i\omega' t}} \, dt
&= \int_{-\infty}^{\infty} e^{i\omega t} e^{-i\omega' t} \, dt \\
&= \int_{-\infty}^{\infty} e^{i(\omega - \omega')t} \, dt \\
&= 2\pi\delta(\omega - \omega')
\end{aligned} \tag{10}
$$

が得られる．デルタ関数の定義より，$\omega \neq \omega'$ のときは $0$ (直交)，$\omega = \omega'$ のときだけ $\infty$ (直交ではない) となるため，**複素フーリエ級数展開での直交性が連続の世界でもそのまま生きている** ことが分かる．<br>
つまり，3で見た通り，直交性によって他の周波数成分が打ち消され，内積をとることで欲しい成分だけが取り出せる仕組みは変わっていない．したがって，フーリエ変換 $F(\omega)$ は **連続な角周波数 $\omega$ に対する係数 (重み) に相当するもの** と解釈できる．

## 5. フーリエ変換のまとめ
フーリエ級数における必須条件だった **周期性の仮定** を排除 ($T \to \infty$) し，非周期の合成波をそのまま扱えるようにしたのがフーリエ変換である．<br>
対象区間が全区間 $(-\infty, \infty)$ に広がったことで，角周波数 $\omega$ は離散値から連続値になり，合成の式も $\sum$ から $\int$ へと変わった．しかし，$e^{i\omega t}$ が自分自身以外の波と直交する性質は連続の世界でも生き続けているため，**「内積をとって欲しい角周波数 $\omega$ の成分 (重み) を取り出す」という本質はフーリエ級数展開からまったく変わっていない**．

複素フーリエ級数展開との対応をまとめると次のようになる．

| | 複素フーリエ級数展開 | フーリエ変換 |
| --- | --- | --- |
| 対象区間 | 有限区間 $[-\frac{T}{2}, \frac{T}{2}]$ (外側に周期 $T$ で複製) | 全区間 $(-\infty, \infty)$ ($T \to \infty$) |
| 角周波数 | 離散値 $n\omega_0$ ($n$ は整数) | 連続値 $\omega$ |
| 波の合成 | 離散和 $\sum$ | 積分 $\int$ |
| 成分の取り出し | 対象区間での内積 ($c_n$) | 全区間での内積 ($F(\omega)$) |
| 直交性 | $m \neq n$ で $0$，$m = n$ で $T$ | $2\pi\delta(\omega - \omega')$ ($\omega \neq \omega'$ で $0$) |

最後に，フーリエ変換と逆フーリエ変換の式を再掲しておく．

$$
F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-i\omega t} \, dt \quad \text{(フーリエ変換)}
$$

$$
f(t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} F(\omega)e^{i\omega t} \, d\omega \quad \text{(逆フーリエ変換)}
$$

## 6. おまけ
### ラプラス変換とのつながり
機械制御 (制御工学) や電気回路の分野でよく登場する **ラプラス変換** は，フーリエ変換の親戚である．

フーリエ変換は積分範囲が $-\infty$ から $\infty$ まであるため，時間とともに $0$ へ減衰しない波 (たとえば $t = 0$ でスイッチを ON にしてずっと一定の値を保つステップ波や，時間とともに発散していく波など) は積分が発散してそのままでは扱えない．

そこで，対象を $t \ge 0$ の世界に限定したうえで，元の波 $f(t)$ に減衰項 $e^{-\sigma t}$ ($\sigma$ は実数) を掛けて無理やり収束させてからフーリエ変換してみる．

$$
\int_{0}^{\infty} \left\{ f(t)e^{-\sigma t} \right\} e^{-i\omega t} \, dt = \int_{0}^{\infty} f(t)e^{-(\sigma + i\omega)t} \, dt
$$

ここで $s = \sigma + i\omega$ とおくと，

$$
F(s) = \int_{0}^{\infty} f(t)e^{-st} \, dt
$$

という式になる．これが **ラプラス変換** である (制御工学や電気系では虚数単位に $j$ を使って $s = \sigma + j\omega$ と書くことが多い)．<br>
フーリエ変換が純粋な振動成分 ($i\omega$) だけを扱うのに対し，ラプラス変換は減衰・発散の度合い ($\sigma$) もまとめて複素数 $s$ に組み込んでいる．さらに微分方程式を単純な掛け算・割り算に直せるため，システムが「安定して収束するか，暴走して発散するか」を調べる制御工学で強力な道具として使われている．