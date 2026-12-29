<p align="center"><img src="../gorseller/super-ssh.svg" alt="Super SSH" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Super SSH](https://learn.cylabacademy.org/library/424)

> [!NOTE]
> Soru, verilen sunucuya SSH ile bağlanmamı istiyordu. Kullanıcı adı, port ve şifre soru sayfasında yazıyor.

## 🟡 Adım 1: Bilgileri al

Soru sayfasında **Launch Instance**'a bas. Sunucu açılınca kullanıcı adı, sunucu, port ve şifre aynı yerde çıkıyor.

## 🟢 Adım 2: Bağlan

Port her seferinde değişebilir, kendi sayfandakini yaz:

```bash
ssh ctf-player@chatelaine.cylabacademy.net -p 45749
```

## 🟢 Adım 3: Şifreyi gir

İlk bağlantıda sorarsa `yes` yaz, sonra şifreyi gir. Şifre yazarken ekranda görünmez, bu normal.

## 🚩 Adım 4: Bayrak

Bağlanınca ekranda: `picoCTF{...}`

## 🔴 Ben nerede takıldım?

`@` yerine boşluk bırakmışım. O zaman SSH `ctf-player`'ı sunucu adı sanıyor.

```diff
- ssh ctf-player chatelaine.cylabacademy.net -p 45749
+ ssh ctf-player@chatelaine.cylabacademy.net -p 45749
```

> [!TIP]
> `@` yazamıyorsan kullanıcı adını `-l` ile ver: `ssh -l ctf-player <sunucu> -p <port>`
