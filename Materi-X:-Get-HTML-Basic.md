<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Get HTML Basic
Sebelumnya kita sudah memulai `simple project` di awal latihan, selanjutnya kita coba memperdalamnya berikut pembahasannya:

![](https://camo.githubusercontent.com/e00e66024aaae6d665bbebecf65eda24a6836aca/68747470733a2f2f6170702e6c657473636f64652e68752f696d672f6c657473636f64656c6f676f3139302e706e67)

**List Pembahasan Materi:**
- Ketentuan Penulisan `Dokument` pada HTML
- Penggunaan `Heading` pada HTML
- Penggunaan `Paragraph` pada HTML
- Penggunaan `Link` pada HTML
- Penggunaan `Gambar` pad HTML
- Menambahkan `icon` pada `Titlebar` Web Browser

Berikut pembahasannya.

### Bag. 1: Ketentuan Penulisan `Dokument` pada HTML
- Semua dokumen `HTML` harus dimulai dengan `deklarasi tipe` dokumen: `<! DOCTYPE html>`.
- Dokumen HTML itu sendiri dimulai dengan `<html>` dan diakhiri dengan `</ html>`.
- `Bagian` dokumen HTML yang `terlihat` adalah antara `<body>` dan  `</ body>`.

`Simple Sourcecode`:
```html

<!doctype html>
<html>
<head>
<title>SIMPLESITE'S</title>
</head>
<body>
Hello! Rabbaanii..
</body>
</html>

```
`Result:`

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic17.png)

### Bag. 2: Penggunaan `Heading` pada HTML
- Setip Judul pada `HTML` di`definisi`kan dengan tag dengan tinggkat `<h1>` sampai `<h6>`.
- `<h1>` men`definisi`kan judul yang paling penting. `<h6>` men`definisi`kan judul yang paling `tidak penting`:

`Simple Sourcecode 2`:
```html

<!doctype html>
<html>
<head>
<title>SIMPLESITE'S</title>
</head>
<body>
<h4>Praktikum Latihan:</h4>
<li><a href="http://192.168.2.40/PRAK-300118/LAT2/filedocument.html">File Document HTML</a></li>
<li><a href="http://192.168.2.40/PRAK-300118/LAT2/header.html">Penggunaan Header pada HTML</a></li>
</body>
</html>

```
`Result:`

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic18.png)

`Simple Sourcecode 2`:
```html

<!doctype html>
<html>
<head>
<title>SIMPLESITE'S</title>
</head>
<body>
<h1>Tingkatan 1</h1>
<h2>Tingkatan 2</h2>
<h3>Tingkatan 3</h3>
<h4>Tingkatan 4</h4>
<h5>Tingkatan 5</h5>
<h6>Tingkatan 6</h6>
</body>
</html>

```
`Result:`

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic19.png)

### Bag. 3: Penggunaan `Paragraph` pada HTML
- `Paragraf HTML` di`definisi`kan dengan tag `<p>` dan ditutup dengan `</p>`, berikut contohnya:

`Simple Sourcecode 3`:
```html

<!doctype html>
<html>
<head>
<title>SIMPLESITE'S</title>
</head>
<body>

<p>
<b>Paragraph 1: Product Speed</b><br>
The first is product speed, which is an aspect of user experience. User experience (UX) refers to 
how the app responds in the moment as the user interacts with it. 
A quality UX is key since it means retaining users and receiving five-star reviews.
</p>

<p>
<b>Paragraph 2: Iteration Speed</b><br>
Iteration speed is a team’s ability to repeatedly learn and then act on those learnings through code or design. 
If your team isn’t familiar with the languages you use, your iteration speed will slow down.
</p>

</body>
</html>

```
`Result:`

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic20.png)

### Bag. 4: Penggunaan `Link` pada HTML
- `Tautan HTML` ditentukan dengan `tag <a href="[link]"> dan ditutup dengan </a>`, berikut contohnya:

`Simple Sourcecode 4`:
```html

<!doctype html>
<html>
<head>
<title>SIMPLESITE'S</title>
</head>
<body>
<a href="https://github.com/septiyadii">GitHub Saya</a>
</body>
</html>

```
`Result:`

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic21.png)

### Bag. 5: Penggunaan `Gambar` pad HTML
- `Gambar HTML` di`definisi`kan dengan tag `<img>` dan diakhiri dengan </img>.
- File `sumber (src)`, `teks alternatif (alt)`, `lebar`, dan `tinggi` disediakan sebagai `atribut`, berikut contohnya, sebelumnya tambahkan contoh gambar pada project disini saya tambahkan folder `pic` untuk semua file gambar dan berikut:




`Simple Sourcecode 4`:
```html

<!doctype html>
<html>
<head>
<title>SIMPLESITE'S</title>
</head>
<body>
<img src="http://192.168.2.40/PRAK-300118/LAT2/pic/facebook.png">My Facebook</img>
</body>
</html>

```
`Result:`

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic25.png)

### Bag. 6: Menambahkan `icon` pada `Titlebar` Web Browser
Untuk menambahkan Icon pada Titlebar di Web browser kita hanya cukup menambahkan 

```html

...
...
...
<head>
<link rel="icon" type="image/gif/png" href="img/pavicon.png">
</head>
...
...
...

```

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag2/pic2.png)

Done. Nah Tugas Akhirnya Bisa Dilihat Seperti Contoh Berikut: [Klik Link Ini](http://htmlpreview.github.io/?https://github.com/septiyadii/Course-of-Website/blob/master/project-latihan/PRAK-300118/LAT2/index.html)

## Tugas
Setelah cara diatas coba praktikkan pembelajaran diatas dan kemudian coba implementasikan kedalam aplikasi webserver kamu, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi, Website atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas