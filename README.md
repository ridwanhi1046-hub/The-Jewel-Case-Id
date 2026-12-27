# The Jewel Case ID

Landing page UMKM responsif untuk toko box & display perhiasan dengan tema modern, premium, cream–gold.

## Cara menjalankan

1. Ekstrak ZIP ke folder pilihan.
2. Buka `The_Jewel_Case_ID/index.html` dengan Chrome, Edge, Firefox, atau Safari.
3. Alternatif (live server): buka folder project di VS Code lalu gunakan Live Server, atau jalankan `python -m http.server 8000` pada folder project dan buka http://localhost:8000.

Tidak diperlukan database, PHP, Node.js, instalasi npm, atau koneksi internet untuk tampilan dan interaksi lokal. Koneksi internet diperlukan untuk membuka WhatsApp.

## Struktur

```
The_Jewel_Case_ID/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   ├── config.js
│   ├── products.js
│   └── app.js
├── images/
│   ├── brand-hero.webp
│   ├── brand-logo.webp
│   ├── favicon.png
│   ├── hero.webp
│   ├── ring.webp
│   ├── necklace.webp
│   ├── earrings.webp
│   ├── bust.webp
│   ├── tray.webp
│   └── bracelet.webp
└── vendor/
    ├── bootstrap.min.css
    ├── bootstrap.bundle.min.js
    └── LICENSE.txt
```

## Fitur

- Navigasi sticky dan menu responsif.
- Hero dengan gambar merek yang dilampirkan.
- Kategori dan katalog 6 contoh produk, filter dan pencarian.
- Detail produk dalam modal, galeri yang dapat diperbesar.
- Informasi toko, keunggulan, FAQ accordion, dan form tanya/pesan.
- Tinjauan pesan, salin pesan, dan integrasi WhatsApp melalui wa.me.

## Konfigurasi WhatsApp

Buka `js/config.js`, ubah:

```js
window.STORE_CONFIG = {
  name: "The Jewel Case ID",
  whatsapp: "628xxxxxxxxxx"
};
```

Isi nomor **resmi toko** dalam format internasional (misalnya awalan 62 untuk Indonesia), tanpa +, spasi, atau tanda hubung. Nilai awal kosong karena nomor belum diberikan. Dalam kondisi tersebut tombol hubungi mengarahkan ke form dan pengunjung dapat menyalin pesan atau membuka WhatsApp untuk memilih kontak sendiri. Tidak ada nomor dummy yang disisipkan.

## Penyesuaian konten

- Katalog: edit `js/products.js`. ID harus unik; kategori menggunakan `box` atau `display`. Ubah nama, detail, foto, dan harga sesuai data produk yang sebenarnya.
- Gambar: simpan foto asli di `images/` dan sesuaikan nama file/path pada HTML atau data produk.
- Desain: edit variabel warna pada awal `css/style.css`.
- Kebijakan toko: edit bagian FAQ dan teks toko di `index.html`.
- Visual merek menggunakan gambar yang dilampirkan; aset katalog merupakan ilustrasi, bukan jaminan barang tersedia. Harga, stok, spesifikasi, dan kebijakan pengiriman harus dikonfirmasi oleh toko.

## Publikasi

Unggah seluruh isi folder `The_Jewel_Case_ID/` ke root hosting (contoh `public_html/`). Pastikan `index.html`, `css/`, `js/`, `images/`, dan `vendor/` berada pada tingkat yang sama.

Bootstrap 5.3.3 digunakan secara lokal (lisensi MIT, banner lisensi terdapat pada file vendor).
Project ini tidak menyimpan informasi pelanggan dan tidak memproses pembayaran atau transaksi. Pesan hanya dibuat di browser dan dikirim sendiri oleh pengunjung melalui WhatsApp.
