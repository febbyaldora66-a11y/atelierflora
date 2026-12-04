# Atelier Flora

Website toko bunga satu halaman. Seluruh kode dan foto ada di satu file, `index.html`, tanpa proses build.

## Fitur

- Slideshow foto di halaman utama
- Katalog buket: fresh flower, artificial flower, money bouquet, dan kawat bulu
- Filter berdasarkan kategori dan jenis bunga
- Keranjang dan form pemesanan dengan pilihan DP 50% atau bayar penuh
- Halaman custom order (`#custom-order`)
- Form kontak dan tombol WhatsApp
- Tampilan terang dan gelap, responsif untuk ponsel dan tablet

## Struktur

```
index.html
README.md
```

## Menjalankan di komputer

Buka `index.html` langsung di browser. Tidak perlu instalasi apa pun.

## Publikasi dengan GitHub Pages

1. Unggah `index.html` ke root repository.
2. Buka Settings, lalu Pages.
3. Pada Source pilih Deploy from a branch.
4. Pilih branch `main` dan folder `/ (root)`, lalu Save.
5. Situs aktif di `https://USERNAME.github.io/NAMA-REPOSITORY/`.

## Mengubah isi

Semua pengaturan ada di `index.html`:

- **Produk:** cari `const P=[`. Setiap produk berisi nama (`n`), kategori (`c`), foto (`img`), dan bunga yang dipakai (`f`).
- **Nomor WhatsApp:** cari `6281239658354` dan ganti dengan nomor baru dalam format `62...`.
- **Email dan jam layanan:** ubah langsung di bagian Kontak dan bagian Tentang.

## Catatan

- Keranjang dan form belum terhubung ke server. Pesanan dikirim lewat WhatsApp.
- Harga tidak ditampilkan di website dan dikonfirmasi lewat WhatsApp.
