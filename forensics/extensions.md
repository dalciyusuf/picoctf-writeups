<p align="center"><img src="../gorseller/extensions.svg" alt="extensions" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [extensions](https://learn.cylabacademy.org/library/52)

> [!NOTE]
> Soru `flag.txt` adında bir dosya veriyor, bunun çok tuhaf bir metin dosyası olduğunu söylüyor ve bayrağı bulmanı istiyor.

## 🔴 Adım 1: Dosyanın içine bak

Dosyayı indir ve içini oku:

```bash
cd ~/Downloads
cat flag.txt
```

Okunur bir metin yerine anlamsız karakterler gelir. Ama en başa dikkat et: orada `PNG` ve `IHDR` yazıyor. Bunlar PNG resimlerinin başında bulunan işaretler. Yani bu bir metin dosyası değil, resim.

Bunu `file` ile de doğrulayabilirsin:

```bash
file flag.txt
```

`file` uzantıya değil, dosyanın ilk baytlarına bakar. Uzantı ise yalnız isimdir, herkes değiştirebilir.

## 🟢 Adım 2: Uzantıyı düzelt

Dosyanın sonunu `.png` yap:

```bash
mv flag.txt flag.png
```

Windows'ta dosyayı seçip `F2` ile de olur. Uzantı görünmüyorsa önce Gezgin'de Görünüm menüsünden "Dosya adı uzantıları"nı aç, yoksa yalnız adı değiştirirsin.

## 🚩 Adım 3: Bayrak

Resmi aç. Bayrak resmin üstünde yazıyor:

`academy{...}`

Elle yazarken `0` ile `O`, `1` ile `l` kolay karışır. Windows'ta Ekran Alıntısı Aracı'nın "Metin eylemleri" düğmesi resimdeki yazıyı kopyalar, yine de bir kere kontrol et.

## 💡 Bir not: EXIF

Resimlerde ilk bakılan yerlerden biri de `exiftool`. Bu soruda işe yarar bir şey vermiyor ama adı akılda kalsın: EXIF, Exchangeable Image File Format demek. Fotoğrafın içine gömülen bilgi standardı; kamera modeli, çekim tarihi, bazen GPS konumu orada durur. Bayrağın orada olduğu bir örnek: [information](information.md).
