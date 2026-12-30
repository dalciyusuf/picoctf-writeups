<p align="center"><img src="../gorseller/sleuth-kit.svg" alt="The Sleuth Kit" width="100%"></p>

[The Sleuth Kit](https://www.sleuthkit.org/), bir disk imajını **bağlamadan (mount etmeden)** incelemeye yarayan komut satırı araçlarıdır. Grafik arayüzle çalışmak istersen aynı ekibin [Autopsy](https://www.sleuthkit.org/autopsy/) programı var.

Kali'de çoğunlukla hazır gelir. Yoksa:

```bash
sudo apt install sleuthkit
```

## Beş kavram

**Disk imajı:** bir diskin birebir kopyası, tek bir dosya olarak durur.

**Bölüm:** diskin ayrılmış parçası.

**Sektör:** diskteki en küçük okuma birimi, çoğunlukla 512 bayt.

**Offset:** bir bölümün imajın kaçıncı sektöründe başladığı.

**Inode:** dosyanın numarası; araçlar dosyayı adıyla değil bununla açar (her dosya sisteminde adı farklıdır, Sleuth Kit hepsine inode der).

## Araçlar

| Araç | Ne yapar |
| --- | --- |
| `mmls` | Bölümleri gösterir |
| `fls` | Dosya ve klasörleri listeler |
| `icat` | Numarası verilen dosyayı okur |
| `srch_strings` | İmajdaki okunabilir yazıları çıkarır |
| `fsstat` | Dosya sisteminin bilgilerini gösterir |
| `istat` | Tek bir numaranın ayrıntılarını (boyut, tarihler) gösterir |

## Komut kalıbı

```text
araç   seçenekler        imaj       numara
icat   -o <başlangıç>    disk.img   <numara>
```

Üç soru gibi düşün: **nasıl** okuyayım, **hangi diske** bakayım, **neyi** istiyorum.

## Adım adım

```mermaid
flowchart LR
    A[disk.img] --> B[mmls<br>bölüm nerede] --> C[fls<br>dosyanın numarası] --> D[icat<br>dosyayı oku]
```

İmaj `.gz` ile sıkıştırılmışsa önce aç:

```bash
gzip -d disk.img.gz
```

Bölümleri listele ve istediğin bölümün `Start` değerini not al:

```bash
mmls disk.img
```

Dosyayı adıyla ara (`-r` alt klasörlere de iner):

```bash
fls -r -o <başlangıç> disk.img | grep rapor.txt
```

Bulduğun numarayla oku. İstersen `>` ile dışarı kaydet:

```bash
icat -o <başlangıç> disk.img <numara>
icat -o <başlangıç> disk.img <numara> > rapor.txt
```

Dosya adı bilmiyorsan, imajın tamamında bir kelime arayabilirsin:

```bash
srch_strings disk.img | grep kelime
```

## `fls` çıktısını okumak

```text
d/d 11:      belgeler
+ r/r 12:    rapor.txt
+ r/r * 13:  eski.txt
V/V 25:      $OrphanFiles
```

| Gördüğün | Anlamı |
| --- | --- |
| `d/d` | Klasör |
| `r/r` | Normal dosya |
| `12` | Inode numarası |
| `+` | Bir klasör içeride (`++` iki klasör içeride) |
| `*` | Silinmiş girdi |
| `$OrphanFiles` | Silinmiş, adı artık bir klasöre bağlı olmayan dosyalar. Gerçek bir klasör değil, aracın gösterdiği sanal bir yer |

Bir klasörün içine bakmak için numarasını sona yaz: `fls -o <başlangıç> disk.img 11`

## Sık hatalar

**`Cannot determine file system type`:** `-o` eksik ya da yanlış. `mmls` ile `Start` değerine tekrar bak.

**İmaja `cd` ile girmeye çalışmak:** imaj klasör değil, dosyadır. İçini `fls` ile gezersin.

**`.gz` dosyasında arama yapmak:** sıkıştırılmış dosyada yazılar görünmez, önce aç.

**`binary file matches`:** `grep` kelimeyi buldu ama dosya ikili olduğu için satırı basmadı. `grep -a` kullan ya da `srch_strings` çıktısında ara.
