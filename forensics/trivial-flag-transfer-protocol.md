<p align="center"><img src="../gorseller/trivial-flag-transfer-protocol.svg" alt="Trivial Flag Transfer Protocol" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Trivial Flag Transfer Protocol](https://learn.cylabacademy.org/library/103)

> [!NOTE]
> Soru bir ağ kaydı veriyor: `tftp.pcapng`. Bayrağı nasıl taşıdıklarını bulmanı istiyor.

## 🔴 Adım 1: Taşınan dosyaları çıkar

Sorunun adı ipucu: TFTP, yani Trivial File Transfer Protocol. Dosya taşıyan çok basit bir protokol, şifreleme yapmaz. Trafiği kaydeden, taşınan dosyaları da geri çıkarabilir.

Kaydı Wireshark'ta aç (`sudo` gerekmez) ve şu yolu izle: **File → Export Objects → TFTP → Save All**.

`sudo` ile açarsan dosyalar senin masaüstüne değil root'unkine gider.

## 🟠 Adım 2: Metinleri oku

Kaydettiğin klasörde hepsinin türüne bak:

```bash
file *
```

İki metin dosyası, birkaç `.bmp` resim ve bir Debian paketi (`program.deb`) var. Metinler anlamsız harflerden oluşuyor. İkisini de [CyberChef](https://gchq.github.io/CyberChef/)'te `ROT13`'ten geçir:

- **Talimat:** TFTP trafiği şifrelemiyor, bayrağı saklamanın bir yolunu bul.
- **Plan:** Programı kullandım, bir parolayla sakladım, fotoğraflara bak. Parola da cümlenin içinde yazıyor.

## 🟢 Adım 3: Programı tanı

Plandaki program o Debian paketi. Kurmadan ne olduğuna bak:

```bash
dpkg -I program.deb
```

`Package:` satırında `steghide` yazıyor. Açıklaması, bir dosyayı `bmp` gibi dosyaların içine gizlediğini söylüyor. Elimizdeki resimler de `.bmp`, parça tamam.

Paketteki dosyayı değil, Kali'nin deposundakini kur:

```bash
sudo apt install steghide
```

Sonra resimleri sırayla dene, parolayı sorunca plandaki kelimeyi gir:

```bash
steghide extract -sf <resim>.bmp
```

`could not extract any data with that passphrase` derse o resim değil, sıradakine geç. Doğru resimde `flag.txt` oluşur.

## 🚩 Adım 4: Bayrak

```bash
cat flag.txt
```

`academy{...}`

Araçların ayrıntısı rehberlerde: [Gizli veri](../rehberler/guvenlik/gizli-veri.md), [Wireshark'ta okumak](../rehberler/ag/wireshark-okumak.md), [Paketler](../rehberler/linux/paketler.md).
