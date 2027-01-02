<p align="center"><img src="../gorseller/plumbing.svg" alt="plumbing" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [plumbing](https://learn.cylabacademy.org/library/48)

> [!NOTE]
> Soru bir sunucu ve port veriyor. Bağlanınca ekrana bir sürü satır akıyor, bayrak onların arasında.

## 🔴 Adım 1: Bağlan ve bak

Sunucu adı ve port soru sayfasında yazıyor:

```bash
nc <sunucu> <port>
```

Satırlar hızla akıp gidiyor, gözle aramak mümkün değil.

## 🟢 Adım 2: Çıktıyı süz

Sorunun adı tesisat demek, ipucu da orada: boru. Linux'ta `|` işaretine pipe (boru) denir. Solundaki komutun çıktısını alıp sağındaki komuta verir:

```bash
nc <sunucu> <port> | grep academy
```

`nc` satırları gönderir, `grep` yalnız içinde `academy` geçeni ekrana basar.

## 🚩 Adım 3: Bayrak

Ekranda tek satır kalıyor: `academy{...}`

## 💡 Başka yol

Çıktıyı önce bir dosyaya kaydedip sonra arayabilirsin:

```bash
nc <sunucu> <port> > cikti.txt
grep academy cikti.txt
```

`>` çıktıyı ekrana değil dosyaya yazar. Aynı çıktıda birkaç farklı şey arayacaksan bu yol daha rahat.
