# Anamolali Tabel
Anomali adalah keadaan munculnya masalah pada saat data di dalam suatu relasi atau tabel dilakukan pemuktharian. Hal ini terjadi ketika sebuah tabel mengandung informasi yang seharusnya terbagi dalam beberapa tabel, sehingga menghasilkan redundansi data atau kehilangan data. Terdapat 3 jenis anomali yaitu:
1. Anomali Penyisipan, yaitu anomali yang terjadi ketika dilakukan insert data baru.
2. Anomali Penghapusan, yaitu anomali yang terjadi ketika suatu data dalam record di hapus.
3. Anomali Pembaruan, yaitu anomali yang terjadi ketika suatu data di dalam record diperbarui/diupdate.

Untuk lebih paham mengenai contoh - contoh dari anomali tersebut maka dapat dilihat contoh relasi atau tabel di bawah ini:

NIM | Nama Mahasiswa | Prodi | Jurusan | Kode Matkul | Nama Matkul | SKS | Nilai
-- | -- | -- | -- | -- | -- | -- | --
1234 | Ria | MI | T.Elektro | M001 | Basis Data | 4 | 80
1235 | Alit | MI | T.Elektro | M001 | Basis Data | 4 | 81
1236 | Nyoman | TRPL | T.Elektro | M002 | Basis Data | 4 | 80
1237 | Ben | TRPL | T.Elektro | M002 | Basis Data | 4 | 90
1235 | Alit | MI | T.Elektro | M003 | Matematika | 2 | 95
1236 | Nyoman | TRPL | T.Elektro | M004 | Pancasila | 2 | 90
1237 | Ben | TRPL | T.Elektro | M004 | Algoritma | 3 | 78
1234 | Ria | MI | T.Elektro | M005 | Algoritma | 3 | 76
1235 | Alit | MI | T.Elektro | M005 | Algoritma | 3 | 67

Pada tabel di atas terdapat 2 data yang dapat digunakan untuk mendapatkan nilai lainnya yaitu data `NIM` dan `Kode Matkul` sehingga dengan begitu primary key yang digunakan berupa **composite key** yang terdiri dari 2 key tersebut.
1. Pertama mari kita lihat anomali penyisipan. Bayangkan jika ada mahasiswa baru tetapi belum memilih mata kuliah, maka nilai dari  `Kode Matkul` akan kosong atau null dengan begitu maka kolom - kolom yang bergantung pada nilai `Kode Matkul` akan mengalami kesalahan juga.
2. Kemudian anomali penghapusan, dapat dilihat terdapat kode mata kuliah `M003` yang mana kode tersebut hanya ada satu di dalam tabel itu. Jika kita menghapus baris dengan `NIM 1235` maka Kode Matkul dengan nilai `M003` akan ikut terhapus dan hilang dari tabel.
3. Terakhir anomali pembaruan, bayangkan kita ingin mengubah nilai SKS dengan kode matkul `M001` maka kita harus merubah nilai SKS tersebut sejumlah kemunculan kode matkul `M001` yang mana hal tersebut menyita waktu jika tidak memiliki pemahaman SQL.

Untuk mengatasi ketiga anomali di atas maka diperlukanlah melakukan normalisasi tetapi sebelum masuk ke normalisasi kita perlu memahami terlebih dahulu mengenai `Functional Depedency`

# Functional Depedency 
`Functional Dedepency` adalah hubangan antar nilai kolom di dalam sebuah relasi atau tabel yang mana kemunculan suatu nilai didasarkan dari kemunculan nilai atau kumpulan nilai lain. `Functional Depedency` sendiri sangatlah penting karena dengan menggunakannya dapat dilihat kekonsistenan dari data di dalam relasi tersebut. Adapun di dalam relasi terdapat 4 jenis `Functional Depedency` yaitu:
1. Depedency Sepenuhnya
2. Depedency Parsial
3. Depedency Total
4. Depedency Transitif