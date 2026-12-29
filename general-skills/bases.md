<p align="center"><img src="../gorseller/bases.svg" alt="Bases" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Bases](https://learn.cylabacademy.org/library/67)

> [!NOTE]
> Soru anlamsız görünen bir metin veriyor, ne anlama geldiğini soruyordu. Tek söylediği "base"lerle ilgili olduğuydu.

## 🟡 Adım 1: Kodlamayı tanı

Metinde büyük harf, küçük harf ve rakam karışık. Bu Base64'e benziyor. Bazen sonunda `=` de olur.

## 🟢 Adım 2: CyberChef'e yapıştır

[CyberChef](https://gchq.github.io/CyberChef/)'i aç, metni **Input** kutusuna yapıştır.

## 🟢 Adım 3: Çöz

Recipe alanına **From Base64** ekle. Çıktıda okunur bir metin görmen lazım.

## 🚩 Adım 4: Bayrak

Çıkan metni süslü parantezin içine yaz: `picoCTF{...}`

## 🔴 Ben nerede takıldım?

İlk seferde çıktının sonunda `==` gördüm. Metni çözmek yerine bir daha kodlamışım.

```diff
- To Base64
+ From Base64
```

> [!TIP]
> Hangi kodlama olduğunu bilmiyorsan **Magic** işlemini ekle, tahmin ediyor. Terminalde: `echo "<metin>" | base64 -d`
