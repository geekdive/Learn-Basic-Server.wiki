<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Mengakses VM untuk Memudahkan Konfigurasi
Jika dalam VM tidak bisa di `Copy` maupun di `Paste` ketika mengambil `source` atau `command`, nah salah satu caranya adalah dengan me`remote` VM dengan `Terminal`, `Putty` atau sejenisnya. Sebelumnya apa sih itu remote, nah dibawah ini akan dijelaskan apa itu remote.

## Apa itu Remote Server
**Dilansir dari Situs:** [IT Jurnal Dot Com](https://www.it-jurnal.com/pengertian-remote-server/)<br>
Secara definisi, `remote server` adalah `server` yang anda `akses` sebagai bagian dari `proses client `tanpa membuka koneksi terpisah, berbeda, ataupun langsung. SQL Server mengatur komunikasi antar server menggunakan RPC. SQL Server yang client terkoneksi oleh client yang bersangkutan membuka koneksi lain ke remote server dan mengajukan permintaan stored procedure ke remote server. Setiap hasil yang dikirim melewati server local, yang mana nantinya juga akan melewatkan hasilnya ke aplikasi client yang memulainya 

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/remote.jpg)

**Berbeda dengan Pendapat dari Website:** [Bisnis Dictionary](http://www.businessdictionary.com/definition/remote-server.html)<br>
`Komputer` yang `tidak terpasang` pada keyboard pengguna, namun di atasnya ia memiliki beberapa tingkat kontrol, entah berada di ruangan yang sama, bagian lain dari bangunan, atau bagian lain dunia. Disebut juga `komputer jarak jauh atau remote host` (`remote computer` or `remote host`).

![nat](https://github.com/septiyadii/Course-of-Website/blob/master/img/nat.png)

Inti dari penjelasan `Remote Server` adalah Kita mengakses komputer server dan kita mengakses sebagai `client` untuk `menajalankan, mengeksekusi, merubah dan lain-lain` artinya kita bisa `mengoperasikan komputer server` dari jarak yang tidak dekat, namun dengan jalur yang jelas. Langgsung saja meremote komputer server melalui terminal:

![ssh](https://raw.githubusercontent.com/septiyadii/Course-of-Website/master/img/updupgsistem/pic8.png)

Sudah di ketahui dalam hal ini **komputer server** dengan profile sebagai berikut:
- IP Address: `192.168.2.40`
- Username: `septiyadii`
- Password: `*********`

![pic1](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/pic1.png)

Untuk Melihat Installasi SSH Server [Disini](https://github.com/septiyadii/Course-of-Website/wiki/Materi-M:-Menginstall-Paket-SSH-Server-pada-VM-Web-Server).

Untuk Komputer Host/Laptop Utama dengan profile sebagai berikut:
- IP Address: `192.168.2.8`

![pic5](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/pic5.png)

## Remote VM dengan Terminal dengan SSH
Sebelum meremote dengan menggunakan terminal di Linux keturunan debian khususnya kita perlu meng`install` `openssh-client` untuk dapat mengakses server

![pic5](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/pic6.png)

![pic5](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/pic7.png)

Selanjutnya untuk meremote server yaitu dengan menggunakan command seperti berikut:<br>
> **septiyadii@webserver: $~** `ssh -l septiyadii 192.168.2.40`

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/remotessh.png)

kemudian ketik `YES` untuk menimpan sertifikat `SSH` sebagai `client` dari server yang kita akses disetujui, dan dibawah  ini gambar dimana kita akan diminta untuk memasukan password untuk mengakses server tersebut.

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/sshpass.png)

dan berikut hasilnya

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/pic8.png)

dan untuk memastikan apakah benar VM yang kita tuju sudah ter-remote dan masuk kedalam sistem, adalah dengan mengecek IP VM tersebut dan berikut:

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/ipserver.png)

## Remote VM dengan Putty
Putty adalah software remote console/ terminal yang digunakan untuk buat remote connection komputer melalui Port SSH atau sebagainya.

Sumber: [http://www.reaperz.net](http://www.reaperz.net/2013/05/apa-itu-putty-dan-kegunaannya.html)

Sebelumnya kita coba download terlebih dahulu Putty untuk OS yang digunakan disini saya menggunakan OS Linux, yaitu sebagai berikut:

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic1.png)

Kemudian kita akan langsung diarahkan ke website resmi `Putty`, lalu scroll sedikit kebawah

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic2.png)

Lalu pada bagian ini kita akan menginstall paket `Putty` dan `Putty-Tools`<br>
> **septiyadii@webserver: $~** `sudo apt -y install putty putty-tools`

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic3.png)

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic4.png)

Jika sudah selesai kemudian selanjutnya adalah mencari aplikasi di komputer kita seperti berikut:

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic5.png)

Jika sudah maka tampak seperti berikut: dan patut di perhatikan yang akan kita gunakan untuk komunikasi server menggunakan `SSH`, `Hostnmae` diisi dengan `IP`, untuk `Port` biarkan `default` yaitu `22`, kemudian untuk menyiman session beri nama session sesuai dengan kebutuhan disini saya beri nama `VM (praktikum-webserver)`

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic6.png)

Jika sudah tekan Open kemudian akan menampilkan informasi persetujuan untuk mengakses server, pilih `Accept` untuk menyetujuinya.

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic7.png)

Kemudian masukkan **Username:** `septiyadii`, dan **Password:** `*********`

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic8.png)

dan dibawah ini hasil dari remote yang berhasil dilakukan

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic9.png)

Kemudian cek IP dengan **ifconfig** seperti dibawah ini

![remote](https://github.com/septiyadii/Course-of-Website/blob/master/img/putty/pic10.png)

Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasi VirtualBox dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas
