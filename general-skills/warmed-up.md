<p align="center"><img src="../gorseller/warmed-up.svg" alt="Warmed Up" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Warmed Up](https://learn.cylabacademy.org/library/58)

> [!NOTE]
> Soru, onaltılık (base 16) bir sayının onluk (base 10) karşılığını istiyordu.

## 🟡 Adım 1: Sayıyı al

Sorudaki sayıyı [CyberChef](https://gchq.github.io/CyberChef/)'te **Input** kutusuna yapıştır, başındaki `0x`'i sil.

## 🟢 Adım 2: Çevir

Recipe alanına sırayla ekle:

1. **From Base**, Radix `16`
2. **To Base**, Radix `10`

## 🚩 Adım 3: Bayrak

**Output**'taki sayıyı süslü parantezin içine yaz: `picoCTF{...}`

## 🔴 Ben nerede takıldım?

`0x`'i silmediğim için hata aldım. `0x` sayının parçası değil, sadece "bu sayı onaltılık" demek.

```diff
- 0x<sayı>
+ <sayı>
```

> [!TIP]
> Terminalde tek satır, burada `0x` kalıyor: `echo $((0x<sayı>))`
