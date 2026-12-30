<p align="center"><img src="../gorseller/pw-crack-4.svg" alt="PW Crack 4" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [PW Crack 4](https://learn.cylabacademy.org/library/248)

> [!NOTE]
> PW Crack serisinin dördüncüsü. Yine üç dosya var: `level4.py`, şifreli bayrak (`.enc`) ve doğru parolanın hash'i (`.bin`). Üçü aynı klasörde olmalı. [PW Crack 3](pw-crack-3.md)'ten tek farkı, 7 yerine 100 olası parola olması. Elle denemek uzun sürer ama aynı döngü aynen çalışıyor.

## 🔴 Adım 1: Kodu oku

```bash
cd ~/Downloads
cat level4.py
```

Hash karşılaştırması ve `pos_pw_list` yine orada. Ne olduklarını [PW Crack 3](pw-crack-3.md) yazısında anlattım.

## 🟡 Adım 2: Deneme döngüsünü ekle

Kopya al ve aç:

```bash
cp level4.py coz.py
nano coz.py
```

En alta şunu ekle:

```python
for parola in pos_pw_list:
    if hash_pw(parola) == correct_pw_hash:
        print("Parola bu:", parola)
```

## 🟢 Adım 3: Parolayı bul

```bash
python3 coz.py
```

Parola sorunca boş bırakıp Enter'a bas, altında doğru parolayı yazar. Sonra asıl programı çalıştır ve o parolayı gir:

```bash
python3 level4.py
```

## 🚩 Adım 4: Bayrak

Bayrak ekranda:

`academy{...}`

## 🔴 Ben nerede takıldım?

Bu sefer döngüyü kendim yazdım, iki hata aldım.

İlki `SyntaxError: cannot assign to function call here. Maybe you meant '==' instead of '='?`. Tek `=` değer atar, `==` ise eşit mi diye sorar.

```diff
- if hash_pw(parola) = correct_pw_hash:
+ if hash_pw(parola) == correct_pw_hash:
```

İkincisi `NameError: name 'correct_hw_hash' is not defined. Did you mean: 'correct_pw_hash'?`. Değişken adını yanlış yazmışım.

```diff
- correct_hw_hash
+ correct_pw_hash
```

Python hatanın satırını ve doğrusunu kendisi söylüyor, hatanın son satırını okumak yetti.
