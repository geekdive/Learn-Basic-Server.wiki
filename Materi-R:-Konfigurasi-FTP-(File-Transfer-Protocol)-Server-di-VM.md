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

## Mengkonfigurasi Directory Khusus FTP Akses
Dalam hal ini kita akan membuat `session` untuk para `user` akses agar ketika `mengakses file` user tidak `sembarangan` masuk `kedalam sistem komputer` atau `sistem filing` yang ada di `server` kita, nah `konfigurasi` ini juga `meminimalisir` user dapat mengakses folder dan file yang tentunya tidak atau `bukan` hak aksesnya, dan ini akah sangat `berbahaya` karena bisa jadi si user yang jail akan `merusak, mencuri bahkan menggagalkan sistem` komputer server kita agar `tidak berfungsi`, tentu sangat berbahaya, dan berikut konfigurasinya:

