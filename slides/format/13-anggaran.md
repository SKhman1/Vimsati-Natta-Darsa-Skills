# Rencana anggaran

**Class:** `.ag` dengan `table.tbl.compact`

## Kapan dipakai

Proposal kegiatan: ringkasan rencana biaya yang diajukan.

## Isi

- Tabel tiga kolom: pos, keterangan, jumlah (rata kanan, `.r`).
- Baris total (`tr.tot`) dengan garis tebal di atas.
- Opsional: kotak catatan sumber dana di bawah.

## Batas

- Maksimal enam pos per slide. Rincian lengkap masuk dokumen proposal, bukan slide.
- Format uang: Rp1.500.000 (titik sebagai pemisah ribuan, tanpa spasi setelah Rp).

## Catatan

Hanya rencana biaya kegiatan yang diajukan. Jangan mencantumkan saldo atau mutasi kas OSIS.

Kerangka HTML: cari `class="slide ag` di `assets/template.html` (anggaran dan susunan acara ada di blok contoh tambahan di akhir file, di dalam komentar).
