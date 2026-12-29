<p align="center"><img src="../gorseller/wave-a-flag.svg" alt="Wave a flag" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Wave a flag](https://learn.cylabacademy.org/library/170)

> [!NOTE]
> Soru `warm` adında bir program veriyor ve yardım seçeneğini açmanı istiyor. Buradaki "flag" bayrak değil, komutun yanına yazılan seçenek.

## 🟡 Adım 1: Dosyayı indir

Soru sayfasından `warm` dosyasını indir, terminalde bulunduğu klasöre git:

```bash
cd ~/Downloads
```

## 🟢 Adım 2: Çalıştırma izni ver

```bash
chmod +x warm
```

## 🟢 Adım 3: Yardımını aç

`./` "bulunduğum klasördeki dosya" demek, `-h` da yardım seçeneği:

```bash
./warm -h
```

## 🚩 Adım 4: Bayrak

Yardım metninin içinde: `picoCTF{...}`

## 🔴 Ben nerede takıldım?

- Dosyayı `cat` ile açtım, anlamsız karakterler çıktı. Bu metin değil program, okumak değil çalıştırmak gerekiyor.
- İzin vermeden çalıştırınca `permission denied` aldım.

> [!TIP]
> Kali'de `/` tuşunu bulamıyorsan klavye düzenini değiştir: `setxkbmap us`, Türkçeye dönmek için `setxkbmap tr`.
