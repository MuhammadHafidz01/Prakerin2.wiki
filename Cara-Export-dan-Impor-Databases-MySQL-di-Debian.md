**Assalamualaikum wr wb**

Kali ini saya akan menjelaskan tentang Cara meng-export dan impor databases MySQL menggunakan Debian. Berikut langkah-langkah nya : 

* Export

1. Login pada Debian terlebih dahulu.

2. Login super user sebagai root/user.

> Command = **su/su nama_user**

3. Pastikan kalian telah membuat Databases, Table, Field dan telah di isi data.

4. Pindah direktori ke */tmp*.

> Command = **cd /tmp**

5. Export Database ke dalam file yang nanti isi file tersebut berisi table,field serta data yang ttelah dibuat dalam database.

> Command = **mysqldump nama_database > nama_file.txt**

![Screenshot_1](https://user-images.githubusercontent.com/75656539/110481165-d903c300-8119-11eb-858b-336106cdd5e0.png)

6. Periksa isi direktori */tmp* apakah file berhasil dibuat atau tidak.

> Command = **ls -lah**

![Screenshot_2](https://user-images.githubusercontent.com/75656539/110481172-da34f000-8119-11eb-8dc7-c6d668aa54f6.png)

7. Akses isi file tersebut untuk melihat isi file.

> Command = **nano nama_file.txt**

![Screenshot_3](https://user-images.githubusercontent.com/75656539/110481175-dacd8680-8119-11eb-8a85-ec0aa81f4154.png)

* Impor

1. Login MySQL sebagai root/user.

> Command = **mysql -u root/nama_user -p**

![Screenshot_4](https://user-images.githubusercontent.com/75656539/110481723-73640680-811a-11eb-9dc6-0aca6e369487.png)

Jika menggunakan root, password cukup langsung Enter saja.

2. Buat database baru.

> Command = **create database nama_database;**

![Screenshot_5](https://user-images.githubusercontent.com/75656539/110481725-73fc9d00-811a-11eb-9da1-962cca203a6e.png)

3. Keluar dari MySQL.

> Command = **CTRL + C**.

4. Impor isi file yang berisi data dari database yang tadi di export ke database yang baru dibuat.

> Command = **mysql -u root/user -p database_baru < file.txt**

![Screenshot_7](https://user-images.githubusercontent.com/75656539/110481719-7232d980-811a-11eb-97fa-a93f9e46b0c9.png)

5. Login kembali ke MySQL.

6. Cek semua database pada user.

> Command = **show databases;**

![Screenshot_9](https://user-images.githubusercontent.com/75656539/110482803-a064e900-811b-11eb-8e63-e9282379014e.png)

7. Akses database pertama yang telah dibuat.

> Command = **use database;**

![Screenshot_10](https://user-images.githubusercontent.com/75656539/110482804-a0fd7f80-811b-11eb-919d-d87a8c2a0b69.png)

8. Tampilkan semua table pada database.

> Command = **show tables;**

![Screenshot_11](https://user-images.githubusercontent.com/75656539/110482795-9e028f00-811b-11eb-882d-aedf67a71481.png)

9. Akses database baru yang tadi sudah di impor.

![Screenshot_12](https://user-images.githubusercontent.com/75656539/110482799-9f33bc00-811b-11eb-91d2-1d2c7e53ea80.png)

10. Tampilkan semua table pada database.

![Screenshot_13](https://user-images.githubusercontent.com/75656539/110483290-2b45e380-811c-11eb-8565-96ea3a0ea575.png)

Sekian dari saya Terimakasih 👍 👍 👍  