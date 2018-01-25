<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Apakah FTP Server Perlu Di Config?
Pertanyaan bagus. nah dalam hal ini kita akan meng-`config` beberapa file yang ada di dalam `VM` web server salah satu nya adalah yang sudah kita install sebelumnya yaitu `FTP Server`, nah FTP Server secara `default` dia akan `mengacu` pada `direktory root user`, nah dalam hal ini user dapat meng-`custom` directorynya secara khusus. berikut implementasi FileZilla sebagai FTP Client mencoba mengakses FTP seperti dibawah ini:

sebelumnya sudah dibawas bahwa ketentuan sebagai berikut adalah:<br>
**Host:** `IP` dari `VM` tujuan<br>
**Username:** `Username` dari `VM` Tujuan<br>
**Password:** `Password` dari `VM` Tujuan<br>
**Port:** `Port FTP` yang digunakan disini `default` *21

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic1.png)

Dibawah ini apabila ingin `menge-test` dan `mengakses` ftp via `web browser` dengan mengetikkan `ftp://ip-tujuan`

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic2.png)

Hasil menampilkan data dari `FTP` yang kita Akses

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic3.png)

Sedangkan dibawah ini kita akan coba `mengakses` menggunakan `file exploler` dengan menggunakan `protocol FTP` sama seperti ketika mengakses via `Web Browser`, dan berikut:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic4.png)

Dibawah ini kita coba gunakan akun `default` pada saat kita login ke VM, dan centang `Forget Password Immediately` pengaturan ini `diterapkan` ketika `user keluar dari session`, bisa langsung `dihapus session` yang sudah dilakukan, agar `meminimalisir` ketika diakses kembali oleh `user original` tidak dapat digunakan karena sebab `session sudah diguanakan` dan tidak dapat dilepas kecuali `menghapus sessio`n itu tadi.

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic5.png)

Berikut adalah hasil akses file explolernya

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic6.png)

Done.

## Membuat Directory Tujuan Khusus FTP Akses
Dalam hal ini kita akan membuat `session` untuk para `user` akses agar ketika `mengakses file` user tidak `sembarangan` masuk `kedalam sistem komputer` atau `sistem filing` yang ada di `server` kita, nah `konfigurasi` ini juga `meminimalisir` user dapat mengakses folder dan file yang tentunya tidak atau `bukan` hak aksesnya, dan ini akah sangat `berbahaya` karena bisa jadi si user yang jail akan `merusak, mencuri bahkan menggagalkan sistem` komputer server kita agar `tidak berfungsi`, tentu sangat berbahaya, dan berikut konfigurasinya:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic7.png)

Sebelumnya kita samakan `persepsi` terlebih dahulu agar pembelajaran kedepan bisa selaras, nah pertama buat direcotry folder didalam server dengan `command` seperti dibawah ini:

Buat Directory Utama dengan nama `praktikumWEB`, `mkdir` merupakan `command` untuk membuat `folder / directory` pada linux

> **septiyadii@webserver:~$** `mkdir praktikumWEB`<br>

Setelah itu untuk melihat apakah folder tersebut sudah tercipta apakah belum, dengan cara melakukan `exekusi` dengan `command` dibawah ini, ls merupakan `command` untuk menampilkan `list` data yang ada didalam folder utama

> **septiyadii@webserver:~$** `ls`<br>
> **praktikumWEB**<br>

Kemudian `buat folder` lagi didalam folder utama `praktikumWEB` dengan nama `praktikum[no_praktikum]`

> **septiyadii@webserver:~$** `mkdir praktikumWEB/praktikum1`<br>
> **septiyadii@webserver:~$** `mkdir praktikumWEB/praktikum2`<br>
> **septiyadii@webserver:~$** `mkdir praktikumWEB/praktikum3`<br>

dan jika sudah selesai maka tampilannya akan seperti berikut:

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic8.png)

## Mengkonfigurasi FTP Server
Setelah membuat folder tujuan selanjutnya adalah tinggal `mengarahkan ke folder tujuan` agar ketika di laod oleh FTP Client file tampil, berikut ulasannya, ketikkan `command` berikut:

> **septiyadii@webserver:~$** `sudo nano /etc/proftpd/proftpd.conf`<br>

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic9.png)

Jika sudah masuk kemudian cari line

> #DefaultRoot                ~

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic10.png)

Nah kemudian pada bagian ini ubah seperti berikut

> DefaultRoot                /home/septiyadii/praktikumWEB/

nah settingan diatas agar folder FTP langsung mengarah pada folder tersebut

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic11.png)

Tekan tombol kombinasi `CTRL+X` untuk menyimpan dan tekan `Y` settingan sekaligus langsung keluar dari editor `nano` ketika selsai di save dengan menekan tombol `Enter`

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic12.png)

Terakhir tekan `Enter`

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic13.png)

dan berikut adalah setelah service di `restart` kemudian `status`nya ditampilkan

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic14.png)

Diakhir pada bagian ini kita coba akses menggunakan `file exploler`, cara mengaksesnya bisa dilihat di materi praktikum cara mengakses FTP Server

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic15.png)

dan dibawah ini kita coba akses melalui browser dan hasilnya tampil.

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic16.png)

dan dibawah ini kita coba akses melalui FTP Client, berikut tampilannya.

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/configftp/pic17.png)

Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasi dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi, Website atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas