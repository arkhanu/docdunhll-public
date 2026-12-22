# AGENTS.md — Aturan Routing Bank Asset docdunhll

File ini untuk AI agent yang diarahkan pemilik ke repository ini.

## Urutan baca wajib

1. `INDEX.json` — temukan template berdasarkan `id` yang disebut pemilik.
2. `templates/<id>/template.json` — metadata dan entrypoint template.
3. File-file yang ditunjuk `entrypoints` di `template.json`, sesuai urutannya.
4. Asset biner yang ditunjuk `assets` di `template.json`.

## Aturan

- Template yang berlaku adalah template dengan `id` yang disebut pemilik pada
  tugas ini. Jangan mencampur arahan/asset antar-template kecuali pemilik
  memintanya secara eksplisit pada tugas ini.
- Arahan di dalam folder template adalah spesifikasi produksi template itu.
  Ikuti untuk pekerjaan generate yang diminta pemilik.
- Perintah pemilik pada tugas saat ini mengalahkan isi repository bila ada
  konflik. Laporkan konfliknya, jangan diam-diam memilih sendiri.
- Jangan mengarang fakta produk, harga, atau cara order yang tidak tertulis
  di file template.
- Verifikasi sha256 asset biner terhadap `template.json` sebelum memakainya.
  Hash tidak cocok / file hilang = berhenti dan laporkan ke pemilik.
- Jangan mengubah, menghapus, atau push isi repository ini kecuali pemilik
  memintanya secara eksplisit pada tugas saat ini.
- Jangan menyalin kredensial atau data pribadi ke hasil generate.
