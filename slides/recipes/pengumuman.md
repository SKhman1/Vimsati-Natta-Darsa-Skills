# Resep deck: pengumuman

Untuk pengumuman acara ke siswa: class meeting, lomba, pentas seni, sosialisasi singkat, pendaftaran. Biasanya 5 sampai 7 slide, dipresentasikan langsung atau disebar sebagai PDF.

| No | Tipe slide | Label | Isi |
|---|---|---|---|
| 1 | Sampul | | Nama acara, satu kalimat ajakan, tanggal atau `[isi: tanggal]`, penyelenggara (OSIS atau sekbid dari preset) |
| 2 | Pernyataan atau ikhtisar | | Pesan utama atau tiga angka kunci (jumlah lomba, jumlah hari, batas daftar). Angka yang tidak ada di bahan user tidak dipakai |
| 3 | Teks dan poin | Lomba atau mata acara | Daftar cabang atau mata acara, satu poin per cabang |
| 4 | Tabel | Jadwal | Waktu, kegiatan, tempat. Sel yang tidak ada di bahan user diisi `[isi: ...]` |
| 5 | Daftar bernomor | Cara daftar | Dua sampai empat langkah. Link, batas waktu dan tempat dari bahan user atau `[isi: ...]` |
| 6 | Penutup | Penutup | Ajakan singkat, kontak sebagai jabatan atau tempat |

Kalau user minta 5 slide: gabungkan slide 2 ke sampul. Kalau ada aturan lomba yang panjang: satu slide detail program per cabang sesudah slide 3.

Footer: `<b>Pengumuman</b> · [Nama acara]`, sama di semua slide.

Jangan tambahkan slide daftar sumber gambar, slide "terima kasih" kedua, atau slide di luar jumlah yang diminta.

## Contoh: prompt tanpa tanggal

Prompt: "Bikin slide pengumuman Class Meeting: futsal, tarik tambang, karaoke. Gaya santai, 5 sampai 6 slide, ada jadwal dan cara daftar."

Prompt ini tidak memberi tanggal, jam, tempat, batas daftar, link, atau aturan lomba. Maka:

- Jadwal: `[isi: tanggal dan jam]`, `[isi: tempat]` di setiap baris.
- Cara daftar: `[isi: link formulir]`, `[isi: batas pendaftaran]`.
- Aturan lomba (jumlah pemain, durasi lagu): `[isi: jumlah pemain]`, bukan angka tebakan.
- Penutup: `[Nama]`, `[Jabatan]`, `[Kelas]`, tanpa nomor HP.
- Saat menyerahkan, sebutkan semua penanda itu ke user.
