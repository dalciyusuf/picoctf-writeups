<p align="center"><img src="../gorseller/first-grep.svg" alt="First Grep" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [First Grep](https://learn.cylabacademy.org/library/85)

> [!NOTE]
> Soru `file` adında bir dosya veriyor. Bayrak içinde, ama elle aramak çok uzun sürer.

## 🔴 Adım 1: İlk deneme

```bash
cat file
strings file
```

İkisi de ekranı anlamsız karakterlerle dolduruyor. Başında `ELF` yok, yani program değil.

## 🟡 Adım 2: Dosyanın türüne bak

İlk `file` komut, ikincisi dosyanın adı:

```bash
file file
```

`ASCII text, with very long lines` diyor: düz metin, yalnız satırları çok uzun.

## 🟢 Adım 3: Kelimeyi ara

Önce aranan kelime, sonra dosyanın adı yazılır:

```bash
grep academy file
```

Bayrak çıkıyor ama kalabalığın içinde. `grep` kelimenin geçtiği satırın tamamını basar, bu satır da upuzun.

## 🟢 Adım 4: Yalnız eşleşen kısmı al

```bash
grep -o 'academy.[^}]*}' file
```

`-o` yalnız eşleşen kısmı basar. Nokta herhangi bir karakter, burada açılan parantez. `[^}]*}` de "kapanan paranteze kadar ne varsa al" demek.

## 🚩 Adım 5: Bayrak

`academy{...}`
