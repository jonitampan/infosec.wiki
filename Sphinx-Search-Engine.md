Sphinx adalah search engine indexing data yang di desain untuk database ( Contoh : Mysql, Oracle ).
Kenapa menggunakan sphinx? Beberapa waktu yang lalu kami coba untuk diskusi dengan mas Digit tentang engine storage yg memudahkan pencarian data, terkompress dan mudah di manage. Lalu beberapa obrolan product XYZ sedang mendevelop dengan menggunakan Engine ini. Lalu kami coba lakukan beberapa riset mengenai Engine ini dari dokumennya maupun POC nya.

Next, terus kenapa sphinx?
Ini kami sadur dari presentasi nya mas Andrew Aksyonoff.
Yaitu orang Russian yang membuat Sphinx di tahun 2001 dengan bahasa C+
[https://www.youtube.com/watch?v=KY_EKcuboaI](https://www.youtube.com/watch?v=KY_EKcuboaI)

Faster as in?

* 10-1000x !!! faster thank MySql on fulltext
1. Just because MySQL degrades heavily when fulltext indexes start to hit the disk
* 2-3x Faster than MySql on scans
1. On s single core
2. Less overheads, but less dinamycs
* 2-4x Faster than Lucene on fulltext
1. At least on our internal benchmarks

Komparasi dengan RDBMS : 
DB table : Sphinx index
DB rows : Sphinx documents
DB column : Sphins fields and attributes

Langkah POC:
1. Install Sphinx di VM
2. Kolaborasikan dengan database. Kebetulan POC menggunakan MySql. 
3. Config dan check sphinx apakah sudah running atau belum.
4. Posisikan index table sesuai yang diinginkan dengan pencarian fulltext.
5. Sphinx search
6. Buat script untuk membanjiri penyimpanan data yang cukup banyak ke database MySql ( 500 rows / seconds ).
6. Done

Kesimpulan:
1. Dapat secara cepat mencari dan mendapatkan hasil sesuai dengan kebutuhan. Bisa diimplementasikan untuk menjadi search engine dengan bantuan source data pada sebuah database. ( Local maupun remote ).
2. Hard to say, penyimpanan data tidak tersinkronisasi secara real time. Dan karena memang masih menggunakan database, untuk storage engine yang kami inginkan masih belum sesuai ekspektasi. Dikarenakan ketika data yang akan di index harus dimasukan ke database, akan dipengaruhi dari sessions database itu sendiri. Bisa terjadi timed out atau data gagal di insert.

Mudah-mudahan bermanfaat.
Terimakasih.