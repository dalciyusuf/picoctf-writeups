<p align="center"><img src="../gorseller/vault-door-training.svg" alt="vault-door-training" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/reverse-engineering.svg" alt="Reverse Engineering"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [vault-door-training](https://learn.cylabacademy.org/library/7)

> [!NOTE]
> Dr. Evil'in laboratuvarını parolayla açılan kasa kapıları koruyor. Kapıların kaynak kodu ele geçirilmiş, kodu okuyup parolayı bulman isteniyor. Bu ilk kapı, yani bir eğitim kasası. Tek dosya veriliyor: `VaultDoorTraining.java`.

Bu bir tersine mühendislik sorusu: bir programın nasıl çalıştığını inceleyip çözmek.

## 🔴 Adım 1: Dosyayı oku

Dosyayı indirdiğin klasöre geç ve `cat` ile aç. Java kaynak kodu da düz metin:

```bash
cd ~/Downloads
cat VaultDoorTraining.java
```

## 🟡 Adım 2: İki yere bak

İlki, yazdığın parolanın alındığı yer. Program yazdığının başındaki bayrak kalıbını ve sondaki kapanan parantezi kesip yalnız ortasını kontrol ediyor.

İkincisi de kontrolün yapıldığı yer:

```java
public boolean checkPassword(String password) {
    return password.equals("****");
}
```

`equals` "eşit mi" demek, Python'daki `==` gibi. Parola tırnağın içinde açık açık duruyor. Burada `****` yazdım, sen kendi dosyanda gerçeğini göreceksin. [PW Crack 1](../general-skills/pw-crack-1.md) ile aynı mantık.

## 🟢 Adım 3: Bayrağı oluştur

Programı çalıştırmaya gerek yok. Tırnağın içindekini al, bayrak çerçevesinin içine koy.

## 🚩 Adım 4: Bayrak

`academy{...}`

## 💡 Aklında kalsın

Kodun yorumunda da soruluyor: parolayı kaynak koda yazmak güvenli mi? Değil. Kodu eline geçiren herkes parolayı görür.
