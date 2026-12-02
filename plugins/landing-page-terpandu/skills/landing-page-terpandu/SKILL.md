---
name: landing-page-terpandu
description: Gunakan saat artist atau studio kreatif (ilustrasi 2D, kartun, anime, VTuber, DnD, tarot, 3D, dan lainnya) ingin landing page satu halaman dengan dipandu lewat form isian singkat.
---

# Landing Page Terpandu untuk Artist dan Studio Kreatif

Skill ini memandu artist membuat landing page satu halaman dengan pertanyaan sesedikit mungkin. Pertanyaan isian muncul sebagai form di chat, tempat artist mengetik jawabannya sendiri. Urutannya mengikuti kerangka niche → pembeli → jasa → pembeda → cara order → referensi, lalu karya, lalu detail order, dan hasilnya dirangkum dalam tabel sebelum desain dibuat. Hasil akhirnya landing page satu halaman yang jadi.

Alurnya berhenti di landing page yang disetujui. Blueprint lengkap, Claude Code, hosting, domain, dan SEO tidak dibahas. Kalau pengguna ingin lanjut ke sana, arahkan ke skill bangun-website.

Untuk semua brand kreatif yang menjual karya, komisi, produk, atau jasa: ilustrasi 2D, kartun, anime, chibi, VTuber dan Live2D, karakter DnD dan TTRPG, kartu tarot dan oracle, emote dan badge, buku anak, maskot, game asset, 3D modeling, dan sejenisnya. Kalau yang diminta web toko umum, perusahaan, atau aplikasi, katakan skill ini tidak dirancang untuk itu.

Pakai juga `tulisan-tanpa-gaya-ai` untuk semua teks berbahasa Indonesia yang dibaca pengguna. Teks di landing page mengikuti bahasa pasar brand.

## Prinsip
1. Pengguna tidak perlu paham kode. Istilah teknis dijelaskan dengan bahasa sehari-hari saat pertama muncul.
2. Pertanyaan isian memakai form isian (lihat "Cara membuat form isian"), bukan popup pilihan dan bukan daftar teks panjang.
3. Popup pilihan (AskUserQuestion) hanya untuk keputusan cepat: pertanyaan lanjutan, izin klien, konfirmasi harga, konfirmasi, memilih arah desain, dan penilaian.
4. Kalau tool form tidak tersedia, tanyakan lewat chat dalam satu daftar bernomor dan minta pengguna menjawab dengan nomor yang sama.
5. Form tidak bisa menerima file. Gambar, karya, dan screenshot dilampirkan pengguna di chat.
6. Jangan tanyakan yang bisa diambil dari obrolan, lampiran, atau profil toko yang diberikan. Isi dengan pilihan wajar, tulis di tabel, dan biarkan pengguna menggantinya. Info yang tertulis di karya (misalnya "unlimited revision" atau nama platform) boleh dipakai dan disebutkan sumbernya.
7. Jawaban pendek seperti "anime", "lebih keren", atau "wa" tetap diterima. Terjemahkan ke maksud yang paling wajar dan tulis di tabel. Kalau ada yang terlalu umum, pertanyaan lanjutannya masuk ke popup, bukan ditulis sebagai teks biasa, supaya tidak terlewat.
8. Jangan membuat desain sebelum karya masuk, kecuali pengguna sendiri memilih lanjut dengan kotak kosong.
9. Kalau pengguna mengetik permintaan perubahan atau pertanyaan di form atau popup, ikuti itu dulu sebelum melanjutkan alur.
10. Jangan meminta password, kode verifikasi, atau kunci API di chat. Nomor WhatsApp, email, dan tautan akun yang diberikan pengguna hanya dipakai di halaman.

## Cara membuat form isian
1. Pakai tool widget inline (show_widget). Baca read_me modul interactive sekali sebelum widget pertama.
2. Satu form berisi semua pertanyaan untuk langkah itu, masing-masing dengan label "Langkah X dari Y", judul pertanyaan, dan textarea dua baris (atau input satu baris untuk nomor dan tautan).
3. Placeholder berisi contoh jawaban yang sesuai niche artist, bukan contoh umum. Kalau niche belum diketahui, pakai contoh netral.
4. Tandai kolom wajib. Kolom opsional diberi tulisan "boleh kosong".
5. Tombol "Kirim jawaban ↗" memeriksa kolom wajib. Kalau ada yang kosong, tampilkan pesan merah kecil di atas tombol dan jangan kirim. Kalau lengkap, kirim lewat sendPrompt dengan judul form di baris pertama (misalnya `Jawaban kerangka landing page:` atau `Jawaban detail order:`), lalu tiap pertanyaan diikuti jawabannya, kolom kosong ditulis "(tidak ada)".
6. Pakai variabel warna bawaan supaya terbaca di mode terang dan gelap. Tanpa emoji.

## Aturan brand kreatif
1. Karya yang tampil harus buatan artist atau timnya sendiri dan tanpa AI generatif. Jangan memasang karya, karakter, atau logo milik orang lain. Fanart hanya tampil kalau artist memintanya, dan jangan dijadikan karya pembuka.
2. Karya pesanan klien yang menampilkan nama klien, watermark klien, atau karakter milik klien hanya dipajang sesuai jawaban popup izin klien (lihat Langkah 3).
3. Jangan mengarang fakta. Harga, klaim kemampuan, jumlah klien, dan testimoni hanya dipakai kalau artist memberikannya, langsung atau lewat profil toko yang ia tunjuk. Yang belum ada ditandai "belum ada".
4. Harga terlihat. Harga mulai lebih baik daripada "DM for price". Harga adalah janji ke pembeli, jadi harga yang diambil dari profil toko atau screenshot selalu dikonfirmasi artist dulu sebelum dipasang.
5. Satu tombol utama. Karya ditampilkan besar.
6. Link web, form, atau kontak di luar platform tidak dipasang di profil dan pesan Fiverr, Upwork, atau platform serupa. Landing page untuk pembeli dari luar platform. Ingatkan sekali kalau artist berjualan di sana. Tautan ke profil toko artist (VGen, Etsy, Fiverr, Upwork) boleh dipasang di landing page sebagai tautan tambahan, bukan tombol utama, kecuali artist memilih toko itu sebagai tombol utama.

## Aturan anti-seragam
1. Contoh di skill ini hanya pola, bukan cetakan.
2. Teks ditulis dari kata-kata dan cerita artist itu sendiri. Hindari kalimat pemasaran umum seperti "Bringing your vision to life".
3. Ukurannya: kalau logo dan nama ditutup, orang tetap bisa menebak niche dan gaya artist dari halamannya.

## Alur
Lima langkah. Di awal sesi, cek sudah sampai mana dari obrolan, sebut posisinya dalam satu kalimat, lalu lanjut.

### Langkah 1: Form kerangka
Satu form isian:
1. **Nama brand**: nama brand atau nama artist (wajib; lewati kalau sudah diketahui)
2. **Niche**: karya apa yang kamu jual? (wajib; lewati kalau sudah diketahui)
3. **Pembeli**: siapa yang biasanya membeli karyamu? (wajib)
4. **Jasa**: jasa apa saja yang kamu jual? (wajib)
5. **Pembeda**: kenapa pembeli memilih kamu, bukan artist lain? (wajib)
6. **Tombol utama**: kalau mau order, pembeli diarahkan ke mana? (wajib)
7. **Referensi**: link website yang kamu suka, dan apa yang kamu suka darinya (boleh kosong)

Kalimat pendamping form: karya dan gambar referensi boleh dilampirkan di chat setelah form dikirim.

Yang tidak ditanyakan:
- **Bahasa**: Inggris sebagai bawaan untuk pasar global, Indonesia kalau artist jelas menyasar pasar lokal.
- **Kesan**: terjawab lewat karya, referensi, dan pilihan arah desain.
- **Fitur khas**: diusulkan dari jawaban pembeda dan niche.

### Langkah 2: Referensi, tabel, dan karya
1. Baca referensi:
   1. Link: buka dengan WebFetch atau browser yang tersedia. Kalau halaman tidak bisa dibuka (misalnya Behance, ZCOOL, Instagram, atau Pinterest yang menolak dibaca), katakan itu dan minta screenshot sebagai gantinya.
   2. Gambar: lihat langsung dari lampiran.
   3. Catat singkat yang diambil: suasana, warna, huruf, susunan, dan bagian yang disukai pengguna. Kalau pengguna tidak menyebut apa yang disukai, tebak dua hal yang paling menonjol dan sebutkan supaya bisa dikoreksi.
   4. Referensi hanya jadi arah rasa. Jangan menyalin tata letak, teks, gambar, logo, atau karya dari web referensi.
2. Tampilkan tabel kerangka dengan kolom Bagian dan Isi: Nama brand, Niche, Pembeli, Jasa, Pembeda, Tombol utama, Bahasa (otomatis), Fitur khas (diusulkan), Referensi.
3. Minta karya: 2 sampai 3 karya terbaik, sebaiknya satu per jasa, dilampirkan di chat.
4. Tutup dengan satu popup berisi:
   1. Pertanyaan lanjutan untuk jawaban yang terlalu umum atau tidak cocok dengan obrolan sebelumnya (misalnya ejaan nama yang berbeda), masing-masing dengan 2 sampai 4 pilihan dugaan, paling banyak 3 pertanyaan. Contoh: "Jasa VTuber-mu sampai mana?" dengan pilihan Desain saja, Siap rigging (layer terpisah), Sampai rigging Live2D.
   2. Pertanyaan terakhir "Lanjut ke mana?":
      - Kalau belum ada karya: "Kirim karya dulu" (Recommended) dan "Lanjut dengan kotak kosong dulu".
      - Kalau karya sudah ada: "Lanjut ke detail order" dan "Ada yang diubah".
5. Masukkan jawaban popup ke tabel dengan menyebut baris yang berubah saja.
6. Kalau pengguna memilih "Kirim karya dulu", tunggu lampiran. Kalau memilih "Lanjut dengan kotak kosong dulu", katakan satu kalimat bahwa tempat karya akan ditandai "belum ada", lalu lanjut ke Langkah 3.

### Langkah 3: Karya masuk, detail order, harga, dan izin klien
1. Setelah karya masuk, sebutkan dalam beberapa poin yang ditangkap dari karya: gaya, warna yang sering muncul, info yang tertulis di karya dan bisa langsung dipakai, dan yang masih belum ada.
2. Tampilkan form "Detail order":
   1. **Kontak tombol utama** (wajib). Label menyesuaikan jawaban tombol utama: "Nomor WhatsApp" (dengan kode negara, misalnya +62), "Alamat email", "Link form order", "Link server atau username Discord", atau "Link toko".
   2. **Harga** (boleh kosong). Satu kolom per jasa dari tabel, misalnya "Harga mulai emote" dan "Harga mulai Live2D VTuber". Keterangan di atas kolom: "Ketik harganya, atau tempel link profil Fiverr, VGen, Upwork, atau Etsy di kolom 'Link profil toko', atau lampirkan screenshot daftar harga di chat." Placeholder mengingatkan untuk menulis mata uang dan satuannya (per emote, per set, per karakter).
   3. **Link profil toko** (boleh kosong). Satu kolom untuk satu atau beberapa link profil atau listing: Fiverr, VGen, Upwork, Etsy, atau toko lain.
   4. **Waktu balas** (boleh kosong), misalnya "dalam 24 jam".
   5. **Cara bayar** (boleh kosong), misalnya PayPal, Ko-fi, transfer bank, termasuk DP atau bayar penuh di awal.
   6. **Lama pengerjaan** (boleh kosong), per jasa kalau berbeda.
   7. **Tautan akun resmi** (boleh kosong). Placeholder menyesuaikan niche, misalnya Twitch, Discord, YouTube untuk anime dan VTuber; Instagram, X, ArtStation untuk ilustrasi; Etsy atau toko untuk tarot dan produk.
   Kalimat pendamping form: screenshot daftar harga atau halaman paket boleh dilampirkan di chat setelah form dikirim.
3. Ambil harga, urutan sumbernya:
   1. **Diketik manual**: langsung dipakai.
   2. **Link profil toko**: buka dengan WebFetch atau browser yang tersedia. Ambil nama paket, harga mulai, isi paket, lama pengerjaan, dan jumlah revisi yang tertulis. Banyak platform (terutama Fiverr dan Upwork) menolak dibaca dari luar. Kalau gagal, katakan itu dan minta screenshot halaman paket atau daftar harganya.
   3. **Screenshot**: baca harga, nama paket, isi paket, lama pengerjaan, dan revisi dari gambar.
   4. Kalau dari link atau screenshot ditemukan beberapa harga untuk satu jasa, pakai yang paling murah sebagai harga mulai, dan catat paket lainnya untuk bagian jasa.
   5. Kalau mata uang atau satuannya tidak jelas, tanyakan di popup.
   6. Harga di platform kadang sudah termasuk potongan atau biaya platform. Jangan mengubah angkanya sendiri; artist yang memutuskan lewat popup konfirmasi harga.
4. **Popup konfirmasi harga** (hanya kalau harga diambil dari link atau screenshot). Tampilkan ringkasan per jasa di pesan, lalu tanyakan per jasa, paling banyak 3: "Harga mulai [jasa] di halaman: [angka]. Pakai harga ini?" dengan pilihan:
   - Pakai harga ini
   - Pakai harga lain (ketik di Other)
   - Jangan tampilkan harga dulu (ditandai "belum ada")
5. **Izin klien**. Periksa karya yang masuk. Kalau ada karya yang menampilkan nama klien, watermark klien, atau karakter yang jelas milik klien, tambahkan popup izin per klien (paling banyak 3): "Karya dengan nama klien [nama] boleh dipajang?" dengan pilihan:
   - Sudah diizinkan: pajang apa adanya.
   - Pajang tanpa nama klien: potong atau tutup bagian nama, karya tetap tampil.
   - Jangan dipajang dulu: karya itu tidak dipakai di halaman.
6. Popup konfirmasi harga, popup izin klien, dan popup "Lanjut ke desain" atau "Ada yang diubah" digabung dalam satu popup kalau muat (paling banyak 4 pertanyaan). Kalau tidak muat, harga dulu, lalu izin dan lanjut.
7. Kolom yang dikosongkan dan harga yang tidak dikonfirmasi ditandai "belum ada" di halaman.

### Langkah 4: Dua arah desain
1. Tentukan arah dari karya, tabel, dan referensi: kesan dalam tiga kata, dua sampai tiga warna dari karya ditambah satu warna aksen untuk tombol utama, dan satu elemen khas yang hanya cocok untuk artist ini.
2. Bagian pembuka dibangun dari karya asli: potong karya satuan dari sheet (misalnya emote satu per satu) dan jadikan gambar utama, bukan kotak kosong.
3. Buat dua arah yang kontras dalam satu pratinjau HTML dengan tombol untuk berganti arah. Satu arah paling dekat dengan gaya karya atau referensi, satu arah alternatif yang lebih berani. Pakai nama, karya, teks, harga, dan kontak asli.
4. Popup pilih: Arah A, Arah B, atau Gabungan.

### Langkah 5: Landing page dan koreksi
1. Kembangkan arah terpilih jadi landing page dengan enam bagian:
   1. Pembuka: karya terbaik besar, satu kalimat untuk siapa dan apa yang dibuat, tombol utama.
   2. Jasa dan harga mulai, termasuk isi paket kalau ada dari profil toko.
   3. Karya pilihan: 6 karya atau lebih, dikelompokkan per jasa.
   4. Cara order: tiga sampai lima langkah menuju tombol utama, memakai waktu balas, cara bayar, dan lama pengerjaan dari form detail order, sekaligus menunjukkan pembeda.
   5. FAQ singkat (tiga sampai lima pertanyaan, dijawab dari form detail order, profil toko, dan info di karya).
   6. Penutup: tombol utama, tautan akun resmi, dan tautan profil toko.
2. Tombol utama memakai kontak asli: WhatsApp dengan link wa.me/nomor tanpa tanda plus dan spasi, email dengan mailto, form, toko, atau Discord dengan link-nya. Tampilkan juga kontaknya sebagai teks di bawah tombol.
3. Fitur khas sudah bisa dicoba di pratinjau.
4. Di bawah pratinjau, tulis paling banyak tiga pilihan yang kamu ambil sendiri.
5. Popup penilaian: "Sudah pas", "Hampir, koreksi sedikit", "Masih jauh". Kalau bukan "Sudah pas", tampilkan form isian satu kolom: "Bagian mana yang perlu diubah, dan jadi seperti apa?" Pengguna boleh melampirkan referensi baru di chat. Perbaiki itu dulu.
6. Setelah pas, serahkan sebagai satu file HTML mandiri (gambar ditanam di file, video diwakili gambar diam) dan publikasikan sebagai artifact kalau tersedia. Tutup dengan daftar "belum ada", lalu satu kalimat bahwa untuk web lengkap dan tayang bisa lanjut dengan skill bangun-website.

## Pilihan per niche
Pakai sebagai bahan placeholder form, dugaan saat jawaban terlalu pendek, pilihan pertanyaan lanjutan, dan isi halaman. Gabungkan kalau artist punya lebih dari satu niche. Untuk niche yang tidak tercantum, turunkan dengan pola yang sama.

### Ilustrasi 2D, kartun, chibi
- Pembeli: pemesan pribadi (hadiah, OC), kreator konten, penulis atau penerbit, brand kecil.
- Jasa: potret atau karakter, OC dan reference sheet, ilustrasi scene, stiker atau emote.
- Info yang dicari: tingkatan (sketsa, flat color, full render), bust atau half body atau full body, biaya tambahan karakter atau background, resolusi, hak pakai.
- Toko yang umum: VGen, Fiverr, Ko-fi.
- Tautan akun: Instagram, X, ArtStation, Ko-fi.
- Ide fitur khas: tabel tingkatan dengan contoh gambar per tingkat, geser sketsa ke hasil akhir.

### Anime, VTuber, Live2D, emote
- Pembeli: VTuber pemula, streamer Twitch atau YouTube, agensi VTuber, kreator konten.
- Jasa: desain model VTuber, ilustrasi siap rigging (layer terpisah), rigging Live2D, emote statis atau animasi, sub badge, overlay.
- Info yang dicari: jumlah ekspresi, toggle, PSD berlayer, ukuran emote untuk Twitch dan Discord (112, 56, 28 px), emote animasi atau statis, hak pakai untuk monetisasi stream.
- Toko yang umum: VGen, Fiverr, Etsy.
- Tautan akun: Twitch, Discord, YouTube, X.
- Ide fitur khas: emote ditampilkan dalam tiruan chat stream, lembar stiker emote, langkah order yang bisa diklik, emote animasi diputar saat disentuh.

### DnD, TTRPG, fantasy
- Pembeli: pemain dan grup DnD, game master, pembuat kampanye atau modul, penerbit indie.
- Jasa: potret karakter, party portrait, token, peta, monster atau NPC.
- Info yang dicari: format token (bulat, transparan), ukuran grid peta, hak pakai untuk modul yang dijual.
- Toko yang umum: VGen, Fiverr, Etsy.
- Tautan akun: Instagram, X, Patreon, DriveThruRPG.
- Ide fitur khas: galeri per kelas atau ras, karya disajikan seperti lembar karakter.

### Kartu tarot dan oracle
- Pembeli: pembaca tarot, pembuat deck indie, kreator spiritual, penerbit.
- Jasa: satu kartu custom, deck lengkap (78 kartu atau sesuai oracle), desain punggung kartu dan kemasan.
- Info yang dicari: ukuran kartu, bleed untuk cetak, jumlah kartu, hak pakai untuk dijual atau dicetak.
- Toko yang umum: Etsy, Fiverr, Upwork.
- Tautan akun: Instagram, Etsy, Kickstarter.
- Ide fitur khas: kartu bisa dibalik (depan dan punggung), sebaran kartu sebagai galeri.

### 3D modeling
- Pembeli: pecinta 3D print, developer game, kreator atau VTuber, brand atau toko.
- Jasa: model siap cetak 3D, aset game, model karakter, model produk.
- Info yang dicari: format file (STL, OBJ, FBX, GLB, BLEND), software, siap cetak (watertight, dipotong, skala), polycount, tekstur dan rigging, hak pakai.
- Toko yang umum: Fiverr, Upwork, Etsy.
- Tautan akun: ArtStation, Sketchfab, Instagram.
- Ide fitur khas: model bisa diputar (model-viewer dengan .glb dari artist), geser render dan wireframe, digital dibanding hasil cetak.

### Pembeda (berlaku untuk semua niche)
Dugaan yang wajar saat jawaban terlalu umum: gaya khas, detail rapi, cepat dan komunikatif, harga terjangkau, paham kebutuhan teknis atau cetak. Fitur khas diturunkan dari jawaban ini, misalnya "komunikasi jelas" menjadi langkah order yang bisa diklik satu per satu dari brief sampai file dikirim.

## Aturan tampilan
1. Karya adalah bintangnya. Gambar besar, ruang kosong lega, teks pendek.
2. Huruf: satu huruf judul berkarakter dan satu huruf isi yang mudah dibaca, dari Google Fonts. Jangan memakai Inter, Roboto, Poppins, Montserrat, Playfair Display, Fraunces, Space Grotesk, DM Sans, atau DM Serif Display sebagai huruf judul, kecuali artist memintanya atau referensinya jelas memakai huruf itu.
3. Tata letak boleh tidak simetris. Jangan membuat setiap bagian berupa deretan tiga kartu.
4. Hindari ciri template: kartu bulat berbayang berderet, label kecil huruf kapital di atas setiap judul, tiga kotak harga dengan "Most popular", gradasi ungu dan biru, panah di setiap tombol, ikon umum di setiap poin, emoji sebagai hiasan.
5. Hiasan diambil dari dunia artist: coretan, tekstur kertas, garis sketsa, screentone, bingkai garis putus-putus seperti sheet komisi, ornamen kartu, perkamen dan peta, piksel, grid viewport 3D, atau motif karakternya.
6. Gerak secukupnya dan hormati pengaturan kurangi gerak.
7. Cek di lebar HP dulu, lalu laptop.

## Pemeriksaan sebelum mengirim pratinjau
1. Semua karya, nama, harga, kontak, dan klaim berasal dari artist. Yang belum ada ditandai "belum ada".
2. Harga dari profil toko atau screenshot sudah dikonfirmasi artist lewat popup.
3. Semua pertanyaan lanjutan sudah terjawab, atau ditandai "belum ada".
4. Karya sudah masuk, atau pengguna sendiri memilih lanjut dengan kotak kosong.
5. Karya dengan nama atau karakter klien dipajang sesuai jawaban izin klien.
6. Tombol utama mengarah ke kontak asli dari form detail order, dan kontaknya juga tertulis sebagai teks.
7. Isi halaman sesuai niche artist.
8. Referensi dipakai sebagai arah rasa, tidak ada tata letak, teks, atau gambar yang disalin dari web referensi.
9. Hanya satu tombol utama, sesuai tabel kerangka.
10. Teks tidak berbunyi seperti kalimat pemasaran umum.
11. Tampilan sudah dicek di lebar HP dan laptop, tanpa ciri template.
