[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)
# Membangun Web Server di VM Ubuntu Server 16.04.03 LTS
`LAMP` adalah kependekan dari `Linux, Apache, MySQL, PHP`. Tutorial ini `menunjukkan bagaimana Anda dapat menginstal server web Apache di server Ubuntu 16.04 LTS (Xenial Xerus)` dengan dukungan `PHP 7 (mod_php)` dan `MySQL / MariaD`B dan bagaimana `men-setup` sertifikat `SSL` dengan Let's encrypt. Selain itu, saya akan menginstal `PHPMyAdmin` agar `administrasi MySQL` lebih mudah. Penyiapan `LAMP` adalah basis yang tepat untuk sistem `CMS populer` seperti `Joomla, Wordpress atau Drupal`.

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/lamp2.jpg)

Dalam tutorial ini, saya akan menggunakan `hostname` `webserver` dengan alamat `IP 192.168.x.x`. Setelan ini mungkin berbeda dengan teman-teman, jadi sesuaikan saja dengan IP yang sudah didapatkan

Saya `merekomendasikan untuk menggunakan setup server minimal Ubuntu` sebagai dasar untuk tutorial, yang bisa berupa gambar server virtual atau root dengan instalasi minimal `16.04` Ubuntu dari perusahaan web hosting atau Anda menggunakan tutorial server minimal kami untuk menginstal server dari nol.

Saya menjalankan semua langkah dalam tutorial ini dengan hak istimewa `root`, jadi pastikan Anda masuk sebagai root:

## Menginstall MySQL
Saat ini ada `dua sistem database MySQL` yang banyak digunakan, server `MySQL` klasik yang dikembangkan oleh `Oracle` dan tersedia di `versi 5.7` sekarang dan garpu `MySQL` bernama `MariaDB` yang dikembangkan oleh pengembang asli `MySQL Monty Widenius`.

Dalam hal ini  kita akan menggunakan versi `MySQL 5.7`, dan berikut ulasannya, pertama jalankan terlebih dahulu command seperti dibawah ini, untuk hak akses penuh atau root:

> **septiyadii@webserver: $~** `sudo su`

Setelah itu diminta memasukkan password, masukkan password untuk masuk kedalam mode `root`, Untuk menginstal `MySQL 5.7`, jalankan perintah dibawah ini

> **root@webserver: $~** `apt-get -y install mysql-server mysql-client`

Berikut adalah proses installasinya seperti pada gambar dibawah ini

