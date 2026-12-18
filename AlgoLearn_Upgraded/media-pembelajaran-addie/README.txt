ALGOLEARN — MEDIA PEMBELAJARAN INTERAKTIF SMK RPL
=================================================

VERSI UPGRADE
-------------
- Mempertahankan enam bab materi, latihan per bab, dan evaluasi akhir 15 soal.
- Dashboard progres, XP, level aktivitas, learning streak, dan badge.
- Praktik interaktif pada masing-masing bab: susun algoritma, identifikasi
  simbol flowchart, pemeriksa pseudocode, simulasi percabangan, dan iterasi.
- Mini quiz di akhir setiap bab.
- Coding Playground dengan Pyodide untuk menjalankan Python sungguhan di browser.
- Progres, nama siswa, nilai, XP, badge, dan tema disimpan di localStorage.
- Tombol ulangi evaluasi mengosongkan jawaban dan memulai dari soal pertama.

STRUKTUR FOLDER
---------------
index.html              Halaman dan struktur website
css/style.css           Tampilan, layout, responsivitas, dan tema gelap
js/script.js            Materi, navigasi, latihan, evaluasi, XP, dan simulasi
assets/images/          Tempat menyimpan gambar tambahan

CARA MENJALANKAN
----------------
1. Ekstrak ZIP.
2. Buka folder media-pembelajaran-addie di Visual Studio Code.
3. Buka index.html.
4. Klik kanan lalu pilih "Open with Live Server".
5. Gunakan browser modern (Chrome, Edge, atau Firefox).

CODING PLAYGROUND / PYTHON
--------------------------
Playground menggunakan Pyodide (Python sungguhan yang berjalan di browser).
Runtime baru dimuat ketika tombol Jalankan pertama kali ditekan, sehingga
tidak memperlambat pemuatan awal website. Koneksi internet diperlukan untuk
mengunduh runtime Pyodide pada penggunaan pertama. Setelah termuat, kode
dijalankan secara lokal di browser tanpa backend.

PENYIMPANAN DATA
----------------
Data disimpan di localStorage browser/perangkat masing-masing. Data tidak
tersinkron otomatis ke perangkat lain dan dapat hilang jika data situs/browser
dibersihkan. Untuk penggunaan bersama di komputer/lab, setiap browser dapat
memiliki progres yang berbeda.

CATATAN PENGEMBANGAN
--------------------
- Teknologi utama: HTML5, CSS3, JavaScript Vanilla.
- Tidak menggunakan React, Vue, Angular, maupun backend.
- Nilai evaluasi minimal lulus adalah 70 dari 100.
- Semua progres pembelajaran bersifat lokal di perangkat pengguna.
- Google Fonts dan Pyodide memerlukan koneksi internet.

PERBAIKAN AUDIT FUNGSIONALITAS
------------------------------
- Event handler disatukan agar tidak saling menimpa antarversi script.
- Navigasi sidebar, menu mobile, tombol dashboard, dan kartu materi ditautkan
  ke halaman atau bab yang sesuai.
- Navigasi bab sebelumnya/selanjutnya dan tombol tandai selesai berfungsi.
- Praktik setiap bab memiliki pemeriksaan/feedback dan XP satu kali per aktivitas.
- Latihan per bab mendukung pilihan jawaban, pembahasan, sebelumnya,
  selanjutnya, dan penyimpanan jawaban di localStorage.
- Evaluasi mendukung navigasi maju/mundur, validasi jawaban, hasil otomatis,
  riwayat nilai, rekomendasi materi, dan pengulangan dengan reset jawaban.
- Playground memiliki Run, Reset, Clear Output, Copy Code, template,
  indentasi Tab, dan Ctrl+Enter.
- Tema gelap dan identitas siswa disimpan.

HASIL PEMERIKSAAN SOURCE CODE
-----------------------------
- JavaScript: lolos pemeriksaan sintaks Node.js (node --check).
- HTML: diperiksa struktur dan duplikasi ID; tidak ditemukan ID ganda.
- Selector ID: selector untuk elemen yang dibuat secara dinamis memang
  dihasilkan saat halaman materi/latihan/evaluasi dirender.
- Pengujian browser interaktif penuh belum dapat diselesaikan di lingkungan
  pembuatan ini karena navigasi browser diblokir oleh kebijakan lingkungan.
  Karena itu, jangan menganggap semua skenario sudah lulus uji browser manual.
  Lakukan pengujian akhir melalui Live Server di Chrome/Edge.

FITUR PENGEMBANGAN TERBARU
--------------------------
- Materi enam bab diperluas dengan contoh penerapan, contoh tambahan, dan
  rangkuman konsep.
- Pencarian materi berdasarkan kata kunci.
- Coding Playground memiliki syntax highlighting, nomor baris, tantangan
  bertingkat, petunjuk, solusi, serta bantuan membaca pesan error.
- Evaluasi memiliki timer 15 menit, pembahasan jawaban, rekomendasi materi,
  dan grafik riwayat nilai. Batas kelulusan tetap 70.
- Halaman Panduan Penggunaan untuk siswa dan guru.

Catatan: syntax highlighting memakai CDN Highlight.js, sedangkan runtime
Python memakai CDN Pyodide. Keduanya memerlukan koneksi internet.
