<p align="center"><img src="../../gorseller/cisco-parolalar.svg" alt="Cisco IOS parolaları" width="100%"></p>

Cisco cihazlarda `enable` komutu yönetici moduna (privileged EXEC) geçirir. Bu geçişi koruyan parola iki komutla tanımlanabilir.

## <img src="../../gorseller/rehber/baslik-uc-komut.svg" alt="Üç komut" width="100%">

| Komut | Ne yapar | Config'te nasıl durur |
| --- | --- | --- |
| <img src="../../gorseller/rehber/enable-password.svg" alt="enable password"> | Eski yöntem | Düz metin |
| <img src="../../gorseller/rehber/enable-secret.svg" alt="enable secret"> | Önerilen yöntem | Tek yönlü hash (type 5 MD5; yeni sürümlerde varsayılan type 9, scrypt) |
| <img src="../../gorseller/rehber/password-encryption.svg" alt="service password-encryption"> | Config'teki düz metin parolaları gizler | Type 7, kolayca geri çevrilir |

```text
Router(config)# enable secret Ornek-Parola-Degistir
```

İki komut birden tanımlıysa **`enable secret` geçerlidir**, `enable password` yok sayılır.

Config'te şuna benzer satırlar görebilirsin:

```text
enable secret 9 $9$....
enable password 7 ....
```

Bunlar senin yazacağın komutlar değil, cihazın **gösterimidir**: rakam parolanın hangi yöntemle saklandığını, sonrası da dönüştürülmüş halini belirtir. Parola koyarken yalnız `enable secret <parola>` yazarsın.

## <img src="../../gorseller/rehber/baslik-duz-metin.svg" alt="Düz metin neden risk?" width="100%">

"Config'i görmek için zaten yetki gerekiyor" diye düşünülebilir. Ama config cihazda kalmaz: yedek sunucusuna kopyalanır, e-postayla gönderilir, destek kaydına eklenir. Dosyayı ele geçiren düz metin parolayı okur.

> [!WARNING]
> `service password-encryption` yalnız omuz üstünden bakana karşı korur. Type 7 parolalar hazır araçlarla çözülür. Ağdan geçen parolayı da korumaz; uzaktan yönetimde Telnet yerine SSH kullan.

## <img src="../../gorseller/rehber/baslik-iki-config.svg" alt="İki ayrı config" width="100%">

| | <img src="../../gorseller/rehber/running-config.svg" alt="running-config"> | <img src="../../gorseller/rehber/startup-config.svg" alt="startup-config"> |
| --- | --- | --- |
| Nerede | RAM | Kalıcı bellek (NVRAM) |
| Ne işe yarar | Şu an çalışan ayarlar | Açılışta yüklenen ayarlar |
| Yeniden başlayınca | Kaydedilmeyen değişiklik kaybolur | Korunur |

Girdiğin komut hemen `running-config`'e işler. Kalıcı olması için:

```text
Router# copy running-config startup-config
```

> [!TIP]
> Yeni parolayı kaydetmeden önce ayrı bir oturumda dene. Yanlış yazdıysan, kaydetmediğin sürece yeniden başlatma eski ayarı geri getirir.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Parola için `enable secret` kullan; `service password-encryption` güçlü koruma değil, yalnız gizlemedir. Yaptığın ayarı kaydetmezsen yeniden başlayınca gider.
