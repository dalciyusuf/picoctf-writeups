<p align="center"><img src="../../gorseller/python-kodu-okumak.svg" alt="Python kodu okumak" width="100%"></p>

Bir betiği anlamak için her satırını sırayla çözmek gerekmez. Ne aradığını bilirsen kod kısalır.

## <img src="../../gorseller/rehber/baslik-nereden.svg" alt="Nereden başlanır?" width="100%">

Program bir şeyi kabul ya da reddediyorsa, kararı veren **karşılaştırma satırını** bul (`if ... ==`). Sonra geriye git: karşılaştırılan değer nereden geldi, onu kim üretti?

```python
dosya = open("renkler.txt")

for satir in dosya:
    renk = satir.strip()
    if renk == "mavi":
        print("Bulundu:", renk)
```

Geriye doğru okuma: `renk` "mavi" ile karşılaştırılıyor. `renk`, `satir`'ın temizlenmiş hali. `satir` da dosyadan geliyor.

```bash
python3 betik.py
```

## <img src="../../gorseller/rehber/baslik-yapi-taslari.svg" alt="Yapı taşları" width="100%">

| Parça | Ne yapar |
| --- | --- |
| `=` | Değer atar: `renk = "mavi"` |
| `==` | Eşit mi diye sorar: `renk == "mavi"` |
| <img src="../../gorseller/rehber/if.svg" alt="if"> | Koşul doğruysa altındaki girintili satırları çalıştırır |
| <img src="../../gorseller/rehber/for.svg" alt="for"> | Bir listenin ya da dosyanın elemanlarını tek tek gezer |
| <img src="../../gorseller/rehber/open.svg" alt="open"> | Dosyayı açar; ad tırnak içinde yazılır |
| <img src="../../gorseller/rehber/strip.svg" alt="strip"> | Yazının başındaki ve sonundaki boşlukları, satır sonunu (`\n`) atar |

Dosyadan okunan satırın sonunda görünmeyen bir `\n` vardır. `strip()` yapılmazsa `"mavi\n"` ile `"mavi"` eşit çıkmaz.

## <img src="../../gorseller/rehber/baslik-karakter.svg" alt="Karakterler ve sayma" width="100%">

<img src="../../gorseller/rehber/chr.svg" alt="chr"> bir sayıyı karaktere çevirir. `0x` sayının onaltılık yazıldığını söyler:

```python
print(chr(0x41))              # A
print(chr(0x41) + chr(0x42))  # AB
```

Python saymaya **0'dan** başlar:

```python
kelime = "python"
print(kelime[0])   # p  (ilk karakter)
print(kelime[4])   # o  (beşinci karakter)
```

## <img src="../../gorseller/rehber/baslik-hata-okumak.svg" alt="Hata mesajını okumak" width="100%">

Hata mesajını **son satırdan** okumaya başla: hatanın türünü ve nedenini orada yazar. Üstteki satırlar nerede olduğunu gösterir.

```text
Traceback (most recent call last):
  File "betik.py", line 2, in <module>
    print(renkk)
          ^^^^^
NameError: name 'renkk' is not defined. Did you mean: 'renk'?
```

| Hata | Sık nedeni |
| --- | --- |
| `NameError` | O adda bir şey yok; çoğunlukla yazım hatası |
| `SyntaxError` | Yazım kuralı bozuk; ör. `if` içinde `==` yerine `=`, eksik `:` |
| `IndentationError` | Girinti yanlış |
| `FileNotFoundError` | Dosya adı ya da klasör yanlış |

Python'da satır başındaki boşluk "bu satır üsttekinin içinde" demektir. `unexpected indent` görürsen o satırda fazladan boşluk vardır. Hatanın söylediği satıra doğrudan gitmek için: `nano +20 betik.py` dosyayı 20. satırda açar.

## <img src="../../gorseller/rehber/baslik-kisaca.svg" alt="Kısaca" width="100%">

Karşılaştırma satırını bul ve değerin izini geriye doğru sür. Hata alırsan önce son satırı ve satır numarasını oku.
