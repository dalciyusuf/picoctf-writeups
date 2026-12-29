<p align="center"><img src="../gorseller/warmed-up.svg" alt="Warmed Up" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Warmed Up](https://learn.cylabacademy.org/library/58)

> [!NOTE]
> Soru, onaltılık (base 16) bir sayının onluk (base 10) karşılığını istiyordu.

## 🔴 Adım 1: İlk deneme

CyberChef'te **From Base** ve **To Base** işlemlerini ekledim ama çıktıda hata aldım. Sayıyı başındaki `0x` ile birlikte yapıştırmışım. `0x` sayının parçası değil, sadece "bu sayı onaltılık" demek.

```diff
- 0x<sayı>
+ <sayı>
```

## 🟢 Adım 2: Çevirmek

[CyberChef](https://gchq.github.io/CyberChef/) ayarları şöyle:

- **From Base:** Radix `16`
- **To Base:** Radix `10`

`0x`'i silince sonuç çıktı.

## 🚩 Adım 3: Bayrak

Çıkan sayıyı bayrak biçimine koydum: `picoCTF{...}`

## 💡 Başka yol

Terminalde tek satır, burada `0x` kalıyor:

```bash
echo $((0x<sayı>))
```
