# Kantor agent AI depo

Simulasi pixel art depo peti kemas kosong. Sembilan agent AI menyiapkan pekerjaan, dan objek **HUMAN** mengambil keputusan di setiap titik human in the loop.

## Menjalankan

Buka `index.html` di browser. Tidak perlu instalasi atau server. Font dimuat dari Google Fonts; tanpa internet, halaman memakai font bawaan.

## Alur

- **Impor:** reservasi, gate in, inspeksi, dokumen, K3, bongkar, gate out, EOR, perbaikan, monitoring
- **Ekspor:** reservasi, gate in, dokumen, K3, muat, gate out, monitoring
- **Reposition:** persiapan, gate in, dokumen, K3, muat, gate out, monitoring

## Hari sibuk

Simulasi antrian harian, bawaan 100 truk bernomor `T001` sampai `T100`, melewati gate in, inspeksi, pencucian, dokumen, bongkar/muat, dan gate out.

- Agent Monitoring mencari titik macet, menguji pilihan dengan simulasi ke depan, lalu meminta keputusan **HUMAN**.
- Hasil dibandingkan dengan hari yang sama tanpa advice.
- Jumlah truk, porsi impor, pola kedatangan, dan jumlah petugas dapat diubah.
- Semua durasi, jumlah petugas, dan nopol adalah data contoh.

## Ringkasan manajemen

Membandingkan empat skenario pada 50, 75, 100, 150, dan 200 truk per hari: kondisi sekarang, tambah satu tim yard, atur jadwal, dan keduanya. Kolom biaya kosong dan diisi pengguna; isiannya hanya tersimpan di browser masing-masing.

## Mode

- **Simulasi:** keluaran agent berasal dari aturan di dalam halaman. Mode ini yang berjalan di GitHub Pages.
- **AI Claude:** hanya tersedia saat halaman dibuka sebagai artifact di Claude. Di luar Claude, dibutuhkan backend sendiri yang menyimpan kunci API. Jangan menaruh kunci API di `index.html`.

## Memasang di GitHub Pages

Settings > Pages > Deploy from a branch > `main` / `(root)`.

## Batasan

Simulasi umum untuk demonstrasi. Semua nama, data, dan batas waktu adalah contoh. Halaman ini tidak terhubung ke sistem operasional mana pun.
