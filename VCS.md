## Version Control System

> **Disclaimer**: belajar version control system lebih enak sambil dicobain. Jadi teori di sini secukupnya aja, tapi lebih banyak habiskan waktu untuk coba-coba ya 🚀

### VCS Secara Singkat
Dalam mengerjakan sebuah proyek, seringkali kita perlu berkolaborasi. Dibutuhkan sistem pengerjaan yang terstruktur agar kolaborasi memiliki akuntabilitas dan tidak mengakibatkan kesalahan atau _bug_ yang mengganggu jalannya proyek. Kita bisa menggunakan _version control system_ (VCS) untuk manajemen aset-aset proyek seperti _source code_.

Berikut ini fungsi-fungsi VCS secara lebih lengkap:
* **Kolaborasi**\
VCS memungkinkan banyak orang/_device_ mengerjakan satu proyek secara bersamaan. Tiap orang/_device_ punya _copy_ aset-aset proyek sendiri. Saat integrasi dengan _master copy_ diperlukan, barulah dia melakukan **_staging_** dan **_commit_** pada file-file yang dikerjakan agar _master copy_ juga memiliki versi file yang sama dengannya.
* **Integrasi**\
Pengerjaan yang dilakukan masing-masin orang/_device_ tidak saling memengaruhi sampai integrasi/**_merging_** dilakukan. Jika ditemukan kesalahan saat integrasi, penentuan versi yang benar dikembalikan kepada orang yang melakukan integrasi.
* **Akuntabilitas**\
VCS menyimpan riwayat pengubahan pada proyek, sehingga jika terdapat kesalahan fatal, orang yang memiliki akses ke proyek bisa memilih untuk kembali atau **_revert_** ke versi sebelumnya yang belum terdapat kesalahan. Hal ini mudah karena setiap versi pengubahan yang dilakukan dapat diidentifikasi kapan, siapa yang mengubah, dan bagian apa yang diubah.

Secara umum, terdapat dua jenis _version control_ yang dibedakan dari cara _versioning_-nya, yaitu:
* **Centralized Version Control**\
We commit - They update
* **Distributed Version Control**\
We commit - We push - They pull - They update

Terdapat beberapa contoh Distributed VCS, seperti Git, Mercurial, dan Subversion. Kita akan lebih banyak membahas **Distributed Version Control** kali ini, persisnya **Git**.

## Dasar-dasar Git
### Three States
![Three States](http://git-scm.com/figures/18333fig0106-tn.png)

Git memiliki 4 _state_ untuk aset/file proyek:
* **Untracked** berarti file tersebut baru ditambahkan atau baru dihapus (di _working directory_)
* **Modified** berarti ada perubahan pada filemu namun kamu belum melakukan _commit_ pada database (di _working directory_)
* **Staged** berarti kamu sudah menandai file yang diubah pada versimu untuk kemudian dilakukan _commit_ (di _staging area_)
* **Committed** berarti data perubahan file telah tersimpan aman pada database lokal (di _git directory_/_repository_)

### Git Interfaces
Kita bisa menggunakan Git dengan berbagai jenis antarmuka:
* CLI (Command Line Interface): UNIX shell, Git Bash, Powershell\
<img src="https://gitforwindows.org/img/gw1.png" width="500" />\
* GUI (Graphical User Interface): GitHub Desktop, Sourcetree, VS Code built-in\
<img src="https://desktop.github.com/images/github-desktop-screenshot-windows.png" width="600" />\

Pada LBE ini, kita akan coba belajar Git Bash dan GitHub Desktop.

### Git, Git Bash, dan Git Bash Terminal di VS Code
1. Download Git dan Git Bash di http://git-scm.com/download
2. Konfigurasi dan install (stepnya cukup banyak, bisa mengikuti tutorial https://www.niagahoster.co.id/blog/git-tutorial-dasar/)
3. Buka VS Code, tekan ``Ctrl + ` ``
4. Di dropdown jenis terminal (kanan atas), pilih Git Bash

### GitHub Desktop
1. Download GitHub Desktop di https://desktop.github.com/
2. Lakukan instalasi
3. Autentikasi akun GitHub-mu dengan memilih File > Options > Accounts > Sign in > Sign in using your browser

### Git SSH

### Versioning di Git
#### Inisialisasi Repository
Secara lokal, repository bisa kita inisialisasi dengan menjalankan:
```
git init
git add .
git commit -m "Initialize project"
```

#### Menambah Remote Repository
Setelah membuat repository lokal, kita bisa menambah _remote repository_ yang tersimpan di _cloud_ agar menjadi rujukan bagi _repository_ lokal.
```
git remote add [nama pendek] [url git]
```
Biasanya kita menambah _remote_ origin dari sebuah _repository_, sehingga _command_ di atas menjadi seperti berikut: `git remote add origin [url]`.

Untuk melihat remote apa saja yang ada, jalankan perintah ini:
```
git remote -v
```

#### Duplikasi Repository
Untuk membuat _local copy_ dari _remote repository_ yang sudah ada sebelumnya, kita bisa menggunakan `git clone`. _Command_ ini akan membuat sebuah direktori baru untuk _repository_ yang di-_clone_ di lokal, mengisi direktori tersebut dengan direktori `.git` dan aset-aset _repository_ yang ada sesuai dengan versi pad saat `git clone` dilakukan.
```
git clone [url git]
```

#### Remote Branches
Setiap remote repository memiliki remote branch. Sebagai contoh, setelah kita duplikasi repository, kita bisa melihat semua remote branches dengan menjalankan perintah:
```
git branch -a
```

_Remote branches_ bukanlah _branch_ yang kita miliki di local. Agar kita juga memiliki _local copy_ dari tiap _remote branch_, kita bisa menjalankan perintah:
```
git checkout [nama branch yang ingin dibuat local copy-nya]
```

Perintah di atas akan secara otomatis membuat _local copy_ berdasarkan _remote branch_ dengan nama yang sama.

#### Branching
<img src="https://miro.medium.com/max/1350/1*8dUFcN4MwRr7HV81--icwQ.png" width="600" />

Lebih lanjut lagi tentang branch, branching adalah membuat cabang dari _repository_ utama (master) dan melanjutkan melakukan pekerjaan pada cabang yang baru tersebut tanpa perlu khawatir mengacaukan yang utama.

Untuk menambah branch baru, kita bisa jalankan perintah ini:
```
git branch [nama branch]
```

Untuk berpindah branch, kita bisa menggunakan perintah di bawah ini:
```
git checkout [nama branch]
```

Untuk melihat branch apa saja yang ada pada _local repository_, lakukan perintah ini:
```
git branch -v
git branch -a (juga menampilkan remote branches, lebih lengkap)
```

#### Merging
<img src="https://miro.medium.com/max/800/1*RTgn1s0GY8r0rSPsAzf8NQ.png" width="600" />

Merging memungkinkan kita mensinkronkan satu branch dengan branch lainnya. Apabila terdapat _conflicting changes_, Git akan stop proses merging dan mengembalikan ke kita untuk mengambil tindakan atau melakukan fix dengan memilih salah satu versi dari _conflicting change_ tersebut atau menghapus keduanya.

Sebagai contoh, untuk melakukan merge branch `feature-a` dengan `master`, kita perlu melakukan:
```
git checkout master
git merge feature-a
``` 

## Latihan
1. Clone repository ini (https://github.com/wiliamhw/LBE-Alpro-2021)
2. Buat branch baru, namakan dengan namamu
3. Tambah file project LBE-mu
4. Lakukan commit dan push ke origin/branch-mu