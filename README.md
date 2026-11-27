# Pemeriksaan Perubahan Kode Python dengan Tree-sitter

Tugas Besar Programming Language Pragmatics  
Kelompok 9 · Kelas 2B D4 Teknik Informatika · Politeknik Negeri Bandung

## Anggota

- Alia Ardani (251524035)
- Shahnaz Saskia Putri (251524062)

## Tujuan

Kami merancang alat berbasis terminal untuk membandingkan kode Python sebelum dan sesudah perubahan dalam sebuah pull request (PR). Alat ini akan menggunakan Tree-sitter untuk mendeteksi dua jenis perubahan.

| Topik | Apa yang diperiksa? | Contoh |
|---|---|---|
| 13 — Variable shadowing | Parameter baru pada fungsi menutupi variabel tingkat modul yang bernama sama dalam file tersebut. | Modul sudah memiliki variabel `pajak`, lalu fungsi `hitung_total` mendapat parameter baru bernama `pajak`. |
| 14 — Global mutable state | PR menambahkan variabel tingkat modul dengan nilai awal berupa literal list atau dictionary. | PR menambahkan `keranjang = []` di luar fungsi. |

Kedua aturan berfokus pada perubahan yang baru diperkenalkan oleh PR. Misalnya, jika `keranjang` sudah ada sebelumnya dan PR hanya mengubah komentar, alat tidak akan melaporkannya sebagai temuan baru.

## Rencana integrasi

GitHub Actions akan menjalankan alat ini setiap kali ada PR. Alat akan menggabungkan hasil analisis Tree-sitter dengan hasil pengujian `pytest`, lalu menampilkan keputusan `PASS`, `FAIL`, atau `ERROR` di terminal dan dalam format JSON. Tahap berikutnya hanya berjalan jika hasilnya `PASS`.