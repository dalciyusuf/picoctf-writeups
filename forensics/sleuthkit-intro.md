<p align="center"><img src="../gorseller/sleuthkit-intro.svg" alt="Sleuthkit Intro" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Sleuthkit Intro](https://learn.cylabacademy.org/library/301)

> [!NOTE]
> Soru bir disk imajı veriyor: `disk.img.gz`. İmajı indirip `mmls` ile içindeki Linux bölümünün boyutunu bulmanı, sonra cevabını uzaktaki kontrol servisine yazıp bayrağı almanı istiyor.

## 🔴 Adım 1: İmajı aç

Disk imajı, bir diskin birebir kopyasıdır. Sonu `.gz` olduğu için sıkıştırılmış; `gzip` ile açılır:

```bash
cd ~/Downloads
gzip -d disk.img.gz
```

Elinde `disk.img` kalır. `gunzip disk.img.gz` de aynı işi yapar.

## 🟡 Adım 2: Bölüm tablosuna bak

Bir disk bölümlere ayrılır ve nerede hangi bölümün olduğu bir tabloda yazar. The Sleuth Kit içindeki `mmls` bu tabloyu gösterir:

```bash
mmls disk.img
```

Tablo şöyle gelir:

```text
Slot      Start        End          Length       Description
000:  Meta      0000000000   0000000000   0000000001   Primary Table (#0)
001:  -------   0000000000   0000002047   0000002048   Unallocated
002:  000:000   0000002048   0000204799   0000202752   Linux (0x83)
```

`Start` bölümün başladığı yer, `End` bittiği yer, `Length` ise boyutu. Üçü de sektör cinsinden. Soru boyutu istiyor, yani sana lazım olan `Description` sütununda `Linux` yazan satırın `Length` değeri.

## 🟢 Adım 3: Cevabı kontrol servisine yaz

Soru sayfasındaki `nc` komutuyla servise bağlan. Port her açılışta değişebilir, `<port>` yerine sana verileni yaz:

```bash
nc xebec.cylabacademy.net <port>
```

Servis şunu sorar:

```text
What is the size of the Linux partition in the given disk image?
Length in sectors:
```

Linux satırından okuduğun `Length` değerini yaz ve Enter'a bas. Baştaki sıfırlarla yazsan da kabul ediyor.

## 🚩 Adım 4: Bayrak

Cevap doğruysa `Great work!` yazar, altında da bayrak gelir:

`academy{...}`
