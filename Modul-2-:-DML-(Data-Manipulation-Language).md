# Data Manipulation Language
DML atau `Data Manipulation Language` merupakan sekumpulan query SQL yang digunakan untuk melakukan manipulasi data  di dalam tabel. Adapun perintah atau operasi utama dari SQL biasanya disebut dengan CRUD atau Create, Read, Update, Delete. Adapun query SQL yang paling umum digunakan untuk melakukan 4 operasi tersebut antara lain:
1. SELECT: digunakan untuk mengambil data dari tabel.
2. INSERT: digunakan untuk menambahkan data ke dalam tabel.
3. UPDATE: digunakan untuk mengubah data yang sudah ada dalam tabel.
4. DELETE: digunakan untuk menghapus data dari tabel.
Berikut contoh penggunaanya:

## SELECT
`SELECT` adalah DML yang digunakan untuk melakukan pengambilan keseluruhan atau beberapa data dari suatu tabel yang kita pilih. Untuk menggunakan select maka dapat dilakukan query sebagai berikut:
```SQL
SELECT * FROM customers;
SELECT nama_kolom_satu,nama_kolom_dua,nama_kolom_n from nama_tabel;
```
Dalam kode di atas penggunaan tanda `*` (asterik/bintang) digunakan untuk menampilkan seluruh kolom yang terdapat di dalam tabel yang dirujuk tetapi selain itu kita juga dapat menentukkan kolom apa saja yang ingin kita tampilkan dengan menuliskan nama nama kolom yang ingin kita tampilkan sebelum from nama_tabel. Contoh penggunaan Select:
```SQL
SELECT * FROM tabel_mahasiswa
SELECT NIM, NamaLengkap, Kelas FROM tabel_mahasiswa
```
Pada contoh di atas query pertama akan mengoutputkan seluruh kolom dari tabel mahasiswa tetapi pada contoh kedua query hanya akan mengambil kolom NIM, NamaLengkap, dan Kelas pada tabel mahasiswa.

## INSERT
`INSERT` adalah query yang digunakan untuk menambahkan suatu data atau value ke dalam suatu tabel yang dipilih seperti contoh di bawah ini:
```SQL
INSERT INTO customers (column_name1, column_name2, column_name3) VALUES ('value1', 'value2', 'value3');
INSERT INTO customers (customer_name, customer_email, customer_phone) VALUES ('John Doe', 'john.doe@example.com', '1234567890');
```
Penggunaannya kita dapat langsung memberikan nilai yang ingin diinsertkan tanpa menuliskan nama nama kolomnya tetapi pastikan jumlah data yang diinsertkan sesuai dengan jumlah kolom. Namun, kita juga dapat menentukkan kolom mana saja yang ingin diinputkan dengan menuliskan kolom kolom apa saja yang ingin diberikan nilai. Selain itu, kita dapat melakukan insert tanpa menuliskan nama kolomnya atau langsung ke value seperti contoh di bawah ini:
```SQL
INSERT INTO data_mahasiswa VALUES ("", 1203321234,"Siti Nur Hijah","0866454343","Surabaya","Belajar","Informatika","FTIB","Perempuan")
```
Namun, pada contoh di atas kita perlu mengingat posisi dari kolom dan jumlah dari kolom yang akan diinsertkan kareana posisi data pada value akan menyesuaikan dengan posisi kolom dan jumlah value yang diisi juga akan menyesuaikan dengan column. Selain itu kita dapat menambahkan beberapa data sekaligus dalam satu kali insert dengan menuliskan data setelah data sebelumnya seperi contoh di bawah ini:
```SQL
INSERT INTO data_mahasiswa VALUES ("", 1203321234,"Siti Nur Hijah","0866454343","Surabaya","Belajar","Informatika","FTIB","Perempuan"),
("",1203322123,"Joko Widodo","087556553231","Solo","Belajar","Informatika","FTIB","Perempuan")
```
Dalam kode di atas kita menggunakan query insert untuk menambahkan 2 baris data ke dalam tabel.

## UPDATE
Query update digunakan untuk mengubah suatu value dari baris data yang kita tentukan. Dalam melakukan update terdapat 2 keyword yang perlu diperhatikan yaitu UPDATE dan SET yang artinya kita ingin mengupdate suatu nilai tabel tertentu pada UPDATE dan melakukan perubahan terhadap kolom tertentu dengan SET. Kemudian diperlukan juga where saat melakukan update karena jika tidak maka seluruh data pada tabel akan terkena update. Contoh:
```SQL
UPDATE nama_tabel SET nama_kolom = 'value' WHERE nama_kolom = value;
UPDATE customers SET customer_name = 'Jane Doe' WHERE customer_id = 1;
```
Pada kode di atas kita melakukan perubahaan value terhadap kolom customer_name dengan data yang memiliki customer_id = 1. Dapat dilihat terdapat keyword set dan where yang mana untuk set dia digunakan untuk menyatakan nilai yang akan menggantikan nilai lama kemudian where digunakan untuk menyatakan suatu kondisi yang dimiliki oleh data yang ingin kita rujuk dan ganti.

## DELETE
`DELETE` adalah query yang digunakan untuk melakukan operasi penghapusan suatu data di dalam tabel. Namun, sebelum itu alangkah baiknya kita berkenalan dengan where clause yaitu query yang digunakan untuk memfilter sekumpulan data ke dalam suatu kondisi yang ditentukan. Dengan menggunakan where maka manipulation yang dilakukan tidak akan berdampak pada seluruh data tetapi hanya pada data yang memenuhi kriteria where clause. Tanpa menggunakan where clause maka query delete akan terimplementasikan ke dalam seluruh baris data tanpa terkecuali. Untuk menghindari hal itu maka where clause sangat penting untuk digunakan. Adapun contoh penggunaan `DELETE` dan `WHERE` adalah sebagai berikut:
```SQL 
DELETE FROM nama_tabel where nama_kolom = value;
DELETE FROM customers WHERE customer_id = 1;
```
Jika truncate menghapus seluruh data maka kita dapat menghapus data tertentu di dalam sebuah tabel dengan menggunakan delete dan where. Perlu sangat diperhatikan penggunaan where disini termasuk pada penggunaan UPDATE. Hal tersebut dikarenakan jika kita tidak menggunakan keyword where maka seluruh data di dalam kolom tersebut akan terhapus atau terganti tanpa terkecuali.