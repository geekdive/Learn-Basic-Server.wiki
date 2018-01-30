<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>

# Emang, Membangun Website itu Mudah?
Oke, sebelumnya pada materi sebelumnya sudah dibahas beberapa materi dasar untuk membangun `webserver` untuk support `praktikum` kali ini, untuk selanjutnya kita akan membuat `website` dengan dukungan `teknologi HTML, CSS, dan digambung dengan Bahasa Pemrograman PHP`, bukan hanya itu `target pembelajaran` kali ini adalah `menampilkan database kedalam website` yang sudah kita buat nantinya, dan `database` tersebut akan `diolah` secara `interface` dengan pengaturan atau `pengelolaan secara langsung` oleh `developer` kali ini:

![](https://app.letscode.hu/img/letscodelogo190.png)

Pada materi kali ini akan dibahas beberapa materi dasar berikut list:
- Mengenal `Struktur Halaman HTML`
- Contoh & `Penjelasan` dasar File Document dalam HTML
- Cara `Memanggil file HTML` ke `Web Browser`
- Mengenal Deklarasi `<!DOCTYPE>`
- Versi `HTML` Sejauh ini

### Bag. 1: Mengenal `Struktur Halaman HTML`
Pada dasarnya `struktur HTML` meng`interpretasikan` sebuah `tubuh`, misalkan seperti: `Kepala, Kaki, Badan dan lain-lain`, berikut tampilan strukturnya:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic1.png)

### Bag. 2: Contoh & `Penjelasan` dasar File Document dalam `HTML`
Berikut penjelasan dari `file struktur` diatas dan `code` dalam dokument `file HTML` adalah sebagai berikut:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic2.png)

**Definisi & Fungsi:**
- Deklarasi `<! DOCTYPE html>` mendefinisikan dokumen ini menjadi `HTML5`
- Elemen `<html>` adalah elemen akar dari halaman HTML
- Elemen `<head>` berisi informasi meta tentang dokumen
- Elemen `<title>` menentukan judul untuk dokumen
- Elemen `<body>` berisi konten halaman yang terlihat
- Elemen `<h1>` mendefinisikan heading besar
- Elemen `<p>` mendefinisikan sebuah paragraf

dan beberapa fungsi dan elemen akan ditambahkan di depan.

### Bag. 3: Cara `Memanggil file HTML` ke `Web Browser`
Setelah kita tahu dasar pemakaian `sourcecode` HTML berikutnya kita coba buat file simple `HTML`nya di `web server` yang sudah kita buat:

**Pertama:**<br>
Akses `FTP` melalui `directory exloler`, jika di linux `ftp://ip-tujuan` (kemudian masukkan `username & password`), jika di windows `\\ip-tujuan` (kemudian masukkan `username & password`), disini karena saya menggunakan linux berikut step by step nya:

Pastikan `server aktif` terlebih dahulu: (IP:`192.168.2.40`), seperti berikut:

![](https://github.com/septiyadii/Course-of-Website/raw/master/img/syarat/pic5.png)

**Kedua:**<br>
Akses `FTP` dengan `ftp://192.168.2.40` seperti beirkut, klik `Connect to Server`, hingga muncul kotak dialog seperti berikut:

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic3.png)

Next, kemudian akan muncul kotak dialog masukkan `username & password user ftp` teman-teman, seperti berikut:

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic4.png)

Jika sudah kemudian akan menampilkan hasil remote `FTP` seperti berikut:

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic5.png)

Kemudian buat folder dengan nama `PRAK-300118-LAT1` seperti dibawah ini

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic6.png)

Kemudian masuk kedalam folder yang sudah dibuat tadi

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic7.png)

Jika sudah kemudian buka `Text Editor` andalan teman-teman, disini saya pakai `Atom Editor`, jika, kemudian tekan `Open Project` seperti berikut

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic8.png)

Cari alamat `directory tujuan folder` yang pasti diarahkan ke `folder project` yang sudah kita buat di `FTP exploler` tadi, seperti berikut:

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic9.png)

Jika sudah kemudian `buat file` di dalam folder yang sudah kita buat tadi, seperti dibawah ini

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic11.png)

Ok, kemudian beri nama `index.html`, sebagai **info.** Bahwa website akan secara `otomatis` memanggil tanpa di `respon` oleh user untuk file berjenis `index.html, index.html dan lainnya`, file ini sejenis `root` yang `otomatis` memanggil file-file yang akan ditampilkan.

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic12.png)

Kemudian buat kode dibawah ini

```html

<!DOCTYPE html>
<html>
  <head>
    <title>PRAK-300118-LAT1</title>
  </head>

  <body>
      <font size="25">Hi, This My First Website</font><br>
      Nama Lengkap: <b>Asep Septiadi</b><br>
      NIS: <b>17180410003</b><br>
      Kelas: <b>RPL (Rekayasa Perangkat Lunak)</b><br>
      Latihan: <b>1</b><br>
      Tanggal: <b>Selasa, 30 Januari 2018</b><br>
  </body>
</html>

```

Jika sudah kemudian Save dan pastikan file tersimpan

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic13.png)

dan berikut adalah bukti sudah `tersimpan` dan ter`identifikasi` di `webserver mesin` kita

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic14.png)

dan berikut adalah tampilan di `website`

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic15.png)

### Bag. 4: Mengenal Deklarasi `<!DOCTYPE>`
- Deklarasi `<! DOCTYPE>` mewakili jenis dokumen, dan membantu browser untuk menampilkan halaman web dengan benar. 
- Itu hanya boleh muncul sekali, di bagian atas halaman `(sebelum ada tag HTML)`.
- Deklarasi `<! DOCTYPE>` tidak sensitif huruf.
- Deklarasi `<! DOCTYPE>` untuk `HTML5` adalah:

### Bag. 5: Versi `HTML` Sejauh ini

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/bag1/pic16.png)

Sumber: [https://www.w3schools.com/html](https://www.w3schools.com/html)

Done.

## Tugas
Setelah cara diatas coba praktikkan pembelajaran diatas dan kemudian coba implementasikan kedalam aplikasi webserver kamu, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi, Website atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas