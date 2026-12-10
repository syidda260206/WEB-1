**jawaban latihan konsep**
1. deretan card perlu h-100 karena h-100 membuat semua card dalam satu baris setinggi card tertinggi.
   fungsi mt-auto pada tombol card mendorong tombol ke dasar card sehingga sejajar walaupun 
   panjang teks berbeda.

2. Modal bisa ditutup lewat: (1) tombol close/data-bs-dismiss, (2) klik backdrop, (3) tombol Esc, (4) JavaScript hide(). Klik backdrop dicegah dengan data-bs-backdrop="static", tombol Esc dicegah dengan data-bs-keyboard="false".

3. event.relatedTarget, yaitu tombol yang memicu modal, sehingga satu modal dapat 
melayani banyak baris data.

4. offcanvas selalu berupa panel geser di semua ukuran layar. offcanvas-lg menjadi panel geser di bawah 992 px (375 px: tersembunyi, dibuka lewat tombol) dan tampil sebagai konten biasa di 992 px ke atas (1280 px: selalu terlihat, tanpa toggle).

5. Sidebar tampil di setiap halaman dan fungsinya untuk berpindah menu. Jika diisi konten lain, ia jadi padat, sulit dipindai, dan tidak muat saat menjadi offcanvas di layar kecil.

6. input terpicu setiap nilai berubah (tiap ketikan), cocok untuk pencarian langsung. change baru terpicu saat fokus hilang atau Enter ditekan, sehingga terasa lambat.

7. Toast: Konfirmasi singkat yang tidak menghentikan kerja. contoh: "Data Rina Aulia tersimpan."
   Alert: Informasi esensial, kesalahan formulir, pengumuman. contoh: "NIM 2310010099 sudah terdaftar."
   Modal: Keputusan yang harus diambil sekarang. contoh: "Hapus data Rina Aulia?"