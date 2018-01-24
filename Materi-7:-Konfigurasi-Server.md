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

## Mengubah Nama Komputer (Hostname)
Selanjutnya kita coba ubah `nama komputer sever` yang sudah kita buat tadi, yaitu caranya sebagai berikut, sebelumnya untuk mengingatkan kembali ketika kita ingin mengubah nama komputer misal: septiyadii@`septiyadii` dan nama yang dibelakang adalah 'Hostname komputer kita, dan nama yang didepan septiyadii@.. adalah `username`, sangat krusial apabila kita ingin mengubah usernamae, jadi abaikan apabila ingin merubah usernama, nah penting ketiaka membuat username di awal-awal installasi harus sesuai dengan keinginan, misal `webserver@septiyadii`, nah berikut adalah cara merubah 'hostname' komputer kita:

