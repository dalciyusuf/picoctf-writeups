<p align="center"><img src="../gorseller/disk-disk-sleuth.svg" alt="Disk, disk, sleuth!" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Disk, disk, sleuth!](https://learn.cylabacademy.org/library/113)

> [!NOTE]
> Soru bir disk imajı veriyor: `dds1-alpine.flag.img.gz`. `srch_strings` aracını ve terminal bilgini kullanarak imajın içindeki bayrağı bulmanı istiyor.

## 🔴 Adım 1: İmajı aç

Dosya sıkıştırılmış olarak iner. Önce aç:

```bash
cd ~/Downloads
gzip -d dds1-alpine.flag.img.gz
```

Elinde `dds1-alpine.flag.img` kalır. Bu bir disk imajı, yani bir diskin birebir kopyası. İkili (binary) bir dosya olduğu için düz metin gibi okunmaz.

Tek başına `cat` ile ekrana basma, terminali bozabilir. Bozulursa `reset` yazıp Enter'a bas.

## 🟢 Adım 2: Okunabilir yazıları ayıkla ve ara

`srch_strings`, The Sleuth Kit'in `strings` aracıdır: ikili dosyanın içindeki okunabilir yazıları çıkarır. Çıktı çok uzun olur, o yüzden `|` ile `grep`'e verip yalnız `academy` geçen satırı süz:

```bash
srch_strings dds1-alpine.flag.img | grep academy
```

## 🚩 Adım 3: Bayrak

Tek satır gelir, bayrak `SAY` kelimesinin yanında:

```text
SAY academy{...}
```

## 💡 Başka yol

Aynı aramayı `strings` ile de yapabilirsin:

```bash
strings dds1-alpine.flag.img | grep academy
```

Yalnız `grep` de yeter. Ama dikkat, şu komut satırı göstermez:

```bash
cat dds1-alpine.flag.img | grep academy
```

```text
grep: (standard input): binary file matches
```

Kelime dosyada var, fakat dosya ikili olduğu için `grep` satırı basmıyor. `-a` seçeneği dosyayı metin say demek; bununla aynı satır gelir:

```bash
grep -a academy dds1-alpine.flag.img
```
