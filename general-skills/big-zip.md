<p align="center"><img src="../gorseller/big-zip.svg" alt="Big Zip" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Big Zip](https://learn.cylabacademy.org/library/322)

> [!NOTE]
> Soru `big-zip-files.zip` adında bir zip veriyor: aç ve bayrağı bul. İçinde iç içe bir sürü klasör ve dosya var, tek tek gezmek mümkün değil.

## 🔴 Adım 1: Zip'i aç ve bak

```bash
cd ~/Downloads
unzip big-zip-files.zip
cd big-zip-files
ls
```

`ls` karşına çok sayıda klasör çıkarıyor. İçlerinde de başka klasörler var.

## 🟡 Adım 2: `grep`'in yardımına bak

```bash
grep --help
```

Aradığımız, alt klasörlere de inen seçenek. O da `-r` (recursive).

Linux'ta seçenekler `/` ile değil `-` ile yazılır.

## 🟢 Adım 3: Bütün klasörlerde ara

```bash
grep academy -r
```

`-r` verip yer yazmazsan `grep` bulunduğun klasörde arar.

Tek satır geliyor: önce dosyanın yolu, sonra `:`, sonra kelimenin geçtiği satır.

```text
klasor_.../dosya.txt:... academy{...}
```

## 🚩 Adım 4: Bayrak

Bayrak o satırın içinde:

`academy{...}`

## 🔴 Ben nerede takıldım?

Klasörlerin içine tek tek bakamayacağımı görünce `grep`'in yardımını açtım, `-r`'yi orada buldum.

## 💡 Başka yol

```bash
grep -r academy .
```

Aynı işi yapar, `.` bulunduğun klasör demek. Yalnız bayrağı görmek istersen `-o` da ekleyebilirsin, ayrıntısı [First Grep](first-grep.md) yazısında.
