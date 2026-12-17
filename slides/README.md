# osis-slides

![Pratinjau tipe slide](assets/preview.png)

Skill AI untuk membuat slide presentasi OSIS SMK Diponegoro 1 Jakarta dengan gaya yang seragam: LPJ, proposal kegiatan, paparan program kerja, pengumuman, dan rapat. Hasilnya satu file HTML 16:9 yang bisa dipresentasikan di browser dan diekspor ke PDF.

## Cara pakai

Pasang folder ini sebagai skill di asisten AI (misal salin ke `~/.claude/skills/osis-slides/` untuk Claude Code, atau unggah sebagai skill di Claude). Lalu minta seperti biasa:

- "Buatkan slide LPJ Triwulan I Sekbid 4 dari dokumen ini."
- "Bikin presentasi proposal class meeting, dipresentasikan ke pembina."
- "Rapikan PPT ini ke gaya OSIS."

### Pakai di AI lain (ChatGPT, Claude, Kimi, Qwen)

Skill ini butuh AI yang punya **mode agentic atau tool call** (bisa membuat file atau menjalankan kode). Pakai ChatGPT, Claude, Kimi, atau Qwen dengan mode itu menyala. Kalau AI-nya tidak punya kemampuan itu, skill akan berhenti sendiri dan menyarankan pindah AI, karena hasilnya biasanya jatuh ke fitur slide bawaan yang berantakan dan cepat kena batas pemakaian saat revisi.

Kalau AI-nya tidak bisa membaca folder skill, tempel isinya ke chat, jangan mode Canvas atau Slides:

1. `SKILL.md` dan resep yang cocok dari `recipes/`.
2. Isi lengkap `assets/template.html`.
3. Untuk AI yang sering melenceng: tempel juga [`khusus/gemini-dola.md`](khusus/gemini-dola.md) paling awal.
4. Tulis permintaan, misalnya "Pakai aturan dan template di atas. Bikin slide pengumuman Class Meeting, 6 slide."

Kalau tanggal, tempat, link atau nama tidak kamu berikan, deck akan berisi penanda `[isi: ...]`. Itu disengaja: isi sendiri sebelum disebar.

Hasil uji di empat AI (Desember 2026): ChatGPT paling patuh, Kimi rapi tapi sempat mengarang tanggal, Qwen sempat membuang CSS panel oranye, Gemini memakai format slide bawaannya sendiri. Aturan di versi ini dibuat untuk mencegah keempat masalah itu.

## Struktur

```
osis-slides/
├── SKILL.md                 alur kerja (dibaca AI pertama kali)
├── README.md                halaman ini
├── NOTICE.md                kredit dan lisensi pihak ketiga
├── presets/
│   ├── vnd-2026-27/         kabinet Vimsati Natta Darsa 2026/2027 (aktif)
│   │   ├── preset.md        identitas, warna, huruf, logo
│   │   └── tokens.css       token CSS
│   └── _kabinet-baru/       contoh kosong untuk kabinet berikutnya
├── recipes/
│   ├── lpj.md               urutan slide LPJ
│   ├── proposal.md          urutan slide proposal
│   ├── presentasi-program.md
│   └── pengumuman.md        pengumuman acara, lomba, class meeting
├── format/
│   ├── README.md            kanvas, skala huruf, komponen, larangan, irama
│   └── 01-sampul.md ... 13-anggaran.md   satu file per tipe slide
├── qa/
│   └── checklist.md         daftar periksa sebelum diserahkan
├── khusus/
│   └── gemini-dola.md       aturan ringkas dan tegas untuk AI cepat
└── assets/
    ├── template.html        template kerja berisi semua tipe slide
    └── preview.png          pratinjau semua tipe slide (preset VND)
```

## Saat kabinet berganti

1. Salin `presets/_kabinet-baru/` menjadi `presets/<singkatan>-<tahun>/`.
2. Isi `preset.md` dan `tokens.css`, tambahkan `logo-osis.png`.
3. Ubah baris "Preset aktif" di `SKILL.md`.

Format, resep, template dan daftar periksa tidak perlu diubah.

## Lisensi dan kredit

Alur kerja diadaptasi dari [frontend-slides](https://github.com/zarazhangrui/frontend-slides) (MIT). Rincian di `NOTICE.md`.
