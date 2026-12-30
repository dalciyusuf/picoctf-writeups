<p align="center"><img src="../gorseller/pw-crack-3.svg" alt="PW Crack 3" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [PW Crack 3](https://learn.cylabacademy.org/library/247)

> [!NOTE]
> PW Crack serisinin üçüncüsü. Soru üç dosya veriyor: parolayı kontrol eden bir program (`level3.py`), şifreli bayrak (`.enc`) ve doğru parolanın hash'i (`.bin`). Üçü aynı klasörde olmalı. Kodda 7 olası parola var, yalnız biri doğru.

## 🔴 Adım 1: Kodu oku

Üç dosyayı indir, o klasöre geç ve programı `cat` ile oku:

```bash
cd ~/Downloads
cat level3.py
```

Bakılacak üç yer var:

- `correct_pw_hash`: doğru parolanın hash'i, `.bin` dosyasından okunuyor.
- `hash_pw`: girdiğin parolanın MD5 hash'ini hesaplayan fonksiyon.
- En alttaki `pos_pw_list`: 7 olası parola.

Hash, paroladan hesaplanan bir parmak izi. Şifreleme değil, geri çevrilmez. Ama aynı parola hep aynı hash'i verir. Program da bunu kullanıyor: girdiğin parolanın hash'ini `correct_pw_hash` ile karşılaştırıyor.

Demek ki 7 parolanın hash'ini tek tek hesaplayıp doğru hash'le karşılaştırırsak parolayı buluruz.

## 🟡 Adım 2: Deneme döngüsünü ekle

Asıl dosya bozulmasın diye bir kopya al ve onu aç:

```bash
cp level3.py coz.py
nano coz.py
```

Dosyanın en altına şunu ekle:

```python
for parola in pos_pw_list:
    if hash_pw(parola) == correct_pw_hash:
        print("Parola bu:", parola)
```

- `for` satırı: listedeki parolaları sırayla alır, o anki parolanın adı `parola` olur.
- `if` satırı: o parolanın hash'ini hesaplar, doğru hash'e eşit mi diye bakar.
- `print` satırı: eşitse parolayı ekrana yazar.

Satır başındaki boşluklar önemli. Python hangi satırın hangisinin içinde olduğunu oradan anlıyor.

Kaydetmek için `Ctrl+O`, Enter, çıkmak için `Ctrl+X`.

## 🟢 Adım 3: Parolayı bul

```bash
python3 coz.py
```

Program yine parola soracak. Boş bırakıp Enter'a bas, altında doğru parolayı yazar.

Sonra asıl programı çalıştır ve o parolayı gir:

```bash
python3 level3.py
```

## 🚩 Adım 4: Bayrak

Bayrak ekranda:

`academy{...}`

## 🔴 Ben nerede takıldım?

Önce şifreli dosyaya `cat` ve `strings` attım, okunur bir şey çıkmadı. Okunacak dosya `level3.py` imiş.

Hash'i kendim hesaplamam gerekiyor sandım, meğer kodda hazır fonksiyon varmış. Döngünün mantığını kurdum ama koda dökerken yardım aldım.

## 💡 Başka yol

Yalnız 7 parola olduğu için `python3 level3.py`'yi her seferinde çalıştırıp sırayla elle de deneyebilirsin.

Olası parolaları sırayla denemeye sözlük saldırısı (dictionary attack) deniyor. Bu soruda yaptığımız bunun küçük bir örneği.
