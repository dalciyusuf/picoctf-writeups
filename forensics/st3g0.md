<p align="center"><img src="../gorseller/st3g0.svg" alt="St3g0" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [St3g0](https://learn.cylabacademy.org/library/305)

> [!NOTE]
> Soru bir PNG resmi veriyor: `academy.flag.png`. Resmi indirip bayrağı bulmanı istiyor. Resim normal açılıyor, üstünde bayrak yok.

## 🔴 Adım 1: Bilinen yerlere bak

Önce üç kolay kontrol:

```bash
cd ~/Downloads
file academy.flag.png
exiftool academy.flag.png
strings academy.flag.png | grep academy
```

`file` bunun gerçekten PNG olduğunu söyler. Diğer ikisinden bayrak çıkmaz.

Sorunun adı ipucu: "stego", yani steganografi. Bilgiyi sıradan görünen bir dosyanın içine saklamak demek.

## 🟢 Adım 2: Gizli bitleri tara

Resimdeki her pikselin rengi sayılarla tutulur. Bu sayıların son biti (LSB) değişince renk o kadar az oynar ki göz fark etmez. O bitler yan yana dizilince ortaya yazı çıkabilir.

`zsteg` bu yerleri senin yerine tek tek dener. Kurulu değilse:

```bash
sudo gem install zsteg
```

`gem`, Ruby'nin paket yöneticisi. `sudo` olmadan kurarsan komut bulunamayabilir.

Sonra resmi ver:

```bash
zsteg academy.flag.png
```

## 🚩 Adım 3: Bayrak

Çıktıda birkaç satır gelir, çoğu anlamsızdır. `text:` yazan okunur satırda bayrak var:

`academy{...}`

`zsteg` yalnız PNG ve BMP resimlerinde çalışır.
