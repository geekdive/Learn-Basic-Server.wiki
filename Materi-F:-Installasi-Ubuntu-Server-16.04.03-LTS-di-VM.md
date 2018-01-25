<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Installasi Ubuntu Server 16.04.03 LTS di VM
Setelah membuat `VM (Virtual Machine)` selanjutnya kita akan menginstall `OS Ubuntu Server` di `VM` yang sebelumnya sudah kita buat, berikut adalah ulasannya:

## a. Menajalankan VM
Nah untuk menginstall `OS Ubuntu Server`, kita `jalankan` terlebih dahulu `VM` dan kemudian ikuti step by step installasiny seperti berikut:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic1.png)

Setelah Running kemudian VM akan menanyakan `.ISO image`, karena pada posisi sebelumnya berlum kita atur `boot` flashnya, berikut ulasannya

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic2.png)

Cari dimana `Lokasi .ISO` image yang sudah kita download sebelumya, seperti pada gambar berikut, jika sudah klik `Open`, selanjutnya `Start VM` dan program akan menjalankan boot flashnya :

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic3.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic4.png)

Pada step ini `pilih bahasa` yang akan diguanakan pada komputer server yang akan kita buat, pilih default seperti dibawah ini:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic5.png)

Jika sudah akan langsung diarahkan ke bagian apakah kita akan menginstall OS Ubuntu Server, Pilih seperti pada gambar berikut:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic6.png)

Setelah itu ikuti langkah dibawah ini

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic7.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic7.1.png)

Lalu kemudian akan menanyakan apakah ingin mengkonfigurasi keyboar, pilih `No`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic7.2.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic7.3.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic7.4.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic7.5.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic7.6.png)

Selanjutnya kita akan mengatur Hostname dari komputer kita, nah untuk memahami penamaan komputer server yang akan kita buat, misal kita ingin membuat penamaan VM: `webserver@me` nah webserver sebagai `username` sedangkan `me` adalah nama komputer kita, nah disini ikuti langkah-langkahnya seperti dibawah ini:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic8.png)

Pada step buat `username` dari komputer server kita

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic8.1.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic8.2.png)

Disini kita diminta untuk membuat `password` untuk `username` yang sudah kita buat tadi, ikut seperti pada gambar berikut:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic8.3.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic8.4.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic9.png)

Nah disini kita akan mengatur jam sesuai dengan daerah kita 

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic10.png)

Pada bagian ini kita akan mengatur partisi untuk installasi OS Ubuntu Server kita, pilih `Guide - use entire disk`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic11.png)

Pilih disk partisi yang sudah kita buat tadi diawal yang ukurannya 10GB, kemudian tekan `Enter`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic11.1.png)

Pada bagian ini komputer sudah secara `otomatis` membuatkan `2 partisi` khusus yang `default` yaitu `2 buah`, 1 buah untuk `swap`, dan `1 buah` lagi untuk posisi `root`, atau tempat dimana `sistem komputer kita diinstallkan`.

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic11.2.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic12.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic13.png)

Pada bagian ini pilih continue, pada bagian ini untuk pengaturan `HTTP proxy` kita tidak perlu, dan tekan `Enter`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic14.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic15.png)

Pilih yang bagian `automaticaly updates`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic16.png)

Pada bagian ini pilih paket yang sudah `default`, lalu klik `Continue`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic17.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic18.png)

Di bagian ini apakah kita ingin menginstallkan `GRUB`? nah GRUB ini berfungsi `untuk memilih OS yang akan kita gunakan`, seperti layaknya `windows`, yang ada pilihan `apakah kita ingin masuk ke mode Windows XP, atau 7` misalkan, nah GRUB Kurang lebih seperti itu fungsinya.

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic19.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic20.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic21.png)

Pada bagian ini klik `Continue` untuk `finishing`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic22.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic23.png)

Dan berikut adalah VM server yang sudah kita buat sebelumnya

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/install-os/pic24.png)

Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasi VirtualBox dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas