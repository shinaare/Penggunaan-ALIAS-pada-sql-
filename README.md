TUJUAN PROYEK

Proyek ini bertujuan untuk mendemonstrasikan keahlian dalam menggunakan  ALIAS dengan AS, tanpa AS dan dengan ""(tanda kutip) pada SQL. Penggunaan alias akan membuat hasil kueri lebih mudah dibaca dan dipahami, terutama ketika berurusan dengan nama kolom yang panjang atau menggabungkan data dari beberapa tabel.

DATASET

Dataset yang digunakan adalah database sampel dvdrental, sebuah skema database umum untuk latihan PostgreSQL. Database ini berisi informasi rinci tentang toko penyewaan DVD, termasuk tabel untuk film, aktor, pelanggan, dan transaksi penyewaan.

ALAT YG DI GUNAKAN

Database: PostgreSQL

Aplikasi Database: DBeaver

Bahasa Pemrograman: SQL

Implementasi dan Kode SQL

Berikut adalah contoh kueri SQL yang menunjukkan penggunaan ALIAS pada tabel film.

1. ALIAS menggunakan AS

SELECT
    title AS judul,
    rating AS rating_usia
FROM
    film;
    
SELECT title AS judul: Bagian ini memilih kolom title dari tabel film. Dengan menggunakan AS judul, nama kolom title di hasil kueri tidak akan muncul sebagai "title", melainkan sebagai "judul".

description AS descripsi: Sama seperti di atas, bagian ini memilih kolom description dan memberinya nama alias "descripsi".

FROM film: Bagian ini menentukan bahwa kueri akan mengambil data dari tabel bernama film.

2. ALIAS tanpa AS

SELECT 
   name genre_id, 
   last_update pembaruan_terakhir
FROM
    category;

SELECT name genre_id: Bagian ini memilih kolom name dari tabel category. Dengan menuliskannya sebagai name genre_id, Anda secara efektif memberikan nama sementara genre_id pada kolom name. Hasil kueri akan menampilkan kolom tersebut dengan nama genre_id.

last_update pembaruan_terakhir: Sama seperti di atas, bagian ini memilih kolom last_update dan memberinya alias pembaruan_terakhir.

FROM category: Bagian ini menentukan bahwa kueri akan mengambil data dari tabel bernama category.

Mengapa Menggunakan 

3. ALIAS DENGAN ""

SELECT 
     city "kota",
     last_update "pembaruan terakhir"
FROM
    city;

Mengandung Spasi: Seperti pada contoh "pembaruan terakhir", tanda kutip diperlukan untuk mengelompokkan kata-kata tersebut menjadi satu nama kolom. Tanpa tanda kutip, SQL akan menganggap "pembaruan" sebagai alias, dan "terakhir" sebagai perintah yang tidak valid.

Mengandung Karakter Khusus: Jika nama alias Anda menggunakan karakter seperti @, #, atau ?, Anda harus menggunakan tanda kutip.

Huruf Kapital (Case-Sensitive): Di PostgreSQL, tanda kutip ganda akan mempertahankan kapitalisasi yang Anda gunakan. Misalnya, jika Anda mengetik "Pembaruan Terakhir", nama kolom akan muncul persis seperti itu. Tanpa tanda kutip, PostgreSQL akan mengonversi nama kolom menjadi huruf kecil secara default (pembaruan terakhir).

Kata Kunci SQL: Jika Anda ingin menggunakan kata kunci SQL sebagai nama alias (misalnya "SELECT", "WHERE"), tanda kutip wajib digunakan.      
