<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Memasang SSH Server Untuk Remote Server
Perlu di perhatikan sebelum `meremote` komputer `server` kita perlu yang namanya `SSH Server` pada `VM` atau komputer server atau komputer tujuan, agar proses `remote` berjalan dan lancar, disamping itu `SSH menunjang tool` yang bisa `dimanfaatkan` oleh `client` dari jarak jauh untuk `mengambil data, dan lain sebagainya`.

## Install Paket SSH Server
`SSH` adalah aplikasi` pengganti remote login seperti telnet, rsh, dan rlogin`, yang jauh lebih `aman`. Fungsi utama aplikasi ini adalah untuk `mengakses` mesin secara `remote`. Sama seperti `telnet, SSH Client` menyediakan User dengan  Shell untuk remote ke mesin. Tidak seperti telnet, SSH menyediakan koneksi enkripsi antara klien dengan server. 

![sshid](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/sshid.png)

Dalam prakteknya, penggunaan menggunakan telnet dan ssh seperti perbedaan dengan mengakses website biasa dengan website yang lebih aman (HTTPS).

sumber: [http://blogs.masterweb.com/](http://blogs.masterweb.com/pengertian-dan-manfaat-ssh/)

Untuk menginstall paket dari SSH Server ini adalah sebagai berikut:<br>**septiyadii@webserver: $~** `sudo apt -y install openssh-server`

![picinst](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/installssh.png)

Jika installasi selesai kemudian lihat status dari SSH Server apakah sudah aktif atau belum, yaitu dengan command seperti berikut:<br>**septiyadii@webserver: $~** `sudo service ssh status`

![sshid](https://github.com/septiyadii/Course-of-Website/blob/master/img/ssh/pic2.png)

Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasi VirtualBox dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas