# Super SSH

[Soru sayfası](https://learn.cylabacademy.org/library) · General Skills · Easy

Verilen sunucuya SSH ile bağlanmamı istiyordu. Kullanıcı adı, port ve şifre soru sayfasında yazıyor.

İlk denemede bağlanamadım. Şunu yazmışım:

```bash
ssh ctf-player chatelaine.cylabacademy.net -p 45749
```

Kullanıcı adıyla sunucunun arasına `@` koymayı unutmuşum. Boşluk bırakınca SSH `ctf-player`'ı sunucu adı sanıyor. Hatayı sorunca öğrendim, doğrusu:

```bash
ssh ctf-player@chatelaine.cylabacademy.net -p 45749
```

`@` kullanmadan da oluyor, kullanıcı adını `-l` ile veriyorsun:

```bash
ssh -l ctf-player chatelaine.cylabacademy.net -p 45749
```

Port her seferinde değişebilir, soru sayfasındakini yazmak lazım. Bağlanınca bayrak geliyor: `picoCTF{...}`
