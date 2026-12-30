<p align="center"><img src="../../gorseller/switch-ve-mac.svg" alt="Switch ve MAC adresi" width="100%"></p>

Bir paket iki adres taşır: **MAC adresi** (ağ kartının yerel ağdaki adresi) ve **IP adresi** (cihazın ağlar arası adresi). İkisi farklı mesafeler için kullanılır.

## <img src="../../gorseller/rehber/baslik-mac-ip.svg" alt="Hedef MAC ve hedef IP" width="100%">

```mermaid
flowchart LR
    A[PC1] --> S[SW1<br>switch] --> R[R1<br>router] --> B[Sunucu<br>başka ağda]
    classDef uc fill:#1D6FE0,stroke:#1D6FE0,color:#ffffff
    classDef sw fill:#0F7B63,stroke:#0F7B63,color:#ffffff
    classDef rt fill:#8A0D22,stroke:#8A0D22,color:#ffffff
    class A,B uc
    class S sw
    class R rt
```

PC1, hedefin başka bir ağda olduğunu görünce veriyi **default gateway**'e (ağdan çıkış kapısı olan router) verir:

| Yol parçası | Kaynak ve hedef MAC | Kaynak ve hedef IP |
| --- | --- | --- |
| PC1'den R1'e | PC1 → **R1** | PC1 → Sunucu |
| R1'den Sunucu'ya | R1 → Sunucu | PC1 → Sunucu |

- **Hedef IP son cihazındır**, çünkü paketin varacağı yeri söyler ve yol boyunca aynı kalır (NAT yapılan yerler hariç).
- **Hedef MAC bir sonraki durağındır.** MAC adresi yalnız o yerel ağda geçerlidir. Router frame'i (MAC başlıklı zarfı) açar ve sonraki ağ için yenisini yazar.
- PC1 router'ın MAC adresini ARP ile ("bu IP kimde?" sorusu) öğrenir.

**Switch neden hop sayılmaz?** Hop, paketin bir router'dan sonrakine geçtiği duraktır. Switch frame'in MAC adreslerine bakıp doğru porta iletir; adresleri ve IP paketini değiştirmez. Posta yolundaki tasnif rafı gibidir: zarf açılmaz, yeni zarf yazılmaz.

## <img src="../../gorseller/rehber/baslik-mac-tablosu.svg" alt="Switch nasıl öğrenir?" width="100%">

Switch gelen her frame'in **kaynak** MAC adresini ve geldiği portu tablosuna yazar. İletirken **hedef** MAC'e bakar:

| Durum | Switch ne yapar |
| --- | --- |
| <img src="../../gorseller/rehber/known-unicast.svg" alt="Known unicast"> Hedef tek bir cihaz ve tabloda var | Yalnız o porta yollar |
| <img src="../../gorseller/rehber/unknown-unicast.svg" alt="Unknown unicast"> Hedef tek bir cihaz ama tabloda yok | Geldiği port dışında aynı VLAN'daki tüm portlara yollar (flooding) |
| <img src="../../gorseller/rehber/broadcast.svg" alt="Broadcast"> Hedef herkes (`FFFF.FFFF.FFFF`) | Aynı şekilde tüm portlara yollar |

Bilinmeyen cihaz cevap verince switch onun portunu da öğrenir. Kullanılmayan kayıtlar bir süre sonra silinir.

## <img src="../../gorseller/rehber/baslik-ayni-lan.svg" alt="Aynı LAN içinde" width="100%">

PC1 ile PC2 aynı ağdaysa router'a gerek yoktur: hedef MAC doğrudan **PC2**'nindir ve switch frame'i PC2'nin portuna iletir.

> [!NOTE]
> Bu trafik router'dan ve oradaki güvenlik cihazından geçmez. Bu yüzden her bilgisayarda ayrıca host-based firewall (cihazın kendi güvenlik duvarı) bulunması gerekir.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

IP adresi son varış yerini, MAC adresi bir sonraki durağı gösterir. Switch kaynak adreslerden öğrenir, hedef adrese göre iletir ve frame'i değiştirmez.
