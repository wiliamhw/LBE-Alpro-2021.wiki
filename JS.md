# JavaScript

## Daftar Isi

- [JavaScript](#javascript)
  - [Daftar Isi](#daftar-isi)
  - [Apa itu JavaScript](#apa-itu-javascript)
  - [Cara Kerja JavaScript](#cara-kerja-javascript)
  - [Cara Menggunakan JavaScript](#cara-menggunakan-javascript)
    - [1. Internal](#1-internal)
    - [2. Eksternal](#2-eksternal)
  - [Deklarasi Variabel](#deklarasi-variabel)
  - [Tipe Data pada JavaScript](#tipe-data-pada-javascript)
    - [1. `number`](#1-number)
    - [2. `string`](#2-string)
    - [3. `boolean`](#3-boolean)
    - [4. `array`](#4-array)
    - [5. `object`](#5-object)
  - [Operator pada JavaScript](#operator-pada-javascript)
    - [1. '+' pada `number` dan `string`](#1--pada-number-dan-string)
    - [2. _Strict equality_ dan _strict inequality_](#2-strict-equality-dan-strict-inequality)
  - [Fungsi](#fungsi)
  - [_Document Object Model (DOM)_](#document-object-model-dom)
    - [Definisi](#definisi)
    - [Akses DOM](#akses-dom)
    - [Kegunaan DOM](#kegunaan-dom)
  - [_Event_ dan _Callbacks_](#event-dan-callbacks)
  - [Referensi](#referensi)

## Apa itu JavaScript

Secara sederhana, HTML dan CSS saja belum tentu cukup untuk memenuhi kebutuhan pengguna, terutama dari segi interaktivitas. Oleh karena itu dibuat sebuah bahasa pemrograman yang dapat menambahkan logika-logika pada laman web dan membuatnya interaktif. Bahasa itu adalah JavaScript.

## Cara Kerja JavaScript

JavaScript bekerja dengan sebuah/beberapa script yang dimuat di HTML lalu dieksekusi _line-by-line_ oleh browser atau JS Runtime (NodeJS). Dalam kasus pengembangan front-end, JavaScript dieksekusi oleh browser. JavaScript menjadi spesial karena dapat mengubah apa yang ditampilkan di layar menyesuaikan dengan kebutuhan walaupun laman telah dimuat. Hal itu dapat diwujudkan oleh [_Document Object Model (DOM)_](#document-object-model-dom) yang akan dijelaskan di bawah.

![Ilustrasi cara kerja JavaScript](https://raw.githubusercontent.com/wiliamhw/LBE-Alpro-2021/modul-3/images/javascript-process.webp)

## Cara Menggunakan JavaScript

Beda sedikit dengan [CSS](https://github.com/wiliamhw/LBE-Alpro-2021/wiki/CSS), JavaScript dapat digunakan dengan dua cara. JavaScript biasanya diletakkan di akhir _tag_ `<body></body>` atau di dalam _tag_ `<head></head>`. Contoh penggunaan JavaScript seperti berikut:

### 1. Internal

```html
<script>
  alert('Halo Peserta LBE Alpro 2021!')
</script>
```

### 2. Eksternal

```html
<script src="script.js"></script>
```

Jangan lupa untuk membuat berkas `script.js`-nya ya!

Contoh isi berkas `script.js`:

```js
alert('Halo Peserta LBE Alpro 2021! Kali ini aku ada pada berkas yang berbeda')
```

## Deklarasi Variabel

Variabel pada JavaScript dideklarasikan dengan menggunakan _keyword_ `var` tanpa diikuti dengan tipe data. Sebagai tambahan, sejak rilisnya ES6 kalian dapat menggunakan `let` atau `const` untuk menggantikan `var`. Untuk lebih jelas mengenai perbedaan ketiga keyword tersebut dapat dilihat pada [link berikut](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/).

Contoh penggunaan variabel:

```js
// Deklarasi dan inisialisasi langsung
let nama = 'Budi Karburator'
```

```js
// Deklarasi dan inisialisasi terpisah
let nama
nama = 'Cecep Kampas Rem'
```

## Tipe Data pada JavaScript

Walaupun saat deklarasi variabel kita tidak perlu menyebutkan tipe data secara eksplisit, namun JavaScript tetap memiliki tipe data.

### 1. `number`

```js
let x = 11 // number
let y = 11.15 // number
// yap, floating point maupun integer dianggap sama yaitu number
```

### 2. `string`

```js
// String dapat menggunakan "" ataupun ''
let nama = 'Ini string'
typeof nama
```

### 3. `boolean`

```js
let isPusing = false // boolean
typeof isPusing
```

### 4. `array`

```js
// Array dapat diisi dengan tipe data yang berbeda pada elemennya
let randomList = ['Alpro', 1, true]
console.log(randomList[0]) // Alpro
console.log(randomList[1]) // 1
console.log(randomList[2]) // true
```

### 5. `object`

```js
// Object sama seperti STL map pada c++ dengan key string dan value yang bebas
const player = {
  firstName: 'Cristiano',
  lastName: 'Ronaldo',
  age: 36,
  club: 'Juventus',
}

// Akses variabelnya sama seperti struct pada C++
console.log(
  'Klub dari ' +
    player.firstName +
    ' ' +
    player.lastName +
    ' adalah ' +
    player.club
)
player.club = 'Manchester United'
// Bahkan kalian bisa langsung menambahkan variabel yang tadinya tidak ada ke dalam objek
player.agent = 'Jorge Mendes'

// Pro Tip: Gunakan fitur template literal agar tidak pusing dalam string formatting
console.log(
  `Klub dari ${player.firstName} ${player.lastName} (${player.agent}) adalah ${player.club}`
)
```

## Operator pada JavaScript

Operator-operator yang ada bisa dikatakan sama seperti C++ dengan beberapa catatan antara lain:

### 1. '+' pada `number` dan `string`

Operator akan dieksekusi dari kiri ke kanan, dan jika setelah penjumlahan `number` ditemukan `string`, maka operasi yang dilakukan adalah _concatenation_

```js
console.log(11 + 'alpro') // 11alpro
console.log(11 + 5 + 'alpro') // 16alpro
```

### 2. _Strict equality_ dan _strict inequality_

Operator `==` dan `!=` tidak membandingkan tipe data, namun hanya nilainya. Oleh karena itu, diperkenalkan operator `===` dan `!==` yang juga membandingkan tipe datanya.

```js
console.log(11 == '11') // true
console.log(11 === '11') // false
```

```text
Fun Fact : Untuk mengatasi kebingungan terhadap tipe data, lahirlah bahasa pemrograman TypeScript.
```

## Fungsi

Fungsi dapat dideklarasikan menggunakan beberapa cara seperti berikut :

```js
// Function Declaration
function add(a, b) {
  return a + b
}
console.log(add(2, 3))

// Function Expression
var add = function (a, b) {
  return a + b
}
console.log(add(2, 3))

// Immediately-invoked Function Expression (IIFE)
// Semicolon bersifat wajib untuk memisahkan statement atas dengan IIFE
;(function () {
  console.log('Fungsi ini langsung dieksekusi tanpa dipanggil')
})()
```

Pada JavaScript juga ada fungsi yang bernama _arrow function_ sejak ES6 yang tidak akan dijelaskan pada modul ini.

## _Document Object Model (DOM)_

### Definisi

DOM adalah JavaScript `object` yang merepresentasikan elemen-elemen HTML.

![Contoh DOM](https://raw.githubusercontent.com/wiliamhw/LBE-Alpro-2021/modul-3/images/dom.webp)

### Akses DOM

1. Dengan ID
   - `document.getElementById('nama-id')`
2. Dengan Tag
   - `document.getElementsByTagName('nama-tag') // return NodeList`
3. Dengan Kelas
   - `document.getElementsByClassName('nama-kelas') // return NodeList`
4. Dengan CSS Selector
   - `document.querySelector('selector')`
   - `document.querySelectorAll('selector') // return NodeList`

### Kegunaan DOM

- Mendapatkan elemen tertentu dari DOM

```js
const par1 = document.getElementById('par-1')
console.log(par1.innerText) // Teks di dalam par-1 akan muncul
```

- Membuat dan menambahkan elemen ke DOM

```js
const p = document.createElement('p')
p.innerText = 'Elemen ini akan muncul ke HTML kalian'
document.querySelector('body').appendChild(p)
```

- Menghapus elemen dari DOM

```js
const par1 = document.querySelector('#par-1')
par1.parentElement.removeChild(e)
```

- Memodifikasi elemen DOM.

```js
const par1 = document.getElementById('par-1')
par1.innerText = 'Elemen ini akan berganti teksnya'
```

Masih banyak lagi manipulasi DOM yang dapat dilakukan namun tidak dapat dimasukkan ke modul ini, silahkan eksplorasi sendiri ya!

## _Event_ dan _Callbacks_

Bingung memberi fungsionalitas pada tombol, ini jawabannya!

```js
function handleClick() {
  alert('Cie bisa bikin tombolnya bekerja')
}

// Cara 1
const button = document.getElementById('btn-1')
button.onclick = handleClick

// Cara 2
const button = document.getElementById('btn-1')
button.addEventListener('click', handleClick)
```

## Referensi

- Flavio Copes. (2018, Mei 6). JavaScript Immediately-invoked Function Expressions (IIFE). Diambil kembali dari Flavio Copes: [https://flaviocopes.com/javascript-iife/](https://flaviocopes.com/javascript-iife/)
- Modul LBE Alpro Pertemuan 4 2020
- Stanford University. (2018). Introduction. Diambil kembali dari Stanford University: [https://web.stanford.edu/class/cs98si/slides/overview.html](https://web.stanford.edu/class/cs98si/slides/overview.html)
- W3Schools. (2015). JavaScript Data Types. Diambil kembali dari W3Schools: [https://www.w3schools.com/js/js_datatypes.asp](https://www.w3schools.com/js/js_datatypes.asp)
- W3Schools. (2015). JavaScript ES6. Diambil kembali dari W3Schools: [https://www.w3schools.com/js/js_es6.asp](https://www.w3schools.com/js/js_es6.asp)
