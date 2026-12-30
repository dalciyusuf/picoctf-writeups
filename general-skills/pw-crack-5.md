<p align="center"><img src="../gorseller/pw-crack-5.svg" alt="PW Crack 5" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [PW Crack 5](https://learn.cylabacademy.org/library/249)

> [!NOTE]
> PW Crack serisinin beşincisi ve sonuncusu. Bu sefer dört dosya var: `level5.py`, şifreli bayrak `level5.flag.txt.enc`, doğru parolanın hash'i `level5.hash.bin` ve olası parolaların olduğu sözlük `dictionary.txt`. Dördü aynı klasörde olmalı. [PW Crack 4](pw-crack-4.md)'ten farkı, kodda `pos_pw_list` olmaması: parolalar ayrı bir sözlük dosyasında.

## 🔴 Adım 1: Kodu ve sözlüğü oku

```bash
cd ~/Downloads
cat level5.py
```

`hash_pw` ve `correct_pw_hash` yine aynı. Hash karşılaştırmasını [PW Crack 3](pw-crack-3.md) yazısında anlattım.

Sözlüğün ilk satırlarına da bak:

```bash
head dictionary.txt
```

Her satırda bir parola var.

## 🟡 Adım 2: Deneme döngüsünü ekle

Kopya al ve aç:

```bash
cp level5.py coz.py
nano coz.py
```

En alta şunu ekle:

```python
k = open('dictionary.txt')
for parola in k:
    parola = parola.strip()
    if hash_pw(parola) == correct_pw_hash:
        print("Parola bu:", parola)
```

Yeni olan ilk üç satır:

- `open` satırı: sözlük dosyasını açar.
- `for` satırı: dosyayı satır satır gezer, o anki satırın adı `parola` olur.
- `strip()` satırı: satır sonundaki görünmeyen `\n` işaretini atar. Atılmazsa hash tutmaz.

## 🟢 Adım 3: Parolayı bul

```bash
python3 coz.py
```

Parola sorunca boş bırakıp Enter'a bas, altında doğru parolayı yazar. Sonra asıl programı çalıştır ve o parolayı gir:

```bash
python3 level5.py
```

## 🚩 Adım 4: Bayrak

Bayrak ekranda:

`academy{...}`

## 🔴 Ben nerede takıldım?

Dosyayı okumak için `read` yazmıştım. Dosyayı `open` açıyor, adı da tırnak içinde yazılıyor.

```diff
- k = read(dictionary.txt)
+ k = open('dictionary.txt')
```

Satır sonu işaretini bilmiyordum, `strip()`'i burada öğrendim. Kodun tamamını toparlarken yardım aldım.
