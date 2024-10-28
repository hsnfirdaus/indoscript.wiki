Operator untuk membandingkan dua isi dengan tipe data yang sama.

## Daftar Operator

Digunakan untuk tipe data boolean, bilangan, dan teks:

- Sama Dengan (==)
- Tidak Sama Dengan (!=)

Digunakan khusus untuk tipe data bilangan:

- Lebih Dari (>)
- Kurang Dari (<)
- Lebih Dari Sama Dengan (>=)
- Kurang dari Sama Dengan (<=)

Contohnya:

```js
var sama = "TEKS1" == "TEKS2";
var lebihDari = 20 > 30;
```

## Negasi

Negasi digunakan untuk membalik hasil boolean, cukup mengguanakan simbol (!) di depan boolean yang akan dibalik.
Contohnya:

```js
var umur = 20;
var apakahMuda = umur < 30;
var apakahTua = !apakahMuda;
```

## Dan Atau

Kata kunci `dan`, dan `atau` digunakan untuk membandingkan dua buah boolean.
Contoh Penggunaannya:

```js

var tua = salah;
var muda = salah;
var umur = 20;

jika ( (tua == salah dan muda == benar) atau umur < 30 ){
    cetakBr("MUDA");
}

```
