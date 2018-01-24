# Konfigurasi Ubuntu Server 16.04.03 LTS di VM
Setelah membuat `VM (Virtual Machine)` kemudian menginstall `OS Server di VM` juga sudah `selesai` selanjutnya kita akan menginstall beberapa `paket` yang akan kita gunakan untuk `membangun Web Server`, berikut ulasannya:

## Meng-Update & Upgrade Paket didalam Server
Sebelum melakukan `Update & Upgrade` paket yang ada di dalam server alangkah lebih baiknya coba kita lakukan `pengaturan untuk VM` yang sudah kita buat, nah yang akan kita `setting` adalah mengatur `jaringan atau network VM` kita, karena kenapa, VM kita secara `default` memiliki `jaringan` yang `menginduk pada VM` dan pastinya `IP dari VM` akan `beda`, nah ini akan `berpengaruh` pada `pengambilan data` dari VM `Web Server` yang sudah kita buat ke `website` maupun `mobile apps` yang didepan akan kita buat, oke so kita buka terlebih dahulu VirtualBox Managernya seperti dibawah ini:

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic1.png)

Setelah masuk ke dalam mode `Setting` kemudian pilih Tab `Network` kemudian pada `Adapter 1` dan pada Bagian `Attached to:` pilih `Bridge Adaptor`

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic2.png)

Nah kemudian pada bagian `Permiscuous mode:` pilih `Allow All`, Jika sudah klik OK, dan coba Jalankan ulang VM.

![pic2](https://github.com/septiyadii/Course-of-Website/blob/master/img/config-vm/pic3.png)

Dan berikut adalah sebelum Settingan Network VM di rubah

