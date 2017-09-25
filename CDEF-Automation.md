Sebelumnya saya mencoba untuk memberikan ide apa itu CDEF Automation. Mungkin pertama kali saya akan coba bahas apa itu Log Data & Log Management.

What Is Log Data?

`Log data is the intrinsic meaning that a log message has. Or put another way, log data is the information pulled out of a log message to tell you why the log message generated. `

Sebuah contoh, pada sebuah web server akan selalu dikunjungi dan mengakses resources (gambar, file, dll.). Jika user mengakses halaman tersebut, web server akan menulis log kedalam sistem nya. Salah satunya source IP Address dari user yang telah mengunjungi halaman tersebut.

Idealnya, untuk sebuah log data harus bisa kurang menjelaskan 5W1H. Namun untuk detail Bagaimana ( how ) sangat jarang ditulis dan dimasukan kedalam log. Hal ini mungkin akan kita temui untuk jenis log Debugging. Atau yang jenis log yang lain dengan level verbose yang benar sangat memberikan banyak informasi.

Untuk isi dasar log itu sendiri biasanya mengandung : 
* Waktu.
* Sumber.
* Data.

