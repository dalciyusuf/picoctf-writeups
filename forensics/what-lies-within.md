<p align="center"><img src="../gorseller/what-lies-within.svg" alt="What Lies Within" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [What Lies Within](https://learn.cylabacademy.org/library/74)

> [!NOTE]
> Soru bir bina resmi veriyor: `buildings.png`. İçinde bir şey olduğunu söylüyor ve bayrağı çıkarmanı istiyor.

## 🔴 Adım 1: Soruyu oku

Soru resimde ne göründüğünü değil, içinde ne olduğunu soruyor. Dosya PNG olduğu için ilk denenecek şey, piksellerin son bitlerine gizlenmiş yazı.

Bunun nasıl çalıştığını ve `zsteg` kurulumunu [St3g0](st3g0.md) yazısında anlattım.

## 🟢 Adım 2: zsteg çalıştır

```bash
cd ~/Downloads
zsteg buildings.png
```

## 🚩 Adım 3: Bayrak

Çıktıdaki okunur `text:` satırında bayrak var:

`academy{...}`

## 💡 Başka yol

Çıktı kalabalık gelirse `grep` ile süz:

```bash
zsteg buildings.png | grep academy
```
