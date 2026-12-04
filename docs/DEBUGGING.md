# Dokumentasi Debugging Bengkel Track

Dokumen ini berisi beberapa permasalahan yang ditemukan selama proses pengembangan aplikasi Bengkel Track beserta analisis penyebab dan solusi yang diterapkan.

## 1. Database Tidak Menyimpan Data Setelah Aplikasi Dibuka Ulang

**Permasalahan:**

Data peminjaman yang sebelumnya sudah dimasukkan tidak muncul kembali setelah aplikasi EXE ditutup dan dijalankan ulang.

**Penyebab:**

Lokasi penyimpanan database SQLite masih menggunakan direktori aplikasi yang dibundel oleh PyInstaller. Hal ini menyebabkan lokasi database tidak sesuai untuk penyimpanan data permanen.

**Solusi:**

Mengubah lokasi penyimpanan database menggunakan folder LOCALAPPDATA pada Windows. Selain itu, ditambahkan mekanisme migrasi database menggunakan library shutil agar database lama dapat dipindahkan ke lokasi penyimpanan baru.

**Hasil Perbaikan:**

Database memiliki lokasi penyimpanan permanen sehingga data tetap tersedia meskipun aplikasi ditutup dan dibuka kembali.

## 2. Error pada Fitur Penghapusan Data Riwayat

**Permasalahan:**

Fitur penghapusan data pada halaman riwayat mengalami error ketika dijalankan.

**Penyebab:**

Terdapat ketidaksesuaian pemanggilan variabel koneksi database. Program menggunakan self.conn, sedangkan koneksi database yang digunakan dalam aplikasi dikelola melalui self.db.

**Solusi:**

Memperbaiki pemanggilan variabel koneksi database agar sesuai dengan variabel yang digunakan dalam program.

**Hasil Perbaikan:**

Fitur penghapusan data dapat berjalan kembali dan data yang dipilih dapat dihapus dari riwayat.

## Kesimpulan

Proses debugging membantu menemukan dan memperbaiki kesalahan selama pengembangan Bengkel Track. Dari proses tersebut, aplikasi menjadi lebih stabil, terutama pada bagian penyimpanan database dan pengelolaan data riwayat.
