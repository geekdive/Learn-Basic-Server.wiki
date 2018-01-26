<kbd>[Kembali Ke Halaman Utama WiKi](https://github.com/septiyadii/Course-of-Website/wiki)</kbd>
# Konfigurasi Folder Web Server di Tentukan Oleh Pengguna
Pada pembahasan kali ini akan dibahas cara mengarahkan `directory root web server default` yang berada di `/var/www/html/` bisa kita alihkan ke directory user yang sudah kita atur sebelumnya, misal: sebelumnya default root web server kita ada di folder tersebut jadi ketika kita membuat file project website, harus mengarah pada directory tersebut;

```
septiyadii@webserver:~$ cd /var/www/html/
septiyadii@webserver:/var/www/html$ sudo mkdir projectWEB
[sudo] password for septiyadii: 
septiyadii@webserver:/var/www/html$ ls -li
total 20
150710 -rw-r--r-- 1 root     root     11321 Jan 25 09:51 index.html
150852 -rw-r--r-- 1 www-data www-data    20 Jan 25 10:23 info.php
150671 drwxr-xr-x 2 root     root      4096 Jan 26 07:16 projectWEB
septiyadii@webserver:/var/www/html$ cd projectWEB/
```
Pada bagian ini sisipkan sourcecode berikut:

```
septiyadii@webserver:/var/www/html/projectWEB$ sudo nano index.html
```

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/project/pic2.png)

```
septiyadii@webserver:/var/www/html/projectWEB$ tree
.
└── index.html

0 directories, 1 file
septiyadii@webserver:/var/www/html/projectWEB$ 
```

dan kita coba akses dengan browser di komputer client, seperti berikut:

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/project/img1.png)

## Merubah Arah Directory Root Web Server 
Kurang lebih gambarannya bisa dilihat pada schema dibawah ini, perhatikan schema dibawah:

Arahkan ke user folder dimana user berada, misalkan seperti dibawah:
```
septiyadii@webserver:~$ cd /home/septiyadii/
```

Kemudian buat folder didalamnya dengan command `sudo mkdir projectWEB`
```
septiyadii@webserver:~$ sudo mkdir projectWEB
septiyadii@webserver:~$ ls
projectWEB
septiyadii@webserver:~$ ls -li
total 4
422207 drwxr-xr-x 2 root root 4096 Jan 26 07:29 projectWEB
```

Kemudian beri hak akses atas folder tersebut dengan command `sudo chmod 777 projectWEB/`
```
septiyadii@webserver:~$ sudo chmod 777 projectWEB/
septiyadii@webserver:~$ ls -li
total 4
422207 drwxrwxrwx 2 root root 4096 Jan 26 07:29 projectWEB
septiyadii@webserver:~$ tree
.
└── projectWEB

1 directory, 0 files
septiyadii@webserver:~$ 
```

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/project/pic4.png)

## Konfigurasi File `proftpd.conf`
pada latihan-latihan sebelumnya kita sudah belajar mengarahkan FTP foldet akses, kemudian dibawah arahkan ke folder dimana sudah kita buat tadi yaitu ke `/home/septiyadii/projectWEB/`:

> **septiyadii@webserver:~$** `sudo nano /etc/proftpd/proftpd.conf`

Atur dan setting DefaultRoot seperti dibawah:
```
# Use this to jail all users in their homes
DefaultRoot                     /home/septiyadii/projectWEB/
```

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/project/pic3.png)

Jika sudah `save` kemudian `restart service` **proftpd**, buat file dan coba akses menggunakan file exploler atau browser client:

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/project/pic5.png)

oke, akses file sudah bisa, dan terarah, selanjutnya `merubah` atau meng`config` arah default **Web Server**, sebelumnya kita masuk ke file configurasi seperti dibawah ini

> septiyadii@webserver:~$ sudo nano /etc/apache2/sites-available/000-default.conf

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/project/pic6.png)

```
DocumentRoot /home/septiyadii/projectWEB    

<Directory /home/septiyadii/projectWEB/>
     Options Indexes FollowSymLinks
     AllowOverride None
     Require all granted
</Directory>
```

Kemudian restart service dari apache dengan commandc`sudo service apache2 restart`

```
septiyadii@webserver:~$ sudo nano /etc/apache2/sites-available/000-default.conf 
septiyadii@webserver:~$ sudo service apache2 restart 
septiyadii@webserver:~$ sudo service apache2 status
● apache2.service - LSB: Apache2 web server
   Loaded: loaded (/etc/init.d/apache2; bad; vendor preset: enabled)
  Drop-In: /lib/systemd/system/apache2.service.d
           └─apache2-systemd.conf
   Active: active (running) since Fri 2018-01-26 07:50:54 WIB; 4s ago
     Docs: man:systemd-sysv-generator(8)
  Process: 2011 ExecStop=/etc/init.d/apache2 stop (code=exited, status=0/SUCCESS
  Process: 2039 ExecStart=/etc/init.d/apache2 start (code=exited, status=0/SUCCE
    Tasks: 6
   Memory: 17.0M
      CPU: 470ms
   CGroup: /system.slice/apache2.service
           ├─2056 /usr/sbin/apache2 -k start
           ├─2059 /usr/sbin/apache2 -k start
           ├─2060 /usr/sbin/apache2 -k start
           ├─2061 /usr/sbin/apache2 -k start
           ├─2062 /usr/sbin/apache2 -k start
           └─2063 /usr/sbin/apache2 -k start

Jan 26 07:50:52 webserver systemd[1]: Starting LSB: Apache2 web server...
Jan 26 07:50:52 webserver apache2[2039]:  * Starting Apache httpd web server apa
Jan 26 07:50:53 webserver apache2[2039]: AH00558: apache2: Could not reliably de
Jan 26 07:50:54 webserver apache2[2039]:  *
```

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/project/pic8.png)

dan berikut adalah tampilanya setelah di atur dan dirubah `Directory Root` dari Web Server 

![](https://github.com/septiyadii/Course-of-Website/blob/master/img/project/pic9.png)

Done.

## Tugas
Setelah cara diatas coba lakukan download aplikasi dan kemudian menginstallnya, dan tuangkan ke dalam tulisan, tulisan boleh di simpan di WiKi, Website atau Tulisan bentuk Softcopy dalam aplikasi Word.
- Dikumpulkan Paling Lambat **Besok** Pada Jam Pertama Kelas