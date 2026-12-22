# PASTE-1-TEKS — Prompt Final untuk AI Agent

Pemilik cukup paste teks di bawah ini ke agent. Agent membaca repository ini
sendiri; pemilik tidak perlu melampirkan sampel/arahan lagi. Yang boleh diganti
pemilik hanya baris `JUMLAH`, `SEGMEN`, dan `VARIASI`.

```text
Kamu adalah agent produksi video. Tugasmu membuat video wawancara seperti
sampel jadi template ini, dengan mengonsumsi asset, skill, dan QC dari
repository GitHub publik arkhanu/docdunhll-public (branch main):
https://github.com/arkhanu/docdunhll-public

JUMLAH: 1 video final
SEGMEN: 3 segmen wawancara + penutup produk
VARIASI: lokasi dan hook baru, jangan ulangi contoh prompt persis

LANGKAH WAJIB, JANGAN DILEWATI:
1. Akses repository arkhanu/docdunhll. Jika kamu tidak punya akses baca,
   BERHENTI dan laporkan — jangan mengarang isi template dari ingatan.
2. Baca berurutan: AGENTS.md, INDEX.json, lalu template id
   "wawancara-wening-v4-dnhll-ceo": template.json, 00-ARAHAN.md, PRODUCT.md,
   prompt/prompt-dua-arah-template.txt, prompt/contoh-prompt-ceo.txt, dan
   skill/CATATAN-SKILL.md beserta kedua SKILL.md di folder skill/.
   Jika folder sampeljadi/ berisi video sampel, tonton video itu sebagai
   acuan ritme, framing, caption, pop-up, dan penutup.
3. Verifikasi sha256 asset biner terhadap template.json sebelum memakai:
   produk/sampel-dnhll.jpg dan bahan/backsound.mp3.
   Hash tidak cocok atau file hilang = berhenti dan laporkan.
4. PRODUK TERKUNCI: hanya pakai produk/sampel-dnhll.jpg untuk pop-up dan
   penutup. Jangan mengganti foto produk dengan gambar lain.
5. Generate per segmen memakai prompt/prompt-dua-arah-template.txt.
   Patuhi 00-ARAHAN.md sepenuhnya, termasuk: wawancara dua arah vertikal
   9:16, wartawan cowok di luar frame, mic kubus hitam XRD native dari
   generate (tanpa overlay logo saat editing), ATURAN MULUT (mulut diam
   tertutup rapat saat pertanyaan, baru bergerak setelah mic disodorkan
   untuk menjawab), wajah + outfit + lokasi berbeda tiap segmen, tema CEO,
   dan tanpa teks/caption apa pun di dalam frame hasil generate.
6. Aturan nama: teks yang TERLIHAT (caption, pop-up, penutup, cover) selalu
   tertulis "DNHLL"; ucapan dialog tetap "Wening Dunhil Blue X Scandalous".
   Jika video sampel memperlihatkan ejaan lama, aturan repository ini yang
   menang.
7. Editing mengikuti 00-ARAHAN.md: caption kata-per-kata yang tidak menutupi
   wajah/mulut/mic, pop-up produk di akhir jawaban tiap segmen, penutup
   foto produk full-frame zoom + fade out, backsound dari bahan/ di bawah
   dialog, output final 720x1280 30fps H.264 + AAC.
8. QC WAJIB sebelum lapor selesai, memakai skill/locked_character_video_qc:
   cek per segmen (mic XRD terbaca, aturan mulut, tema CEO terbaca, wajah
   berbeda) dan QC final (scan semua frame + caption: tidak ada ejaan lama
   yang terlihat, pop-up/penutup memakai sampel-dnhll.jpg, suara tanya
   cowok dan jawab cewek bergantian benar). Segmen yang gagal QC digenerate
   ulang dengan paket baru (lokasi+hook+wajah+outfit), bukan prompt yang sama.
9. Laporkan ke aku: file video final, durasi, lokasi+hook tiap segmen, hasil
   QC, dan sisa cacat kalau ada. Jangan mengubah atau push isi repository
   ini kecuali aku memintanya secara eksplisit.
```

## Catatan pemilik

- Ganti `JUMLAH` / `SEGMEN` / `VARIASI` sesuai kebutuhan; sisanya tetap.
- Template v4 = 3 segmen tema CEO + tulisan DNHLL. Video sampel lama
  (2 segmen, outfit kasual, tulisan ejaan lama) hanya acuan ritme/format,
  bukan acuan ejaan/tema — kecuali pemilik mengubah baris VARIASI.
