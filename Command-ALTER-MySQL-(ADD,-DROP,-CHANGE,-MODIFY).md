**Assalamualaikum wr wb**

Kali ini saya akan menjelaskan command **ALTER** pada MySQL. Command ALTER digunakan untuk merubah atau memodifikasi tabel yang sudah ada atau sebelumnya pernah kita buat, baik itu menambahkan kolom baru, modifikasi kolom ataupun menghapus kolom. Singkatnya, ALTER TABLE ini digunakan untuk merubah struktur sebuah table.

* Menambahkan Field pada table.

> Command : **alter table nama_table add nama_field tipedata(value range) NOT NULL/NULL;**

![Screenshot_5](https://user-images.githubusercontent.com/75656539/110418235-c2ce1680-80c9-11eb-9c2c-7ff40a91adc3.png)

* Mengubah nama Field pada table.

> Command : **alter table nama_table change nama_field nama_field_baru tipedata(value);**

![Screenshot_6](https://user-images.githubusercontent.com/75656539/110418238-c366ad00-80c9-11eb-8d67-f404a8290527.png)

Untuk tipedata nya tetap seperti yang telah dibuat.

* Memodifikasi tipe data pada Field.

> Command : **alter table nama_table nama_field tipedata_baru(value);**

![Screenshot_7](https://user-images.githubusercontent.com/75656539/110418228-c1045300-80c9-11eb-88b3-76dceca91a2f.png)

* Menghapus Field pada table.

> Command : **alter table nama_table drop nama_field;**

![Screenshot_8](https://user-images.githubusercontent.com/75656539/110418234-c2358000-80c9-11eb-8f17-081c8ee1c42c.png)

Berikut cara ADD, DROP, CHANGE, dan MODIFY field pada ALTER command, namun jika kita menambahkan field dengan cara diatas field akan otomatis ditempatkan di urutan paling belakang. Bagaimana jika kita ingin menambahkan field namun tidak mau ditempatkan diurutan paling akhir? Caranya dengan mennggunakan AFTER, cara nya gampang hanya menambahkan **AFTER nama_table** pada command ADD. Contohnya seperti dibawah : 

* Menambahkan field pada table dengan spesifik penempatan

> Command : **alter table nama_table add nama_field tipedata(value) NOT NULL/NULL after nama_table;**

![Screenshot_1](https://user-images.githubusercontent.com/75656539/110419458-f3af4b00-80cb-11eb-8af7-522e81799cb9.png)

Field akan ditambahkan setelah field yang dimasukan pada command. AFTER hanya dapat digunakan untuk ADD, jika ingin mengubah posisi field caranya dengan DROP lalu ADD menggunakan AFTER.

Sekian dari saya Terimakasih 👍 👍 👍 