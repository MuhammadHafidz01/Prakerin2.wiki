**Assalamualaikum wr wb**

Kali ini saya akan menjelaskan tentang LIMIT dan ORDEY BY clause. LIMIT clause digunakan untuk menampilkan isi data pada field berdasarkan urutan/posisi, sedangkan ORDER BY clause digunakan untuk mengurutkan isi data pada field dari kecil-besar ataupun sebaliknya. Agar lebih jelas kita akan melakukan praktek sebagai berikut : 

* LIMIT clause

![Screenshot_3](https://user-images.githubusercontent.com/75656539/110478281-c50a9200-8116-11eb-942f-4cd95d0bdb0f.png)

Command = **select * from nama_table LIMIT 2;**

![Screenshot_4](https://user-images.githubusercontent.com/75656539/110478498-00a55c00-8117-11eb-973f-f5de910d4ebc.png)

Command akan menampilkan isi data 2 teratas/pertama pada table. Contoh lainnya sebagai berikut : 

Command = **select * from nama_table LIMIT 4;**

![Screenshot_5](https://user-images.githubusercontent.com/75656539/110478733-3a766280-8117-11eb-9683-ea41148e2aca.png)

Command akan menampilkan isi data 4 teratas pada table.

* ORDER BY clause

![Screenshot_3](https://user-images.githubusercontent.com/75656539/110478281-c50a9200-8116-11eb-942f-4cd95d0bdb0f.png)

Command = **select * from nama_table ORDER BY nama_field;**

![Screenshot_6](https://user-images.githubusercontent.com/75656539/110479150-afe23300-8117-11eb-8c58-68c19c62e41d.png)

Command akan mengurutkan isi data pada field berdasarkan nama yang abjad awalnya dari A-Z. 

Untuk mengurutkan isi data dari yang besar-kecil menggunakan command sebagai berikut : 

Command = **select * from nama_table ORDER BY nama_field DESC;**

![Screenshot_7](https://user-images.githubusercontent.com/75656539/110479633-339c1f80-8118-11eb-99cb-0fac26377ad6.png)

Command akan mengurutkan isi data pada field berdasarkan nama yang abjad awalnya dari Z-A.

Sekian dari saya Terimakasih 👍 👍 👍 