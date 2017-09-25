# Apa itu Log Data?

`Log data is the intrinsic meaning that a log message has. Or put another way, log data is the information pulled out of a log message to tell you why the log message generated. `

Sebuah contoh, pada sebuah web server yang dikunjungi oleh user, user akan otomatis mengakses resources didalamnya (web pages, gambar, file, dll.). Jika user mengakses halaman tersebut, web server akan menulis log kedalam sistem nya. Salah satunya source IP Address dari user yang telah mengunjungi halaman tersebut.

Idealnya, untuk sebuah log data harus bisa kurang lebih menjelaskan 5W1H. Namun untuk detail ( how,why ) sangat jarang ditulis dan dimasukan kedalam log. Hal ini mungkin akan kita temui untuk jenis log Debug. Atau yang jenis log yang lain dengan level verbose yang tinggi dan itu akan memberikan banyak informasi.

Untuk isi dasar log itu sendiri biasanya mengandung : 
* Waktu.
* Sumber.
* Data.

# Penggunaan Log
Log dapat memberi tahu anda banyak hal tentang apa yang terjadi pada jaringan dan sistem operasi Anda. Dari informasi kinerja sistem/perangkat, sampai deteksi kesalahan & Intrusion Detection. Log bisa juga menjadi sumber informasi "forensik" yang bagus untuk menentukan "apa yang terjadi" setelah sebuah kejadian / incident .
Dan log dapat digunakan sebagai bahan audit trail untuk tujuan audit.

# Log Management 
adalah sebuah tempat/tools yang bertugas untuk menangani sejumlah besar pesan log yang dihasilkan komputer (juga dikenal sebagai audit records, audit trails, event-log, access log, system log dll.). 
Log Management umumnya meliputi:

* Log collection : Himpunan berbagai macam pesan log.
* Centralized log aggregation : Pengumpulan log secara terpusat dari beberapa sumber.
* Long-term log storage and retention : Tempat penyimpanan dan retensi log jangka panjang.
* Log rotation : Rotasi Log. Dengan mengunakan Log management, engineer tidak perlu bersusah payah untuk merotasi log nya perhari. Walaupun untuk keperluan tertentu ( file integrity ) engineer memang memerlukan log yang berada pada local storage.
* Log analysis (in real-time and in bulk after storage) : Analisis log (secara real-time dan dalam jumlah massal setelah penyimpanan)
* Log search and reporting : Pencarian dan pelaporan log. Hal ini digunakan untuk first level sampai ke level Manajemen dalam bentuk reporting.

# Mengapa menggunakan Log Management?
Pendapat saya menggunakan Log management sangatlah memudahkan dalam pencarian log. Sebagai contoh, jika engineer diminta untuk mencari access log di sebuah sistem yang terdiri dari 100 Server. Apakah engineer akan masuk dan mengecek satu per satu server untuk dapat menemukan log yang dimaksud? Hal ini akan sangat merepotkan dan memakan waktu yang lama. Selebihnya bisa digunakan untuk kebutuhan yang lainnya. 

# Arsitektur Log Management
Pada umumnya Log Management terdiri dari 3 bagian, yaitu :
* Collector / Forwarder : Berfungsi sebagai data source input. Ada 2 macam input disini, ada active dan passive. Untuk passive itu sendiri biasanya digunakan untuk TCP / UDP data input. Listen port dan menerima data dari berbagai sumber. Input data secara Active bisa dengan cara dipush oleh agent ke storage log management.
* Storage : Berfungsi sebagai tempat dimana log tersebut diidentifikasi sebagai log apa, dilakukan proses indexing agar cepat dalam pencarian sebuah data.
* Search Engine : Sebagai tempat dimana para pengguna log management mencari data / informasi yang dimaksud dan memfilter sesuai dengan kebutuhan nya. 

# Analisa Lanjutan ( Security )
Jika Security Analyst sudah mengetahui sebuah pattern atau statistik beberapa event dalam waktu tertentu. Tentunya hal itu akan menjadikan sebuah informasi yang lebih jauh dalam analisa. Sebagai contoh ketika sebuah web server diserang dengan menggunakan teknik scanning web, Sqli tester dll. Maka access log dalam web server tersebut akan bisa digunakan sebagai informasi warning ( alert ) jika ada kemungkinan penyerang berhasil masuk kedalam sistem. 

# Use Case Development
Cukup banyak use case yang secara umum digunakan untuk keperluan Security. Tentunya use case ini akan melibatkan banyak source data dalam implementasinya. Untuk itu lebih banyak data yang tercollect ( normalize log ). Akan menghasilkan use case yang lebih baik. Tentunya akan meminimalisir noise False Positive dalam sebuah Alert sistem.

Sebagai contoh beberapa kategori use case common pada Security : 
1. Authentication Activities
2. Shared Accounts
3. Session Activities
4. Connections Details
5. Abnormal Administrative Behavior
6. Information Theft 
7. Vulnerability Scanning and Correlation
8. Statistical Analysis
9. Intrusion Detection and Infections
10. System Change Activities 

Untuk penggunaan lebih jauhnya, Log Management berfungsi sebagai salah satu data source pada SIEM ( Security Information and Event Management ).

Terimakasih, semoga bermanfaat.

# Tautan Bacaan
1. Log Management : [https://en.wikipedia.org/wiki/Log_management](https://en.wikipedia.org/wiki/Log_management)
2. Best Log Management Tools: 51 Useful Tools for Log Management, Monitoring, Analytics, and More : [https://stackify.com/best-log-management-tools/](https://stackify.com/best-log-management-tools/)
3. Effective Use Case Modeling for Security
Information & Event Management : [https://www.sans.org/reading-room/whitepapers/detection/effective-case-modeling-security-information-event-management-33319](https://www.sans.org/reading-room/whitepapers/detection/effective-case-modeling-security-information-event-management-33319)
4. Top 10 Use Cases SIEM : [https://www.logpoint.com/da/about-us/blog/302-top-10-use-cases-for-siem](https://www.logpoint.com/da/about-us/blog/302-top-10-use-cases-for-siem)