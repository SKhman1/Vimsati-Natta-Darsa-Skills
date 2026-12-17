# Aturan ringkas untuk AI cepat (Gemini, Doubao/Dola, dan sejenisnya)

File ini tidak menggantikan `SKILL.md`. Isinya aturan yang paling sering dilanggar, ditulis tegas. Kalau ada yang bertentangan, ikuti yang lebih ketat.

## Cek kemampuan dulu

Langkah 0 di `SKILL.md` berlaku penuh. Kalau di percakapan ini kamu tidak punya tool call atau mode agentic (tidak bisa membuat file atau menjalankan kode), berhenti dan jangan membuat slide. Bilang ke user dengan ramah bahwa skill ini perlu AI yang punya mode agentic atau tool call, dan sarankan pindah ke ChatGPT, Claude, Kimi, atau Qwen. Jangan menilai dari nama model, cek kemampuannya.

## Wajib

1. Jawab dengan **satu file HTML**. Isinya salinan utuh `assets/template.html`, lalu teksnya diganti. Jangan memakai fitur slide bawaanmu (Canvas, Slides, presentasi otomatis).
2. Salin **seluruh** `<style>` dan `<script>` template tanpa diubah satu baris pun. Yang boleh dihapus hanya `<section>` slide yang tidak dipakai.
3. Huruf: Plus Jakarta Sans. Warna: putih, oranye `#e0701a`, teks gelap `#15171c`. Tidak ada warna lain.
4. Sampul: nama OSIS dan sekolah di kiri atas, panel oranye di kanan. Penutup: panel oranye di kiri.
5. Setiap slide isi: label oranye kecil, judul, footer `<b>Jenis deck</b> · Nama acara` dan `n / total`.
6. Data yang tidak diberikan user ditulis `[isi: ...]`. Contoh: `[isi: tanggal]`, `[isi: link formulir]`, `[isi: tempat]`, `[Nama]`.
7. Jumlah slide persis seperti yang diminta.

## Dilarang

- Tailwind, Bootstrap, Font Awesome, ikon font, `<script src>`, CSS dari luar.
- Foto atau gambar dari internet. Slot foto dibiarkan kosong.
- Font lain (Poppins, Inter, Montserrat), latar gelap atau navy, warna hijau atau biru.
- Sudut membulat, bayangan, gradasi, emoji, huruf kapital semua, angka 01 02 03.
- Mengarang tanggal, jam, tempat, link (termasuk "s.id/..."), biaya, nama orang, atau nomor HP.
- Teks kerja yang ikut tampil: "stub", "contoh", "placeholder", "lorem", "data dummy".
- Slide tambahan seperti "Image Sources" atau "Sumber gambar".
- Meminta NIS, nomor induk, atau nomor HP siswa di slide cara daftar.

## Cek terakhir sebelum menjawab

Jawab ya atau tidak untuk setiap baris. Kalau ada satu "tidak", perbaiki dulu.

- Apakah file dimulai dari salinan template dan `<style>`-nya utuh?
- Apakah satu-satunya link luar adalah Google Fonts Plus Jakarta Sans?
- Apakah sampul dan penutup punya panel oranye?
- Apakah semua tanggal, tempat, link dan nama berasal dari user atau berbentuk `[isi: ...]`?
- Apakah jumlah slide sesuai permintaan?

## Cara menempel skill ini

Ini hanya untuk AI yang punya mode agentic atau tool call tetapi tidak bisa membaca folder skill. Tempel tiga hal ini ke chat (bukan mode Canvas atau Slides), berurutan:

1. Isi file ini.
2. Isi `SKILL.md` dan resep yang cocok (misal `recipes/pengumuman.md`).
3. Isi lengkap `assets/template.html`.

Lalu tulis permintaanmu, misalnya: "Pakai aturan dan template di atas. Bikin slide pengumuman Class Meeting, 6 slide."
