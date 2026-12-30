<p align="center"><img src="../gorseller/pw-crack-2.svg" alt="PW Crack 2" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [PW Crack 2](https://learn.cylabacademy.org/library/246)

> [!NOTE]
> PW Crack serisinin ikincisi. Soru yine iki dosya veriyor: parolayı kontrol eden bir program (`level2.py`) ve şifreli bayrak. İkisi aynı klasörde olmalı. Parola verilmiyor, bulman isteniyor.

## 🔴 Adım 1: Kodu oku

İki dosyayı indir, o klasöre geç ve programı `cat` ile oku:

```bash
cd ~/Downloads
cat level2.py
```

PW Crack 1'deki gibi `if` satırına bak. Bu sefer parola açık açık yazmıyor:

```python
if( user_pw == chr(0x..) + chr(0x..) + chr(0x..) + chr(0x..) ):
```

Sayıların yerine `0x..` koydum, sen kendi dosyanda gerçeklerini göreceksin.

- `0x`, sayının onaltılık yazıldığını gösteren işaret (Warmed Up'ta da vardı).
- `chr()` sayıyı ASCII tablosundaki karaktere çevirir. Örneğin `chr(0x41)` = `A`.
- `+` burada toplama yapmıyor, karakterleri yan yana ekliyor.

Yani parola 4 karakter.

## 🔴 Ben nerede takıldım?

Sayıları düz onluk sandım, ASCII tablosunda o sıradaki karakterlere bakacaktım. Baştaki `0x` onaltılık demekmiş.

## 🟡 Adım 2: Parolayı çevir

[CyberChef](https://gchq.github.io/CyberChef/)'i aç ve **From Hex** işlemini kullan. `0x`'leri at, dört sayıyı aralarında boşluk bırakarak birden yaz. Dört karakter tek seferde çıkar.

## 🟢 Adım 3: Parolayı gir

```bash
python3 level2.py
```

Sorunca parolayı bitişik ve harfleri küçük yaz, Enter'a bas.

## 🚩 Adım 4: Bayrak

Bayrak ekranda:

`academy{...}`

## 💡 Başka yol

Terminalde `python3` yazıp Python'u aç, `chr(0x41)` gibi ifadeyi aynen yaz. Python sonucu kendisi gösterir.
