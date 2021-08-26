# Dasar-dasar CSS #

CSS adalah kepanjangan dari _Cascading Style Sheet_ yang berfungsi untuk mengatur tampilan elemen yang tertulis dalam bahasa markup. Fungsi lain dari CSS yakni untuk memisahkan konten dari tampilan visual dalam sebuah website.

CSS biasa digunakan untuk: 
* Mempermudah dan mempercepat proses desain 
* Mempercepat memuat halaman
* Memudahkan pemeliharaan
* Standar pengembangan web

## Cara Menggunakan CSS ##
Ada 3 cara untuk menggunakan CSS saat membuat sebuah website: 
### 1. External CSS ###
External CSS yaitu saat kita menggunakan file khusus untuk CSS di luar kode HTML kita. Yang harus dilakukan yaitu menambahkan elemen _link_ dalam _section_ head di file HTML kita dan menginputkan referensi file css kita.<br> 
```html
<head>
<link rel="stylesheet" href="style.css">
</head>
```
Contoh isi file CSS: 
```css
body {
  background-color: lightblue;
}

h1 {
  color: navy;
  margin-left: 20px;
}
```
<img src="https://www.kursuswebsite.org/wp-content/uploads/2016/03/EKSTERNAL.png">

### 2. Internal CSS ###
Internal CSS adalah style yang digabungkan di dalam file HTML, internal CSS diletakan di antara tag <head> dan </head> dengan menggunakan tag <style> dan </style>.

```css
<head>
<style>
body {
  background-color: linen;
}

h1 {
  color: maroon;
  margin-left: 40px;
}
</style>
</head>
```
<img src="https://www.kursuswebsite.org/wp-content/uploads/2016/03/internal.png">

### 3. Inline CSS ###
Inline CSS yaitu pemakaian CSS yang diberikan di tag HTML tertentu dengan menambahkan atribut style di tag HTML yang mau diberikan CSS. Biasanya digunakan untuk pemformatan khusus pada tag HTML tidak untuk keseluruh elemen dalam dokumen web.<br>
Inline CSS juga tidak efisien dikarenakan bisa membuat file HTML kita penuh dengan atribut-atribut style di setiap tag HTML.
```html
<body>

<h1 style="color:blue;text-align:center;">This is a heading</h1>
<p style="color:red;">This is a paragraph.</p>

</body>
```

<img src="https://www.kursuswebsite.org/wp-content/uploads/2016/03/inline.png">

## Syntax CSS ##
<img src="https://dhirajkumarsingh.files.wordpress.com/2012/05/css-structure-anatomy.png">

## CSS Comments ##

Untuk melakukan comment pada CSS, syntax yang digunakan adalah `/* ini comment */`. Jika menggunakan **Visual Studio Code**, dapat menggunakan shortcut `ctrl + /`.

Contoh :

```css
/* Ini comment */
body {
    background-color: red;
}

/* Ini comment juga */
/* body {
    background-color: red;
} */
```

# CSS Selectors #
Selektor adalah kata kunci dan simbol yang digunakan pada CSS untuk menyeleksi atau memilih elemen HTML.

Ada 5 macam selector penting yaitu: 
* Selector Universal 
Selector universal biasa disimbolkan dengan `*`. Biasa digunakan untuk melakukan reset padding dan margin, dan akan terimplementasikan ke semua elemen pada HTML. 

* Selektor Tag
* Selektor Class
* Selektor ID
* Selektor Atribut

## CSS Units ##

CSS mempunyai beberapa satuan ukuran panjang. Banyak **CSS properties** yang menggunakan satuan panjang, seperti `width`, `margin`, `padding`, `font-size`, dll. Satuan panjang ditulis diikuti dengan unit panjang, seperti `10px`, `2em`, dll.

### Absolute lengths

Panjang unit absolut bernilai tetap dan akan tampil sama seperti panjang nilai absolut tersebut. Satuan absolute tidak direkomendasikan digunakan, karena ukuran layar yang berbeda-beda. Namun, mereka dapat digunakan jika medium output diketahui

| Unit | Description                  |
| ---- | ---------------------------- |
| cm   | centimeters                  |
| mm   | milimeters                   |
| in   | inches (1in = 96px = 2.54cm) |
| px   | pixels (1px = 1/96th of 1in) |
| pt   | points (1pt = 1/72 of 1in)   |
| pc   | picas (1pc = 12 pt)          |

```css
h1 {
    font-size: 1.5cm;
}
h2 {
    font-size: 1in;
}
p {
    font-size: 50pt;
    line-height: 20px;
}
```

### Relative lengths

panjang unit relatif menggunakan panjang yang relatif terhadap panjang properti yang lain. Panjang unit relatif ter-"scales" lebih baik ketika dirender di berbagai platform

| Unit | Description                  |
| ---- | ---------------------------- |
| em   | Relative to the font-size of the element (2em means 2 times the size of the current font)                  |
| ex   | Relative to the x-height of the current font (rarely used)                   |
| ch   | Relative to width of the "0" (zero) |
| rem   | Relative to font-size of the root element |
| vw   | Relative to 1% of the width of the viewport*   |
| vh   | 	Relative to 1% of the height of the viewport*          |
| vmin   | Relative to 1% of viewport's* smaller dimension         |
| vmax   | 	Relative to 1% of viewport's* larger dimension         |
|  %   | 	Relative to the parent element          |

Tip : 
* `rem` dan `em` unit sangat direkomendasikan untuk membuat layout yang "scalable"
* Viewport = ukuran browser window. Jika viewport 50cm, 1vw = 0.5cm.

```css
h1 {
  font-size: 15vmin;
}

html {
  font-size:16px;
}

div {
  font-size: 3rem;
  border: 1px solid black;
}

#top-div {
  font-size: 2em;
  border: 1px solid red;
}

```