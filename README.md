# Web Toko SHOES EXTENSION

Web toko satu file (`index.html`) untuk dagangan Agay: sandal dan sepatu
wanita, plus koleksi anak perempuan. Katalog tampil di web ini, pembelian
bisa di toko resmi platform atau langsung via WhatsApp customer service.

## Status sekarang

Katalog terisi **14 produk Shopee asli** SHOES EXTENSION, hasil pembacaan
toko Shopee Agay pada **14 Des 2026 pukul 03.55 WIB**. Semua harga, harga
coret, rating, jumlah terjual, dan tombol beli di katalog berasal dari
Shopee. Harga bisa berubah mengikuti promo toko, catatan itu juga tertulis
di halaman katalog dan FAQ.

- Nama toko: SHOES EXTENSION / Extension Store, Kabupaten Bogor.
- Shopee: https://id.shp.ee/ZUja2Zhq — rating 4,9 dari 68 penilaian,
  14 produk.
- Toco: https://toco.id/link/eh3CuLoMHcr4ffKKNVoYQW
- Lazada: https://s.lazada.co.id/s.04u7C3
- TikTok Shop: https://vt.tiktok.com/ZSGBP6mXy/?page=Mall
  (profil @extensionstore1)
- WhatsApp Customer Service: 0851-5677-9493
  (https://wa.me/6285156779493) untuk beli langsung tanpa perantara
  toko online, ditambahkan atas perintah Agay 14 Des 2026.
- Lokasi persis dari link Google Maps Agay (14 Des 2026):
  Bengkel Sepatu pa Aki, 9Q74+G2C, Sukaresmi, Kec. Tamansari,
  Kabupaten Bogor, Jawa Barat 16610. Koordinat -6.6361816,
  106.7550177. Buka pukul 08.00, rating Google Maps 5,0 dari
  1 ulasan. Link: https://maps.app.goo.gl/pZyKb5f1K2LCjams6 — semua
  tombol "Buka Lokasi Toko di Google Maps" di web mengarah ke link
  persis itu, sematan peta memakai titik koordinat persis tanpa
  API key. Jam tutup dan hari buka tidak ditulis, jangan mengarang.

Produk terlaris, Sepatu Mary Jane Hitam Elegan Tali Gesper Pita
(Rp61.348, rating 4,9 dari 55 penilaian, 163 terjual), tampil paling
depan dengan badge Terlaris. Tiga produk berharga rentang ditampilkan
sebagai rentang harga dan rentang harga coret, urut harga memakai harga
terendahnya. Ukuran hanya diisi untuk produk anak (31–35) dan produk yang
ukuran lamanya sudah terverifikasi, warna hanya yang tercantum di data
Shopee. Badge jumlah pengikut tidak ditampilkan karena angkanya konflik
antar tampilan, diganti badge 14 produk dan Mary Jane 163 terjual.

Belum di-deploy ke mana pun.

## Logo dan foto produk

Logo toko dari Agay terpasang di `assets/logo-extension-store.jpg`
(lingkaran hitam-emas EXTENSION STORE, Step Up Your Style), dipakai di
hero, navigasi, footer, dan favicon. Tema web hitam-emas elegan mengikuti
logo.

Foto produk asli lokal di folder `foto/` terpasang di 8 dari 14 kartu,
tanpa hotlink:

- `foto/mary-jane-hitam.jpg` — Mary Jane Hitam Elegan (terlaris)
- `foto/sandal-heels-kupu-kupu-glitter.jpg` — Sandal Heels Kupu-Kupu Glitter
- `foto/mule-heels-glossy.jpg` — Mule Heels Glossy Patent Pita Kristal
- `foto/sandal-anak-double-strap-diamond.jpg` — Sandal Anak Double Strap
- `foto/sandal-anak-heels-diamond-glitter.jpg` — Sandal Pesta Anak Glitter
- `foto/selop-anak-pointed-toe.jpg` — Selop Anak Pointed Toe
- `foto/flat-shoes-premium-hitam.jpg` — Flat Hitam Simple Elegan
- `foto/sepatu-hitam-pointed-pita.jpg` — Flat Pointed Toe Pita Depan

Enam produk belum punya foto lokal dan memakai placeholder grafis
hitam-emas: Mary Jane Merah Aesthetic, Flat Pointed Toe Aksen Tali,
Mary Jane Hitam Aesthetic, Flat Pita Anyaman, Flat Anyaman Aksen Kepang,
dan Flat Hitam Pointed Toe. Pasang foto aslinya ke folder `foto/` lalu
isi field `foto` produk itu di array `PRODUK`, placeholder hilang
otomatis. Jangan memakai foto produk lain untuk produk yang belum ada
fotonya.

## Cara mengedit katalog

Buka `index.html`, cari bagian `const PRODUK = [...]` di dalam `<script>`.
Satu objek per produk:

```js
{ nama:"Sepatu Mary Jane Hitam Elegan Tali Gesper Pita", kategori:"sepatu",
  harga:61348, hargaMax:0, hargaCoret:115750, hargaCoretMax:0,
  ukuran:[36,37,38,39,40], warna:["Hitam","Brown","Krem","Marun"],
  foto:"foto/mary-jane-hitam.jpg", platform:"Shopee", terjual:163,
  rating:4.9, penilaian:55, terlaris:true, warnaUtama:"#171310",
  link:"https://shopee.co.id/..." }
```

- `kategori`: `"sandal"`, `"sepatu"`, atau `"anak"`.
- `harga` dan `hargaCoret` angka tanpa titik. Bila harga di Shopee berupa
  rentang, `harga` isi yang terendah dan `hargaMax` yang tertinggi,
  begitu juga `hargaCoretMax` untuk rentang harga coret. Isi 0 bila
  harga tunggal atau tidak ada harga coret. Badge diskon persen dihitung
  otomatis dari harga dan harga coret terendah.
- `ukuran` dan `warna` kosongkan `[]` bila tidak diketahui, jangan
  mengarang.
- `rating` dan `penilaian` isi 0 bila produk belum ada penilaian,
  tidak akan tampil. `terjual` sesuai angka Shopee.
- `terlaris:true` hanya untuk produk terlaris, tampil paling depan
  dengan badge Terlaris.
- `platform` label tombol beli (semua "Shopee"), `link` URL produk
  Shopee masing-masing.

Harga dan stok Shopee berubah mengikuti promo toko. Perbarui katalog ini
berkala dari halaman toko Shopee, dan jangan mengubah fakta
harga/ukuran/warna tanpa bukti dari halaman produknya.

## Fitur

- Filter kategori sandal/sepatu/anak, filter ukuran, pencarian nama/warna,
  urut harga termurah/termahal (harga rentang memakai harga terendah).
- Kartu produk: foto lokal atau placeholder hitam-emas, badge diskon,
  badge Terlaris, harga dan harga coret format rupiah (rentang bila
  berlaku), warna, rating beserta jumlah penilaian, terjual, chip
  ukuran, tombol Beli di Shopee ke produk masing-masing, dan tombol
  Beli Langsung via WhatsApp ke CS 0851-5677-9493.
- Bagian toko resmi empat platform: Shopee, Toco, Lazada, TikTok Shop.
- Tombol WhatsApp melayang, bagian Customer Service & lokasi toko,
  tombol Beli Langsung via WhatsApp di tiap kartu produk dengan nama
  produk terisi di pesan, tombol Buka Lokasi Toko di Google Maps ke link
  persis Agay https://maps.app.goo.gl/pZyKb5f1K2LCjams6, alamat persis
  Bengkel Sepatu pa Aki, Sukaresmi, Kec. Tamansari, Kabupaten Bogor,
  dan sematan peta titik koordinat -6.6361816, 106.7550177 tanpa
  API key.
- Bagian keunggulan, cara order 3 langkah, FAQ ukuran dengan tabel
  panjang kaki, footer dengan link empat toko.
- Responsif HP, tanpa library eksternal, satu file saja. Referensi
  eksternal hanya link toko resmi, link produk Shopee, wa.me nomor CS
  6285156779493, dan Google Maps.

## Deploy nanti

Tinggal unggah folder ini (index.html + assets/ + foto/) ke hosting statis
gratis (mis. Netlify) setelah Agay setuju.
