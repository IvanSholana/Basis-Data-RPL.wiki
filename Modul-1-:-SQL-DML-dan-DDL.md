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
CREATE TABLE nama_tabel();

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
ALTER TABLE nama_tabel

ALTER TABLE customers
ADD COLUMN phone VARCHAR(20);
```
Alter tabel di atas menyatakan bahwa kita akan melakukan perubahan terhadap tabel dengan nama `customers` yang mana perubahan yang dilakukan adalah penambahan kolom baru dengan nama `phone` dengan tipe data char dan total karakter yang dapat disimpan sejumlah 20.
**DROP**
```SQL
DROP TABLE nama_tabel;

DROP TABLE customers;
```
Drop tabel digunakan untuk menghapus sebuah tabel yang mana pada kode di atas adalah tabel customer. Perlu diingat ketika ingin menghapus sebuah tabel perlu dipastikan sudah tidak ada relasi tabel tersebut dengan tabel lainnya karena dapat menggagalkan perintah drop.
**TRUNCATE**
```SQL
TRUNCATE TABLE nama_tabel;
```
Truncate berbeda dengan drop, jika drop menghapus tabel itu sendiri maka truncate digunakan untuk mengosongkan seluruh data di dalam tabel.

# Constraint
Dalam mendeklarasikan database terdapat constraint atau aturan - aturan yang dapat ditetapkan kepada kolom data di dalam database. Constraint sendiri diterapkan untuk menjaga integritas dan kekonsistenan data di dalam database sehingga dapat menghindari terjadinya anomali data. Adapun demikian terdapat banyak macam dari constraint yang antara lain:
1. Primary Key Constraint
2. Unique Constraint 
3. Foreign Key Constraint
4. Not Null Constraint
5. Check Constraint
6. Default Constraint

## Primary Key
Pertama mari kita bahas mengenai primary key. Seperti diketahui bahwa primary key merupakan nilai yang digunakan sebagai identitas utama dari suatu baris data yang membedakannya dengan data lain agar menghindari duplikasi data. Untuk mendeklarasikan primary key di dalam DDL dapat dilakukan dengan cara berikut:
```SQL
create table mahasiswa(
ID INT(10),
PRIMARY KEY (ID)
);
```
Pada contoh di atas kita mendeklarasikan ID sebagai primary key dari table mahasiswa, seperti kita ketahui primary key tidak terbatas pada satu kolom saja tetapi dapat terdiri dari beberapa kolom sekaligus. Oleh karena itu, dapat kita deklarasikan pula pada SQL untuk melakukan hal tersebut seperti di bawah ini:
```SQL
create table mahasiswa(
ID INT(10),
NamaLengkap char(20),
PRIMARY KEY (ID,NamaLengkap)
);
```
Pada contoh di atas kita mendeklarasikan kolom ID dan NamaLengkap menjadi primary key pada tabel mahasiswa.

## Foreign Key
Foreign key adalah kolom yang berperan sebagai penghubung antara 2 tabel atau lebih atau disebut dengan relasi. Dengan foreign key ini membuat kita memungkinkan untuk melakukan operasi join yang akan dibahas pada materi selanjutnya. Sebelum membuat foreign key maka perlu 2 hal yang perlu disiapkan yaitu kolom yang akan dijadikan referensi foreign key pada kolom rujukan dan kolom yang akan menyimpan data dari foreign key pada tabel yang merujuk. 

## DML
DML atau `Data Manipulation Language` merupakan sekumpulan query SQL yang digunakan untuk melakukan manipulasi data  di dalam tabel. Adapun perintah atau operasi utama dari SQL biasanya disebut dengan CRUD atau Create, Read, Update, Delete. Mari coba kita lihat penggunaan Query SQL untuk melakukan operasi CRUD tersebut:
1. SELECT: digunakan untuk mengambil data dari tabel.
2. INSERT: digunakan untuk menambahkan data ke dalam tabel.
3. UPDATE: digunakan untuk mengubah data yang sudah ada dalam tabel.
4. DELETE: digunakan untuk menghapus data dari tabel.
Berikut contoh penggunaanya:
**SELECT**
```SQL
SELECT * FROM customers;
SELECT nama_kolom_satu,nama_kolom_dua,nama_kolom_n from nama_tabel;
```
Dalam kode di atas penggunaan tanda `*` atau asterik/bintang digunakan untuk menampilkan seluruh kolom yang terdapat di dalam tabel yang dirujuk tetapi selain itu kita juga dapat menentukkan kolom apa saja yang ingin kita tampilkan dengan menuliskan nama nama kolomnya sebelum from.
**INSERT**
```SQL
INSERT INTO customers (column_name1, column_name2, column_name3) VALUES ('value1', 'value2', 'value3');
INSERT INTO customers (customer_name, customer_email, customer_phone) VALUES ('John Doe', 'john.doe@example.com', '1234567890');
```
Dalam kode di atas kita menggunakan query insert untuk menambahkan data ke dalam tabel. Penggunaannya kita dapat langsung memberikan nilai yang ingin diinsertkan tanpa menuliskan nama nama kolomnya tetapi pastikan jumlah data yang diinsertkan sesuai dengan jumlah kolom. Namun, kita juga dapat menentukkan kolom mana saja yang ingin diinputkan dengan menuliskan kolom kolom apa saja yang ingin diberikan nilai.
**UPDATE**
```SQL
UPDATE nama_tabel SET nama_kolom = 'value' WHERE nama_kolom = value;
UPDATE customers SET customer_name = 'Jane Doe' WHERE customer_id = 1;
```
Pada kode di atas kita melakukan perubahaan value terhadap kolom customer_name dengan data yang memiliki customer_id = 1. Dapat dilihat terdapat keyword set dan where yang mana untuk set dia digunakan untuk menyatakan nilai yang akan menggantikan nilai lama kemudian where digunakan untuk menyatakan suatu kondisi yang dimiliki oleh data yang ingin kita rujuk dan ganti.
**DELETE**
```SQL
DELETE FROM nama_tabel where nama_kolom = value;
DELETE FROM customers WHERE customer_id = 1;
```
Jika truncate menghapus seluruh data maka kita dapat menghapus data tertentu di dalam sebuah tabel dengan menggunakan delete dan where. Perlu sangat diperhatikan penggunaan where disini termasuk pada penggunaan UPDATE. Hal tersebut dikarenakan jika kita tidak menggunakan keyword where maka seluruh data di dalam kolom tersebut akan terhapus atau terganti tanpa terkecuali.

# Latihan
Buatlah tabel dengan struktur sebagai berikut:
![image](https://user-images.githubusercontent.com/94579033/236255780-00917e38-ead5-4191-b144-074b71c40663.png)
-  Modifikasi alamat menjadi “Jl. Kecebong No. 6” pada table mahasiswa untuk mahasiswa dengan nim “A-12345”
-  Hapus mahasiswa dengan nim “A-12345“ pada tabel mahasiswa
-  Update nama mahasiswa menjadi nama anda


