[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)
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