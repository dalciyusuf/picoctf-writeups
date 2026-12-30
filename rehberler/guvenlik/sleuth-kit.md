<p align="center"><img src="../../gorseller/sleuth-kit.svg" alt="The Sleuth Kit" width="100%"></p>

[The Sleuth Kit](https://www.sleuthkit.org/), bir disk imajını **bağlamadan (mount etmeden)** incelemeye yarayan komut satırı araçlarıdır. Grafik arayüzle çalışmak istersen aynı ekibin [Autopsy](https://www.sleuthkit.org/autopsy/) programı var.

Kali'de çoğunlukla hazır gelir. Yoksa:

```bash
sudo apt install sleuthkit
```

## <img src="../../gorseller/rehber/baslik-kavramlar.svg" alt="Beş kavram" width="100%">

| Kavram | Anlamı |
| --- | --- |
| <img src="../../gorseller/rehber/disk-imaji.svg" alt="Disk imajı"> | Bir diskin birebir kopyası, tek bir dosya olarak durur. |
| <img src="../../gorseller/rehber/bolum.svg" alt="Bölüm"> | Diskin ayrılmış parçası. |
| <img src="../../gorseller/rehber/sektor.svg" alt="Sektör"> | Diskteki en küçük okuma birimi, çoğunlukla 512 bayt. |
| <img src="../../gorseller/rehber/offset.svg" alt="Offset"> | Bir bölümün imajın kaçıncı sektöründe başladığı. |
| <img src="../../gorseller/rehber/inode.svg" alt="Inode"> | Dosyanın numarası; araçlar dosyayı adıyla değil bununla açar (her dosya sisteminde adı farklıdır, Sleuth Kit hepsine inode der). |

## <img src="../../gorseller/rehber/baslik-araclar.svg" alt="Araçlar" width="100%">

| Araç | Ne yapar |
| --- | --- |
| <img src="../../gorseller/rehber/mmls.svg" alt="mmls"> | Bölümleri gösterir |
| <img src="../../gorseller/rehber/fls.svg" alt="fls"> | Dosya ve klasörleri listeler |
| <img src="../../gorseller/rehber/icat.svg" alt="icat"> | Numarası verilen dosyayı okur |
| <img src="../../gorseller/rehber/srch_strings.svg" alt="srch_strings"> | İmajdaki okunabilir yazıları çıkarır |
| <img src="../../gorseller/rehber/fsstat.svg" alt="fsstat"> | Dosya sisteminin bilgilerini gösterir |
| <img src="../../gorseller/rehber/istat.svg" alt="istat"> | Tek bir numaranın ayrıntılarını (boyut, tarihler) gösterir |

## <img src="../../gorseller/rehber/baslik-kalip.svg" alt="Komut kalıbı" width="100%">

```text
araç   seçenekler        imaj       numara
icat   -o <başlangıç>    disk.img   <numara>
```

Üç soru gibi düşün: **nasıl** okuyayım, **hangi diske** bakayım, **neyi** istiyorum.

## <img src="../../gorseller/rehber/baslik-adimlar.svg" alt="Adım adım" width="100%">

```mermaid
flowchart LR
    A[disk.img] --> B[mmls<br>bölüm nerede] --> C[fls<br>dosyanın numarası] --> D[icat<br>dosyayı oku]
    classDef imaj fill:#8A0D22,stroke:#8A0D22,color:#ffffff
    classDef mmls fill:#6D4AFF,stroke:#6D4AFF,color:#ffffff
    classDef fls fill:#1D6FE0,stroke:#1D6FE0,color:#ffffff
    classDef icat fill:#0F7B63,stroke:#0F7B63,color:#ffffff
    class A imaj
    class B mmls
    class C fls
    class D icat
```

### 1. İmajı aç

İmaj `.gz` ile sıkıştırılmışsa önce aç:

```bash
gzip -d disk.img.gz
```

### 2. <img src="../../gorseller/rehber/mmls.svg" alt="mmls"> Bölümü bul

Bölümleri listele ve istediğin bölümün `Start` değerini not al:

```bash
mmls disk.img
```

### 3. <img src="../../gorseller/rehber/fls.svg" alt="fls"> Dosyayı bul

Dosyayı adıyla ara (`-r` alt klasörlere de iner):

```bash
fls -r -o <başlangıç> disk.img | grep rapor.txt
```

### 4. <img src="../../gorseller/rehber/icat.svg" alt="icat"> Dosyayı oku

Bulduğun numarayla oku. İstersen `>` ile dışarı kaydet:

```bash
icat -o <başlangıç> disk.img <numara>
icat -o <başlangıç> disk.img <numara> > rapor.txt
```

<img src="../../gorseller/rehber/srch_strings.svg" alt="srch_strings"> Dosya adı bilmiyorsan, imajın tamamında bir kelime arayabilirsin:

```bash
srch_strings disk.img | grep kelime
```

## <img src="../../gorseller/rehber/baslik-cikti.svg" alt="fls çıktısını okumak" width="100%">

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
| `l/l` | Link (kısayol) |
| `12` | Inode numarası |
| `+` | Bir klasör içeride (`++` iki klasör içeride) |
| `*` | Silinmiş girdi |
| `$OrphanFiles` | Silinmiş, adı artık bir klasöre bağlı olmayan dosyalar. Gerçek bir klasör değil, aracın gösterdiği sanal bir yer |

Bir klasörün içine bakmak için numarasını sona yaz: `fls -o <başlangıç> disk.img 11`

## <img src="../../gorseller/rehber/baslik-bolumler.svg" alt="Hangi bölüm hangisi?" width="100%">

`mmls` birden fazla bölüme aynı adı, `Linux (0x83)`, verebilir. Farkı içindeki dosya adlarından anlarsın:

```bash
fls -o <başlangıç> disk.img
```

| Bölüm | Nasıl anlarsın | Ne işe yarar |
| --- | --- | --- |
| <img src="../../gorseller/rehber/boot.svg" alt="Boot"> | `vmlinuz` (çekirdek), `initramfs` (açılıştaki geçici sistem), `extlinux.conf`, `ldlinux.sys` ya da `grub` (başlatıcı) görürsün; `home`, `root`, `etc` yoktur | Bilgisayarı açan dosyalar |
| <img src="../../gorseller/rehber/kok.svg" alt="Kök"> | `home`, `root`, `etc`, `usr`, `var` görürsün | Asıl sistem. Aradığın dosya çoğunlukla burada |
| <img src="../../gorseller/rehber/swap.svg" alt="Swap"> | `mmls` onu `Linux Swap / Solaris x86 (0x82)` diye gösterir; dosya sistemi olmadığı için `fls` okuyamaz | RAM dolunca kullanılan alan. İçinde yazı `srch_strings` ile aranabilir |

## <img src="../../gorseller/rehber/baslik-hatalar.svg" alt="Sık hatalar" width="100%">

> [!WARNING]
> **`Cannot determine file system type`:** `-o` eksik ya da yanlış. `mmls` ile `Start` değerine tekrar bak.

**İmaja `cd` ile girmeye çalışmak:** imaj klasör değil, dosyadır. İçini `fls` ile gezersin.

**`.gz` dosyasında arama yapmak:** sıkıştırılmış dosyada yazılar görünmez, önce aç.

> [!TIP]
> **`binary file matches`:** `grep` kelimeyi buldu ama dosya ikili olduğu için satırı basmadı. `grep -a` kullan ya da `srch_strings` çıktısında ara.
