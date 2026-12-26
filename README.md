# Kantor agent AI depo

Simulasi pixel art depo peti kemas kosong. Sembilan agent AI menyiapkan pekerjaan, dan objek **HUMAN** mengambil keputusan di setiap titik human in the loop.

## Menjalankan

Buka `index.html` di browser. Tidak perlu instalasi atau server. Font dimuat dari Google Fonts; tanpa internet, halaman memakai font bawaan.

## Alur

- **Impor:** reservasi, gate in, inspeksi, dokumen, K3, bongkar, gate out, EOR, perbaikan, monitoring
- **Ekspor:** reservasi, gate in, dokumen, K3, muat, gate out, monitoring
- **Reposition:** persiapan, gate in, dokumen, K3, muat, gate out, monitoring

## Mode

- **Simulasi:** keluaran agent berasal dari aturan di dalam halaman. Mode ini yang berjalan di GitHub Pages.
- **AI Claude:** hanya tersedia saat halaman dibuka sebagai artifact di Claude. Di luar Claude, dibutuhkan backend sendiri yang menyimpan kunci API. Jangan menaruh kunci API di `index.html`.

## Memasang di GitHub Pages

Settings > Pages > Deploy from a branch > `main` / `(root)`.

## Batasan

Simulasi umum untuk demonstrasi. Semua nama, data, dan batas waktu adalah contoh. Halaman ini tidak terhubung ke sistem operasional mana pun.
