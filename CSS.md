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

# CSS Selectors #
Selektor adalah kata kunci dan simbol yang digunakan pada CSS untuk menyeleksi atau memilih elemen HTML.

Ada 5 macam selector penting yaitu: 
* Selector Universal 
Selector universal biasa disimbolkan dengan `*`. Biasa digunakan untuk melakukan reset padding dan margin, dan akan terimplementasikan ke semua elemen pada HTML. 

* Selektor Tag
* Selektor Class
* Selektor ID
* Selektor Atribut

