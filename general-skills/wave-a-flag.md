<p align="center"><img src="../gorseller/wave-a-flag.svg" alt="Wave a flag" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Wave a flag](https://learn.cylabacademy.org/library/170)

> [!NOTE]
> Soru `warm` adında bir program veriyor ve yardım seçeneğini açmanı istiyor. Buradaki "flag" bayrak değil, komutun yanına yazılan seçenek.

## 🔴 Adım 1: İlk deneme

Dosyayı indirip `cat` ile açtım, anlamsız karakterler çıktı. Çünkü bu bir metin değil, program. Okumak değil çalıştırmak gerekiyor.

## 🟡 Adım 2: Çalıştırma izni ver

`./warm` yazınca `permission denied` dedi. Önce izin ver, sonra çalıştır:

```bash
chmod +x warm
./warm
```

`./` "bulunduğum klasördeki dosya" demek.

## 🟢 Adım 3: Yardımı aç

Program açılınca ne yapabildiğini öğrenmek için `-h` istediğini kendisi söylüyor:

```bash
./warm -h
```

## 🚩 Adım 4: Bayrak

Bayrak yardım metninin içinde: `picoCTF{...}`

> [!TIP]
> Kali'de `/` tuşunu bulamıyorsan klavye düzenini değiştir: `setxkbmap us`, Türkçeye dönmek için `setxkbmap tr`.
