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

`cd Add` yazıp **Tab**'a bas. Her basışta bir sonraki klasör ekleniyor, yeni bir şey gelmeyene kadar devam et, sonra Enter.

## 🟢 Adım 3: Programı çalıştır

`ls` yazınca `fang-of-haynekhtnamet` çıkıyor. Bu bir program, `./f` yazıp **Tab** ile tamamla:

```bash
./fang-of-haynekhtnamet
```

İzin hatası verirse önce `chmod +x fang-of-haynekhtnamet`.

## 🚩 Adım 4: Bayrak

Program çalışınca ekranda: `picoCTF{...}`

## 🔴 Ben nerede takıldım?

- Zip'in içine `cd` ile girmeye çalıştım. Zip klasör değil, önce açmak gerekiyor.
- `./` neden lazım, oturmamıştı. Sadece adını yazarsan Linux onu `ls` gibi hazır bir komut sanıp sistemde arar. `./` "bu klasördeki dosyayı çalıştır" demek.
