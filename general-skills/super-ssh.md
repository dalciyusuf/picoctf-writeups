<p align="center"><img src="../gorseller/super-ssh.svg" alt="Super SSH" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Super SSH](https://learn.cylabacademy.org/library/424)

> [!NOTE]
> Soru, verilen sunucuya SSH ile bağlanmamı istiyordu. Kullanıcı adı, port ve şifre soru sayfasında yazıyor.

## 🔴 Adım 1: İlk deneme

İlk yazdığım komutla bağlanamadım. Kullanıcı adıyla sunucunun arasına `@` koymayı unutmuşum. Boşluk bırakınca SSH `ctf-player`'ı sunucu adı sanıyor. Hatayı sorunca öğrendim.

```diff
- ssh ctf-player chatelaine.cylabacademy.net -p 45749
+ ssh ctf-player@chatelaine.cylabacademy.net -p 45749
```

## 🟢 Adım 2: Bağlanmak

```bash
ssh ctf-player@chatelaine.cylabacademy.net -p 45749
```

> [!WARNING]
> Port her seferinde değişebilir, soru sayfasındakini yazmak lazım.

İlk bağlantıda sorarsa `yes` yaz, sonra soru sayfasındaki şifreyi gir. Şifre yazarken ekranda görünmez, bu normal.

## 🚩 Adım 3: Bayrak

Bağlanınca bayrak geliyor: `picoCTF{...}`

## 💡 Başka yol

`@` kullanmadan da oluyor, kullanıcı adını `-l` ile veriyorsun:

```bash
ssh -l ctf-player chatelaine.cylabacademy.net -p 45749
```
