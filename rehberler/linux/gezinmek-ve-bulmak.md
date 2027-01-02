<p align="center"><img src="../../gorseller/gezinmek-ve-bulmak.svg" alt="Gezinmek ve bulmak" width="100%"></p>

Terminalde işin yarısı nerede olduğunu bilmek ve aradığın dosyaya ulaşmaktır. Birkaç kısa yol ve dört komut yeter.

## <img src="../../gorseller/rehber/baslik-kisa-yollar.svg" alt="Yerlerin kısa adı" width="100%">

| Kısa yol | Neresi | Örnek |
| --- | --- | --- |
| `/` | Kök klasör, her şeyin en üstü | `cd /` |
| `~` | Kendi ev klasörün | `cd ~` |
| `.` | Bulunduğun klasör | `find . -name notlar.txt` |
| `..` | Bir üst klasör | `cd ..` |
| `-` | Bir önceki klasör (yalnız `cd` ile) | `cd -` |

`cd` tek başına da eve döner. `/root` kök klasör değil, root kullanıcısının ev klasörüdür.

## <img src="../../gorseller/rehber/baslik-listelemek.svg" alt="ls ile listelemek" width="100%">

Adı nokta ile başlayan dosya ve klasörler gizlidir, düz `ls` göstermez.

| Komut | Ne gösterir |
| --- | --- |
| `ls` | Bulunduğun klasör, gizliler hariç |
| `ls -a` | Gizliler dahil |
| `ls -l` | Boyut, sahip, izin ve tarih ile |
| `ls -R` | Alt klasörlerin içi de, gizliler hariç |
| `ls -aR` | Hepsi |

Tek harfli seçenekler birleşir: `ls -a -R` ile `ls -aR` aynı. Harfin büyüklüğü önemlidir, `-r` sıralamayı ters çevirir.

## <img src="../../gorseller/rehber/baslik-find.svg" alt="find ile aramak" width="100%">

Kalıp: `find`, nerede, neye göre.

```bash
find . -name notlar.txt
find ~ -iname "*.pdf"
find . -type d -name yedek
```

- `-name` adı harfi harfine arar, `-iname` büyük küçük harf ayırmaz.
- `*` "ne olursa olsun" demek. Yıldızlı adı tırnak içinde yaz.
- `-type f` yalnız dosya, `-type d` yalnız klasör.
- Gizli klasörlere de girer. Bulamazsa hata vermez, boş döner.

> [!NOTE]
> `find` dosyanın **adını** arar. Dosyanın **içindeki** yazıyı arıyorsan `grep -r` gerekir: [Dosyada yazı aramak](dosyada-arama.md).

## <img src="../../gorseller/rehber/baslik-less.svg" alt="Uzun dosyada gezmek" width="100%">

`cat` uzun dosyayı ekrandan akıtır. `less` ise sayfa sayfa açar:

```bash
less uzun-dosya.txt
```

| Tuş | Ne yapar |
| --- | --- |
| Boşluk / `b` | Sayfa aşağı / yukarı |
| `G` / `g` | En sona / en başa |
| `/kelime` ve Enter | Kelimeyi arar |
| `n` / `N` | Sonraki / önceki sonuç |
| `q` | Çıkış |

`man ls` gibi kılavuz sayfaları da `less` ile açılır, tuşlar aynıdır. Log dosyasında en yeni kayıt çoğunlukla en alttadır, `G` ile oraya atlarsın.

## <img src="../../gorseller/rehber/baslik-tab-tusu.svg" alt="Tab ile tamamlama" width="100%">

Klasörde tek bir şey varsa harf yazmana bile gerek yok, Tab adı doldurur. İç içe klasörlerde tek tek `cd` yapmak yerine yolu tek satırda Tab'la uzat. Dosyayı okumak için klasöre girmen de gerekmez:

```bash
cat klasor/alt-klasor/dosya.txt
```

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Ne var diye bakmak için `ls -a`, adını bildiğin dosya için `find`, içindeki yazı için `grep -r`, uzun dosyayı okumak için `less`. Yolu elle yazma, Tab'a bas.
