<p align="center"><img src="../gorseller/whats-a-netcat.svg" alt="What's a Netcat?" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [What's a Netcat?](https://learn.cylabacademy.org/library/34)

> [!NOTE]
> Soru, verilen sunucunun portuna Netcat ile bağlanmamı istiyordu. Sunucu adı ve port soru sayfasında yazıyor.

## 🟡 Adım 1: Bilgileri al

Soru sayfasında **Launch Instance**'a bas. Sunucu açılınca adı ve portu aynı yerde çıkıyor.

## 🟢 Adım 2: Bağlan

`nc`, sonra sunucu, sonra port. `<sunucu>` yerine kendi sayfandaki adı, `44819` yerine kendi portunu yaz:

```bash
nc <sunucu> 44819
```

## 🚩 Adım 3: Bayrak

Bağlanınca sunucu kendisi gönderiyor: `picoCTF{...}`

## 🔴 Ben nerede takıldım?

SSH'teki gibi portu `-p` ile vermeye kalktım. Netcat'te hedef port düz yazılıyor.

```diff
- nc <sunucu> -p 44819
+ nc <sunucu> 44819
```

> [!TIP]
> **SSH'ten farkı:** SSH giriş ister, şifreler ve karşıda terminal açar. Netcat porta düz bağlanır; giriş de şifreleme de yok.
