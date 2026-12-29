<p align="center"><img src="../gorseller/whats-a-netcat.svg" alt="What's a Netcat?" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Challenge Library](https://learn.cylabacademy.org/library) içinde "What's a Netcat?"

> [!NOTE]
> Soru, verilen sunucunun portuna Netcat ile bağlanmamı istiyordu. Sunucu adı ve port soru sayfasında yazıyor.

## 🔴 Adım 1: İlk deneme

Bir önceki soruda SSH'e portu `-p` ile vermiştim, burada da öyle yapmaya kalktım. Netcat'te hedef port öyle verilmiyormuş, adresin arkasına düz yazılıyor.

```diff
- nc <sunucu> -p 44819
+ nc <sunucu> 44819
```

## 🟢 Adım 2: Bağlanmak

```bash
nc <sunucu> 44819
```

> [!WARNING]
> Port her seferinde değişebilir, soru sayfasındakini yazmak lazım.

## 🚩 Adım 3: Bayrak

Bağlanınca bayrak geldi: `picoCTF{...}`

## 💡 SSH'ten farkı ne?

SSH kullanıcı adı ve şifre ister, bağlantıyı şifreler ve karşıda bir terminal açar. Netcat porta düz bağlanır: giriş yok, şifreleme yok. Sunucu ne gönderirse onu görürsün, ne yazarsan o gider.
