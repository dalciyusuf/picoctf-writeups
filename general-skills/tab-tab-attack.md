<p align="center"><img src="../gorseller/tab-tab-attack.svg" alt="Tab, Tab, Attack" width="100%"></p>

<img src="../gorseller/etiket/easy.svg" alt="Easy"> <img src="../gorseller/etiket/general-skills.svg" alt="General Skills"> <img src="../gorseller/etiket/picoctf.svg" alt="picoCTF">

**CTF linki:** [Tab, Tab, Attack](https://learn.cylabacademy.org/library/176)

> [!NOTE]
> Soru bir zip veriyor. İçinde uzun adlı, iç içe klasörler var; bunları elle yazmak yerine **Tab** ile tamamlamanı istiyor.

## 🟡 Adım 1: Zip'i aç

Zip'in olduğu klasörde `unzip Add` yazıp **Tab**'a bas, adın gerisi kendisi gelir:

```bash
unzip Addadshashanammu.zip
```

## 🟢 Adım 2: En dibe in

İç içe 7 klasör var. Önce ilkine gir:

```bash
cd Addadshashanammu
```

Sonra `cd ` yazıp **Tab**'a basmaya devam et. Her basışta bir klasör daha ekleniyor, kalan altısı tek satırda tamamlanıyor:

```bash
cd Almurbalarammi/Ashalmimilkala/Assurnabitashpi/Maelkashishi/Onnissiralis/Ularradallaku
```

## 🟢 Adım 3: Programı çalıştır

`ls` yazınca iki dosya çıkıyor: `fang-of-haynekhtnamet` ve `fang-of-haynekhtnamet.c`. Uzantısız olan program, `.c` olan onun kaynak kodu. `./f` yazıp **Tab** ile tamamla:

```bash
./fang-of-haynekhtnamet
```

İzin hatası verirse önce `chmod +x fang-of-haynekhtnamet`.

## 🚩 Adım 4: Bayrak

Program çalışınca ekranda: `*ZAP!* academy{...}`

## 🔴 Ben nerede takıldım?

- Zip'in içine `cd` ile girmeye çalıştım. Zip klasör değil, önce açmak gerekiyor.
- `./` neden lazım, oturmamıştı. Sadece adını yazarsan Linux onu `ls` gibi hazır bir komut sanıp sistemde arar. `./` "bu klasördeki dosyayı çalıştır" demek.
