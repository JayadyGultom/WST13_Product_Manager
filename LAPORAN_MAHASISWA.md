# Laporan Praktikum Pertemuan 13
Nama:   Jayady Managam Gultom
NPM:    12523027
Kelas:  Teknik Informatika - A
URL GitHub: https://github.com/JayadyGultom/WST13_Product_Manager.git

## 1. Pemeriksaan lingkungan
Docker Engine Community 29.10.2 berjalan di Ubuntu WSL dengan Docker Compose 5.8.1. Docker CLI Windows tidak terhubung ke Engine; perintah dijalankan melalui WSL sebagai root karena user WSL biasa tidak memiliki izin ke `/var/run/docker.sock`.

Hasil akhir `docker compose ps`: service `app` berjalan pada port 3000 dan service `db` berstatus `healthy`.
URL aplikasi: http://127.0.0.1:3000 — health check mengembalikan `{"status":"ok"}`.

## 2. Hasil pengujian
Tes baseline sebelum perubahan tidak direkam. Setelah perbaikan, `bunx playwright test` berhasil menjalankan seluruh skenario: 5 passed. Eksekusi awal sempat menemukan locator ambigu pada skenario 02–04; locator diperketat dan seluruh suite dijalankan ulang hingga lulus.

| Skenario | Passed / Failed / Skipped | Bukti pemeriksaan |
|---|---|---|
| 01 | Passed | Heading Product Manager terlihat |
| 02 | Passed | Sel produk Keyboard terlihat |
| 03 | Passed | Produk dengan nama unik tampil setelah disimpan |
| 04 | Passed | Alert berisi `Nama produk wajib diisi` |
| 05 | Passed | Harga Keyboard berubah menjadi `Rp175.000` |

Validasi tambahan: `node --check public\app.js`, `bunx playwright test --list`, serta health check aplikasi berhasil.

## 3. Investigasi kasus 04
Gejala: Saat nama produk kosong dikirim, UI tidak menampilkan pesan validasi yang diminta.
Penyebab: Handler submit hanya memvalidasi harga dan tidak memeriksa nama produk kosong.
Lokasi kode: `public/app.js`.
Perbaikan: Setelah memangkas spasi nama, handler kini memeriksa `name === ""`, menampilkan `Nama produk wajib diisi` pada elemen alert, lalu menghentikan submit.
Bukti hasil tes ulang: Skenario 04 Passed dalam `bunx playwright test`.

## 4. Skenario 05
Langkah pengujian yang ditulis: Buka halaman, pilih baris produk `Keyboard`, klik tombol `Ubah Harga Keyboard`, jawab dialog prompt dengan `175000`, lalu periksa harga pada baris tersebut.
Assertion yang digunakan: Sel pada baris `Keyboard` dengan nama `Rp175.000` harus terlihat.
Hasil: Passed. Produk Keyboard menampilkan harga `Rp175.000`.

## 5. Refleksi
Unit test memeriksa fungsi atau logika secara terpisah, sedangkan browser E2E test menjalankan alur melalui antarmuka seperti pengguna sungguhan dan memeriksa hasil yang tampil. E2E membantu menemukan masalah integrasi UI, server, dan database, tetapi membutuhkan aplikasi berjalan.

## 6. Perubahan dan verifikasi
- `public/app.js`: menambahkan validasi nama kosong dengan pesan yang jelas.
- `tests/products.spec.ts`: memperketat locator agar tidak ambigu, menghapus status skip pada skenario 05, dan menguji perubahan harga melalui dialog.
- Seluruh 5 skenario E2E berhasil.
- [Buka laporan HTML Playwright](playwright-report/index.html).
- Screenshot ringkasan hasil (5 passed, 0 failed):

![Ringkasan hasil pengujian Playwright](hasil-akhir.png)

URL GitHub untuk pengumpulan: https://github.com/JayadyGultom/WST13_Product_Manager.git
