# agent-skills-ecommerce

Ecommerce: Shopee, TikTok Shop, video produk, hook jualan.

Kumpulan 6 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (6)

| Skill | Deskripsi |
|---|---|
| [ecommerce-video-ads](skills/ecommerce-video-ads/SKILL.md) | >- |
| [higgsfield-generate](skills/higgsfield-generate/SKILL.md) | / |
| [shopee_seller_operations](skills/shopee_seller_operations/SKILL.md) | Operasi Shopee Seller Centre KinanFresh: ubah listing, harga, stok, variasi, deskripsi produk. Kunci scope dan eksklusi dulu, verifikasi hasil live sesudahnya. |
| [short-form-ffmpeg-cookbook](skills/short-form-ffmpeg-cookbook/SKILL.md) | >- |
| [varg-ads](skills/varg-ads/SKILL.md) | >- |
| [varg-video-prompting](skills/varg-video-prompting/SKILL.md) | >- |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
