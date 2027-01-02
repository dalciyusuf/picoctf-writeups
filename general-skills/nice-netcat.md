<p align="center"><img src="../gorseller/nice-netcat.svg" alt="Nice netcat..." width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Nice netcat...](https://learn.cylabacademy.org/library/156)

> [!NOTE]
> Soru bir sunucu ve port veriyor. Bağlanınca program cevap veriyor ama İngilizce değil, başka bir dilde konuşuyor.

## 🔴 Adım 1: Bağlan

Sunucu adı ve port soru sayfasında yazıyor:

```bash
nc <sunucu> <port>
```

Ekrana alt alta sayılar geliyor: `97`, `99`, `97`... Yazı yok.

## 🟡 Adım 2: Sayıları tanı

Bilgisayarda her karakterin bir numarası var, buna ASCII deniyor. `97` küçük `a`, `99` küçük `c` demek. Yani her satır bir harf.

Sayıların başında `0x` yok, o yüzden bunlar onaltılık değil, normal onluk sayı.

## 🟢 Adım 3: Yazıya çevir

Tek tek tablodan bakmaya gerek yok. Sayıların hepsini kopyala, [CyberChef](https://gchq.github.io/CyberChef/)'te **From Decimal** işlemini ekle ve Input kutusuna yapıştır.

> [!TIP]
> **From** o biçimde yazılmış veriyi çözer, **To** düz veriyi o biçime çevirir. Elimizde onluk sayı olduğu için From Decimal.

## 🚩 Adım 4: Bayrak

Output kutusunda: `academy{...}`

En sondaki `10` bir harf değil, satır sonu işareti. Bayrağa dahil değil.

## 💡 Başka yol

Çevirme işini terminalde de yapabilirsin:

```bash
nc <sunucu> <port> | awk '{printf "%c", $1}'
```

`awk` her satırdaki sayıyı alıp `%c` ile karaktere çevirir.
