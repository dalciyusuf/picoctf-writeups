<p align="center"><img src="../gorseller/glory-of-the-garden.svg" alt="Glory of the Garden" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Glory of the Garden](https://learn.cylabacademy.org/library/44)

> [!NOTE]
> Soru bir bahçe resmi veriyor: `garden.jpg`. Dosyanın göründüğünden fazlasını barındırdığını söylüyor ve bayrağı bulmanı istiyor.

## 🔴 Adım 1: Dosyada kelimeyi ara

Resmi indir ve içinde `academy` kelimesini ara:

```bash
cd ~/Downloads
grep academy garden.jpg
```

Şu cevap gelir:

```text
grep: garden.jpg: binary file matches
```

Bu bir hata değil, iyi haber: aradığın kelime dosyada var. Ama dosya ikili (binary), yani düz metin değil. Bu yüzden `grep` satırın kendisini basmıyor.

`cat garden.jpg | grep academy` de aynı sonucu verir. `cat` veriyi değiştirmeden `grep`'e aktarır, dosya yine ikili kalır.

## 🟢 Adım 2: Dosyayı metin say

`grep`'e dosyayı metin gibi okumasını söylemek gerekiyor. Bunun seçeneği `-a`. Seçeneklerin listesine `grep --help` ile bakınca bulunur.

```bash
grep -a academy garden.jpg
```

Bu sefer uzun bir anlamsız karakter yığını gelir. Korkma: `grep` kelimenin geçtiği satırın tamamını basıyor, resmin verisi de o satırın içinde. Aradığın yazı en sonda.

## 🚩 Adım 3: Bayrak

Çıktının en sonunda `Here is a flag:` yazısı ve yanında bayrak var:

`academy{...}`

## 💡 Başka yol

`strings` dosyanın içindeki okunabilir yazıları ayıklar, `grep` de onların içinden arar:

```bash
strings garden.jpg | grep academy
```

Yığını hiç görmek istemiyorsan:

```bash
grep -a -o "academy.*" garden.jpg
```

`-o` satırın tamamını değil yalnız eşleşen kısmı basar. `.*` ise `academy`'den sonra ne varsa onu da al demek.
