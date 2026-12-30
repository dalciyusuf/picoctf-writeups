<p align="center"><img src="../gorseller/pw-crack-1.svg" alt="PW Crack 1" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [PW Crack 1](https://learn.cylabacademy.org/library/245)

> [!NOTE]
> 5 soruluk PW Crack serisinin ilki. Soru iki dosya veriyor: parolayı kontrol eden bir program (`level1.py`) ve şifreli bayrak (`level1.flag.txt.enc`, `.enc` yani encrypted). Parola verilmiyor, bulman isteniyor.

## 🔴 Adım 1: İlk deneme

İki dosyayı da aynı klasöre indir, o klasöre geç ve programı çalıştır:

```bash
cd ~/Downloads
python3 level1.py
```

`level1.flag.txt.enc` çalıştırılacak bir program değil, sadece şifreli veri. Parolayı soran `level1.py`:

```text
Please enter correct password for flag:
```

Parolayı henüz bilmiyoruz, `Ctrl+C` ile çık.

## 🟡 Adım 2: Kodu oku

Python dosyası düz metin, yani `cat` ile içini okuyabilirsin:

```bash
cat level1.py
```

Bize lazım olan bölüm şu:

```python
def level_1_pw_check():
    user_pw = input("Please enter correct password for flag: ")
    if( user_pw == "****"):
        print("Welcome back... your flag, user:")
        decryption = str_xor(flag_enc.decode(), user_pw)
        print(decryption)
        return
    print("That password is incorrect")
```

`input` parolayı soruyor, `if` de yazdığını tırnak içindeki değerle karşılaştırıyor (`==` "eşit mi" demek). Yani parola o tırnağın içinde açıkça duruyor. Burada `****` yazdım, sen kendi dosyanda gerçeğini göreceksin.

Üstteki `str_xor` fonksiyonuna takılma, dosyanın kendisi de onun bayrağı bulmana yardım etmeyeceğini yazıyor.

## 🟢 Adım 3: Parolayı gir

Programı tekrar çalıştır:

```bash
python3 level1.py
```

Bu sefer sorunca tırnağın içinde gördüğün parolayı yaz ve Enter'a bas.

## 🚩 Adım 4: Bayrak

Bayrak ekranda:

`academy{...}`

## 💡 Aklında kalsın

Parola kodun içine açık açık yazılırsa dosyayı okuyan herkes görür.
