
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
3. Jika sisa hasil bagi angka dengan 2 adalah 0,  maka tampilkan genap
5. Jika tidak  , maka tampilkan ganjil
5. selesai

## Algoritma menghitung luas dan lingkaran ##

1. Mulai
2. masukan nilai jari jari lingkaran,  yang akan dihitung .
3. Memproses nilai jari jari lingkaran menggunakan konstanta dengan dua rumus utama yaitu Luas dan Lingkaran
4. Jika nilai luas dan keliling sudah dihitung , maka tampilkan.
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

```mermaid

flowchart LR
    A((Mulai)) --> B[/ r/]
    B --> C["L = π * r * r<br/>K = 2 * π * r"]
    C --> D[/L, K/]
    D --> E(((Selesai)))


```

### PSEUDOCODE ###

``` pseudocode
DECLARE  angka : INTEGER
    INPUT angka
    IF (angka % 2 == 0) THEN
        PRINT "genap"
    ELSE
        PRINT "ganjil"
    ENDIF

```

```pseudocode

DECLARE r : INTEGER 

CONST phi = 3.14
INPUT r

luas = phi * r * r
keliling = 2 * phi * r

IF (luas != NULL && keliling != NULL) THEN PRINT luas,keliling
ENDIF