# agent-skills-visual-styles

Gaya visual, mood, genre, dan world-building untuk gambar/animasi/3D.

Kumpulan 11 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (11)

| Skill | Deskripsi |
|---|---|
| [game-genre-art](skills/game-genre-art/SKILL.md) | Paket art direction per genre game: action, card, metroidvania, narrative VN, open world, puzzle, racing, RPG, shooter, soulslike, stealth, strategy, survival s |
| [horror-style](skills/horror-style/SKILL.md) | Psychological horror art direction for Blender assets inspired by Silent Hill, Resident Evil, Chilla's Art, Fear to Fathom, and Iron Lung. Use for sparse indust |
| [isometric-style](skills/isometric-style/SKILL.md) | Isometric and strategy-game art direction for Blender including diorama framing, true-iso camera setup, readable silhouettes, and tile asset rules. |
| [lowpoly-style](skills/lowpoly-style/SKILL.md) | Low-poly art direction for Blender inspired by PS1/PS2, Lethal Company, Mouthwashing, and Fear to Fathom. Use for readable silhouettes, minimal polygons, simple |
| [mood-direction](skills/mood-direction/SKILL.md) | Paket arah mood visual: brutalist, cozy wholesome, dark gritty, dream surreal, neon retrofuturism sebagai bab referensi. |
| [psx-horror-style](skills/psx-horror-style/SKILL.md) | PS1/PSX-era horror art direction combining low-poly affine textures, limited color depth, fog, and psychological horror staging for Blender assets. |
| [realistic-style](skills/realistic-style/SKILL.md) | Photorealistic AAA art direction for Blender including photogrammetry cleanup, real-world scale, high-poly workflows, PBR accuracy, and scan optimization. Use f |
| [stylized-style](skills/stylized-style/SKILL.md) | Stylized art direction for Blender with shape language, exaggeration, color harmony, NPR rendering, and hand-painted asset workflows. Use for non-photorealistic |
| [visual-styles](skills/visual-styles/SKILL.md) | Paket gaya visual: anime, cartoon, chibi, comic, manga, pixel art, retro, vector, painterly, noir, minimalist, dan gaya visual lain sebagai bab referensi. Pakai |
| [voxel-style](skills/voxel-style/SKILL.md) | Voxel and Minecraft-adjacent art direction for Blender with block grid modeling, limited palettes, and chunk-friendly assets. |
| [world-direction](skills/world-direction/SKILL.md) | Paket arah dunia: apocalypse, biome, fantasy, historical, sci-fi punk worlds sebagai bab referensi. |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
