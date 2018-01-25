<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Konfigurasi Ubuntu Server 16.04.03 LTS di VM
Setelah membuat `VM (Virtual Machine)` kemudian menginstall `OS Server di VM` juga sudah `selesai` selanjutnya kita akan menginstall beberapa `paket` yang akan kita gunakan untuk `membangun Web Server`, berikut ulasannya:

## Persiapan Meng-Update & Upgrade Paket didalam Server
Sebelum melakukan `Update & Upgrade` paket yang ada di dalam server alangkah lebih baiknya coba kita lakukan `pengaturan untuk VM` yang sudah kita buat, nah yang akan kita `setting` adalah mengatur `jaringan atau network VM` kita, karena kenapa, VM kita secara `default` memiliki `jaringan` yang `menginduk pada VM` dan pastinya `IP dari VM` akan `beda`, nah ini akan `berpengaruh` pada `pengambilan data` dari VM `Web Server` yang sudah kita buat ke `website` maupun `mobile apps` yang didepan akan kita buat, oke so kita buka terlebih dahulu VirtualBox Managernya seperti dibawah ini:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic1.png)

Setelah masuk ke dalam mode `Setting` kemudian pilih Tab `Network` kemudian pada `Adapter 1` dan pada Bagian `Attached to:` pilih `Bridge Adaptor`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic2.png)

Nah kemudian pada bagian `Permiscuous mode:` pilih `Allow All`, Jika sudah klik OK, dan coba Jalankan ulang VM.

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic3.png)

Dan berikut adalah `sebelum` Settingan `Network VM` di rubah

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic4.png)

Kemudian dan dibawah ini adalah `sesudah` Settingan `Network VM` di rubah, pastikan `IP VM` yang sudah kita buat tadi sama dengan `IP komputer/laptop` kita, seperti pada gambar berikut:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic5.png)

Dan berikut adalah command line sebagai panduang dasar penggunaan CLI:<br>
- `poweroff`: Untuk Mematikan VM
- `reboot`: Untuk Mereboot VM
- `sudo su`: Masuk ke posisi root
- `ls`: Melihat list daftar yang ada di dalam folder
- `ls -li`: Melihat list daftar yang ada di dalam folder dengan detail dari setiap file
- `nano`: Adalah text edtior untuk mengedit dalam mode CLI
- Tombol kombinasi `CTRL+X`: Keluar dari dalam editor text nano
- Tombol kombinasi `CTRL+O`: Menyimpan editan yang ada di editor nano
- `sudo service [aplikasi] [start|stop|restart|status]`: Menjalankan, Merestart, Memberhentikan atau Melihat status dari aplikasi yang ada di komputer server
- `sudo apt -y install [nama_paket_aplikasi]`: Menginstall paket aplikasi yang tersedia
- Tombol `TAB` pada Keyboard: Berfungsi untuk membantu memanggil paket atau service yang ingin dieksekusi oleh user
- `update`: Berfungsi untuk meng-Update sistem paket yang ada didalam sistem komputer server
- `upgrade`: Berfungsi untuk memperbaharui peket-paket yang ada di dalam sistem komputer server

**Note:** Jika beberapa command line tidak ada di sini namun digunakan, sisipkan dalam tulisan untuk melengkapi kekurangan.

## Mengubah Nama Komputer (Hostname) pada file `Hostname` **(/etc/hostname)**
Selanjutnya kita coba ubah `nama komputer sever` yang sudah kita buat tadi, yaitu caranya sebagai berikut, sebelumnya untuk mengingatkan kembali ketika kita ingin mengubah nama komputer misal: septiyadii@`septiyadii` dan nama yang dibelakang adalah `Hostname komputer kita, dan nama yang didepan septiyadii@.. adalah `username`, sangat krusial apabila kita ingin mengubah usernamae, jadi abaikan apabila ingin merubah usernama, nah penting ketiaka membuat username di awal-awal installasi harus sesuai dengan keinginan, misal `webserver@septiyadii`, nah berikut adalah cara merubah `hostname` komputer kita:

Pertama kita coba masuk ke file konfigurasi hostname seperti dibawah ini<br>
**septiyadii@webserver: $~** `sudo nano /etc/hostname`
 
![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic6.png)

Yang artinya dimana kita coba menjalankan dan `mengedit file hostname` di dalam `editor nano` dengan hak akses `administrator/root`, berikut dibawah ini adalah ketika kita sudah masuk kedalam `editor nano`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic7.png)

Kemudian coba rubah namanya misalkan `webserver` seperti gambar dibawah ini

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic8.png)

Jika sudah tekan tombol kombinasi `CTRL+X` untuk menyimpan file yang sudah kita `edit` tadi, seperti tampak di bawah ini akan muncul pemberitahuan apakah ingin di simpan atau tidak editan tersebut

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic9.png)

Tekan tombol `Y` untuk menyetujinya, dan akan memberikan pesan konfirmasi bahwa file yang diedit tadi disimpan di alamat direktori tersebut `File Name to Write: /etc/hostname`, Tekan `Enter` Untuk `menyimpan` dan langsung `keluar` dari editor `nano`:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic10.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic11.png)

Setelah itu langsung kita beranjak ke settingan atau konfigurasi untuk `hosts` pada direktory dan file `/etc/hosts`, dengan mengetikkan command seperti berikut **septiyadii@webserver: $~** `sudo nano /etc/hosts`, nah mungkin ada pertanyaan, `kenapa kok di file ini perlu di setting juga`, jadi intinya `hostname` ini akan bekerja pada sistem server yang sudah kita buat tadi, `jika salah satu di ubah dan yang **lainnya** tidak di rubah` maka proses sistem yang mungkin akan kita `eksekusi` akan mengalami `error` jadi `2 file` ini harus di ubah, dan ke-2 file ini nama `hostname` **harus** sama misalkan `webserver`:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic13.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic14.png)

dan ini di konfigurasi `hostname`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic6.png)

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic11.png)

Dan berikut ini didalam file konfigurasi `/etc/hosts`, dan ini sebelum dirubah, karena pada saat pembuatan awal nama komputer server kita adalah `septiyadii`, dan berikut:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic14.png)

Dibawah ini gambar dimana `hostname` sudah dirubah menjadi `webserver`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic15.png)

Kemudian tekan tombol kombinasi `CTRL+X` untuk `menyimpan` sekaligus `keluar` dari `editor nano` kemudian akan muncul seperti berikut. 

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic16.png)

Lalu kemudian tekan tombol `Y` untuk menyetujui dan menyimpan editan file

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic17.png)

Lalu reboot sistem komputer server seperti command di bawah ini

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic18.png)

dan berikut adalah hasil konfigurasinya

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic19.png)

Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasi dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi, Website atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas