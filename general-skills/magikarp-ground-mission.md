<p align="center"><img src="../gorseller/magikarp-ground-mission.svg" alt="Magikarp Ground Mission" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Magikarp Ground Mission](https://learn.cylabacademy.org/library/189)

> [!NOTE]
> Soru bir sunucuya SSH ile bağlanmanı istiyor. Bayrak üç parçaya bölünmüş, her parça başka bir klasörde.

## 🔴 Adım 1: Bağlan

**Launch Instance**'a bas. Kullanıcı adı, sunucu, port ve şifre soru sayfasında çıkıyor:

```bash
ssh ctf-player@<sunucu> -p <port>
```

## 🟢 Adım 2: İlk parça

```bash
ls
cat 1of3.flag.txt
cat instructions-to-2of3.txt
```

İlk dosya bayrağın başını veriyor, ikincisi sıradaki yeri söylüyor: her şeyin kökü, kısaca `/`.

## 🟢 Adım 3: İkinci parça

`/` kök klasör, bütün klasörlerin en üstü:

```bash
cd /
ls
cat 2of3.flag.txt
cat instructions-to-3of3.txt
```

Talimat bu sefer eve dönmeni söylüyor, kısaca `~`.

## 🟢 Adım 4: Üçüncü parça

`~` kendi ev klasörün:

```bash
cd ~
ls
cat 3of3.flag.txt
```

## 🚩 Adım 5: Bayrak

Üç parçayı sırayla, arada boşluk bırakmadan birleştir: `academy{...}`

Son dosyanın sonunda satır sonu yok, o yüzden `}` işaretinin hemen arkasına komut satırı yapışıyor. `ctf-player@...` kısmı bayrağa dahil değil.

## 💡 Başka yol

Klasöre hiç girmeden de okuyabilirsin:

```bash
cat /2of3.flag.txt
cat ~/3of3.flag.txt
```

> [!TIP]
> `/` ile `/root` aynı yer değil. `/` kök klasör, `/root` ise root kullanıcısının ev klasörü.
