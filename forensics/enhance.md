<p align="center"><img src="../gorseller/enhance.svg" alt="Enhance!" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Enhance!](https://learn.cylabacademy.org/library/265)

> [!NOTE]
> Soru bir resim dosyası veriyor: `drawing.flag.svg`. İçindeki bayrağı bulman isteniyor. Resmi açınca siyah bir elips ve ortasında beyaz bir daire görünüyor, yazı yok.

## 🔴 Adım 1: Dosyanın içini oku

SVG resmi aslında düz metindir (XML). Yani `cat` ile içi okunur.

```bash
cd ~/Downloads
cat drawing.flag.svg
```

Uzun bir çıktı gelir. Bayrağı doğrudan aramayı dene:

```bash
cat drawing.flag.svg | grep academy
```

`|` (pipe) soldaki komutun çıktısını sağdakine verir. `grep academy drawing.flag.svg` aynı işi tek komutla yapar.

Bu komut hiçbir şey vermiyor. Çünkü harflerin arasına boşluk konmuş ve ayrı satırlara bölünmüş.

## 🟢 Adım 2: Yazı parçalarını listele

SVG'de yazılar `text` etiketinde, parçaları da onun içindeki `tspan` etiketlerinde durur.

```bash
grep tspan drawing.flag.svg
```

Bütün parçalar sırayla gelir. Harfler satır sonlarında, `</tspan>`'den hemen önce. İlk parçalarda sırayla `a`, `c`, `a`, `d` görürsün, yani `academy` kelimesi başlıyor.

Satır sonlarındaki harfleri yukarıdan aşağı birleştir, boşlukları sil.

## 🚩 Adım 3: Bayrak

Birleştirince bayrak çıkıyor:

`academy{...}`

## 🔴 Ben nerede takıldım?

Önce resmin metadatasında arayacağımı düşündüm. `grep academy` boş dönünce `grep text` denedim, yalnız son parça geldi. Öbürlerini gözle buldum. `academy` harf harf ayrı satırlarda olduğu için ilk bakışta göremedim.

```diff
- grep text drawing.flag.svg
+ grep tspan drawing.flag.svg
```

## 💡 Yazı resimde neden görünmüyor?

Yazının stilinde iki şey var:

- `font-size:0.0035px`: gözle görülemeyecek kadar küçük.
- `fill:#ffffff`: beyaz. Resmin ortasındaki çok küçük siyah noktanın üstünde duruyor.

Sorunun adı da buradan: "Enhance!", görüntüyü yakınlaştır, netleştir demek.
