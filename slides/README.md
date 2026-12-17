# osis-slides

![Pratinjau tipe slide](assets/preview.png)

Skill AI untuk membuat slide presentasi OSIS SMK Diponegoro 1 Jakarta dengan gaya yang seragam: LPJ, proposal kegiatan, paparan program kerja, dan rapat. Hasilnya satu file HTML 16:9 yang bisa dipresentasikan di browser dan diekspor ke PDF.

## Cara pakai

Pasang folder ini sebagai skill di asisten AI (misal salin ke `~/.claude/skills/osis-slides/` untuk Claude Code, atau unggah sebagai skill di Claude). Lalu minta seperti biasa:

- "Buatkan slide LPJ Triwulan I Sekbid 4 dari dokumen ini."
- "Bikin presentasi proposal class meeting, dipresentasikan ke pembina."
- "Rapikan PPT ini ke gaya OSIS."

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
│   └── presentasi-program.md
├── format/
│   ├── README.md            kanvas, skala huruf, komponen, larangan, irama
│   └── 01-sampul.md ... 13-anggaran.md   satu file per tipe slide
├── qa/
│   └── checklist.md         daftar periksa sebelum diserahkan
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
