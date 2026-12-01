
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
3.  menghitung sisa hasil bagi angka dengan 2 menggunakan operator modulus, lalu memeriksa apakah hasilnya sama dengan 0.
4. Jika sisa hasil bagi adalah 0, bilangan dikategorikan sebagai bilangan genap dan hasilnya ditampilkan.
5. Jika sisa hasil bagi bukan 0 , bilangan dikategorikan sebagai bilangan ganjil dan hasilnya ditampilkan .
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
    A((Mulai)) --> B[/ Angka/]
    B --> C{angka%2 == 0 ?}
    C -->|ya| D[/ Genap/]
    C -->|Tidak | E[/ Ganjil/]
    D --> F(((Selesai)))
    E --> F

```