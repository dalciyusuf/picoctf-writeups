<p align="center"><img src="../gorseller/information.svg" alt="information" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [information](https://learn.cylabacademy.org/library/186)

> [!NOTE]
> Soru bir kedi resmi veriyor: `cat.jpg`. Dosyaların gizlice değiştirilebileceğini söylüyor ve bayrağı bulmanı istiyor. Resme bakınca yalnız kedi görünüyor.

## 🔴 Adım 1: Metadata'ya bak

Metadata, dosyanın içeriği dışında dosya hakkında tutulan bilgidir. Resimlerde bunun bilinen türlerinden biri EXIF'tir: kamera, çekim tarihi, boyut gibi şeyler burada durur. Bu alanlara elle istenen yazı da konabilir.

Resmi indir ve `exiftool` ile bu bilgileri listele:

```bash
cd ~/Downloads
exiftool cat.jpg
```

`exiftool` yoksa Kali'de şöyle kurulur:

```bash
sudo apt install libimage-exiftool-perl
```

İlk bakışta tuhaf bir şey yok gibi. Ama `License` satırına dikkat et: orada lisans bilgisi yerine rastgele görünen bir harf yığını var.

## 🟢 Adım 2: Base64'ü çöz

Bu harf yığını Base64. Base64 şifreleme değil, veriyi harf ve rakamlarla yazma yöntemi; parola istemeden geri çevrilir.

`License` satırındaki değeri kopyala ve şu komutta `<License değeri>` yazan yere yapıştır:

```bash
echo '<License değeri>' | base64 -d
```

`echo` değeri yazar, `|` onu sağdaki komuta verir, `base64 -d` de çözer.

## 🚩 Adım 3: Bayrak

Komutun çıktısı bayrağın kendisi:

`academy{...}`

## 💡 Başka yol

Terminal kullanmadan [CyberChef](https://gchq.github.io/CyberChef/) ile de olur: `From Base64` işlemini tarife sürükle, `License` değerini Input kutusuna yapıştır. Sonuç Output kutusunda çıkar.
