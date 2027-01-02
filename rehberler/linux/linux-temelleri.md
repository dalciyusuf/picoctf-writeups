<p align="center"><img src="../../gorseller/linux-temelleri.svg" alt="Linux&#x27;ta ilk adımlar" width="100%"></p>

Terminalde ilk günlerde zorlayan şeyler azdır: program çalıştırmak, yardım okumak, başka bir makineye bağlanmak ve arşiv açmak.

## <img src="../../gorseller/rehber/baslik-calistirmak.svg" alt="Program çalıştırmak" width="100%">

`ls` yazınca çalışır, çünkü terminal o komutun yerini bilir. Bulunduğun klasördeki bir programı ise başına `./` koyarak, yani "buradaki" diyerek çağırırsın.

İndirilen dosyanın çoğu zaman çalıştırma izni yoktur ve `Permission denied` alırsın. `chmod +x` bu izni ekler:

```bash
chmod +x program
./program
```

Python betiğini `python3 betik.py` diye çalıştırırsan izin gerekmez, çünkü çalışan program `python3`'tür.

> [!WARNING]
> Kaynağını bilmediğin bir dosyayı çalıştırma.

## <img src="../../gorseller/rehber/baslik-script.svg" alt="Script çalıştırmak" width="100%">

Script, komutların alt alta yazıldığı düz metin dosyasıdır; sonu çoğunlukla `.sh` olur. Çalıştırınca komutlar yukarıdan aşağı sırayla işler:

```bash
bash yedekle.sh belgeler
```

Dosya adından sonra yazdığın şeye **argüman** denir, script onu içeride `$1` adıyla görür. Eksik bırakırsan çoğu script kalıbını yazar: `Usage: yedekle.sh <klasor>`.

| Yazılış | `chmod +x` gerekir mi? |
| --- | --- |
| `bash yedekle.sh` | Hayır |
| `./yedekle.sh` | Evet |

Düz metin olduğu için çalıştırmadan önce `cat yedekle.sh` ile ne yaptığını oku.

## <img src="../../gorseller/rehber/baslik-yardim.svg" alt="Seçenekler ve yardım" width="100%">

Linux'ta seçenekler `/` ile değil `-` ile yazılır. Kısa seçenek tek tire (`-h`), uzun seçenek çift tire (`--help`) alır. Her program ikisini de tanımayabilir.

```bash
grep --help
```

Yardımın başındaki `Usage` (kullanım) satırı komutun kalıbını verir:

```text
Usage: cevir (-e | -d) [dosya]
```

| Gösterim | Genel anlamı |
| --- | --- |
| `( a \| b )` | Birini seçmelisin |
| `[ ... ]` | İsteğe bağlı |
| `<ad>` ya da büyük harfli `AD` | Yerine kendi değerini yaz |

Bu bir gelenektir, her program birebir uymaz.

Daha uzun açıklama için kılavuz sayfasını aç: `man grep`. Çıkmak için `q`.

## <img src="../../gorseller/rehber/baslik-baglanmak.svg" alt="Uzak sunucuya bağlanmak" width="100%">

| | <img src="../../gorseller/rehber/ssh.svg" alt="ssh"> | <img src="../../gorseller/rehber/nc.svg" alt="nc"> |
| --- | --- | --- |
| Ne yapar | Uzak bilgisayarda terminal açar | Bir porta düz bağlantı kurar (Netcat) |
| Giriş (kullanıcı, parola) | İster | Kendisi istemez |
| Şifreleme | Var | Yok |
| Yazılış | `ssh kullanici@sunucu -p 2222` | `nc sunucu 2222` |

`ssh`'de port `-p` ile verilir, `nc`'de sunucudan sonra düz yazılır. `-p`'yi yazmazsan `ssh` 22. porta gider; `nc`'nin ise varsayılan portu yoktur. `ssh`'de kullanıcı adını yazmazsan kendi bilgisayarındaki adın gönderilir.

`ssh` bir sunucuya ilk kez bağlanırken parmak izini (fingerprint) gösterip güvenip güvenmediğini sorar. `yes` dersen kaydeder; aynı adresin parmak izi sonradan değişirse seni uyarır.

## <img src="../../gorseller/rehber/baslik-arsiv.svg" alt="Arşiv açmak" width="100%">

| Biçim | Ne yapar | Açma |
| --- | --- | --- |
| <img src="../../gorseller/rehber/zip.svg" alt="zip"> `.zip` | Birçok dosyayı tek pakette toplar ve sıkıştırır | `unzip dosya.zip` |
| <img src="../../gorseller/rehber/gzip.svg" alt="gzip"> `.gz` | Tek bir dosyayı sıkıştırır | `gzip -d dosya.gz` |
| <img src="../../gorseller/rehber/tar.svg" alt="tar"> `.tar` | Birçok dosyayı tek dosyada toplar, sıkıştırmaz | `tar -xf dosya.tar` |
| `.tar.gz` | Önce `tar` ile toplanmış, sonra `gzip` ile sıkıştırılmış | `tar -xzf dosya.tar.gz` |

`gzip -d` açınca `.gz` dosyasını siler; kalsın istersen `gzip -dk` kullan. Arşiv klasör değildir, `cd` ile içine girilmez; önce açılır.

## <img src="../../gorseller/rehber/baslik-tab-tusu.svg" alt="Tab ile tamamlama" width="100%">

Adın ilk birkaç harfini yazıp `Tab` tuşuna bas, terminal gerisini tamamlar. Aynı harflerle başlayan birden çok ad varsa bir kez daha basınca seçenekleri listeler. Uzun ve karışık adlarda yazım hatasını önler. Ayrıntısı [Gezinmek ve bulmak](gezinmek-ve-bulmak.md) rehberinde.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Kendi klasöründeki programı `./` ile çalıştır, izin yoksa `chmod +x` ver. Takılınca `--help` ve `Usage` satırını oku; `ssh` şifreli oturum açar, `nc` yalnız porta bağlanır.
