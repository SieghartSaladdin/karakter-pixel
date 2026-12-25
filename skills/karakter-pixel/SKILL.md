---
name: karakter-pixel
description: Gaya gambar dan cara membuat karakter pixel 2D banyak sisi untuk game ini. Pakai setiap kali membuat atau mengubah karakter, hero, NPC, musuh manusia, baju, jaket, jubah, celana, sepatu, rambut, wajah, aksesori, atau senjata, juga saat pemain bilang "bikin karakter baru", "ganti baju", "skin baru", "outfit", "samain gayanya", atau memberi gambar acuan karakter, walaupun kata "skill" atau "gaya" tidak disebut. Menjaga ukuran badan, pixel, outline, dan warna tetap sama di semua karakter.
---

# Karakter pixel yang konsisten

Semua karakter memakai **satu badan yang sama**. Yang berganti hanya isi slot: rambut, wajah, atasan, bawahan, sepatu, aksesori, senjata.
Itu yang membuat karakter terlihat satu keluarga walaupun bajunya berbeda jauh. Kalau badannya ikut diubah, baju lama tidak muat lagi
dan animasi combat harus disetel ulang.

Contoh jadi: `assets/hero.png` (hero di game, 8 sisi) dan `assets/acuan.webp` (gambar pemain yang ditiru).

## Desain dulu, baru gambar

1. Tulis desainnya dalam tabel slot, satu baris per slot: bentuk, bahan, warna. Tunjukkan ke pemain sebelum menggambar, karena
   menggambar ulang jauh lebih mahal daripada mengganti satu baris.
2. Desain harus milik pemain: gambar yang ia berikan sebagai karakter buatannya, atau rancangan baru. Gambar karakter anime atau game yang
   sudah ada hanya dipakai untuk mempelajari **gaya** (outline, bayangan, proporsi), jangan disalin wajah, rambut, dan bajunya: game ini
   akan jadi milik pemain, dan karakter orang lain di dalamnya bisa membuatnya bermasalah.
3. Beri tiap karakter **satu ciri siluet** (bentuk rambut, kerah, jubah) dan **satu warna aksen** di atas dasar gelap. Dari belakang, arah yang
   paling sering dilihat pemain, ia harus bisa dikenali dari dua hal itu saja.

## Badan baku

Tinggi 89 pixel dari ujung rambut sampai sol. Ukuran dalam pixel gambar.

| Bagian | Baris dari atas | Ukuran |
|---|---|---|
| Rambut sampai dagu | 0-26 | massa 24 lebar, ujung jabrik sampai 28 |
| Mata | 21-22 | di sepertiga bawah kepala, jarak antar mata 4 |
| Leher terlihat | 26-28 | 6 lebar; hilang kalau kerahnya tinggi |
| Atasan sampai kelim | 28-52 | badan 14-16 lebar dengan outline, bahu ke bahu 26 |
| Lengan | siku di baris 45, kepalan 51-56 | lengan 4, kepalan 4-5 |
| Kaki | 53-89 | celana 8-10 per kaki, renggang di bawah |
| Sepatu | 84-89 | 8-10 lebar dari depan, 11 panjang dari samping |

Baju boleh lebih lebar dari badan (jubah, lengan gembung, celana longgar) paling banyak 4 pixel per sisi. Kain yang lebih lebar
menutup kepalan tangan dan senjata.

## Gaya

- **Outline** gelap 1 pixel di sekeliling. Dibuat otomatis, jangan digambar.
- **3 sampai 5 tingkat warna per bahan**, jaraknya dekat. Bidang besar dan tenang. Tidak ada bintik tunggal, garis tipis goyang, atau gradasi halus.
- **Cahaya dari kiri atas depan.** Sisi yang menjauh dan bagian di bawah kerah, lengan, dan kelim lebih gelap satu tingkat.
- **Lipatan** berupa bidang miring lebar 2-3 pixel, sedikit saja: dari dada ke pinggang, di lutut, di atas sepatu.
- **Bahan gelap harus tetap terbaca**: lengan, badan, dan kaki dipisah garis gelap atau beda satu tingkat, bukan garis terang.
- **Warna redup, agak ungu.** Tidak ada hitam murni atau putih murni. Warna per bahan ada di `references/palet.md`.
- **Wajah kecil dan rendah**: kelopak atas tebal gelap, iris gelap, putih mata di sisi luar, mulut 2 pixel, tanpa hidung. Poni menutup dahi,
  dengan celah kulit di atas tiap mata.
- **Rambut**: satu massa bulat, jabrik tipis 2-3 pixel di tepi, bercak terang lembut di sepertiga atas, garis helai gelap di bawahnya.

Cara tiap jenis baju dan aksesori dibaca di ukuran ini ada di `references/baju.md`. Baca sebelum menggambar baju.

## Cara menggambar

Tiap bagian badan digambar dari 24 arah putar x 8 arah atas-bawah oleh skrip Python. Satu tampilan (`look`) adalah satu folder di
`tools/hand/`, berisi `head.py torso.py arms.py legs.py`. Bagian yang tidak berubah cukup diimpor dari look lain.

1. Salin folder look yang paling mirip, misalnya `tools/hand/hero/` ke `tools/hand/namabaru/`. Untuk ganti baju saja, isi `head.py` cukup
   `from ..hero.head import PARTS, draw`.
2. Kalau ada gambar acuan, ubah jadi peta pixel dulu: `python3 tools/trace.py gambar.webp folder_hasil` menulis huruf per pixel. Meniru dari peta itu jauh
   lebih tepat daripada mengira-ngira dari gambar.
3. Gambar bentuk dengan `solid.py` (tumpukan irisan bulat dengan kulit yang dicat). Pandangan depan dan belakang kepala boleh ditulis tangan
   sebagai baris huruf. Kontrak `PARTS` dan `draw(name, turn, tilt)` tertulis di bagian atas `tools/hand/solid.py`.
4. Warna ambil dari `tools/hand/palette.py`. Bahan baru: tambahkan di sana dari `references/palet.md`. Semua karakter berbagi file ini.
5. `python3 tools/make_sprites.py namabaru` membuat gambarnya. `python3 tools/sheet.py namabaru_torso hasil.png` menampilkan semua sisinya.
6. `tools/film.sh namabaru` memotret karakternya di arena: depan, 8 sisi, lari, tebas, tangkis, dan kamera asli game. Lihat gambarnya sendiri.
7. Pasang:
   - Baju atau armor hero: tambah barangnya di `KINDS`, `scripts/items.gd`, dengan `look` nama folder itu. Tiap slot (badan, kaki, sepatu, tangan)
     bisa dicampur dengan tampilan lain, jadi pinggang dan pergelangan harus pas dengan semua. Ikon tas dibuat `python3 tools/make_ui.py`.
   - Topi, helm, tanduk: satu folder berisi `head.py` dengan `worn(gear)` dari `tools/hand/gear.py`, barangnya di slot `head`. Sayap: `wing.py` dan `bulu.py`.
     Kain yang berkibar tidak digambar, cukup satu baris di `RIBBONS`, `scripts/puppet.gd`.
   - Musuh berbadan orang: tambah di `KINDS`, `scripts/foes.gd`. `px` mengatur besarnya, `kit` senjata dan gerakan yang dipinjam.
   - Musuh yang bukan orang: rangkanya di `scripts/foes/NAMA.gd`, dimainkan `scripts/creature.gd`.
8. `tools/xgodot.sh tools/outfits.gd -- hasil.png SENJATA BADAN/KAKI/SEPATU/TANGAN/KEPALA/PUNGGUNG ...` memotret campuran baju dari 8 sisi. `SENJATA:run` saat lari, `SENJATA:jump:0.3` saat lompat.

Kerjakan berputar: gambar, potret, sebut satu perbedaan terburuk, perbaiki. Rambut dan kerah biasanya butuh putaran paling banyak.
Kalau dikerjakan beberapa agen, bagi per file (kepala, badan, lengan, kaki) dan beri tiap agen salinan game sendiri. Yang menilai jangan
agen yang menggambar.

## Periksa sebelum bilang jadi

- [ ] Berdiri di sebelah hero: tinggi, besar kepala, garis mata, dan kerapatan pixel sama.
- [ ] Dari belakang langsung dikenali.
- [ ] Berputar 24 arah tanpa ada yang meloncat, bolong, atau garis lepas.
- [ ] Lari, tebas, dan tangkis: tidak ada celah di bahu, siku, pinggang, lutut. Kepalan dan senjata tidak tertutup kain.
- [ ] Tidak ada tonjolan di pantat atau pinggang belakang. Pemain pernah menolak hero karena ini.
- [ ] `godot --headless --path . -s tests/test_combat.gd` lulus.
