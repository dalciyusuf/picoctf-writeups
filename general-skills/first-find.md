<p align="center"><img src="../gorseller/first-find.svg" alt="First Find" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [First Find](https://learn.cylabacademy.org/library/320)

> [!NOTE]
> Soru bir zip veriyor: aç ve içindeki `uber-secret.txt` dosyasını bul.

## 🔴 Adım 1: Zip'i aç ve bak

```bash
cd ~/Downloads
unzip <indirdiğin-dosya>.zip
ls -R
```

`-R` alt klasörlerin içini de listeler. Bir sürü kitap dosyası çıkıyor ama `uber-secret.txt` yok.

## 🟡 Adım 2: Gizli klasörleri de göster

Linux'ta adı nokta ile başlayan dosya ve klasörler gizlidir, `ls` onları göstermez. `-a` ekleyince görünürler:

```bash
ls -aR
```

Bu sefer `.secret` adında bir klasör çıkıyor, dosya onun içinde. Sonu `:` ile biten satır klasörün yolunu, altındakiler de içindekileri gösterir.

## 🟢 Adım 3: `find` ile ara

Klasör çok olsaydı listeye gözle bakmak zor olurdu. `find` dosyayı adıyla arar, gizli klasörlere de girer:

```bash
find . -name uber-secret.txt
```

Üç parça var: `find`, nerede arasın (`.` bulunduğun klasör demek), neye göre arasın (`-name` ve dosyanın adı). Ekrana dosyanın yolunu yazar.

## 🚩 Adım 4: Bayrak

Çıkan yolu `cat` ile aç:

```bash
cat <çıkan yol>
```

Ekranda: `academy{...}`

> [!TIP]
> `find` hiçbir şey yazmadıysa hata yoktur, o adla dosya bulamamıştır. Önce adı doğru yazdığına bak, harfi harfine tutması gerekir.

## 💡 Başka yol

Bulup okumayı tek satırda yapabilirsin:

```bash
cat "$(find . -name uber-secret.txt)"
```

Dosyanın adını değil içindeki kelimeyi arıyorsan `find` yerine `grep -r` gerekir, o da [Big Zip](big-zip.md) yazısında.
