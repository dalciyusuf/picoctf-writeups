<p align="center"><img src="../../gorseller/wireshark-okumak.svg" alt="Wireshark&#x27;ta okumak" width="100%"></p>

Kayıtta yüzlerce paket olabilir ama aslında birkaç konuşma vardır. Paketleri tek tek gezmek yerine önce büyük resme bak, sonra konuşmayı oku.

## <img src="../../gorseller/rehber/baslik-okuma-sirasi.svg" alt="Hangi sırayla?" width="100%">

```mermaid
flowchart LR
    A[Protocol Hierarchy<br>ne var] --> B[Filtre<br>ilgilendiğini ayır] --> C[Follow Stream<br>konuşmayı oku] --> D[Export Objects<br>dosyayı al]
    classDef a fill:#6D4AFF,stroke:#6D4AFF,color:#ffffff
    classDef b fill:#1D6FE0,stroke:#1D6FE0,color:#ffffff
    classDef c fill:#0F7B63,stroke:#0F7B63,color:#ffffff
    classDef d fill:#B45309,stroke:#B45309,color:#ffffff
    class A a
    class B b
    class C c
    class D d
```

| Özellik | Nerede | Ne yapar |
| --- | --- | --- |
| <img src="../../gorseller/rehber/protocol-hierarchy.svg" alt="Protocol Hierarchy"> | Statistics menüsü | Trafikte hangi protokoller var, ne kadar |
| <img src="../../gorseller/rehber/follow-stream.svg" alt="Follow Stream"> | Pakete sağ tık → Follow | Bir konuşmanın paketlerini birleştirir |
| <img src="../../gorseller/rehber/export-objects.svg" alt="Export Objects"> | File menüsü | Taşınan dosyaları diske kaydeder |

## <img src="../../gorseller/rehber/baslik-follow.svg" alt="Konuşmayı birleştirmek" width="100%">

TCP veriyi küçük paketlere bölerek gönderir. Follow, bunları sırayla birleştirip tek metin gibi gösterir: kırmızı istemci, mavi sunucu.

Her konuşmanın bir numarası vardır. Penceredeki Stream sayısını değiştirerek ya da filtreyle gezersin:

```text
tcp.stream eq 0
tcp.stream eq 1
```

HTTP'de yalnız isteğe değil cevaba da bak; bilgi çoğunlukla sunucunun cevabındadır.

## <img src="../../gorseller/rehber/baslik-dosya-cikarmak.svg" alt="Dosya çıkarmak" width="100%">

Şifrelenmeyen protokollerle taşınan dosya, kayıttan geri çıkar: **File → Export Objects**, sonra protokol (HTTP, TFTP, SMB...), sonra **Save All**.

| Protokol | Neden okunur |
| --- | --- |
| HTTP | Şifreleme yok (HTTPS'te var) |
| TFTP | Giriş de şifreleme de yok |

## <img src="../../gorseller/rehber/baslik-arama-bos.svg" alt="Arama boş dönerse" width="100%">

`frame contains` yazdığını birebir arar. Boş dönmesi "yok" demek değildir:

- Büyük küçük harf farklı olabilir.
- Yazı iki pakete bölünmüş olabilir: Follow ile bak.
- Yazı kodlanmış olabilir: kelimenin [ROT13 ya da Base64](../guvenlik/kodlama-ve-hash.md) hâlini ara.

## <img src="../../gorseller/rehber/baslik-hatalar.svg" alt="Sık hatalar" width="100%">

> [!WARNING]
> Kayıt dosyası okurken Wireshark'ı `sudo` ile açma. Kaydettiğin dosyalar root'un klasörüne (`/root`) gider ve sen göremezsin.

Export listesi boşsa durum çubuğuna bak: "No Packets" yazıyorsa dosya açık değildir.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Önce Protocol Hierarchy, sonra filtre, sonra Follow. Dosya taşınmışsa Export Objects. Filtre yazımı için: [Wireshark: yakalama ve filtre](wireshark-filtreler.md).
