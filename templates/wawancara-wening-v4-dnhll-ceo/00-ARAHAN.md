# TEMPLATE WAWANCARA WENING — V4 DNHLL TEMA CEO (2026-12-22)
Rombakan dari template slim, revisi 2026-12-22.
Khusus varian Dunhil. Pola dasar sama dengan batch Video 6/7/8, dua aturan baru di bawah ini
MENGGANTIKAN aturan lama untuk konten Dunhil berikutnya.

## ATURAN BARU 1 — TEKS TERTULIS "DNHLL", UCAPAN TETAP "Dunhil"
- DILARANG teks "DUNHIL" tampil/terlihat di mana pun dalam konten: caption kata-per-kata,
  teks layar, pop-up, penutup, cover/thumbnail.
- Bentuk tertulisnya selalu: **DNHLL** (label terbaca "DNHLL BLUE X SCANDALOUS",
  caption terbaca "Wening DNHLL Blue x Scandalous").
- UCAPAN di dialog tetap diucapkan "Dunhil" seperti biasa — yang diubah hanya tulisannya.
- Pop-up & penutup WAJIB pakai produk/sampel-dnhll.jpg (label sudah DNHLL).
  Foto asli berlabel lama hanya referensi internal, TIDAK BOLEH ditampilkan.
- QC tambahan: scan frame final + caption, pastikan tidak ada tulisan lama yang lolos.

## ATURAN BARU 2 — TEMA PEREMPUAN CEO
- Perempuan dewasa berpakaian cantik ala CEO / office lady Jepang: blazer elegan,
  blus rapi, rok pendek di atas lutut (mini pencil skirt), sepatu hak, tas tangan elegan,
  rambut tertata, makeup rapi, aura percaya diri dan berwibawa.
- Badan cukup berisi / montok, proporsional dan elegan.
- Wajah + warna outfit tetap beda tiap segmen. Framing sebisa mungkin menangkap outfit
  (medium shot dari lutut/paha ke atas) supaya tema CEO-nya terbaca.
- Lokasi menyesuaikan tema: lobi gedung kantor mewah, plaza mall, kafe elegan,
  depan gedung perkantoran, restoran mewah, hotel lobby. Pool lama yang stabil
  (bioskop, minimarket, food street, taman kota, konser) tetap boleh sebagai pengganti
  kalau lokasi tema CEO gagal generate berulang.

## KONSEP (tetap)
Wawancara DUA ARAH vertikal 9:16. Wartawan COWOK bertanya dari luar frame
(suara + tangan pegang mic), perempuan CEO menjawab.
1 final = 3 segmen lokasi berbeda + penutup foto produk (darurat 2 segmen boleh).
Mic kubus HITAM glossy tercetak "XRD" putih besar + aksen merah-emas, NATIVE dari generate.
DILARANG overlay logo mic saat editing — mic salah = generate ulang segmennya.

## ATURAN MULUT (tetap, WAJIB di setiap prompt)
Saat wartawan bertanya, mulut perempuan diam tertutup rapat, hanya mendengarkan/mengangguk.
Mulut hanya bergerak SETELAH mic disodorkan ke dekat mulutnya (giliran menjawab).
Kalimat wajibnya sudah ada di prompt/prompt-dua-arah-template.txt — salin persis.
QC per segmen: frame blok pertanyaan = mulut diam; frame blok jawaban = mulut bergerak.

## PRODUK
- Botol kaca kotak bening, tutup hitam glossy, cairan amber keemasan, label putih logo W emas.
- Tertulis di konten: DNHLL BLUE X SCANDALOUS. Diucapkan: "Wening Dunhil Blue X Scandalous".
- Klaim poster: aromatic & fresh, tahan lama, pria elegan & modern.
- Harga/cara order belum ada info resmi — jangan cantumkan.

## LANGKAH PRODUKSI
1. Pilih 3 lokasi tema CEO + 3 hook baru. Contoh prompt siap tembak 1 video ada di
   prompt/contoh-prompt-ceo.txt.
2. Generate per segmen dari prompt/prompt-dua-arah-template.txt. Mentah standar 10 dtk 720x1280.
   Dialog di prompt ditulis dengan ucapan "Dunhil" (itu ucapan, bukan teks tampil).
   Prompt juga wajib melarang teks/caption apa pun di dalam frame.
3. Generate gagal? GANTI PAKET (lokasi+hook+wajah+outfit), jangan ulangi prompt sama.
   Slot ditolak berulang jangan dipaksa; final 2 segmen yang lolos QC lebih baik.
4. QC segmen: mic XRD terbaca 2 muka kubus + ATURAN MULUT + tema CEO terbaca
   (blazer + rok di atas lutut + badan berisi) + wajah beda antar segmen +
   tidak ada teks tertulis nama lama di frame.
5. Editing ffmpeg:
   - Pisahkan blok tanya (cowok ±100-175 Hz) vs jawab (cewek ±180-350 Hz) via RMS 100ms + pitch F0.
   - Potong jeda antar-blok; dialog jangan kepotong (ekor jawaban setelah jeda mikro dipertahankan).
   - Caption kata-per-kata DejaVuSans-Bold 80px putih border hitam; posisi Y fleksibel per framing,
     tidak boleh menutupi wajah/mulut/mic. Kata nama varian di caption ditulis **DNHLL**.
   - Pop-up produk/sampel-dnhll.jpg ~1,2 dtk di akhir jawaban tiap segmen (~660px tengah).
   - Penutup foto sampel-dnhll.jpg full-frame zoom 4,5 dtk fade out:
     input 1 frame + zoompan d=135 (JANGAN -loop 1).
   - Audio: loudnorm I=-15 per segmen; sound bahan/ volume 0.18 di bawah dialog, 0.35 di penutup;
     limiter 0.95. Output 720x1280 30fps H.264 + AAC 160k. Backup final md5-identik.
6. QC final: wajah/outfit/mic/mulut/suara + scan teks DNHLL. Final yang lolos
   dilaporkan ke pemilik beserta file final, durasi, lokasi+hook tiap segmen,
   dan sisa cacat kalau ada. JANGAN upload atau publish ke mana pun tanpa
   perintah eksplisit pemilik.
