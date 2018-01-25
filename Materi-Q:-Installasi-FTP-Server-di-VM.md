<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Apa itu FTP Server?
`FTP` atau `File Transfer Protocol` adalah `protokol internet` yang berjalan dalam satu lapisan aplikasi yang berfungsi untuk `tukar menukar data antara client dan server` dalam `1 jaringan`. Sebelum melakukan pengiriman data akan dibuatkan sesi komunikasi terlebih dahulu oleh FTP dengan menggunakan `protokol TCP`.

`FTP server` berperan sebagai komputer yang `menerima request tukar – menukar data dari client`. `FTP client` berperan sebagai `komputer yang me-request kepada FTP server untuk tukar – menukar data`. Secara `default FTP` menggunakan `kode ASCII untuk transfer data`, jadi sebenarnya `FTP tidak aman` untuk transfer data hal ini dikarenakan FTP melakukan transfer data tanpa melalui `enkripsi` terlebih dahulu melainkan melalui clear text.

`Sniffing data username` dan `password` bisa saja dilakukan oleh seseorang yang menggunakan `protocol analyzer` hal ini akibat transfer data yang tidak terenkripsi. Solusi dari terjadinya kejadian ini adalah menggunakan `SFTP` yaitu `FTP yang berbasis SSH sehingga data yang di transfer di enkripsi terlebih dahulu`.

![pic1](http://www.lostsaloon.com/wp-content/uploads/chromium-ftp-server.png)

`FTP` juga merupakan `aplikasi yang powerful` atau aplikasi yang sangat berguna itu karena FTP `menyediakan akses kepada user atau pengunjung untuk mengakses data yang tersimpan di server`, dan data ini dapat di akses secara `bersamaan` oleh komputer dalam `jumlah yang besar.`

`Biasanya port` yang digunakan dalam `FTP` ada dua yaitu port `20` dan `21`. FTP server listen pada `port 21` yaitu untuk `incoming connection dari FTP client`. Biasanya `port 20` untuk `data` port dan `port 21` untuk `command port`.terdapat `2 mode koneksi pada FTP server` yaitu `pasif` mode dan `aktif mode`

Sumber: [idcloudhost.com](https://idcloudhost.com/mengenal-apa-itu-ftp-server-dan-manfaatnya/)

***Catatan:** `Sebelum menjalankan installasi pastikan komputer VM bisa di remote oleh komputer Host dan praktikum tersebut bisa menambah nilai`
## Installasi FTP Server di VM (Web Server)
Untuk menginstall FTP Server alangkah lebih baiknya kita hidupkan terlebih dahulu Server VM yang akan kita installkan FTP, berikut tampilannya:

> **septiyadii@webserver: $~** `sudo apt -y install proftpd`

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/ftps/pic1.png)

ditengah-tengah installasi kita akan dimintai pertanyaan apakah kita akan menginstall paket dengan mode `standalone` atau `from inetd`  pilih yang mode `standalone`

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/ftps/pic2.png)

berikut proses installasinya dan tunggu installasi hingga selesai dilakukan

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/ftps/pic3.png)

dibawah ini kita bisa melihat status dari `proftpd service` yang telah aktif:

> **septiyadii@webserver: $~** `sudo service proftd status`

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/ftps/pic4.png)

Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasinya dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas