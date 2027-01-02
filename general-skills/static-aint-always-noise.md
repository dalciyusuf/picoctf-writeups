<p align="center"><img src="../gorseller/static-aint-always-noise.svg" alt="Static ain't always noise" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Static ain't always noise](https://learn.cylabacademy.org/library/163)

> [!NOTE]
> Soru iki dosya veriyor: `static` adında bir program ve `ltdis.sh` adında bir script. Script, programı incelemeye yarıyor.

## 🔴 Adım 1: Script'i çalıştır

```bash
cd ~/Downloads
bash ltdis.sh
```

Hata geliyor, ama ne yapacağını da söylüyor:

```text
Usage: ltdis.sh <program-file>
```

Yani script, inceleyeceği programın adını da istiyor. `< >` işaretleri yazılmaz, orayı sen doldurursun.

## 🟢 Adım 2: Programın adını ver

```bash
bash ltdis.sh static
```

Script iki dosya üretiyor:

| Dosya | İçinde ne var |
| --- | --- |
| `static.ltdis.x86_64.txt` | Programın komutları (assembly) |
| `static.ltdis.strings.txt` | Programın içindeki okunabilir yazılar |

## 🟢 Adım 3: Yazılara bak

Bayrak bir yazı olduğu için ikinci dosya lazım:

```bash
cat static.ltdis.strings.txt
```

## 🚩 Adım 4: Bayrak

Listenin içinde: `academy{...}`

> [!TIP]
> `.sh` dosyası, komutların alt alta yazıldığı düz bir metindir. Çalıştırmadan önce `cat` ile içine bak.

## 💡 Başka yol

Script'e gerek kalmadan, programın yazılarını kendin çıkarıp süzebilirsin:

```bash
strings static | grep academy
```

`strings` komutunun ayrıntısı [strings it](strings-it.md) yazısında.
