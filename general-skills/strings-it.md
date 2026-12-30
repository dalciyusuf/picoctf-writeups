<p align="center"><img src="../gorseller/strings-it.svg" alt="strings it" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [strings it](https://learn.cylabacademy.org/library/37)

> [!NOTE]
> Soru `strings` adında bir dosya veriyor ve bayrağı dosyayı çalıştırmadan bulmanı istiyor.

## 🟡 Adım 1: Dosyayı indir

```bash
cd ~/Downloads
```

## 🔴 Adım 2: İlk deneme

```bash
cat strings
```

Upuzun, anlamsız bir çıktı geliyor. En başında `ELF` yazıyor: bu metin değil, derlenmiş bir Linux programı.

## 🟢 Adım 3: Okunabilir yazıları ayıkla

`strings` komutu dosyanın içinden yalnız okunabilir metinleri çıkarır. İlk `strings` komut, ikincisi dosyanın adı:

```bash
strings strings
```

## 🟢 Adım 4: Süz

Hâlâ çok fazla satır var. Bayrak `academy` ile başladığı için onu ara:

```bash
strings strings | grep academy
```

## 🚩 Adım 5: Bayrak

Geriye tek satır kalıyor: `academy{...}`

> [!TIP]
> Dosyanın başında `ELF` görürsen Linux programıdır. Emin olmak için `file strings` yaz, dosyanın türünü söyler.
