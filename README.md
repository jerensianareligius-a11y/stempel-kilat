# �llvm StempelKilat — Toko Stempel Online (Sehari Jadi!)

Website e-commerce & layanan cetak stempel custom: modern, responsif (mobile-friendly), 1 file `index.html` siap deploy ke **GitHub Pages** tanpa instalasi.

🔗 **Live Demo:** `https://<username-anda>.github.io/stempelkilat/`
📱 Target: Pengguna Indonesia • Bahasa Indonesia • Mata uang Rupiah (Rp)

---

## ✨ Fitur

- **Navbar** — Logo StempelKilat, menu (Beranda, Jenis Stempel, Cara Pesan, Galeri/Portofolio, Kontak) + CTA *Pesan Sekarang* + menu mobile
- **Hero Section** — Headline "Cetak Stempel Custom Kilat, Sehari Jadi!", tombol ke katalog & WhatsApp, ilustrasi produk
- **Katalog Jenis Stempel** (grid card + harga mulai + tombol pesan):
  - Stempel Flash / Otomatis
  - Stempel Trodat / Shiny
  - Stempel Kayu / Runaflek
  - Stempel Tanggal / Lunas / Legalitas
  - Stempel Emboss (Timbul)
  - Isi ulang tinta + aksesoris
- **Form Simulasi & Pemesanan Custom:**
  - Pilihan jenis, bentuk (Bulat / Persegi Panjang / Oval), ukuran S/M/L
  - Warna tinta (Hitam, Biru, Merah, Ungu, Hijau)
  - Input teks + unggah desain/logo (JPG, PNG, PDF • maks 5 MB)
  - Jumlah pcs + kecepatan (Reguler / Kilat / Same Day)
  - Live preview cetakan + kalkulator estimasi harga otomatis (Rp)
  - Tombol **Kirim Pesanan ke WhatsApp** (format pesan otomatis) + Salin Ringkasan
- **Cara Pemesanan** — 4 langkah (Pilih → Kirim Desain → ACC → Cetak & Kirim)
- **Testimoni + FAQ accordion** (lama pengerjaan, pengiriman, isi ulang tinta, pembayaran)
- **Kontak + Footer + Floating WhatsApp**

## 🎨 Desain

- `HTML5 + Tailwind CSS (CDN) + Vanilla JavaScript` — 1 file `index.html`
- Palet: Putih, Biru Tua Navy `#0A2463` / Royal Blue `#1E40AF`, aksen Oranye `#F59E0B`
- Font: Plus Jakarta Sans • Ikon: Font Awesome

---

## 🚀 Cara Menjalankan Lokal

```bash
# opsi 1: klik 2x file index.html
# opsi 2: via live server
npx serve .
```

Lalu buka `http://localhost:3000`.

## ☁️ Deploy ke GitHub Pages (Gratis)

1. Buat repo baru `stempelkilat` (Public) di GitHub.
2. Upload `index.html` + `README.md` ini ke root (folder paling atas).
3. Buka `Settings > Pages`:
   - Source: `Deploy from a branch`
   - Branch: `main` — Folder: `/ (root)` — Save
4. Tunggu ±1 menit, akses di:
   `https://<username>.github.io/stempelkilat/`

## 📲 Cara Ganti Nomor WhatsApp Admin

Semua tombol WA terpusat di **1 variabel**. Edit di `index.html`:

```js
const WA_ADMIN = "6281234567890"; // <-- GANTI DI SINI
```

Gunakan format internasional **tanpa `+`, spasi, atau strip**:

| Nomor asli | Tulis di kode |
|---|---|
| 0812-3456-7890 | `6281234567890` |
| 0857-1234-5678 | `6285712345678` |

> Catatan: file logo/desain tidak terkirim otomatis via link WA (batasan WhatsApp). Alur yang dipakai: klik tombol → chat terbuka berisi detail pesanan → pembeli melampirkan file manual di chat. Sudah dijelaskan di form & format pesan.

## 🛠️ Kustomisasi Cepat

| Kebutuhan | File / Bagian |
|---|---|
| Harga dasar | `const BASE_PRICE = {...}` di `<script>` |
| Tambahan ukuran / bentuk | `const SIZE_ADD`, `const SHAPE_ADD` |
| Alamat, jam, sosmed | Bagian `<!-- KONTAK -->` & `<!-- FOOTER -->` |
| Warna tema | `tailwind.config` di `<head>` |
| Produk katalog | `const PRODUCTS = [...]` |

## 📂 Struktur Repo

```
stempelkilat/
├── index.html   # website utama (wajib di root, huruf kecil)
└── README.md    # file ini
```

## 📄 Lisensi

Bebas dipakai untuk usaha sendiri. © 2026 StempelKilat.
