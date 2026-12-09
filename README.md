# Durasi Kain LJK (aplikasi web statis / PWA)

Masukkan **Stock Detail** → download **DATA DURASI KAIN LJK**. Semua diolah di browser.

Aturan: umur dihitung dari kolom **Trans. Date** terhadap tanggal laporan (otomatis dari nama file, bisa diubah).
`Trans. Date` ≥ tanggal laporan − 2 tahun → *1 SD 2 TAHUN*; lebih lama → *LEBIH DARI 2 TAHUN*.
CORAK = kolom `Material`; nilai = jumlah `Qty` (yard) per `Jenis Proses`.
Jenis proses yang belum dikenal masuk sheet `LAINNYA`.

Pasang: taruh folder ini sebagai repo `durasi` di akun GitHub, aktifkan Pages → `https://sampurnaku.github.io/durasi/`.
Library (SheetJS, ExcelJS) sudah ada di `lib/` sehingga tetap jalan offline.
