<p align="center"><img src="../gorseller/2warm.svg" alt="2warm" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [2warm](https://learn.cylabacademy.org/library/86)

> [!NOTE]
> Soru, onluk (base 10) bir sayının ikilik (base 2) karşılığını istiyordu.

## 🟢 Adım 1: Kafadan çevirmek

Bunu araç kullanmadan yaptım. İkinin kuvvetlerini büyükten küçüğe dizdim, toplamı sayıyı veren kuvvetlerin altına 1, kalanlara 0 koydum. Aynı yöntem 13 sayısında şöyle görünüyor:

| 8 | 4 | 2 | 1 |
| :---: | :---: | :---: | :---: |
| 1 | 1 | 0 | 1 |

8 + 4 + 1 = 13, soldan sağa okuyunca `1101`.

> [!WARNING]
> Aradaki sıfırları atlamamak lazım, ben basamakları sayarken bir ara karıştırdım.

## 🚩 Adım 2: Bayrak

Çıkan sayıyı bayrak biçimine koydum: `picoCTF{...}`

## 💡 Başka yol

CyberChef'te **From Base** (Radix `10`) ve **To Base** (Radix `2`). Terminalde de:

```bash
echo "obase=2; <sayı>" | bc
```
