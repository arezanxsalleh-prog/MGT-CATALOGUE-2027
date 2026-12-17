MAT GANU THUNDERBLAST CATALOG 2027 — PEMBETULAN
Versi ini membenamkan data katalog ke dalam index.html supaya kategori/produk boleh dipaparkan tanpa fetch catalog.json (lebih serasi dengan preview Acode dan hosting statik).
Masih perlu muat naik SEMUA folder images dan assets bersama index.html supaya gambar dipaparkan.

Struktur wajib:
index.html
catalog.json (salinan data untuk rujukan/edit)
assets/
  hero-banner.webp
  mascot-scene.webp
  mascot.webp
  decor-frame.webp
images/
  [kategori]/[gambar produk].webp

Jika guna GitHub/Vercel: upload kandungan ZIP, bukan fail ZIP sebagai satu fail, dan pastikan index.html berada di root repository. Jika guna Acode, extract ZIP dahulu dan buka index.html dari folder yang sama dengan assets/ dan images/.
Harga boleh diubah dalam index.html pada `CATALOG_DATA` atau catalog.json; selepas mengubah catalog.json sahaja, salin perubahan price ke CATALOG_DATA dalam index.html. WhatsApp: 60172900078.
