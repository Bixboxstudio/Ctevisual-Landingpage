# Landing Page Terpandu

Skill Claude untuk artist dan studio kreatif yang ingin punya landing page satu halaman tanpa harus paham kode. Claude memandu lewat form isian singkat, lalu membuat halaman dari karya, harga, dan kontak asli milik artist.

Cocok untuk: ilustrasi 2D, kartun, chibi, anime, VTuber dan Live2D, emote dan badge, DnD dan TTRPG, kartu tarot dan oracle, 3D modeling, dan niche kreatif sejenis.

## Alurnya

1. **Form kerangka**: nama brand, niche, pembeli, jasa, pembeda, tombol order, dan link referensi.
2. **Tabel dan karya**: Claude merangkum jawaban dalam tabel, lalu meminta 2 sampai 3 karya terbaik.
3. **Detail order**: kontak untuk tombol order, harga (diketik, dari link Fiverr, VGen, Upwork, Etsy, atau dari screenshot), waktu balas, cara bayar, lama pengerjaan, tautan akun, dan izin klien untuk karya pesanan.
4. **Dua arah desain** yang memakai karya asli, lalu pilih satu.
5. **Landing page jadi** dengan enam bagian: pembuka, jasa dan harga, karya, cara order, FAQ, dan penutup.

Yang belum diberikan artist ditandai "belum ada", tidak dikarang.

## Cara memasang

### Di Claude Code

```
/plugin marketplace add Bixboxstudio/Ctevisual-Landingpage
/plugin install landing-page-terpandu@landing-page-terpandu
```

### Di aplikasi Claude (claude.ai)

1. Unduh file `SKILL.md` dari folder `plugins/landing-page-terpandu/skills/landing-page-terpandu/`.
2. Masukkan ke folder bernama `landing-page-terpandu`, lalu jadikan file zip.
3. Buka Settings, lalu bagian Skills, dan unggah file zip itu.

## Cara memakai

Ketik misalnya "bikin landing page" atau "mulai landing page terpandu", lalu ikuti form yang muncul.

Skill ini paling bagus dipakai bersama skill `tulisan-tanpa-gaya-ai` untuk teks berbahasa Indonesia. Untuk web lengkap yang tayang dengan domain sendiri, lanjutkan dengan skill `bangun-website`.

## Catatan

- Link landing page tidak boleh dipasang di profil atau pesan Fiverr, Upwork, atau platform serupa. Halaman ini untuk pembeli dari luar platform.
- Karya yang dipajang harus buatan artist sendiri dan tanpa AI generatif.

Dibuat oleh Bixboxstudio.
