# DBMS dan SQL
Dalam mempermudah melakukan pengolahan database dan menghubungkan antara user dengan database maka diperlukan sebuah DBMS atau (Database Management System). Dengan menggunakan DBMS yang dalam matkul ini menggunakan MariaDB maka kita dapat melakukan manipulasi terhadap database menggunakan Query atau perintah yang pada pembalajaran kali ini menggunakan SQL (Structured Query Language). Salah satu contoh sederhana penggunaan SQL adalah:
```SQL
SELECT nama_lengkap from data_mahasiswa
```
Pada Query di atas kita melakukan pengambilan data pada kolom `nama_lengkap` di dalam tabel `data_mahasiswa`.

Untuk menggunakan SQL maka kita perlu melakukan instalasi terhadap MariaDB dan SQL itu sendiri. Pada pembelajaran kali ini untuk mempermudah dan mempersingkat penyediaan resource keperluan pembelajaran kita dapat menginstall SQL melalui XAMPP. Dikarenakan kita menginstall SQL melalui XAMPP maka untuk menggunakan SQL kita harus terlebih dahulu mengaktifkannya melalui XAMPP Control, kemudian jika ingin menggunakan SQL di phpmyadmin maka perlu diaktifkan pula apache sebagai web servernya.

![image](https://user-images.githubusercontent.com/94579033/236236644-9baa68bc-4336-4f7e-8a49-66275f924337.png)

# DDL dan DML
Pembelajaran selanjutnya adalah kita akan belajar mengenai DDL dan DML untuk melakukan pengolahan database melalui query query SQL.
![](https://assets.digitalocean.com/articles/how-to-use-sql-header/SQL-header-image.jpg)
## DDL
DDL atau `Data Definition Languange` seperti kepanjangannya yaitu `Definition` artinya DDL merupakan perintah atau query di dalam SQL untuk melakukan pendefinisian dari database itu sendiri seperti struktur dan schemanya (hubungan antara tabel, kolom, konstrain, dan indeks dalam basis data). DDL juga digunakan untuk memanipulasi struktur dari databasenya seperti menambahkan kolom atau mengganti nama kolom. Adapun query dari DDL yang dapat digunakan antara lain:
1. CREATE: digunakan untuk membuat tabel, view, indeks, trigger, atau objek database lainnya.
2. ALTER: digunakan untuk mengubah struktur tabel, seperti menambahkan kolom atau mengubah tipe data kolom.
3. DROP: digunakan untuk menghapus tabel, view, indeks, trigger, atau objek database lainnya.
4. TRUNCATE: digunakan untuk menghapus seluruh data dalam tabel.
Contoh penggunaan:
**CREATE**
```SQL
CREATE TABLE customers (
  id INT PRIMARY KEY,
  name VARCHAR(50),
  email VARCHAR(50)
);
``` 
Pada contoh di atas kita melakukan pendeklarasian atau membuat sebuah tabel dengan nama  customers. Kemudian di dalamnya kita deklarasikan kolom-kolom yang akan dimiliki oleh tabel tersebut beserta tipe data, dan constraint dari kolom tersebut. Adapun secara garis besar tipe data yang dapat kita gunakan di dalam SQL antara lain:
1. Tipe data karakter: mencakup tipe data CHAR, VARCHAR, dan TEXT.
2. Tipe data numerik: mencakup tipe data INT, FLOAT, DECIMAL, dan NUMERIC.
3. Tipe data tanggal dan waktu: mencakup tipe data DATE, TIME, dan TIMESTAMP.
4. Tipe data boolean: mencakup tipe data BOOLEAN.
5. Tipe data binary: mencakup tipe data BLOB dan CLOB.
6. Tipe data lainnya: mencakup tipe data XML, JSON, dan UUID.
Kemudian `Primary Key` sendiri merupakan constraint yang menyatakan bahwa kolom tersebut adalah identitas dari tiap row sehingga haruslah bersifat unik atau tidak boleh sama dengan row lain. Aturan harus unik atau tidak boleh sama inilah yang disebut dengan `constraint`.
**ALTER**
```SQL
ALTER TABLE customers
ADD COLUMN phone VARCHAR(20);
```
Alter tabel di atas menyatakan bahwa kita akan melakukan perubahan terhadap tabel dengan nama `customers` yang mana perubahan yang dilakukan adalah penambahan kolom baru dengan nama `phone` dengan tipe data char dan total karakter yang dapat disimpan sejumlah 20.
**DROP**
```SQL
DROP TABLE customers;
```
Drop tabel digunakan untuk menghapus sebuah tabel yang mana pada kode di atas adalah tabel customer. Perlu diingat ketika ingin menghapus sebuah tabel perlu dipastikan sudah tidak ada relasi tabel tersebut dengan tabel lainnya karena dapat menggagalkan perintah drop.
**TRUNCATE**
```SQL
TRUNCATE TABLE nama_tabel;
```
Truncate berbeda dengan drop, jika drop menghapus tabel itu sendiri maka truncate digunakan untuk mengosongkan seluruh data di dalam tabel.

