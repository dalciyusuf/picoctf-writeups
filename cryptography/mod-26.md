<p align="center"><img src="../gorseller/mod-26.svg" alt="Mod 26" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/cryptography.svg" alt="Cryptography"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Mod 26](https://learn.cylabacademy.org/library/144)

> [!NOTE]
> Soru, ROT13'ü bilip bilmediğimi soruyor ve içinde şifreli bir metin olan `values.txt` dosyasını veriyordu.

## 🔵 Adım 1: ROT13 ne?

Her harfi alfabede 13 harf ileri kaydırıyorsun. Alfabe 26 harf olduğu için 13 harf daha kaydırınca başa dönüyorsun, yani şifreleyen işlem çözen işlemin aynısı. Sorunun adı da buradan geliyor.

## 🟢 Adım 2: Çözmek

[CyberChef](https://gchq.github.io/CyberChef/)'te çözdüm. Dosyadaki metni yapıştırıp **ROT13** işlemini eklemek yetti.

## 🚩 Adım 3: Bayrak

Metin düzelince bayrak okundu: `picoCTF{...}`

## 💡 Başka yol

Terminalde de aynı kaydırma yapılıyor:

```bash
cat values.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```
