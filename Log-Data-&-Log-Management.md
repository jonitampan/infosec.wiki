# Apa itu Log Data?

`Log data is the intrinsic meaning that a log message has. Or put another way, log data is the information pulled out of a log message to tell you why the log message generated. `

Sebuah contoh, pada sebuah web server akan selalu dikunjungi dan mengakses resources (gambar, file, dll.). Jika user mengakses halaman tersebut, web server akan menulis log kedalam sistem nya. Salah satunya source IP Address dari user yang telah mengunjungi halaman tersebut.

Idealnya, untuk sebuah log data harus bisa kurang lebih menjelaskan 5W1H. Namun untuk detail ( how,why ) sangat jarang ditulis dan dimasukan kedalam log. Hal ini mungkin akan kita temui untuk jenis log Debug. Atau yang jenis log yang lain dengan level verbose yang tinggi dan itu akan memberikan banyak informasi.

Untuk isi dasar log itu sendiri biasanya mengandung : 
* Waktu.
* Sumber.
* Data.

# Log berguna sebagai:
Log dapat memberi tahu anda banyak hal tentang apa yang terjadi pada jaringan dan sistem operasi Anda. Dari informasi kinerja sistem/perangkat, sampai deteksi kesalahan & Intrusion Detection. Log bisa juga menjadi sumber informasi "forensik" yang bagus untuk menentukan "apa yang terjadi" setelah sebuah kejadian / incident .
Dan log dapat digunakan sebagai bahan audit trail untuk tujuan audit.

#Log Management 
adalah sebuah tempat/tools yang bertugas untuk menangani sejumlah besar pesan log yang dihasilkan komputer (juga dikenal sebagai audit records, audit trails, event-log, access log, system log dll.). 
Log Management umumnya meliputi:

* Log collection : Himpunan berbagai macam pesan log.
* Centralized log aggregation : Pengumpulan log secara terpusat dari beberapa sumber.
* Long-term log storage and retention : Tempat penyimpanan dan retensi log jangka panjang.
* Log rotation : Rotasi Log. Dengan mengunakan Log management, engineer tidak perlu bersusah payah untuk merotasi log nya perhari. Walaupun untuk keperluan tertentu ( file integrity ) engineer memang memerlukan log yang berada pada local storage.
* Log analysis (in real-time and in bulk after storage) : Analisis log (secara real-time dan dalam jumlah massal setelah penyimpanan)
* Log search and reporting : Pencarian dan pelaporan log. Hal ini digunakan untuk first level sampai ke level Manajemen dalam bentuk reporting.



