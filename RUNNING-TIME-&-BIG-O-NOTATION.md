# Running Time
 merupakan istilah yang digunakan dalam dunia algoritma dan pemrograman untuk menilai seberapa cepat atau lama suatu program atau algoritma mampu menyelesaikan suatu tugas.

simple search: jik ada 100 item maka kita membutuhkan 100 tebakan
               jika ada 4 milyar item maka kita membutuhkan 4 milyar tebakan
binary search: jika ada 100 item maka kita membutuhkan 7 tebakan
               jika ada 4 milyar item maka kita membutuhkan 32 tebakan

# Big O Notation
Big O Notation adalah salah satu konsep penting dalam ilmu komputer dan analisis algoritma yang digunakan untuk mengukur kinerja algoritma dan kompleksitas waktu. Notasi ini membantu kita memperkirakan berapa lama waktu yang dibutuhkan untuk menjalankan suatu algoritma dalam kaitannya dengan ukuran inputnya.

# contoh kasus

Bob mengerjakan algoritma untuk NASA. Algoritma ini digunakan ketika roket mendarat di bulan, dan dalam hal ini Bob  hanya memiliki waktu 10 detik
lalu bob mencoba menggunakan pencarian biner dan pencarian sederhana, jika dibandingkan pencarian sederhana, lebih mudah untuk ditulis. dan Bob tidak mau, nanti banyak error pada kodenya. namun jika menggunakan binary search maka akan lebih cepat.

Misalnya dibutuhkan 1 milidetik untuk memeriksa satu elemen. Untuk lebih berhati-hati, Bob sebaiknya menggunakan pemeriksaan pada daftar dengan 100 elemen menggunakan dua algoritma yang sama. Jika Anda menggunakan simple search, Bob memerlukan 100 ms untuk menjalankan kode. Namun, jika bob menggunakan simple search, Bob memerlukan waktu 7 ms untuk mengeksekusi kode.

Namun secara realistis, daftar tersebut berisi sekitar miliaran elemen. Jika Bob menggunakan binary search, hanya membutuhkan waktu 30ms. Dapat dikatakan pencarian biner 15 kali lebih cepat dibandingkan pencarian sederhana. Jadi simple search menggunakan 450ms untuk memproses miliaran elemen. 450 ms ini masih di bawah ambang batas treshold 10 detik, jadi Bob memutuskan untuk menggunakan simple search. Apakah Bob melakukan hal yang benar?

Bob melakukan hal yang salah, tentu saja binary search dan simple search tidak berjalan dengan kecepatan yang sama.


jika jumlah item dalam daftar meningkat, simple binary memerlukan waktu  untuk running. sedangkan simple search membutuhkan waktu lebih lama. Jadi, jika ada lebih banyak item dalam list, binary search akan lebih cepat dibandingkan simple search.

.