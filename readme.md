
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
3. Jika sisa hasil modulus angka dengan 2 adalah 0,  maka tampilkan genap
5. Jika tidak  , maka tampilkan ganjil
5. selesai

## Algoritma menghitung luas dan lingkaran ##

1. Mulai
2. masukan nilai jari jari lingkaran,  yang akan dihitung .
3. Jika nilai jari jari lingkaran di modulus 7 sama dengan 0 maka nilai PI 22/7 
4. Jika tidak , maka nilai PI 3.14
5. menhitung luas lingkaran dengan rumus kuadrat jari jaring lingkarang dikalikan dengan PI
6. Menghitung keliling lingkaran dengan rumus 2 dikali PI dikali jari jari lingkaran .
7. menampilkan luas dan keliling lingkaran.
8. selesai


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

flowchart TD
    A((Mulai)) --> B[/ r/]
    B --> C{r % 7 == 0?}
    C -->|ya| D[ PI 22/7]
    C -->|Tidak | E[ PI 3.14]
    D -->F["L = π * r * r"]
    E --> F
    F --> G["K = 2 * π * r"]
    G --> H[/L, K/]
    H --> I(((Selesai)))


```

### PSEUDOCODE ###

``` pseudocode
DECLARE  angka : INTEGER
    INPUT angka
    IF (angka MOD 2 == 0) THEN
        PRINT "genap"
    ELSE
        PRINT "ganjil"
    ENDIF

```

```pseudocode

DECLARE r : INTEGER 
DECLARE phi : REAL
DECLARE L : REAL
DECLARE K : REAL
 
INPUT r

IF (r MOD 7 = 0) THEN 
    phi <- 22/7
ELSE 
    phi <- 3.14
ENDIF

L = phi * r * r
K = 2 * phi * r

OUTPUT L , K

