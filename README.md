# agent-skills-visual-styles

Gaya visual, mood, genre, dan world-building untuk gambar/animasi/3D.

Kumpulan 53 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (53)

| Skill | Deskripsi |
|---|---|
| [analog-found-footage-horror](skills/analog-found-footage-horror/SKILL.md) | Analog, VHS, CRT, and found-footage horror aesthetics for Blender shots including camera imperfections and documentary framing. |
| [anime-style](skills/anime-style/SKILL.md) | Anime and cel-shaded art direction for Blender with hard color breaks, toon shaders, clean silhouettes, and anime proportion language. |
| [apocalypse-worlds](skills/apocalypse-worlds/SKILL.md) | Apocalyptic and dystopian world art direction for Blender including post-apocalyptic, zombie, alien invasion, post-human, dystopian, and utopian contrast sets. |
| [biome-worlds](skills/biome-worlds/SKILL.md) | Biome and setting art direction for Blender covering underwater, desert, arctic, jungle, underground, and floating-island environments. |
| [body-horror-style](skills/body-horror-style/SKILL.md) | Body horror art direction for Blender focusing on flesh wrongness, mutation, fusion, and visceral material storytelling. |
| [brutalist-mood](skills/brutalist-mood/SKILL.md) | Brutalist and concrete-monument mood direction for Blender architecture and scenes with raw concrete, monumental scale, and austere composition. |
| [cartoon-style](skills/cartoon-style/SKILL.md) | Cartoon art direction for Blender with squash-stretch readable shapes, bold colors, and graphic silhouettes for games and animation. |
| [comic-book-style](skills/comic-book-style/SKILL.md) | Comic book and graphic-novel art direction for Blender with ink-line emphasis, halftone cues, and high-contrast framing. |
| [cosmic-eldritch-horror](skills/cosmic-eldritch-horror/SKILL.md) | Cosmic, eldritch, and Lovecraftian horror art direction for Blender with non-Euclidean cues, impossible scale, and incomprehensible forms. |
| [cozy-wholesome-mood](skills/cozy-wholesome-mood/SKILL.md) | Cozy, cute, wholesome, relaxing, and peaceful mood direction for Blender assets and scenes. |
| [dark-gritty-mood](skills/dark-gritty-mood/SKILL.md) | Dark, grim, gritty, rusty, abandoned, decayed, industrial, lonely, and melancholic mood direction for Blender. |
| [dream-surreal-mood](skills/dream-surreal-mood/SKILL.md) | Dreamlike, surreal, mysterious, mystical, hopeful, and chaotic mood direction for Blender scenes. |
| [dream-weirdcore-style](skills/dream-weirdcore-style/SKILL.md) | Dreamcore, weirdcore, and traumacore-inspired art direction for Blender with nostalgic wrongness, liminal nostalgia, and surreal childhood spaces. |
| [fantasy-worlds](skills/fantasy-worlds/SKILL.md) | Fantasy world-building art direction for Blender covering medieval, high fantasy, dark fantasy, and urban fantasy asset language. |
| [folk-horror-style](skills/folk-horror-style/SKILL.md) | Folk horror art direction for Blender with rural ritual uncanny, pastoral daylight dread, and community-wrongness storytelling. |
| [frutiger-aero-style](skills/frutiger-aero-style/SKILL.md) | Frutiger Aero art direction for Blender with glossy skeuomorphism, aqua UI cues, nature-tech optimism, and mid-2000s futurism. |
| [genre-action-combat](skills/genre-action-combat/SKILL.md) | Art direction for action, hack-and-slash, beat 'em up, and fighting-game readable combat spaces and prop language in Blender. |
| [genre-card-party-idle](skills/genre-card-party-idle/SKILL.md) | Art direction for card games, deck builders, party games, idle/incremental, educational, and rhythm game presentational spaces in Blender. |
| [genre-metroidvania-roguelike](skills/genre-metroidvania-roguelike/SKILL.md) | Art direction for metroidvania, roguelike, and roguelite games in Blender with biome gates, room modules, and run-readable props. |
| [genre-narrative-vn](skills/genre-narrative-vn/SKILL.md) | Art direction for visual novel, interactive movie, walking simulator, and story-driven presentation spaces in Blender. |
| [genre-open-world-sandbox](skills/genre-open-world-sandbox/SKILL.md) | Art direction for open world and sandbox games in Blender with biome landmarks, traversable scale, and discovery props. |
| [genre-puzzle-platformer](skills/genre-puzzle-platformer/SKILL.md) | Art direction for puzzle and platformer games in Blender with readable interactables, jump volumes, and clear hazard language. |
| [genre-racing-sports](skills/genre-racing-sports/SKILL.md) | Art direction for racing and sports games in Blender with track landmarks, stadium kits, and high-speed readability. |
| [genre-rpg](skills/genre-rpg/SKILL.md) | Art direction for RPG, JRPG, CRPG, ARPG, and MMORPG worlds in Blender including loot rarity reads and region identity. |
| [genre-shooter](skills/genre-shooter/SKILL.md) | Art direction for FPS, TPS, shooter, battle royale, and extraction-shooter maps and props in Blender with sightline and cover language. |
| [genre-soulslike](skills/genre-soulslike/SKILL.md) | Art direction for soulslike games in Blender with monumental melancholy spaces, fog gates, bonfire landmarks, and lethal readability. |
| [genre-stealth](skills/genre-stealth/SKILL.md) | Art direction for stealth-game spaces in Blender with shadow volumes, patrol-friendly layouts, and concealment materials. |
| [genre-strategy-sim](skills/genre-strategy-sim/SKILL.md) | Art direction for strategy, RTS, turn-based strategy, tower defense, MOBA, city builder, colony sim, and simulation games in Blender. |
| [genre-survival](skills/genre-survival/SKILL.md) | Art direction for survival and survival-horror gameplay spaces in Blender emphasizing resource props, crafting readability, and tension routes. |
| [hand-painted-style](skills/hand-painted-style/SKILL.md) | Hand-painted texture art direction for Blender with brushwork albedo, soft value transitions, and stylized PBR restraint. |
| [hd-2d-style](skills/hd-2d-style/SKILL.md) | HD-2D art direction combining pixel characters/sprites with 3D environments, depth of field, and theatrical lighting. |
| [historical-worlds](skills/historical-worlds/SKILL.md) | Historical and period world art direction for Blender including Western, pirate, samurai/ninja, Viking, ancient Egypt/Greece/Rome, Victorian, modern, and military eras. |
| [horror-style](skills/horror-style/SKILL.md) | Psychological horror art direction for Blender assets inspired by Silent Hill, Resident Evil, Chilla's Art, Fear to Fathom, and Iron Lung. Use for sparse industrial environments, analog aesthetics, an |
| [indie-horror-aesthetics](skills/indie-horror-aesthetics/SKILL.md) | Indie horror aesthetic pack for Blender covering Silent Hill, Fear to Fathom, Puppet Combo, corporate horror, cabin/forest/hospital horror, and related looks. |
| [isometric-style](skills/isometric-style/SKILL.md) | Isometric and strategy-game art direction for Blender including diorama framing, true-iso camera setup, readable silhouettes, and tile asset rules. |
| [liminal-space-style](skills/liminal-space-style/SKILL.md) | Liminal space and Backrooms art direction for Blender with empty transitional architecture, wrong familiarity, and endless repetition. |
| [lowpoly-style](skills/lowpoly-style/SKILL.md) | Low-poly art direction for Blender inspired by PS1/PS2, Lethal Company, Mouthwashing, and Fear to Fathom. Use for readable silhouettes, minimal polygons, simple materials, and strong atmosphere. |
| [manga-style](skills/manga-style/SKILL.md) | Manga-inspired art direction for Blender emphasizing monochrome value design, speed lines, screentone feel, and manga panel staging. |
| [minimalist-style](skills/minimalist-style/SKILL.md) | Minimalist and abstract-leaning art direction for Blender with reduced forms, limited palettes, and negative space. |
| [neon-retrofuturism](skills/neon-retrofuturism/SKILL.md) | Neon, vaporwave, synthwave, and retrofuturistic mood/art direction for Blender with grid horizons, chrome, and dusk palettes. |
| [noir-style](skills/noir-style/SKILL.md) | Noir art direction for Blender with high-contrast lighting, wet streets, silhouettes, and monochrome or limited-color grading. |
| [painterly-style](skills/painterly-style/SKILL.md) | Painterly art direction spanning watercolor and oil-painting looks for Blender using soft edges, pigment texture, and illustrative lighting. |
| [pixel-art-style](skills/pixel-art-style/SKILL.md) | Pixel-art and texel-constrained art direction for Blender assets destined for pixel rendering, low-res textures, or HD-2D-adjacent pixel reads. |
| [psx-horror-style](skills/psx-horror-style/SKILL.md) | PS1/PSX-era horror art direction combining low-poly affine textures, limited color depth, fog, and psychological horror staging for Blender assets. |
| [realistic-style](skills/realistic-style/SKILL.md) | Photorealistic AAA art direction for Blender including photogrammetry cleanup, real-world scale, high-poly workflows, PBR accuracy, and scan optimization. Use for cinematic and AAA game realism. |
| [retro-16bit-style](skills/retro-16bit-style/SKILL.md) | Retro 16-bit art direction for Blender-assisted SNES/Genesis-era color richness, dither cues, and sprite-like clarity. |
| [retro-8bit-style](skills/retro-8bit-style/SKILL.md) | Retro 8-bit art direction for Blender-assisted pixel/low-res aesthetics inspired by NES-era constraints. |
| [sci-fi-punk-worlds](skills/sci-fi-punk-worlds/SKILL.md) | Sci-fi and punk world art direction for Blender including hard sci-fi, space, cyberpunk, steampunk, dieselpunk, atompunk, solarpunk, biopunk, and clockpunk. |
| [stop-motion-craft-style](skills/stop-motion-craft-style/SKILL.md) | Stop-motion and craft aesthetics for Blender including claymation, paper craft, and handmade physical-material cues. |
| [stylized-style](skills/stylized-style/SKILL.md) | Stylized art direction for Blender with shape language, exaggeration, color harmony, NPR rendering, and hand-painted asset workflows. Use for non-photorealistic game and animation projects. |
| [vector-style](skills/vector-style/SKILL.md) | Vector-clean art direction for Blender with flat fills, sharp silhouettes, and UI-like graphic clarity. |
| [visual-console-eras](skills/visual-console-eras/SKILL.md) | Visual era art direction for Blender covering PS1–PS5 stylistic cues, retro arcade, DOS, CRT, VHS, and film-grain presentation. |
| [voxel-style](skills/voxel-style/SKILL.md) | Voxel and Minecraft-adjacent art direction for Blender with block grid modeling, limited palettes, and chunk-friendly assets. |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
