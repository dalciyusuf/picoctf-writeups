<p align="center"><img src="../gorseller/mod-26.svg" alt="Mod 26" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/cryptography.svg" alt="Cryptography"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Mod 26](https://learn.cylabacademy.org/library/144)

> [!NOTE]
> Soru, ROT13'ü bilip bilmediğimi soruyor ve içinde şifreli bir metin olan `values.txt` dosyasını veriyordu.

## 🟡 Adım 1: Dosyayı aç

`values.txt` dosyasını aç, içindeki şifreli metni kopyala.

## 🟢 Adım 2: CyberChef'e yapıştır

[CyberChef](https://gchq.github.io/CyberChef/)'i aç, metni **Input** kutusuna yapıştır.

## 🟢 Adım 3: ROT13 ekle

Soldaki aramaya `ROT13` yaz, işlemi **Recipe** alanına sürükle.

## 🚩 Adım 4: Bayrak

**Output** kutusunda okunuyor: `picoCTF{...}`

## 💡 ROT13 ne?

Her harfi alfabede 13 harf kaydırır. Alfabe 26 harf olduğu için aynı işlem metni geri de çözer, sorunun adı da buradan geliyor. Terminalde:

```bash
cat values.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```
