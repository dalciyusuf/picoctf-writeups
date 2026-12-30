<p align="center"><img src="../gorseller/sleuthkit-apprentice.svg" alt="Sleuthkit Apprentice" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Sleuthkit Apprentice](https://learn.cylabacademy.org/library/300)

> [!NOTE]
> Soru bir disk imajı veriyor, `disk.flag.img.gz`, ve sadece bayrağı bul diyor. Dosyanın adı da yeri de verilmiyor.

## 🔴 Adım 1: İmajı aç

```bash
gzip -d disk.flag.img.gz
```

Elinde `disk.flag.img` kalır.

## 🟡 Adım 2: Bölümlere bak

```bash
mmls disk.flag.img
```

Bu sefer tabloda 5 satır var. Sırayla:

| Satır | `Start` |
| --- | --- |
| `Primary Table` | |
| `Unallocated` | |
| `Linux (0x83)` | 2048 |
| `Linux swap (0x82)` | |
| `Linux (0x83)` | 360448 |

İlk ikisinde dosya aramayacağız. `swap`, RAM dolunca kullanılan alan; dosya sistemi olmadığı için `fls` onu okuyamaz. Geriye iki `Linux` bölümü kalıyor ve ikisinin de adı aynı.

## 🟡 Adım 3: Hangi bölüm hangisi?

Adına bakarak anlaşılmıyor, o yüzden ikisinin de içindeki dosya adlarına bakıyoruz. Önce 2048:

```bash
fls -o 2048 disk.flag.img
```

Gelenler arasında şunlar var: `ldlinux.sys`, `vmlinuz-virt`, `initramfs-virt`, `extlinux.conf`, birkaç `.c32` dosyası ve bir link:

```text
l/l 18:	boot
```

Bunun boot bölümü olduğunu şuradan anlıyoruz:

- `vmlinuz` Linux'un çekirdeği.
- `initramfs` açılışta geçici olarak kullanılan küçük sistem.
- `ldlinux.sys`, `extlinux.conf` ve `.c32` dosyaları sistemi başlatan programın parçaları.
- `home`, `root`, `etc` gibi klasörler yok.

Yani burada bilgisayarı açan dosyalar duruyor. Şimdi 360448:

```bash
fls -o 360448 disk.flag.img
```

Burada `home`, `etc`, `usr`, `root` gibi klasörler çıkıyor. Asıl sistem bu, aramayı burada yapacağız.

## 🟢 Adım 4: Dosyayı ara

İlk akla gelen `academy` kelimesini aratmak:

```bash
fls -r -o 360448 disk.flag.img | grep academy
```

Hiçbir şey gelmez. Çünkü `fls` dosyaların içini değil, yalnız adlarını listeler. Ad içinde geçebilecek bir kelime arayalım:

```bash
fls -r -o 360448 disk.flag.img | grep flag
```

```text
++ r/r * 2082(realloc):	flag.txt
++ r/r 2371:	flag.uni.txt
```

İki sonuç var:

- `flag.txt` satırındaki `*`, dosyanın silinmiş olduğunu gösterir. `(realloc)` ise 2082 numarasının sonradan başka bir dosyaya verildiğini söyler. Yani 2082'yi okursan eski `flag.txt` değil, başka bir içerik gelir.
- `flag.uni.txt` sağlam. Bize lazım olan numara `2371`.

Addaki `uni` büyük ihtimalle Unicode (UTF-16) demek. Öyleyse harflerin arasında boş baytlar olur ve imajda yapılan düz bir yazı araması bunu büyük ihtimalle bulamaz.

## 🟢 Adım 5: Dosyayı oku

```bash
icat -o 360448 disk.flag.img 2371
```

## 🚩 Adım 6: Bayrak

Komut bayrağı ekrana basar:

`academy{...}`

Araçların hepsini bir arada görmek istersen: [The Sleuth Kit rehberi](../rehberler/guvenlik/sleuth-kit.md)
