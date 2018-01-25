<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Update & Upgrade Sistem Linux Ubuntu Server 16.04.03 LTS
Pada kesempatan kali ini saya akan menjelaskan salah satu `langkah penting` yang harus dilakukan `setelah install Ubuntu`, yakni cara `update system dan update aplikasi di Ubuntu`. `Update sistem` yang dimaksud **bukanlah** update sistem `operasi secara keseluruhan`, melainkan hanya `update inti sistem (kernel)` serta seluruh aplikasi yang terinstall.

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/upgrade.png)

Perlu diketahui bahwa `update sistem dan aplikasi` sangat penting untuk dilakukan. Hal ini dikarenakan setiap sistem atau program yang dibuat tidak `100% sempurna`. Setiap ada celah keamanan `(bug)` yang ditemukan, maka pihak pengembang harus segera memperbaikinya. Jika tidak, celah keamanan tersebut bisa saja disusupi atau dimanfaatkan oleh oknum-oknum yang tidak bertanggung jawab.

`Update sistem` dan aplikasi tersebut tidak hanya bertujuan untuk `menambal celah` atau `kelemahan sistem` saja, namun juga untuk `penambahan fitur baru` pada sistem atau `aplikasi terinstall`. Buat kamu yang menggunakan `Ubuntu` versi _desktop_ maupun versi _servernya_, kamu bisa melakukan `update system` berikut ulasannya:

## Step 1: Update Sistem
Untuk melakukan `Update Sistem` ini cukup dengan mengetikkan `command` di bawah ini:

> **septiyadii@webserver: $~** `sudo apt -y update`

Nah sebelumnya juga temen-temen pasti melihat tampilan seperti dibawah ini

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic1.png)

Langsung eksekusi untuk perintah `update` seperti berikut, nah jika pada awal kita menggunakan command `sudo` maka sistem akan meminta memasukkan `password` untuk hak akses `root` installasi

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic2.png)

## Step 2: Upgrade Sistem
> **septiyadii@webserver: $~** `sudo apt -y upgrade`

Selanjutnya jika paket sudah kita dapatkan selanjutnya kita lansung upgrade paket yang ada didalam sistem dengan menajalankan `command` seperti diatas yaitu `upgrade`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic3.png)

Pada bagian ini kita akan dimintai persetujuan tekan tombol `Y` untuk menyetujui dan menginstall atau memperbaharui paket yang ada di dalam sistem server kita, tunggu proses upgrade seperti dibawah 

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic4.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic5.png)

Dan dibawah ini adalah hasil akhir dari proses `upgrade`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic6.png)

Jika sudah langsung `reboot` sistem agar installasi paket berjalan dengan sempurna

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/updupgsistem/pic7.png)

Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasinya dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas