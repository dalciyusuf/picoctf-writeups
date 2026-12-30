<p align="center"><img src="../gorseller/python-wrangling.svg" alt="Python Wrangling" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Python Wrangling](https://learn.cylabacademy.org/library/166)

> [!NOTE]
> Soru üç dosya veriyor: şifreleyen ve çözen bir Python betiği (`ende.py`), parola (`password.txt`) ve şifreli bayrak (`flag.txt.en`, `.en` yani encrypted). İstenen, betiği parolayla çalıştırıp bayrağa ulaşmak.

## 🔴 Adım 1: İlk deneme

Üç dosyayı da aynı klasöre indir, o klasöre geç ve betiği çalıştır:

```bash
cd ~/Downloads
python3 ende.py
```

Betik nasıl kullanılacağını söylüyor:

```text
Usage: ende.py (-e/-d) [file]
```

`-e` encrypt (şifrele), `-d` decrypt (şifreyi çöz). Bize lazım olan `-d`.

## 🟡 Adım 2: Parolayı oku

```bash
cat password.txt
```

Ekrana gelen satır parola, kopyala.

## 🟢 Adım 3: Şifreyi çöz

`-d`'den sonra şifreli dosyanın adı yazılır:

```bash
python3 ende.py -d flag.txt.en
```

`Please enter the password:` deyince parolayı yapıştır ve Enter'a bas.

## 🚩 Adım 4: Bayrak

Bayrak ekranda:

`academy{...}`

## 🤦 Ben nerede takıldım?

Önce `./ende.py` yazdım, izin hatası verdi. İzin vereyim derken `chmod`'da sırayı ters yazdım:

```diff
- chmod ./ende/py +x
+ chmod +x ende.py
```

Sonradan anladım ki `python3 ende.py` ile çalıştırınca izne hiç gerek yokmuş.

Bir de `-d`'den sonra `password.txt` yazdım, `InvalidToken` hatası geldi. O dosya zaten düz metin, şifreli olan `flag.txt.en`:

```diff
- python3 ende.py -d password.txt
+ python3 ende.py -d flag.txt.en
```
