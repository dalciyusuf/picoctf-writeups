<p align="center"><img src="../../gorseller/gizli-veri.svg" alt="Resimde gizli veri" width="100%"></p>

Bir resim normal görünürken içinde başka bir yazı ya da dosya taşıyabilir. Buna steganografi denir: bilgiyi şifrelemek değil, varlığını saklamak.

## <img src="../../gorseller/rehber/baslik-lsb.svg" alt="Nasıl saklanır?" width="100%">

Resimdeki her pikselin rengi sayılarla tutulur. Sayının son biti (LSB, en önemsiz bit) değişince renk gözle görülmeyecek kadar az oynar:

| | Sayı | İkilik |
| --- | --- | --- |
| Önce | 200 | `1100100`**`0`** |
| Sonra | 201 | `1100100`**`1`** |

Bu son bitler yan yana dizilince gizli bir yazı ya da dosya oluşur.

## <img src="../../gorseller/rehber/baslik-hangi-gizli.svg" alt="Hangi araç ne zaman?" width="100%">

| | <img src="../../gorseller/rehber/zsteg.svg" alt="zsteg"> | <img src="../../gorseller/rehber/steghide.svg" alt="steghide"> |
| --- | --- | --- |
| Ne yapar | Bilinen gizleme yerlerini tarar | Dosyayı parolayla gizler ve çıkarır |
| Parola | İstemez | Sorar |
| Dosya türü | PNG, BMP | JPG, BMP, WAV, AU |
| Kurulum | `sudo gem install zsteg` | `sudo apt install steghide` |

```bash
zsteg resim.png
steghide extract -sf resim.bmp
```

## <img src="../../gorseller/rehber/baslik-steghide-kalip.svg" alt="steghide komut kalıbı" width="100%">

| Parça | Anlamı |
| --- | --- |
| `extract` | Çıkar |
| `embed` | Göm |
| `-sf` | Stego file: içinde gizli veri olan dosya |
| `-cf` | Cover file: verinin içine gömüleceği dosya |
| `-ef` | Embed file: gömülecek dosya |

```bash
steghide embed -cf resim.bmp -ef not.txt
```

## <img src="../../gorseller/rehber/baslik-hatalar.svg" alt="Sık hatalar" width="100%">

| Ne oldu | Neden |
| --- | --- |
| `could not extract any data with that passphrase` | Parola yanlış ya da bu dosyada veri yok |
| `zsteg: command not found` | Kurulu değil ya da `sudo` olmadan kuruldu |
| `zsteg` anlamsız satırlar basıyor | Normal; okunur `text:` satırını ara |

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Önce `file`, `exiftool` ve `strings`. Sonuç yoksa PNG'de `zsteg`; elinde parola varsa ve dosya JPG ya da BMP ise `steghide`.
