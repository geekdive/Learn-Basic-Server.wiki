<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Membuat User untuk FTP (File Transfer Protocol) Akses Untuk User dan Memberi Hak Akses terhadap FTP Akses
Seperti yang kita sadari, Anda berada di direktori home `default` untuk pengguna `septiyadii`, itulah mengapa kita akan membuat user baru dengan mengarah pada folder yang sudah dibuat sebelumnya yaitu folder `/home/septiyadii/praktikumWEB/` sebagai folder utama akses user, jadi kita bisa mengaksesnya dengan mudah.

## Membuat User Baru untuk Akses FTP Server Kita
Oke sudah dibahas diatas, bahwa untuk alasan keamanan kita perlu membuat user baru untuk mengakses folder yang sudah dibuat dan di konfigurasi sebelumya, langsung saja misalkan kita akan membuat user dengan nama **general_user** untuk membuat user tersebut kita perlu mengeksekusi command seperti dibawah ini:

### 1. Buat User Baru
```
septiyadii@webserver:~$ sudo adduser general_user
perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
	LANGUAGE = (unset),
	LC_ALL = (unset),
	LC_PAPER = "id_ID.UTF-8",
	LC_ADDRESS = "id_ID.UTF-8",
	LC_MONETARY = "id_ID.UTF-8",
	LC_NUMERIC = "id_ID.UTF-8",
	LC_TELEPHONE = "id_ID.UTF-8",
	LC_IDENTIFICATION = "id_ID.UTF-8",
	LC_MEASUREMENT = "id_ID.UTF-8",
	LC_CTYPE = "en_US.UTF-8",
	LC_TIME = "id_ID.UTF-8",
	LC_NAME = "id_ID.UTF-8",
	LANG = "en_US.UTF-8"
    are supported and installed on your system.
perl: warning: Falling back to a fallback locale ("en_US.UTF-8").
Adding user `general_user' ...
Adding new group `general_user' (1001) ...
Adding new user `general_user' (1001) with group `general_user' ...
Creating home directory `/home/general_user' ...
Copying files from `/etc/skel' ...
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
Changing the user information for general_user
Enter the new value, or press ENTER for the default
	Full Name []: Asep Septiadi
	Room Number []: -
	Work Phone []: -
	Home Phone []: -
	Other []: -
Is the information correct? [Y/n] y
septiyadii@webserver:~$
```
### 2. Membuat Folder untuk Tujuan Akses dari User Baru
Kemudian kita akan mengarahkan ke folder dimana user berada seperti pada **command** berikut:

```
septiyadii@webserver:~$ cd /home/general_user/
septiyadii@webserver:/home/general_user$ mkdir praktikumWEB
mkdir: cannot create directory 'praktikumWEB': Permission denied
septiyadii@webserver:/home/general_user$ sudo mkdir praktikumWEB
septiyadii@webserver:/home/general_user$ sudo mkdir praktikumWEB/praktikum1
septiyadii@webserver:/home/general_user$ sudo mkdir praktikumWEB/praktikum2
septiyadii@webserver:/home/general_user$ sudo mkdir praktikumWEB/praktikum3
septiyadii@webserver:/home/general_user$ tree
.
└── praktikumWEB
    ├── praktikum1
    ├── praktikum2
    └── praktikum3

4 directories, 0 files
septiyadii@webserver:/home/general_user$ 
```

### 3. Mengkonfigurasi Arah Direktory Default File proftpd.conf
kemudian pada settingan `proftpd.conf` atur dan arahkan ke folder `/home/general_user/praktikumWEB/` seperti berikut:

> **septiyadii@webserver:~$ **`sudo nano /etc/proftpd/proftpd.conf`

```
# Use this to jail all users in their homes
DefaultRoot                     /home/general_user/praktikumWEB/
```
Jika sudah kemudian restart service proftpd dengan `command` seperti berikut:

> **septiyadii@webserver:~$ **`sudo service proftpd [start|stop|restart|status]`

### 4. Coba Akses dengan File Exploler
Untuk mengecek dan mengetes bisa kita lakukan seperti dibawah ini, sebelumnya coba beri kan hak akses terhadap folder yang akan dituju dengan command seperti berikut, pada bagian ini ketikkan command dibawah ini:

> `ftp://ip-tujuan` kemudian tekan tombol **Connect**

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/usercreate/pic3.png)

Pada bagian ini masukkan `Username & Password` lalu pilih centang `Forget password immediately`

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/usercreate/pic4.png)

Berikut adalah hasil dari akses atau remote folder dengan FTP 

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/usercreate/pic5.png)

Kemudian coba buat folder seperti dibawah ini

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/usercreate/pic6.png)

Dan dibawah ini adalah hasilnya

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/usercreate/pic8.png)

> **septiyadii@webserver:~$** `sudo chmod 777 /home/general_user/praktikumWEB/`

Untuk memastikan lihat struktru directory nya, jika belum menginstall tree program ketik dan exekusi command dibawah ini:

> **septiyadii@webserver:~$ ** `sudo apt -y install tree`

```
septiyadii@webserver:~$ tree /home/general_user/
/home/general_user/
└── praktikumWEB
    ├── praktikum1
    ├── praktikum2
    ├── praktikum3
    └── tesCreateFile

5 directories, 0 files
septiyadii@webserver:~$ 
```
Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasi dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi, Website atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas