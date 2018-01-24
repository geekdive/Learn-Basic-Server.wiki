# Apa itu IP Address?
Dilansir dari situs resmi [WiKi](https://id.wikipedia.org/wiki/Alamat_IP) (`Internet Protocol Address` atau sering disingkat `IP`) adalah `deretan angka biner antara 32 bit sampai 128 bit` yang dipakai sebagai `alamat identifikasi` untuk `tiap komputer host` dalam `jaringan Internet`. Panjang dari angka ini adalah 32 bit (untuk IPv4 atau IP versi 4), dan 128 bit (untuk IPv6 atau IP versi 6) yang menunjukkan alamat dari komputer tersebut pada jaringan Internet berbasis TCP/IP.

## Mengatur IP Static Pada Komputer Server
Sebelum beranjak pada `installasi paket-paket web server` alangkah lebih baiknya kita `ubah IP dinamic` menjadi `static`, agar ketika suatu saat nanti ketika di `remote` oleh `client IP tidak berubah-ubah`, berikut ulasannya:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/ip.jpg)

Kurang lebih berikut skema simple dari projek server dan pengelolaan database kita seperti dibawah ini:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic8.png)

## Deskripsi dari keadaan Real
Dalam hal ini misalkan komputer utama saat ini memiliki `IP` sebagai berikut:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic9.png)

Kemudian misal pada komputer virtual yang sudah kita buat sebelumnya memiliki `IP` sebagai berikut:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic10.png)

dan berikut adalah tampilan dimana ip masih DHCP or Dinamic atau juga bisa disebut set IP dengan mengikuti subnet yang router atur.

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic11.1.png)

## Merubah IP Server Menjadi Static (Manual)
Untuk merubah `IP Server` menjadi `Static` bisa kita lakukan dengan cara yaitu sebagai berikut, dan sebelum merubah IP alangkah lebih baik nya kita coba scan terlebih dahulu IP yang tersedia di dalam jaringan, pertama coba akses Google dan masukkan keyword download ip scanner for linux