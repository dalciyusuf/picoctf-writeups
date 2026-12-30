<p align="center"><img src="../../gorseller/buffer-overflow.svg" alt="Buffer overflow" width="100%"></p>

Buffer (tampon), programın veri koymak için ayırdığı sabit boyutlu bellek alanıdır. Overflow (taşma), bu alana sığandan fazlasını yazmaktır. Bu rehber kavramı ve korunmayı anlatır.

## <img src="../../gorseller/rehber/baslik-kutu.svg" alt="16 baytlık kutu" width="100%">

`char ad[16];` yan yana 16 gözlü bir raf gibidir. Her göz 1 bayt tutar. Raf dolunca fazlası kaybolmaz, **yandaki rafa** yazılır.

C dilinde yazının bittiğini sondaki `\0` (null karakteri) gösterir ve o da bir göz kaplar. Yani 16'lık kutuya en çok 15 harf sığar. Türkçe `ş`, `ğ`, `ı` gibi harfler UTF-8'de 2 bayt tutar.

| Fonksiyon | Sorun |
| --- | --- |
| <img src="../../gorseller/rehber/gets.svg" alt="gets"> | Klavyeden okur, kutunun boyunu hiç bilmez. C11 standardından çıkarılmıştır. |
| <img src="../../gorseller/rehber/strcpy.svg" alt="strcpy"> | Kopyalar, hedef yeterli mi diye bakmaz. |

```c
/* GÜVENSİZ: uzunluk denetimi yok */
char ad[16];
strcpy(ad, girdi);
```

## <img src="../../gorseller/rehber/baslik-tasma.svg" alt="Taşınca ne olur?" width="100%">

Bir fonksiyon çağrılınca, iş bitince nereye dönüleceği (**dönüş adresi**) çoğunlukla yerel kutularla aynı bellek bölgesinde, yığında (stack) durur. Taşan veri bu bilgiyi ezebilir. Program geçersiz bir adrese gitmeye çalışır ve çöker.

Taşma her zaman hemen çökme yaratmaz; bazen program sessizce yanlış çalışır. Saldırganlar için asıl fırsat da programın akışını değiştirebilmektir.

<img src="../../gorseller/rehber/sigsegv.svg" alt="SIGSEGV"> (segmentation violation), program erişmemesi gereken belleğe dokununca gönderilen sinyaldir. Özel bir kural yoksa program kapanır ve `Segmentation fault` mesajı görünür.

## <img src="../../gorseller/rehber/baslik-sinyaller.svg" alt="Sinyaller" width="100%">

Sinyal, işletim sisteminin bir programa gönderdiği kısa bildirimdir. `signal(olay, fonksiyon)` çağrısı "bu sinyal gelince bu fonksiyonu çalıştır" demektir.

| Sinyal | Ne zaman gelir |
| --- | --- |
| <img src="../../gorseller/rehber/sigsegv.svg" alt="SIGSEGV"> | Geçersiz bellek erişimi |
| <img src="../../gorseller/rehber/sigint.svg" alt="SIGINT"> | Terminalde `Ctrl+C` |
| <img src="../../gorseller/rehber/sigterm.svg" alt="SIGTERM"> | `kill` komutu: kapanmasını ister |
| <img src="../../gorseller/rehber/sigkill.svg" alt="SIGKILL"> | `kill -9`: zorla kapatır, program bunu yakalayamaz |

## <img src="../../gorseller/rehber/baslik-savunma.svg" alt="Güvenli karşılığı" width="100%">

| Riskli | Güvenli karşılığı |
| --- | --- |
| <img src="../../gorseller/rehber/gets.svg" alt="gets"> | <img src="../../gorseller/rehber/fgets.svg" alt="fgets"> okunacak en fazla boyutu alır |
| <img src="../../gorseller/rehber/strcpy.svg" alt="strcpy"> | <img src="../../gorseller/rehber/snprintf.svg" alt="snprintf"> hedef boyutunu alır, sığmayanı keser |

```c
char ad[16];
fgets(ad, sizeof(ad), stdin);
char hedef[16];
snprintf(hedef, sizeof(hedef), "%s", ad);
```

- Her girdinin uzunluğunu denetle.
- Derleyici uyarılarını ve korumalarını (ör. stack protector) açık tut.
- Beklenmedik uzun girdiler ve sürekli çöken bir servis, izleme tarafında saldırı işareti olabilir.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Buffer overflow, sabit boyutlu kutuya sığandan fazlasını yazmaktır ve yandaki belleği bozar. Korunmanın temeli boyut sınırı alan fonksiyonlar kullanmak ve girdiyi denetlemektir.
