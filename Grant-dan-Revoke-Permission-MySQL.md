**Assalamualaikum wr wb**

Pada kesempatan kali ini saya akan membahas tentang **Grant dam Revoke Permission** pada MySQL. Apa itu Grant permission? Itu merupakan command/perintah yang digunakan untuk memberi/menambahkan hak akses pada user untuk melakukan konfigurasi pada database di MySQL. Sedangkan Revoke permission kebalikan dari Grant permission, command ini digunakan untuk menghapus/mencabut hak akses yang dimiliki user.

Dalam permission MySQL ada beberapa jenis tipe permission, yaitu :

1. ALL PRIVILEGES = memberi pengguna MySQL suatu akses penuh (create,select,delete,dll)

2. CREATE = memberi pengguna MySQL hak akses untuk membuat database ataupun table.

3. DROP = memberi pengguna MySQL hak akses untuk menghapus database ataupun table.

4. DELETE = memberi pengguna MySQL hak akses untuk menghapus baris/data pada table.

5. INSERT = memberi pengguna MySQL hak akses untuk menyisipkan/menginput data pada table.

6. SELECT = memberi pengguna MySQL hak akses untuk menampilkan seluruh isi dari database dan table.

7. UPDATE = memberi pengguna MySQL hak akses untuk memperbarui data pada table.

8. GRANT OPTION = memberi pengguna MySQL hak akses untuk memberikan izin atau menghapus privilese pengguna lainnya.

***
**PENGUJIAN**

1. Login ke MySQL menggunakan user root.

> Command : **mysql -u root -p**

![Screenshot_25](https://user-images.githubusercontent.com/75656539/109304206-7fc0a780-786e-11eb-84d7-f77cb7d63ddf.png)

Untuk password nya tidak usah diisi, langsung Enter saja.

2. Masuk ke Database MySQL.

> Command : **use mysql**

![Screenshot_26](https://user-images.githubusercontent.com/75656539/109304202-7e8f7a80-786e-11eb-9f39-2927b4bcb7de.png)

3. Buat user baru pada MySQL.

> Command : **create user 'newuser'@'localhost' identified by 'password';**

![Screenshot_1](https://user-images.githubusercontent.com/75656539/109303767-d5e11b00-786d-11eb-9cb1-d32ed04672be.png)

4. Beri hak akses pada user yang telah dibuat.

> Command : **grant tipe_permission on * . * to 'newuser'@'localhost';**

![Screenshot_2](https://user-images.githubusercontent.com/75656539/109303799-e2657380-786d-11eb-8955-5cd465e6513f.png)

5. Setelah memberi hak akses untuk user baru, selalu pastikan untuk memuat ulang semua privilese.

> Command : **flush privileges;**

![Screenshot_3](https://user-images.githubusercontent.com/75656539/109303802-e2657380-786d-11eb-9302-e2e5e042e97d.png)

6. Keluar dari user root dan Login menggunakan user yang telah dibuat.

![Screenshot_4](https://user-images.githubusercontent.com/75656539/109303806-e2fe0a00-786d-11eb-9e69-9fb7d5cb41c0.png)

7. Buat Database .

> Command : **Create database nama;**

![Screenshot_5](https://user-images.githubusercontent.com/75656539/109303807-e396a080-786d-11eb-8cec-309ade01cdca.png)

8. Masuk ke Database yang dibuat.

> Command : **use database**

![Screenshot_27](https://user-images.githubusercontent.com/75656539/109305578-83edc480-7870-11eb-8dd3-acb162ef1f03.png)

9. Buat table dan field yang sudah di rancang.

![Screenshot_6](https://user-images.githubusercontent.com/75656539/109305745-c0212500-7870-11eb-9b35-88fd6627b9f3.png)

![Screenshot_8](https://user-images.githubusercontent.com/75656539/109305783-ce6f4100-7870-11eb-9e0e-98d862dc74c5.png)

10. Input data ke field pada table, kemudian tampilkan isi table tersebut.

![Screenshot_7](https://user-images.githubusercontent.com/75656539/109305918-05dded80-7871-11eb-9205-faff8ef622da.png)

![Screenshot_9](https://user-images.githubusercontent.com/75656539/109305923-07a7b100-7871-11eb-992d-9a8a94af2a50.png)

![Screenshot_10](https://user-images.githubusercontent.com/75656539/109305925-08404780-7871-11eb-9802-5e2da126ad94.png)

11. Hapus baris/data pada table.

![Screenshot_11](https://user-images.githubusercontent.com/75656539/109306145-50f80080-7871-11eb-9c1f-943900c7eeb0.png)

12. Menambahkan field pada table.

![Screenshot_12 1](https://user-images.githubusercontent.com/75656539/109306563-ed220780-7871-11eb-8e46-cbadc2ff0f44.png)

13. Memperbarui data pada field.

![Screenshot_12](https://user-images.githubusercontent.com/75656539/109306562-ebf0da80-7871-11eb-819b-3cc7f6cec643.png)

Kesimpulan di atas adalah karena saya memberi permission ALL PRIVILEGES pada user, saya dapat melakukan semua command seperti langkah-langkah di atas. Namun jika saya hanya memberi permission select, maka user hanya bisa menampilkan isi data dan tidak dapat membuat, menambahkan, maupun menghapus data pada Database.