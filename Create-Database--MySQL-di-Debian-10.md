**Assalamualaikum wr wb**

Sebelumnya saya menjelaskan cara membuat database di mysql menggunakan XAMPP, kali ini saya akan menjelaskan cara membuat database di mysql juga tapi kali ini saya menggunakan Debian 10. Langsung saja kita bahas langkah-langkah nya.

Langkah-langkah :

1. Update repository kalian terlebih dahulu sebelum melakukan konfigurasi.

> Command : *apt-get update*

2. Install *MySQL* pada debian.

> Command : *apt-get install default-mysql-server*

![Screenshot_3](https://user-images.githubusercontent.com/75656539/109298954-e9d54e80-7866-11eb-9cbd-9a349db1a42d.png)

3. Install mysql secure untuk mengamankan settingan default mysql. 

> Command : *mysql-secure-installation*

![Screenshot_4](https://user-images.githubusercontent.com/75656539/109299252-65370000-7867-11eb-9ccb-322f7ccc55dd.png)

![Screenshot_5](https://user-images.githubusercontent.com/75656539/109299256-66682d00-7867-11eb-9c2c-f73810f84d7f.png)

4. Login ke mysql menggunakan user root. Lalu buat Database yang kalian mau gunakan.

> Command : *mysql -u root -p* | *create database nama;*

![Screenshot_7](https://user-images.githubusercontent.com/75656539/109299379-96afcb80-7867-11eb-84d7-d98e4fdd07e9.png)

5. Gunakan Database yang telah dibuat.

> Command : *use Database*

![Screenshot_8](https://user-images.githubusercontent.com/75656539/109299557-e0001b00-7867-11eb-8571-b8bc1a8eb649.png)

6. Buat tabel dan field yang telah kalian rancang dengan rumus nya.

> Command : *create table nama (* | *namafield tipedata(value range) NOT NULL/NULL,* | *PRIMARY KEY (Namafield)*

![Screenshot_9](https://user-images.githubusercontent.com/75656539/109299773-379e8680-7868-11eb-8d35-6d1d4c7ec7bc.png)

![Screenshot_13](https://user-images.githubusercontent.com/75656539/109300555-37eb5180-7869-11eb-96db-bd1214a75d60.png)

7. Insert data ke field pada tabel yang telah dibuat. Jika sudah di insert langsung dicek dengan select.

> Command : *insert into table (field1,field2,field3,.....)* | *values (data1,data2,data3,......);* | *select * from table;*

![Screenshot_10](https://user-images.githubusercontent.com/75656539/109300955-ce1f7780-7869-11eb-9478-0718959a99d2.png)

![Screenshot_14](https://user-images.githubusercontent.com/75656539/109300954-cd86e100-7869-11eb-93c9-0a1b82a70752.png)

![Screenshot_14 1](https://user-images.githubusercontent.com/75656539/109300948-cc55b400-7869-11eb-8e7c-1017a996b699.png)

![Screenshot_14 2](https://user-images.githubusercontent.com/75656539/109300951-cd86e100-7869-11eb-9b0b-ab7c20138edc.png)

8. Delete satu baris data pada field dengan karakteristik.

> Command : *delete from table where field='data';* | untuk menghapus semua data pada table *delete from table;*

![Screenshot_18](https://user-images.githubusercontent.com/75656539/109301212-3c643a00-786a-11eb-9c68-e8d9c3a6ad87.png)

9. Menambahkan field pada tabel.

> Command : *alter table namatable* | *add namafield tipedata(value range);*

![Screenshot_20](https://user-images.githubusercontent.com/75656539/109301481-9a911d00-786a-11eb-8c7f-aeb156795380.png)

10. Update data pada tabel.

> Command : *update namatable* | *set field='data';*

![Screenshot_21](https://user-images.githubusercontent.com/75656539/109301657-d4faba00-786a-11eb-9b0e-16b034a28275.png)
