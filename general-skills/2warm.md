<p align="center"><img src="../gorseller/2warm.svg" alt="2warm" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [2warm](https://learn.cylabacademy.org/library/86)

> [!NOTE]
> Soru, onluk (base 10) bir sayının ikilik (base 2) karşılığını istiyordu.

Araç kullanmadan, kafadan yapılıyor. Cevap ortaya çıkmasın diye adımları 13 sayısıyla gösteriyorum.

## 🟡 Adım 1: İkinin kuvvetlerini diz

Büyükten küçüğe, sayını geçmeyecek kadar: 8, 4, 2, 1. Senin sayın daha büyük, soluna 16 ve 32 de gelir.

## 🟢 Adım 2: Toplamı bul

Hangilerinin toplamı sayıyı veriyor? 8 + 4 + 1 = 13.

## 🟢 Adım 3: 1 ve 0 koy

Toplama girenlere 1, girmeyenlere 0:

| 8 | 4 | 2 | 1 |
| :---: | :---: | :---: | :---: |
| 1 | 1 | 0 | 1 |

Soldan sağa oku: `1101`. Aradaki sıfırları atlama, ben basamakları sayarken bir ara karıştırdım.

## 🚩 Adım 4: Bayrak

Kendi sayını süslü parantezin içine yaz: `picoCTF{...}`

> [!TIP]
> Kontrol için CyberChef: **From Base** `10`, **To Base** `2`. Terminalde: `echo "obase=2; <sayı>" | bc`
