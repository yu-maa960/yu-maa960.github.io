---
title: フーリエ変換のメモ
summary: 厳密さはいったん置いて、自分の言葉で整理したやつ
updated: 2026-12-24
---

※厳密な証明や収束条件は省いた、工学寄りの理解メモ。

## ざっくり何をしてるか

$$X(\omega) = \int_{-\infty}^{\infty} x(t) e^{-j\omega t} \, dt$$

文中の数式も $$x_1 + x_2$$ のように書けば、アンダースコアで崩れない。

## コード表示テスト

```cpp
#include <complex>

int main() {
    std::complex<double> z(1.0, 0.0);
    return 0;
}
```
