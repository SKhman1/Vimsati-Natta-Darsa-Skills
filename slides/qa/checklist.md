# Daftar periksa sebelum diserahkan

Periksa dengan **melihat setiap slide** di browser (atau render ke gambar), bukan hanya membaca kode. Semua P0 wajib lolos.

## P0: tidak boleh ada

- [ ] Angka, tanggal, nama program, status atau nama orang yang berbeda dari bahan user, atau yang dikarang.
- [ ] Data pribadi: nomor HP, alamat, NIS/NISN, nilai, data kesehatan, masalah pribadi, saldo atau rincian kas OSIS.
- [ ] Teks yang keluar dari area isi, terpotong, menumpuk dengan elemen lain, atau menabrak footer.
- [ ] Huruf jatuh ke font cadangan (Arial). Cek bahwa Plus Jakarta Sans, atau huruf preset kabinet, termuat.
- [ ] Teks lebih kecil dari 20 px pada kanvas 1920×1080.
- [ ] Penanda bahasa kerja seperti "contoh", "template", "Opsi A", nama file atau nama class yang tampil di slide.
- [ ] Emoji, gradasi, bayangan, gambar latar, warna di luar token preset.
- [ ] Tanda pisah panjang (— atau –) di mana pun.
- [ ] Nomor halaman di footer salah atau tidak urut.
- [ ] Tanggal, jam, tempat, link, biaya, nama orang, nomor kontak, nama sekbid atau aturan lomba yang tidak ada di bahan user, padahal seharusnya `[isi: ...]`.
- [ ] Sampul tanpa panel oranye di kanan, atau penutup tanpa panel oranye di kiri.
- [ ] Ada `<script src>`, `<link>` selain Google Fonts huruf preset, ikon font, atau `<img>` yang mengambil gambar dari internet (`http`).
- [ ] Blok `<style>` template diringkas atau ditulis ulang, atau ada class baru di luar template.
- [ ] Teks kerja yang tampil: "stub", "dummy", "lorem", "placeholder", "contoh".
- [ ] Slide di luar jumlah yang diminta user, termasuk slide sumber gambar.
- [ ] Slide yang meminta NIS, nomor induk atau nomor HP siswa.

## P1: perbaiki sebelum diserahkan

- [ ] Setiap slide isi punya label, judul, dan footer yang sama gayanya.
- [ ] Lebih dari tiga slide padat berturut-turut.
- [ ] Foto memotong kepala orang (harus terpotong dari bawah saja) atau tampil gepeng.
- [ ] Judul lebih dari dua baris.
- [ ] Istilah tidak konsisten (misal "proker" di satu slide, "program kerja" di slide lain). Pilih satu, utamakan bentuk lengkap.
- [ ] Penanda `[isi: ...]` yang tersisa belum disebutkan ke user.

## P2: rapikan bila sempat

- [ ] Area kosong besar di bawah slide (lebih dari sepertiga area isi). Besarkan isi atau gabungkan.
- [ ] Baris terakhir paragraf hanya satu kata.
- [ ] Program berurutan sudah selang-seling foto kiri dan kanan.

## Cara memeriksa

1. Buka HTML di Chrome, tekan panah kanan sampai slide terakhir.
2. Ubah ukuran jendela ke kecil dan besar. Kanvas harus mengecil utuh tanpa isi bergeser.
3. Tekan Ctrl+P: pratinjau cetak harus satu slide per halaman.
4. Bila bisa menjalankan perintah, cari tanda pisah panjang: `grep -nP '[\x{2013}\x{2014}]' deck.html` harus kosong.
5. Bila bisa menjalankan perintah, cek sumber luar: `grep -nE '<script src|<link[^>]+stylesheet|<img[^>]+src="http' deck.html` hanya boleh menampilkan baris Google Fonts.
6. Bila bisa menjalankan perintah, cek teks kerja: `grep -niE 'stub|dummy|lorem|placeholder' deck.html` harus kosong.

Kalau satu slide kelebihan isi, perbaiki dengan urutan ini: rapatkan jarak (sedikit kelebihan), ringkas kalimat (sedang), pecah jadi dua slide (banyak). Jangan mengecilkan huruf di bawah ukuran pada `format/README.md`.
