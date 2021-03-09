**Assalamualaikum wr wb**

Kali ini saya akan menjelaskan tentang Cara Backup database MySQL menggunakan Debian. Langsung saja langkah-langkah nya sebagai berikut : 

1. Login pada debian terlebih dahulu

2. Login super user sebagai root/user.

> Command = **su/su user**.

3. Login ke MySQL sebagai root/user.

> Command : **mysql -u root/user -p**

Untuk menggunaka root, pada password langsung Enter saja.

4. Akses database yang mau di backup.

> Command = **use database**

5. Backup database kedalam file baru pada direktori.

> Command = **select * from nama_table into outfile '/lokasi_direktori/file.txt;**

![Screenshot_1](https://user-images.githubusercontent.com/75656539/110484535-52e97b80-811d-11eb-8706-1dbec58fbcf7.png)

6. Keluar dari MySQL.

> Command = **exit/CTRL + C**

![Screenshot_2](https://user-images.githubusercontent.com/75656539/110484544-53821200-811d-11eb-8c6d-a18a02531efc.png)

7. Cek isi direktori yang dijadikan tempat file backup untuk melihat apakah database berhasil dibackup atau belum.

> Command = **ls -lah**

![Screenshot_3](https://user-images.githubusercontent.com/75656539/110484546-541aa880-811d-11eb-8e26-a6b7547ff3bf.png)

8. Akses file backup untuk melihat isi file tersebut.

> Command = **nano file.txt**

![Screenshot_4](https://user-images.githubusercontent.com/75656539/110484548-54b33f00-811d-11eb-9ecc-4f9692d6afe0.png)

![Screenshot_5](https://user-images.githubusercontent.com/75656539/110484554-554bd580-811d-11eb-8f49-cadb7d3b3c5d.png)

Sekian dari saya Terimakasih 👍 👍 👍 