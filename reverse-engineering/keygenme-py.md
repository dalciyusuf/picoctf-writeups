<p align="center"><img src="../gorseller/keygenme-py.svg" alt="keygenme-py" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/reverse-engineering.svg" alt="Reverse Engineering"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [keygenme-py](https://learn.cylabacademy.org/library/121)

> [!NOTE]
> Soru açıklama vermiyor, tek dosya var: `keygenme-trial.py`. "Arcane Calculator" adlı bir programın deneme sürümü, menüdeki `c` seçeneği lisans anahtarı istiyor. Doğru anahtarı koddan çıkarmak gerekiyor. O anahtar aynı zamanda bayrak.

Adındaki keygen, anahtar üreten program demek.

## 🔴 Adım 1: Dosyayı oku

Dosyayı indirdiğin klasöre geç ve `cat` ile aç:

```bash
cd ~/Downloads
cat keygenme-trial.py
```

Kod uzun ama çoğu gürültü: yıldız listesi, menü, en alttaki şifreli blok. Bakılacak iki yer var.

## 🟡 Adım 2: Anahtarın kalıbı

En üstte anahtarın üç parçadan oluştuğu görünüyor:

- Baştaki sabit kısım: hazır yazıyor.
- Ortadaki 8 karakter: `xxxxxxxx` diye yer tutucu duruyor. Bulacağımız yer burası.
- Sondaki kapanan parantez: o da hazır.

Orada kullanıcı adı da var: `PATEL`.

## 🟡 Adım 3: Kontrol fonksiyonu

`check_key` fonksiyonunda "Check dynamic part" yorumunun altında 8 tane `if` var. Hepsi şu biçimde:

```python
if key[i] != hashlib.sha256(username_trial).hexdigest()[4]:
```

Yani 8 karakter, `PATEL`'in SHA-256 hash'inden alınıyor. Köşeli parantezdeki sayı, hash'in kaçıncı karakteri olduğunu söylüyor.

Python 0'dan sayar. `[4]` dördüncü değil, beşinci karakter.

Sayılar karışık sırada. Kendi kodundaki `if`'leri yukarıdan aşağı takip et ve karakterleri o sırayla al.

## 🟢 Adım 4: Hash'i bul

[CyberChef](https://gchq.github.io/CyberChef/)'te **SHA2** işlemini seç, Size 256 olsun, girdiye `PATEL` yaz. Hepsi büyük harf, sonunda boşluk ya da yeni satır olmasın.

Terminalde de aynı sonuç çıkar:

```bash
printf 'PATEL' | sha256sum
```

Şimdi 8 karakteri sırayla yan yana koy ve `xxxxxxxx` yerine yaz.

Doğrulamak istersen programı çalıştır, `c` seç ve anahtarı gir:

```bash
python3 keygenme-trial.py
```

Anahtar doğruysa program tam sürümü `keygenme.py` diye kaydediyor.

## 🚩 Adım 5: Bayrak

Girdiğin anahtar bayrağın kendisi:

`academy{...}`

## 🔴 Ben nerede takıldım?

Önce `xxxxxxxx`'i gerçek değer sandım, meğer yer tutucuymuş.

Hash'i alırken kullanıcı adını iki t ile yanlış yazdım, bambaşka bir hash çıktı. Tek harf değişince hash'in tamamı değişiyor.

0'dan saymayı da bir kere karıştırdım.

## 💡 Aklında kalsın

Program anahtarı kontrol etmek için hesabı kendi içinde yapıyorsa, kodu okuyan o hesabı tekrar edip anahtarı üretebilir.
