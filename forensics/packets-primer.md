<p align="center"><img src="../gorseller/packets-primer.svg" alt="Packets Primer" width="100%"></p>

<img src="../gorseller/etiket/medium.svg" alt="Medium"> <img src="../gorseller/etiket/forensics.svg" alt="Forensics"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Packets Primer](https://learn.cylabacademy.org/library/286)

> [!NOTE]
> Soru bir ağ kaydı veriyor: `network-dump.flag.pcap`. Bir paket analiz programıyla açıp bayrağı bulmanı istiyor.

## 🔴 Adım 1: Wireshark'ta aç

`.pcap`, ağdan geçen paketlerin kaydıdır. Wireshark ile açılır:

```bash
cd ~/Downloads
wireshark network-dump.flag.pcap
```

İlk akla gelen, kelimeyi doğrudan aramak. Filtre çubuğuna şunu yaz:

```text
frame contains "academy"
```

Hiç paket kalmıyor. Bu, bayrak yok demek değil: `frame contains` yazdığını tek paketin içinde birebir arar.

## 🟢 Adım 2: Konuşmayı birleştir

TCP bir konuşmayı küçük paketlere bölüp gönderir. Tamamını okumak için paketleri birleştirmek gerekir:

1. Filtreyi temizle.
2. Bir TCP paketine sağ tıkla.
3. **Follow → TCP Stream** seç.

Açılan pencere o konuşmanın bütün verisini sırayla, tek metin gibi gösterir. Kırmızı bir tarafın, mavi öbür tarafın gönderdiği.

## 🚩 Adım 3: Bayrak

Bayrak açılan pencerede:

`academy{...}`
