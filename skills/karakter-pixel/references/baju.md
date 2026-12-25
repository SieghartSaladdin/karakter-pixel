# Cara baju dibaca di ukuran 89 pixel

Lebar dalam pixel gambar. Kalau suatu detail lebih kecil dari ini, buang: ia hanya jadi bintik.

## Atasan
- **Kaus**: leher bulat, bayangan V di bawahnya, lengan pendek melebar ke kelim 7-8, kelim gelap 1.
- **Kerah tinggi**: tabung 3-5 baris, sedikit lebih lebar dari leher, menutup dagu sampai bawah mulut. Bayangan gelap di bawah tepinya.
- **Resleting**: satu garis 1 lebar yang satu tingkat lebih terang dari kainnya, dari kerah ke kelim.
- **Jaket terbuka**: dua bidang luar dengan garis lapisan dalam yang terang, 2-3 lebar, di tepi bukaan. Tudung terbaca sebagai dua segitiga di kiri
  kanan leher, dan sebagai gumpalan datar di punggung.
- **Lengan panjang**: melebar sedikit ke pergelangan, 2 lipatan, manset gelap. Kepalan tetap terlihat.
- **Jubah panjang**: kelim di antara lutut dan mata kaki, terbelah di depan dan belakang. Bagian di bawah pinggang adalah part kain terpisah
  (`tail_front`, `tail_back`) supaya kaki bisa melangkah. Belakangnya harus jatuh lurus, jangan menggembung.

## Pinggang dan aksesori
- **Sabuk**: 2-3 baris, gesper kotak 3x3 dengan titik gelap di tengah.
- **Tali dada**: 2 lebar, miring dari bahu ke pinggul, dengan garis gelap di sisi bawahnya.
- **Kain pinggang**: 3-5 lebar, menggantung di samping paha, jangan di depan kepalan.
- **Gelang dan pelindung lengan**: 4-5 baris, satu garis lebih terang di tengah.
- **Sarung tangan tanpa jari**: gelap sampai buku jari, 2 baris kulit di ujung.

## Bawahan dan sepatu
- **Celana longgar**: 8-10 lebar, lipatan di lutut, 2-3 tumpukan lipatan di atas sepatu.
- **Celana ketat**: 6-7 lebar, hampir tanpa lipatan.
- **Celana gembung**: paling lebar di bawah lutut lalu mengerut tajam, betis 5-6.
- **Kargo**: kantong 3x4 di sisi luar paha, beda satu tingkat, tanpa garis terang.
- **Sepatu kets**: bagian atas abu, sol terang 2 baris yang rata di tanah, celah gelap di antaranya.
- **Bot**: tinggi 8-12 baris, satu atau dua tali melintang, sol gelap.
- **Sandal**: jari terlihat sebagai 2-3 bidang kulit, sol gelap.

## Senjata
- **Katana**: 3 tebal, garis terang di tepi bawah yang makin terang ke ujung, gagang gelap 5-6, pelindung kotak kecil.
- Digambar oleh `shaders/sword.gdshader`, bukan oleh skrip bagian badan.

## Kepala
- **Helm tertutup dan tudung seukuran kepala, bukan kepala ditambah helm**: sekitar 24 lebar dan 26 sampai 29 tinggi, sama dengan kepala dan rambutnya.
  Rambutnya hilang di dalam. Pemain pernah menolak helm 35 tinggi. `fitted()` di `tools/hand/gear.py` mengecilkannya.
- **Celah mata helm**: 3-4 baris gelap, mata satu baris terang di dalamnya. Lebih tipis dari itu terbaca seperti hidung.
- **Rambut jabrik**: ujung tipis 2-3 keluar dari massa, jarak tidak rata.
- **Rambut lurus**: tepi hampir rata, 3-4 helai lebar di poni, garis gelap di antaranya.
- **Rambut putih**: helai lebih banyak dan lebih kontras daripada rambut hitam, bayangan ungu muda.
- **Masker atau kerah menutup mulut**: tepi atasnya tepat di bawah mata.
