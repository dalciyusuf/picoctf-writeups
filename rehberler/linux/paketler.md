<p align="center"><img src="../../gorseller/paketler.svg" alt="Paket kurmak ve incelemek" width="100%"></p>

Linux'ta programlar çoğunlukla paketle gelir. Kali ve Debian'da paketin uzantısı `.deb`'dir.

## <img src="../../gorseller/rehber/baslik-kim-kurar.svg" alt="Hangi araç ne zaman?" width="100%">

| Araç | Ne yapar | Örnek |
| --- | --- | --- |
| <img src="../../gorseller/rehber/apt.svg" alt="apt"> | Programı resmî depodan indirip kurar | `sudo apt install steghide` |
| <img src="../../gorseller/rehber/dpkg.svg" alt="dpkg"> | Eldeki `.deb` dosyasıyla çalışır | `dpkg -I program.deb` |
| <img src="../../gorseller/rehber/gem.svg" alt="gem"> | Ruby ile yazılmış programı kurar | `sudo gem install zsteg` |

## <img src="../../gorseller/rehber/baslik-paket-bak.svg" alt="Kurmadan bakmak" width="100%">

```bash
dpkg -I program.deb
dpkg -c program.deb
```

| Seçenek | Ne yapar |
| --- | --- |
| `-I` (büyük) | Bilgi: adı, sürümü, açıklaması |
| `-c` | Paketin içindeki dosyaları listeler |
| `-i` (küçük) | **Kurar** |

Çıktıda önce `Package:` (adı) ve `Description:` (ne işe yaradığı) satırlarına bak.

> [!WARNING]
> Nereden geldiğini bilmediğin `.deb` dosyasını kurma. Adını `-I` ile öğren, aynı programı `apt` ile depodan al.

## <img src="../../gorseller/rehber/baslik-root-ev.svg" alt="sudo ile açınca dosya nereye gider?" width="100%">

`sudo` programı root kullanıcısı olarak çalıştırır. O programda "Desktop" artık root'un masaüstüdür:

| | Ev klasörü |
| --- | --- |
| Sen | `/home/<kullanıcı>` |
| root | `/root` |

`/root` normal kullanıcıya kapalıdır, girince `Permission denied` gelir. Dosyan orada kaldıysa:

```bash
sudo ls /root/Desktop
sudo cp /root/Desktop/dosya.txt ~/Desktop/
sudo chown $USER ~/Desktop/dosya.txt
```

`cp` kopyalar, `chown` dosyanın sahibini değiştirir. Nerede olduğunu `pwd` söyler.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Depodan kurmak için `apt`, eldeki pakete bakmak için `dpkg -I`. `sudo`'yu yalnız gerektiğinde kullan.
