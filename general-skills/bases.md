<p align="center"><img src="../gorseller/bases.svg" alt="Bases" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Bases](https://learn.cylabacademy.org/library/67)

> [!NOTE]
> Soru anlamsız görünen bir metin veriyor, ne anlama geldiğini soruyordu. Tek söylediği "base"lerle ilgili olduğuydu.

## 🔴 Adım 1: İlk deneme

Base64 olabileceğini düşündüm ama CyberChef'te ilk seferde çıktının sonunda `==` gördüm. Bu, metni çözmek yerine bir daha kodladığım anlamına geliyormuş.

```diff
- To Base64
+ From Base64
```

## 🟢 Adım 2: Çözmek

[CyberChef](https://gchq.github.io/CyberChef/)'te **From Base64** ile okunur bir metin çıktı.

## 🚩 Adım 3: Bayrak

Çıkan metni bayrak biçimine koydum: `picoCTF{...}`

## 💡 Base64 nasıl tanınır?

- Büyük harf, küçük harf, rakam, `+` ve `/` karakterlerinden oluşur.
- Sonunda bir ya da iki `=` olabilir, uzunluğu genelde 4'ün katıdır.
- Emin olamazsan CyberChef'teki **Magic** işlemi hangi kodlama olduğunu tahmin ediyor.

Terminalde de çözülüyor:

```bash
echo "<metin>" | base64 -d
```
