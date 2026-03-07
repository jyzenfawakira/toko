# DATABASE TOKO
Materi dari projek ini adalah contoh penggunaan **JOIN pada MariaDB/MySQL** untuk menggabungkan data dari dua tabel: 

pelanggan
-
pesanan
- 
Relasi nya itu adalah 1 pelanggan dapat memiliki beberapa pesanan.

1. **Membuat Database**
 <img width="597" height="145" alt="Screenshot 2026-03-05 134946" src="https://github.com/user-attachments/assets/807b12b3-8995-4315-8762-f798b9638c55" />
 
Fungsi Database Toko ini dibuat yaitu untuk menyimpan data pelanggan dan pesanan.

2. **Membuat Tabel dan Data Tabel,**
**Tabel dan Data Pelanggan**
<img width="785" height="310" alt="Screenshot 2026-03-05 140114" src="https://github.com/user-attachments/assets/17e88961-376d-4bd5-8dc0-30c9592397c2" />

Fungsi Tabel ini yaitu untuk menyimpan data pelanggan.

Struktur tabel:

| Kolom        | Tipe Data | Keterangan     |
| ------------ | --------- | -------------- |
| id_pelanggan | INT       | Primary key    |
| nama         | VARCHAR   | Nama pelanggan |

Contoh Data:

|id_pelanggan   |nama   |
|---------------|-------|
|1              |Andi   |
|2              |budi   |
|3 	            |sari   |

**Tabel dan Data Pesanan**
<img width="870" height="355" alt="Screenshot 2026-03-05 140303" src="https://github.com/user-attachments/assets/3be655a4-17e6-4b2a-b2f2-844772d0e6db" />

Fungsi dari Tabel Pesanan ini yaitu digunakan untuk menyimpan data produk yang dipesan pelanggan.

Struktur Tabel:

| Kolom        | Tipe Data | Keterangan   |
| ------------ | --------- | ------------ |
| id_pesanan   | INT       | Primary key  |
| id_pelanggan | INT       | ID pelanggan |
| produk       | VARCHAR   | Nama produk  |

3. **Inner Join**
<img width="939" height="254" alt="Screenshot 2026-03-05 144134" src="https://github.com/user-attachments/assets/47b09e7a-0e38-4cac-9621-9bb359369b70" />

Query:

select pelanggan.nama,   pesanan.produk

from pelanggan

INNER JOIN pesanan

ON pelanggan.id_pelanggan = pesanan.id_pelanggan;

Hasil:

| nama | produk     |
| ---- | ---------- |
| andi | laptop     |
| budi | smartphone |
| andi | headset    |

Fungsi dari INNER JOIN ini yaitu mengambil dan menggabungkan data dari dua tabel yang memilikki kecocokan.

4. **LEFT JOIN**
<img width="948" height="287" alt="Screenshot 2026-03-05 142056" src="https://github.com/user-attachments/assets/ab83ffdb-939b-48dd-ab0d-97ed4bda1e0b" />

Query:
select pelanggan.nama,  pesanan.produk

from pelanggan

LEFT JOIN pesanan

ON pelanggan.id_pelanggan = pesanan.id_pelanggan;

Hasil:

| nama | produk     |
| ---- | ---------- |
| andi | laptop     |
| budi | smartphone |
| andi | headset    |
| sari | NULL       |

Fungsi dari LEFT JOIN adalah menggabungkan dua tabel dengan mengambil seluruh data dari tabel kiri (tabel pertama) dan data yang cocok dari tabel kanan (tabel kedua).

Jika pelanggan tidak memiliki pesanan, maka produk atau hasilnya akan bernilai NULL.

5. **Right Join**
<img width="954" height="259" alt="Screenshot 2026-03-05 142112" src="https://github.com/user-attachments/assets/b4f8d588-7d62-4752-868e-a90231faed75" />

Query:

select pelanggan.nama,  pesanan.produk

from pelanggan

RIGHT JOIN pesanan

ON pelanggan.id_pelanggan = pesanan.id_pelanggan;

Hasil:

| nama | produk     |
| ---- | ---------- |
| andi | laptop     |
| budi | smartphone |
| andi | headset    |

Fungsi RIGHT JOIN yaitu adalah untuk mengambil seluruh baris dari tabel kanan dan baris yang cocok dari tabel kiri.

