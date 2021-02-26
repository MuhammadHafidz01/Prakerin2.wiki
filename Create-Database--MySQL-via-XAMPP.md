**Assalamualaikum wr wb**

Kali ini saya akan menjelaskan langkah-langkah membuat Database MySQL via XAMPP. MySQL adalah sebuah database management system (manajemen basis data) menggunakan perintah dasar **SQL** (Structured Query Language). Jadi MySQL adalah database server yang gratis dengan lisensi GNU General Public License (GPL) sehingga dapat Anda pakai untuk keperluan pribadi atau komersil tanpa harus membayar lisensi yang ada.

Langkah-langkah konfigurasi : 

1. Install terlebih dahulu aplikasi XAMPP nya. Jika belum download bisa klik link berikut https://www.apachefriends.org/download.html .

2. Buka *XAMPP Control Panel* pada PC kalian, klik *Start* pada MySQL.

![Screenshot_2](https://user-images.githubusercontent.com/75656539/109264004-d611f400-7836-11eb-8c9a-aac11053e53c.png)

3. Jalankan *cmd* dan pindah ke direktori MySQL.

> Command : **cd /xampp/mysql/bin**

![Screenshot_1](https://user-images.githubusercontent.com/75656539/109264128-107b9100-7837-11eb-9c24-612fed3f76ef.png)

4. Masuk ke MySQL sebagai root/user.

> Command : **mysql -u root -p**

![Screenshot_3](https://user-images.githubusercontent.com/75656539/109264298-589ab380-7837-11eb-90e6-ff68d03f84ac.png)

5. Buat Database.

> Command : **Create database nama**

![Screenshot_4](https://user-images.githubusercontent.com/75656539/109264380-7c5df980-7837-11eb-8aa3-2d85329a340a.png)

6. Gunakan Database yang telah dibuat.

> Command : **use database**.

![Screenshot_5](https://user-images.githubusercontent.com/75656539/109264472-9f88a900-7837-11eb-84fb-9b56c48d9e83.png)

7. Buat table beserta field dengan memasukan rumus yang sudah dibuat.

> Rumus : Buat tabel (**Create table nama (**) | Buat field (**nama tipedata(values range) NOT NULL/NULL ;**)

![Screenshot_6](https://user-images.githubusercontent.com/75656539/109264591-cb0b9380-7837-11eb-937d-88f5026ffa24.png)

Tipe data disini ada 2, yaitu **INT** dan **VARCHAR**. **INT** digunakan untuk data yang isinya hanya angka seperti No Telp, No Rumah DLL. Sedangkan **VARCHAR** digunakan untuk data yang isinya bervariasi seperti huruf,simbol,angka.

NOT NULL = untuk memastikan bahwa nilai pada field tersebut tidak boleh kosong.

NULL = nilai pada field tersebut boleh kosong/tidak diisi.

8. Insert data field pada tabel.

> Command : **insert into tabel (field 1,field 2,field 3,.....)** | **values(data 1,data 2,data 3,....);**

![Screenshot_6 1](https://user-images.githubusercontent.com/75656539/109264598-ccd55700-7837-11eb-97dc-103778b401c5.png)

9. Tampilkan isi tabel.

> Command : **select * from table**

![Screenshot_6 0](https://user-images.githubusercontent.com/75656539/109264596-cc3cc080-7837-11eb-8d99-12543766f5a1.png)

10. Menambahkan field baru pada tabel.

> Command : **alter table nama** | **add nama tipedata(value range);**

![Screenshot_11](https://user-images.githubusercontent.com/75656539/109267015-7ec25280-783b-11eb-8a51-d9820e7d8bf2.png)

11. Menghapus data pada field dengan karakteristik.

> Command : **delete from table where field='data'**

![Screenshot_12](https://user-images.githubusercontent.com/75656539/109267751-a9f97180-783c-11eb-959c-cf0c7c95f02a.png)

12. Melakukan Update data pada field.

> Command : **Update table** | **set field='data';**

![Screenshot_13](https://user-images.githubusercontent.com/75656539/109268048-18d6ca80-783d-11eb-9f61-d4459c2e8f07.png)

Sekian dari saya kurang lebihnya mohon dimaafkan. Wassalamualaikum wr wb.