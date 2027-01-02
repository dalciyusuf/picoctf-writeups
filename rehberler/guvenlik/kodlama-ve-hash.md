<p align="center"><img src="../../gorseller/kodlama-ve-hash.svg" alt="Kodlama ve hash" width="100%"></p>

Okunmayan bir yazı görünce akla "şifreli" demek gelir. Oysa üç farklı şeyden biri olabilir ve hepsine farklı yaklaşılır.

## <img src="../../gorseller/rehber/baslik-uc-fark.svg" alt="Üç ayrı şey" width="100%">

| | Amacı | Geri çevrilir mi? | Örnek |
| --- | --- | --- | --- |
| <img src="../../gorseller/rehber/kodlama.svg" alt="Kodlama"> (encoding) | Veriyi başka biçimde yazmak | Evet, anahtar gerekmez | Base64, onaltılık |
| <img src="../../gorseller/rehber/sifreleme.svg" alt="Şifreleme"> (encryption) | İçeriği gizlemek | Evet, ama anahtarla | AES |
| <img src="../../gorseller/rehber/hash.svg" alt="Hash"> | Verinin parmak izini çıkarmak | Hayır | SHA-256 |

Kodlama gizlilik sağlamaz.

## <img src="../../gorseller/rehber/baslik-base64.svg" alt="Base64" width="100%">

Tanıma ipuçları:

- Yalnız `A-Z`, `a-z`, `0-9`, `+` ve `/` kullanır.
- Sonunda bir ya da iki `=` olabilir. Bu bir dolgudur; veri tam oturduysa hiç olmaz, yani `=` görmemek Base64 olmadığını göstermez.
- Standart biçimde uzunluk 4'ün katıdır. Bazı türleri (URL için olanı `-` ve `_` kullanır) dolguyu atabilir.

```bash
echo -n 'merhaba' | base64        # bWVyaGFiYQ==
echo 'bWVyaGFiYQ==' | base64 -d   # merhaba
```

CyberChef gibi araçlarda yön önemlidir: **From Base64** çözer, **To Base64** bir kez daha kodlar.

Aynı kural sayılarda da geçerli: **From Decimal** `97`'yi `a` yapar, **To Decimal** `a`'yı `97` yapar. Sayının başında `0x` varsa onluk değil onaltılıktır, o zaman **From Hex**.

## <img src="../../gorseller/rehber/baslik-sayilar.svg" alt="Onaltılık ve ikili" width="100%">

Baştaki `0x`, sayının parçası değil, "bu sayı onaltılık (hexadecimal)" işaretidir. Onaltılıkta `0-9` sonrası `A-F` (10-15) gelir.

| Onaltılık | Onluk | Karakter (ASCII) |
| --- | --- | --- |
| `0x1F` | 31 | yazdırılamaz |
| `0x41` | 65 | `A` |
| `0x61` | 97 | `a` |

İkiliye çevirirken basamak değerlerini diz, toplama girene `1`, girmeyene `0` yaz. Örnek, 13:

| 8 | 4 | 2 | 1 |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 1 |

8 + 4 + 1 = 13, yani `1101`.

## <img src="../../gorseller/rehber/baslik-rot13.svg" alt="ROT13" width="100%">

Her harfi alfabede 13 ileri kaydırır. İngiliz alfabesinde 26 harf olduğu için aynı işlemi iki kez uygulamak yazıyı geri getirir. Rakamlar ve işaretler değişmez.

```bash
echo 'Merhaba' | tr 'A-Za-z' 'N-ZA-Mn-za-m'   # Zreunon
```

## <img src="../../gorseller/rehber/baslik-hash-nasil.svg" alt="Hash ve karşılaştırma" width="100%">

Aynı girdi her zaman aynı hash'i verir, tek harf değişse sonuç bambaşka olur. Hash geri çevrilmez; ama bir tahminin hash'ini hesaplayıp eldekiyle **karşılaştırabilirsin**. Parola listesiyle yapılan sözlük saldırısı budur.

```bash
printf 'merhaba' | sha256sum
```

> [!IMPORTANT]
> Bu yüzden kısa ve yaygın parolalar çabuk bulunur. MD5 gibi eski ve hızlı yöntemler parola saklamaya uygun değildir; bunun için salt (her parolaya eklenen rastgele değer) kullanan, bilerek yavaş yöntemler seçilir: Argon2, scrypt, bcrypt.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Kodlama herkesin geri çevirebileceği bir yazım biçimi, şifreleme anahtarla açılan bir kilit, hash ise geri dönüşü olmayan bir parmak izidir. Önce hangisine baktığını anla, sonra araç seç.
