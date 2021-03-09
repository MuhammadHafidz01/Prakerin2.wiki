**Assalamualaikum wr wb**

Kali ini saya akan menjelaskan tentang Wildcard SQL, karakter Wildcard digunakan untuk menggantikan satu atau lebih karakter. Karakter wildcard digunakan dengan operator SQL LIKE. Operator LIKE digunakan dalam klausa WHERE untuk mencari pola tertentu dalam field.

Karakter Wildcard ada 2 yaitu sebagai berikut : 

**% (Percent)** = Digunakan untuk mencari/mencocokan 1 atau lebih karakter pada data di field.

**_ (Underscore)** = Digunakan untuk mencari/mencocokan 1 karakter pada data di field.  

Agar lebih mudah dipahami, langsung dipraktekan langsung sebagai berikut : 

* % (Percent)

1. **Select * from nama_table where field LIKE 'XXX%';**. -> Mencari isi data yang 3 karakter depan nya memiliki nilai XXX.

![Screenshot_1](https://user-images.githubusercontent.com/75656539/110424653-b485f780-80d5-11eb-816f-3faec3ce0244.png)

Contoh diatas, command akan menampilkan isi data pada field Gaji yang karakter pertama nya memiliki nilai 4.

2. **Select * from nama_table where field LIKE '%XXX';** -> Mencari isi data yang 3 karakter paling belakang nya memiliki nilai XXX

![Screenshot_2](https://user-images.githubusercontent.com/75656539/110425398-df248000-80d6-11eb-8dcc-20cb8a5a9fa8.png)

Contoh diatas, command akan menampilkan isi data pada field Gaji yang karakter paling belakang nya memiliki nilai 4.

3.  **Select * from nama_table where field LIKE '%XXX%';** -> Mencari isi data yang memiliki nilai XXX disemua posisi.

![Screenshot_3](https://user-images.githubusercontent.com/75656539/110425716-5eb24f00-80d7-11eb-9cbb-c0418b0cdce3.png)

Contoh diatas, command akan menampilkan isi data pada field Gaji yang memiliki nilai 4 diposisi manapun. 

Kesimpulan nya karakter % bisa digunakan untuk mencari isi data pada field tanpa harus memasukan isi data yang dicari secara spesifik, jika kalian mencari isi data namun lupa isi data tersebut secara spesifik kalian bisa menggunakan karakter % ini.

* _ (Underscore)

1. **Select * from nama_table where field LIKE 'XXX____';** -> Mencari isi data yang memiliki total 7 karakter dimana karakter 1 - 3 memiliki nilai XXX.

![Screenshot_10](https://user-images.githubusercontent.com/75656539/110426271-5eff1a00-80d8-11eb-988b-820abc945b08.png)

Contoh diatas, command akan menampilkan isi data pada field Gaji yang memiliki total 7 karakter dimana karakter 1 - 4 memiliki nilai 4500.

2. **Select * from nama_table where field LIKE '____XXX';** -> Mencari isi data yang memiliki total 7 karakter dimana karakter 5 - 7 memiliki nilai XXX.

![Screenshot_11](https://user-images.githubusercontent.com/75656539/110426206-45f66900-80d8-11eb-8ce7-24fa95ff600d.png)

Contoh diatas, command akan menampilkan isi data pada field Gaji yang memiliki total 7 karakter dimana karakter 2 - 7 memiliki nilai 500000.

Kesimpulan nya karakter _ digunakan untuk mencari isi data pada field dengan memasukan data yang dicari secara spesifik. Berbeda dengan % yang bisa mencari isi data tanpa harus memasukan data yang dicari secara spesifik, karakter _ tidak dapat menampilkan isi data yang dimasukan secara tidak spesifik/lengkap.

Sekian dari saya Terimakasih 👍 👍 👍 