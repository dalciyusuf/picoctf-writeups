<p align="center"><img src="../gorseller/wireshark-doo-dooo-do-doo.svg" alt="Wireshark doo dooo do doo..." width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Wireshark doo dooo do doo...](https://learn.cylabacademy.org/library/115)

> [!NOTE]
> Soru bir ağ kaydı veriyor: `shark1.pcapng`. Açıklama yok, yalnız bayrağı bulup bulamayacağını soruyor.

## 🔴 Adım 1: Kelimeyi ara

Kaydı Wireshark'ta aç ve filtreye yaz:

```text
frame contains "academy"
```

Boş döner. Kayıtta 900'den fazla paket var, çoğu HTTP. Tek tek gezmek uzun sürer, işe yarar bir şey de kolay göze çarpmaz.

## 🟢 Adım 2: Kelimenin kodlanmış hâlini ara

`frame contains` yazdığını birebir arar. Bayrak kodlanmışsa düz arama onu bulamaz. İlk denenecek kodlama en basiti: ROT13. Her harfi alfabede 13 ileri kaydırır.

[CyberChef](https://gchq.github.io/CyberChef/)'te `ROT13` işlemine `academy` yaz, `npnqrzl` çıkar. Şimdi bunu ara:

```text
frame contains "npnqrzl"
```

Paket bulunur. Sağ tıkla, **Follow → TCP Stream** de. Metnin içinde süslü parantezli, harfleri anlamsız bir satır var.

## 🚩 Adım 3: Bayrak

O satırı kopyala ve CyberChef'te yine `ROT13`'e ver. ROT13'te aynı işlem geri de çözer. Satır `The flag is` diye başlar, devamında bayrak gelir:

`academy{...}`

Rakamlar, `_` ve süslü parantez değişmez. Sonda `\n` görürsen alma, o yalnız "alt satıra geç" işareti.
