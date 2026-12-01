
# ALGORITMA #

## Cara untuk memindahkan air di dalam gelas kopi dan teh # 

1. Mulai
2. siapkan gelas penampung untuk menampung 
3. tuangkan kopi pada gelas kopi  ke gelas penampung
4. lalu tuangkan  gelas teh  ke gelas kopi 
5. setelah itu tuangkan kopi yang terdapat pada gelas penampung   ke gelas teh .
6. selesai

## Membuat Algoritma menentukan bilangan ganjil genap ##

1. Mulai.
2. Masukan angka
3. jika bilangan bulat itu bisa dibagi dua maka bilangan tersebut adalah bilangan genap
4. jika bilangan bulat tersebut jika dibagi terdapat sisa maka bilangan bulat tersebut adalah ganjil
5. selesai

## Algoritma menghitung luas dan lingkaran ##

1. Mulai
2. tentukan nilai jari jari atau diameter , jika sudah diketahui bagi dua untuk mendapatkan jari jari
3. Pilih nilai pendekatan , jika jari jari atau diameter kelipatan 7 ,  bukan kelipatan 7.
4. hitung pangkat dan kalikan
5. selesai


### Flowchart ###

``` mermaid

flowchart TD
    A((Mulai)) --> B[/Masukkan Angka/]
    B --> C{Genap atau Ganjil?}
    C -->|Habis dibagi 2| D[Tampilkan Genap]
    C -->|Sisa 1| E[Tampilkan Ganjil]
    D --> F(((Selesai)))
    E --> F

```