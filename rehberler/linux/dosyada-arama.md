<p align="center"><img src="../../gorseller/dosyada-arama.svg" alt="Dosyada yazı aramak" width="100%"></p>

Elinde bir dosya var ve içinde belli bir yazıyı arıyorsun. Dosyayı açıp gözle taramak yerine birkaç küçük komut bu işi yapar.

## <img src="../../gorseller/rehber/baslik-hangi-arac.svg" alt="Hangi araç ne zaman?" width="100%">

| Araç | Cevapladığı soru |
| --- | --- |
| <img src="../../gorseller/rehber/file.svg" alt="file"> | Bu dosya aslında ne? Uzantıya değil içeriğe bakar. |
| <img src="../../gorseller/rehber/strings.svg" alt="strings"> | İkili (binary, yani düz metin olmayan) dosyada okunabilir ne yazılar var? |
| <img src="../../gorseller/rehber/grep.svg" alt="grep"> | Şu kelime hangi satırda geçiyor? |
| <img src="../../gorseller/rehber/exiftool.svg" alt="exiftool"> | Dosyanın metadata bilgisi (tarih, yazar, kamera, konum gibi dosya hakkındaki bilgiler) ne? |

```bash
file resim.jpg
strings program | grep -i hata
grep "parola" notlar.txt
exiftool resim.jpg
```

Klasördeki her dosyanın türünü tek seferde görmek için `file *` yaz. `*` "buradaki hepsi" demek.

`|` (pipe), soldaki komutun çıktısını sağdaki komuta girdi olarak verir. Yukarıda `strings` yazıları çıkarır, `grep` aralarından süzer.

<img src="../../gorseller/rehber/cat.svg" alt="cat"> neden yetmez? `cat` arama yapmaz, dosyanın tamamını ekrana döker. Uzun dosyada aradığın kaybolur, ikili dosyada anlamsız karakterler gelir.

## <img src="../../gorseller/rehber/baslik-uzanti.svg" alt="Uzantı yalan söyleyebilir" width="100%">

Uzantı yalnız isimdir. Gerçek türü dosyanın ilk baytları (magic bytes) söyler; `file` da oraya bakar.

| Dosyanın başı | Gerçek türü |
| --- | --- |
| `PNG` ve biraz ileride `IHDR` | PNG resmi |
| `ELF` | Linux programı |
| `PK` | ZIP arşivi |
| `%PDF` | PDF belgesi |

**EXIF** (Exchangeable Image File Format), fotoğrafın içine gömülen bilgi standardıdır: kamera modeli, çekim tarihi, bazen GPS konumu. `exiftool` adı da buradan gelir. Fotoğraf paylaşmadan önce konum yazıyor mu diye bakmak iyi olur.

## <img src="../../gorseller/rehber/baslik-grep-secenek.svg" alt="grep ve seçenekleri" width="100%">

Kalıp: `grep [seçenekler] kelime dosya`

| Seçenek | Ne yapar | Örnek |
| --- | --- | --- |
| `-i` | Büyük küçük harf ayırmaz | `grep -i hata kayit.log` |
| `-r` | Alt klasörlerdeki dosyalarda da arar | `grep -r parola ayarlar/` |
| `-o` | Satırın tamamını değil, yalnız eşleşen kısmı basar | `grep -o "kod-[0-9]*" veri.txt` |
| `-a` | İkili dosyayı metin sayar ve satırı basar | `grep -a kamera resim.jpg` |

> [!NOTE]
> **`binary file matches`** bir hata değildir. "Kelime bu dosyada var, ama dosya ikili olduğu için satırı basmadım" demektir. `grep -a` kullan ya da `strings dosya | grep kelime` yaz. İkincisinin çıktısı daha temiz olur.

## <img src="../../gorseller/rehber/baslik-bos-donerse.svg" alt="grep boş dönerse" width="100%">

Boş çıktı, kelimenin yazdığın haliyle bulunmadığını söyler. Bilginin dosyada olmadığını kanıtlamaz.

| Olası neden | Ne denersin |
| --- | --- |
| Harflerin büyüklüğü farklı | `grep -i` |
| Kelime bölünmüş (araya etiket, boşluk, satır sonu girmiş) | Etraftaki yapıyı ara, dosyayı metin olarak oku |
| Kodlanmış (ör. Base64, ROT13) | Kelimenin kodlanmış hâlini ara ya da bloğu bulup çöz |
| Sıkıştırılmış (`.gz`, `.zip`) | Önce aç, sonra ara |
| Unicode (UTF-16): Latin harflerin arasına sıfır baytı girer | `strings -e l dosya \| grep kelime` |
| Metin olarak değil, metadata alanında kodlu duruyor | `exiftool dosya` |

## <img src="../../gorseller/rehber/baslik-hatalar.svg" alt="Sık hatalar" width="100%">

> [!WARNING]
> İkili dosyaya `cat` (ya da `grep -a`) uygulayınca terminal yazıları bozulabilir. Körlemesine de olsa `reset` yazıp Enter'a bas, düzelir.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Önce `file` ile dosyanın ne olduğuna bak, metinse `grep`, ikiliyse `strings` ile ara, dosya hakkındaki bilgi için `exiftool` kullan. Boş sonuç "yok" demek değildir: yazı bölünmüş, kodlanmış, sıkıştırılmış ya da Unicode olabilir.
