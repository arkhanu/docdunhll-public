# SKILL TAMBAHAN YANG DIGUNAKAN — PRODUKSI WAWANCARA WENING
Dua custom skill di folder ini adalah skill tambahan yang dipakai selama produksi seri ini:

1. muse_video_prompt_skill/ — workflow prompt video: struktur prompt, generate per segmen,
   stitching multi-segmen, dan verifikasi frame (bin/extract_frames.py). Dipakai untuk menyusun
   prompt wawancara dua arah dan mengecek frame hasil generate.
   Sumber: github.com/masonmosen/muse-video-prompt-skill (lisensi MIT, lihat LICENSE).

2. locked_character_video_qc/ — gerbang QC pra-rilis: cek frame awal, ketepatan produk/karakter,
   dan suara sebelum upload. Di seri Wening diterapkan sebagai QC mic XRD native, aturan mulut
   (diam saat pertanyaan, bergerak saat jawaban), ketepatan varian pop-up/penutup, dan pitch tanya/jawab.
   Skill buatan sendiri dari pelajaran produksi locked-character sebelumnya.

Di luar dua skill itu, produksi memakai kemampuan bawaan: generate video,
dan editing ffmpeg (caption drawtext, pop-up overlay, zoompan penutup, loudnorm,
analisis RMS/F0). Hasil final dilaporkan ke pemilik; jangan upload atau publish
ke mana pun tanpa perintah eksplisit pemilik.
