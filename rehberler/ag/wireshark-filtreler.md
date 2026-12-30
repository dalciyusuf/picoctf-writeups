<p align="center"><img src="../../gorseller/wireshark-filtreler.svg" alt="Wireshark filtreleri" width="100%"></p>

Wireshark ağ kartından geçen paketleri kaydedip gösteren bir araçtır. İki tür filtresi vardır ve yazımları birbirinden farklıdır. Yalnız izin verilen ağda kayıt al.

## <img src="../../gorseller/rehber/baslik-iki-filtre.svg" alt="İki ayrı filtre" width="100%">

| | <img src="../../gorseller/rehber/capture-filter.svg" alt="Capture filter"> | <img src="../../gorseller/rehber/display-filter.svg" alt="Display filter"> |
| --- | --- | --- |
| Ne zaman | Kayıttan **önce** | Kayıttan **sonra** |
| Uymayan paket | Dosyaya hiç girmez | Dosyada durur, yalnız gizlenir |
| Nereye yazılır | Açılış ekranındaki arayüz listesinin üstüne | Paket listesinin üstündeki çubuğa |

| Ne istiyorsun | Capture filter | Display filter |
| --- | --- | --- |
| Yalnız DNS | `port 53` | `dns` |
| Tek bir IP | `host 192.168.0.23` | `ip.addr == 192.168.0.23` |
| Web portları | `tcp port 80 or tcp port 443` | `tcp.port in {80, 443}` |

```text
tcp.port in {80, 443, 8080}
frame contains "google"
frame matches "google"
```

Port listesinde **virgül** gerekir (Wireshark 4.0'dan beri), aranan kelime **tırnak** içine yazılır. `contains` büyük küçük harfi ayırır, `matches` ayırmaz. Şifreli içerik bu yolla okunamaz.

Emin değilsen geniş kaydet, sonra süz: kayda girmeyen paket geri gelmez.

## <img src="../../gorseller/rehber/baslik-nereden-yakala.svg" alt="Neyi görebilirsin?" width="100%">

- **Promiscuous mode:** kart normalde kendisine gelmeyen frame'leri atar; bu mod onları da Wireshark'a verir. Yine de switch başkasının trafiğini çoğunlukla senin portuna göndermez.
- **Loopback:** bilgisayarın kendi kendine konuşması (`127.0.0.1`). Windows'ta Npcap ile gelen "Adapter for loopback traffic capture" arayüzünden yakalanır.

| | <img src="../../gorseller/rehber/span.svg" alt="SPAN"> | <img src="../../gorseller/rehber/tap.svg" alt="Tap"> |
| --- | --- | --- |
| Nedir | Switch ayarı: bir portun kopyasını başka porta yollar | Kablonun arasına takılan fiziksel cihaz |
| Artısı | Ek cihaz istemez, kesinti olmaz | Switch'ten bağımsız, daha eksiksiz kayıt |
| Eksisi | Yoğunlukta paket düşebilir, bozuk frame'ler gelmeyebilir | Maliyet; takarken kısa kesinti |

## <img src="../../gorseller/rehber/baslik-cevapsiz-syn.svg" alt="Cevapsız SYN" width="100%">

SYN, TCP bağlantısını başlatan ilk pakettir. Cevap olarak SYN-ACK beklenir. Yalnız ilk SYN'leri görmek için:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Cevap yoksa istemci kaydında hep aynı şey görünür: tekrarlanan SYN. Ayırmak için **iki uçta aynı anda** kayıt al:

| Sunucu tarafındaki kayıt | Sorun nerede |
| --- | --- |
| SYN hiç gelmemiş | Gidiş yolunda kayboldu (ör. firewall) |
| SYN gelmiş, SYN-ACK çıkmamış | Sunucuda |
| SYN-ACK çıkmış, istemciye ulaşmamış | Dönüş yolunda kayboldu |

## <img src="../../gorseller/rehber/baslik-dosya-bicimi.svg" alt="Kayıt dosyası" width="100%">

| Biçim | Fark |
| --- | --- |
| <img src="../../gorseller/rehber/pcap.svg" alt="pcap"> | Eski ve sade; hemen her araç okur |
| <img src="../../gorseller/rehber/pcapng.svg" alt="pcapng"> | Wireshark'ın varsayılanı; birden çok arayüzü ve paket yorumlarını da saklar |

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Capture filter neyin kaydedileceğini, display filter neyin gösterileceğini belirler. Bir paketi görmüyorsan önce filtreye, sonra yakalama noktasının o trafiği görüp görmediğine bak.
