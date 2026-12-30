<p align="center"><img src="../gorseller/disk-disk-sleuth-2.svg" alt="Disk, disk, sleuth! II" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Disk, disk, sleuth! II](https://learn.cylabacademy.org/library/137)

> [!NOTE]
> Soru bir disk imajı veriyor: `dds2-alpine.flag.img.gz`. Bayrağın olduğu dosyanın adı belli, `down-at-the-bottom.txt`, ama yeri belli değil. İstenen, o dosyayı imajın içinden bulup okumak.

## 🔴 Adım 1: İmajı aç

```bash
gzip -d dds2-alpine.flag.img.gz
```

Elinde `dds2-alpine.flag.img` kalır. Bu tek bir dosya, `cd` ile içine girilmez. İçini The Sleuth Kit araçlarıyla okuyacağız.

## 🟡 Adım 2: Bölümün yerini bul

```bash
mmls dds2-alpine.flag.img
```

`Linux` yazan satırın `Start` değeri 2048. Yani dosya sistemi 2048. sektörde başlıyor. Sonraki komutlarda bunu `-o 2048` diye vereceğiz.

## 🟡 Adım 3: Dosyalara bak

`fls` imajın içindeki dosyaları listeler:

```bash
fls -o 2048 dds2-alpine.flag.img
```

```text
d/d 26417:      home
r/r 12: .dockerenv
d/d 20321:      bin
d/d 18290:      root
...
```

Bu yalnız en üst klasör, aradığımız dosya burada yok. `d/d` klasör, `r/r` dosya, ortadaki sayı da inode, yani dosyanın numarası.

## 🟢 Adım 4: Dosyayı her yerde ara

`-r` alt klasörlere de iner. Çıktı uzun olduğu için `grep` ile dosyanın adını süz:

```bash
fls -r -o 2048 dds2-alpine.flag.img | grep down-at-the-bottom
```

```text
+ r/r 18291:    down-at-the-bottom.txt
```

Baştaki `+` dosyanın bir klasörün içinde olduğunu gösterir. Bize lazım olan numara: `18291`.

## 🟢 Adım 5: Dosyayı oku

`icat` numarası verilen dosyanın içini ekrana basar:

```bash
icat -o 2048 dds2-alpine.flag.img 18291
```

## 🚩 Adım 6: Bayrak

Dosyada bayrak düz yazı olarak durmuyor. Harfleri yuvarlakların içine tek tek çizilmiş (ASCII çizim). Soldan sağa okuyup birleştirince bayrak çıkar:

`academy{...}`

Harfler bitişik olmadığı için `grep academy` burada hiçbir şey bulmaz.
