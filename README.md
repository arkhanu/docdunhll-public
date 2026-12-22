# docdunhll-public — Bank Asset Sampel & Template Generate

Repository publik ini adalah **bank asset sampel**: tempat menyimpan asset, arahan,
dan template supaya AI agent bisa generate konten harian **tanpa** pemilik harus
mengirim ulang sampel + arahan setiap kali. Pemilik cukup paste satu teks pendek
(lihat `PASTE-1-TEKS.md`) yang menunjuk ke repository ini dan ID template-nya.

## Cara agent memakai repository ini

1. Baca `AGENTS.md` (aturan routing) dan `INDEX.json` (katalog template).
2. Pilih template berdasarkan `id` yang disebut pemilik. Jika pemilik tidak
   menyebut ID, tanyakan ID-nya — jangan menebak template.
3. Di folder template terpilih, baca berurutan:
   - `template.json` — metadata, entrypoint, dan daftar asset + hash-nya.
   - `00-ARAHAN.md` — arahan utama template.
   - `PRODUCT.md` — fakta produk (bila ada).
   - folder `prompt/` — template prompt dan contoh siap pakai.
4. Gunakan asset biner dari folder template itu sendiri (`produk/`, `bahan/`),
   bukan dari ingatan atau hasil generate ulang, kecuali arahan template
   menyatakan lain.
5. Verifikasi hash asset terhadap `template.json` sebelum memakai asset biner.
   Jika hash tidak cocok atau file hilang, berhenti dan laporkan — jangan
   mengganti asset diam-diam.

## Struktur

```text
.
├── README.md          # file ini
├── AGENTS.md          # aturan routing untuk AI agent
├── INDEX.json         # katalog semua template (machine-readable)
├── PASTE-1-TEKS.md    # contoh teks pendek yang di-paste pemilik ke agent
└── templates/
    └── <id-template>/
        ├── template.json
        ├── 00-ARAHAN.md
        ├── PRODUCT.md
        ├── prompt/
        ├── produk/
        ├── bahan/
        └── skill/
```

## Menambah template baru

1. Buat folder `templates/<id-template>/` (huruf kecil, tanda hubung).
2. Taruh arahan sebagai `00-ARAHAN.md`, fakta produk sebagai `PRODUCT.md`,
   prompt di `prompt/`, asset tampil di `produk/`, bahan pendukung di `bahan/`.
3. Buat `template.json` berisi metadata + daftar file + sha256 asset biner.
4. Daftarkan template di `INDEX.json`.
5. Jangan menaruh kredensial, token, atau path absolut mesin lokal di repository
   ini. Repository ini boleh dibaca agent; isinya harus aman dibaca agent.
