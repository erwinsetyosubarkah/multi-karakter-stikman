# Multi-Karakter Stikman (`multi-karakter-stikman`)

Skill direktori produksi video animasi **stikman multi-karakter** bertema edukasi ringan, fakta menarik, dan tips kehidupan sehari-hari (*life tips*) yang dibalut komedi ringan untuk YouTube, Shorts, TikTok, dan Reels.

Skill ini memandu proses produksi secara terstruktur mulai dari **Setup Gate** (penentuan jumlah karakter, nama, peran, bahasa audio, dan mode penyampaian `Narasi` / `Dialog` / `Narasi dan Dialog`), **Phase A** (*Director's Proposal & Storyboard*), hingga **Phase B** (*Standalone English Clip Prompts* siap pakai untuk generator video AI maupun rencana produksi aset berlapis).

---

## Fitur Utama

* **Dukungan Multi-Karakter Terkunci (*Frozen Multi-Character Anchor*):** Menjaga konsistensi siluet, pakaian, warna aksen, dan profil suara setiap karakter di seluruh klip berdurasi 10 detik agar tidak tertukar atau berubah bentuk.
* **3 Mode Penyampaian Audio:** Mendukung format **Narasi** (*narration-only*), **Dialog** (*character dialogue-only*), maupun **Narasi dan Dialog** (*combined*) dalam bahasa audio apa pun (Indonesia, Inggris, Jawa, dll.).
* **Prompt Generasi 100% Bahasa Inggris:** Otomatis menyusun *prompt* teknis dalam bahasa Inggris yang bersih dari teks layar (*no subtitles/speech bubbles*), lengkap dengan catatan pasca-produksi (*CapCut/SFX Note*) secara terpisah.
* **69 Pilihan Gaya Visual:** Terdiri dari **36 Model Engine Styles (`A1`–`A36`)** dan **33 Code Engine Styles (`B1`–`B33`)**.

---

## Struktur File Repository

```text
multi-karakter-stikman/
├── assets/
│   ├── preview-styles-a1-a9.png             # Gambar preview gaya inti A1-A9
│   ├── preview-styles-b1-b8.png             # Gambar preview gaya inti B1-B8
│   ├── preview-styles-a10-a19-b9-b18.png    # Gambar preview gaya A10-A19 & B9-B18
│   ├── preview-styles-a20-a34-b19-b33.png   # Gambar preview gaya A20-A34 & B19-B33
│   ├── preview-style-a35.png                # Gambar preview referensi gaya A35
│   └── preview-style-a36.png                # Gambar preview referensi gaya A36
├── SKILL.md                                 # File instruksi utama skill (Setup Gate, Phase A & Phase B)
└── README.md                                # Dokumentasi bahasa Indonesia & katalog lengkap 69 gaya visual
```

---

## Cara Menggunakan

1. Unggah atau pasang folder skill ini ke dalam direktori skills asisten AI Anda.
2. Panggil skill dengan menyebutkan topik video yang ingin dibuat (contoh: *"Buatkan video stikman multi-karakter tentang cara mengatasi susah tidur"*).
3. Jawab pertanyaan **Setup Gate** (jumlah karakter, nama karakter, kode gaya `A1`–`A36` atau `B1`–`B33`, rasio aspek `9:16` / `16:9`, durasi, bahasa audio, dan mode `Narasi` / `Dialog` / `Narasi dan Dialog`).
4. Tinjau dan setujui **Phase A** (naskah & *storyboard*), lalu dapatkan **Phase B** (*prompt* siap *copy-paste* per klip 10 detik).

---

## Galeri Preview Visual Lengkap (Seluruh 69 Gaya: `A1`–`A36` & `B1`–`B33`)

Seluruh 69 variasi gaya visual telah dilengkapi *preview* visual yang tersimpan di folder `assets/` (serta kartu referensi `A36` yang ditampilkan pada pesan pembuatan paket ini):

### 1. Model Engine Styles (`A1` – `A9`) — Gaya Inti (*Core Styles*)
![Preview Model Engine Styles A1-A9](assets/preview-styles-a1-a9.png)

### 2. Code Engine Styles (`B1` – `B8`) — Gaya Inti (*Core Styles*)
![Preview Code Engine Styles B1-B8](assets/preview-styles-b1-b8.png)

### 3. Tambahan Model & Code Engine Styles (`A10` – `A19` & `B9` – `B18`)
![Preview 20 Tambahan Engine Styles A10-A19 dan B9-B18](assets/preview-styles-a10-a19-b9-b18.png)

### 4. Tambahan Model & Code Engine Styles (`A20` – `A34` & `B19` – `B33`)
![Preview 30 Tambahan Engine Styles A20-A34 dan B19-B33](assets/preview-styles-a20-a34-b19-b33.png)

### 5. Referensi Gaya `A35` (*Warm Thick-Line 2D Cartoon*)
<img src="assets/preview-style-a35.png" alt="Preview Style A35 - Warm Thick-Line 2D Cartoon" width="320" />

### 6. Referensi Gaya `A36` (*2.5D Low-Poly Cel-Shaded Toon Hybrid*)
*Mencakup: **A36** 2.5D Low-Poly Cel-Shaded Toon Hybrid — karakter & lingkungan 3D low-poly berbidang geometris yang dipadukan dengan outline tinta hitam cel-shaded 2D dan pencahayaan toon hangat.*
*(Lihat gambar kartu referensi `A36` di atas; simpan sebagai `assets/preview-style-a36.png` saat mengunggah ke GitHub)*

---

## Katalog Lengkap 69 Gaya Visual (Visual Styles) & Preview

Skill ini mendukung **69 gaya visual terkurasi** yang dibagi ke dalam dua mesin produksi utama:
1. **Model Engine (`A1` – `A36`)**: Menghasilkan *prompt* video mandiri berdurasi ±10 detik untuk model AI generatif video (seperti Google Flow, Veo, Kling, Runway).
2. **Code Engine (`B1` – `B33`)**: Memecah adegan menjadi aset berlapis (*layered assets*) dan spesifikasi animasi berbasis *timeline* untuk rendering kode/lokal.

---

### A. Model Engine Styles (`A1` – `A36`)

| Kode | Nama Gaya | Deskripsi & Karakteristik Visual | Preview Prompt / Gambaran Adegan |
| :--- | :--- | :--- | :--- |
| **A1** | **Classic Black & White** | Stikman monokrom minimalis (kepala berongga, ketebalan garis sedang seragam) di atas kanvas datar putih murni (*Light*) atau hitam pekat (*Dark*), maksimal 3 warna aksen jenuh pada properti. | *Minimalist monochrome stick figures with hollow heads on a pure flat white canvas, holding a bright red megaphone, crisp uniform black line weight, clean 2D animation.* |
| **A2** | **Modern Pop (Beanie Zeke & Friends)** | Stikman 2D minimalis dengan aksesori warna solid ikonik (seperti kupluk merah terang tanpa pom-pom, kaus kuning, atau hoodie kontras) dan anggota tubuh garis hitam. Sub-varian: **A2a** (*Modern Studio Tech* — studio putih dengan grid lantai halus & UI kaca biru elektrik) dan **A2b** (*Cinematic Story* — latar cerita penuh warna sinematik). | *2D minimalist stick character wearing a smooth bright red beanie and yellow t-shirt in a high-key white studio with subtle floor grid and floating cyan glass UI panels.* |
| **A3** | **Prehistoric Cave (Dark & Light Comedy)** | Kepala putih ekspresif, tangan/kaki garis hitam, kostum kulit hewan di gua prasejarah atau api unggun; menggunakan ritme komedi *setup -> escalation -> ironic payoff*. | *Expressive white-filled head stickman wearing spotted animal-hide tunic inside a warm torch-lit prehistoric cave, comedic wide-eyed reaction next to a stone wheel.* |
| **A4** | **Cozy Storytelling** | Karakter minimalis berkepala putih dengan garis tubuh gelap dan siluet rambut/pakaian khas di lingkungan kartun 2D penuh warna dengan variasi sudut kamera sinematik. | *Cozy 2D cartoon living room with warm afternoon sunlight, minimalist white-headed stick character with messy brown hair silhouette holding a steaming mug.* |
| **A5** | **Historical Cartoon** | Kepala bulat putih, mata oval hitam sederhana, tangan/kaki garis hitam tipis dalam kostum era sejarah tertentu dengan *cel shading* dan latar lukisan sejarah. | *Historical 2D cel-shaded cartoon stick figure wearing a classical scholar robe standing before ancient stone temple columns under a painterly golden sky.* |
| **A6** | **Amber Noir** | Stikman berkerudung (*hoodie*) dan jas hujan panjang bergerak menembus cahaya kuning keemasan (*amber*) dan bayangan ungu tua/noir untuk cerita misteri komedi. | *Trench-coated stick figure silhouetted against dramatic golden amber streetlamp light and deep plum noir shadows on a foggy cobblestone alley.* |
| **A7** | **Rubber Hose Animation** | Fisika anggota tubuh lentur ala kartun klasik tahun 1930-an (*rubber-hose*), gerakan memantul ritmis, dan pembingkaian komedi *slapstick*. | *Vintage 1930s rubber-hose style stick character with bouncy elastic limbs and pie-cut eyes, rhythmic jaunty walk cycle on a classic sepia-toned cartoon stage.* |
| **A8** | **Studio Ghibli** | Latar lingkungan hijau asri bergaya lukisan cat air (*painterly watercolor*) yang dipadukan dengan karakter stikman minimalis ekspresif dan cahaya hangat penuh nostalgia. | *Lush painterly watercolor meadow with drifting clouds and warm nostalgic sunlight, minimalist expressive stick character standing beside a rustic wooden fence.* |
| **A9** | **Voxel Sandbox** | Lingkungan dan properti balok 3D (*voxel*) yang diisi karakter stikman/balok bergaya kubus dengan sudut kamera isometrik tajam atau dinamis. | *3D blocky voxel diorama room with colorful cubic furniture and stylized voxel stick figures, crisp isometric angle with soft global illumination.* |
| **A10** | **Neon Cyberpunk** | Figur stikman dengan garis luar bercahaya (*glowing neon*) warna cyan dan magenta di atas jalanan kota malam futuristik yang basah serta papan reklame hologram. | *Glowing neon cyan and magenta outline stick figures standing on a rain-slicked futuristic cyber-city street with holographic signs and wet asphalt reflections.* |
| **A11** | **Paper Cutout** | Karakter dan lingkungan berlapis kertas karton (*layered papercraft*) dengan bayangan *drop-shadow* realistis yang memberikan kedalaman fisik 3D. | *Tactile 3D layered cardstock paper-cutout diorama, minimalist ink stickmen mounted on thick textured paper layers with soft studio drop shadows.* |
| **A12** | **Claymation** | Karakter stikman dan set miniatur dari tanah liat/plastisin (*clay*) bertekstur sidik jari halus dengan gerakan *stop-motion* yang khas. | *Charming miniature claymation set, sculpted matte plasticine stick characters with subtle fingerprint textures and tiny colored clay props under warm softbox light.* |
| **A13** | **Pop-Up Book** | Halaman buku cerita *pop-up* 3D yang terbuka dan melipat menjadi adegan berdimensi dengan tekstur ilustrasi cat air klasik yang hangat. | *3D folding pop-up storybook opening on a wooden table, dimensional paper trees and stick characters rising from the pages with warm classic watercolor textures.* |
| **A14** | **Ink Wash & Sumi-E** | Sapuan kuas tinta hitam tradisional Asia Timur (*brushstroke*) yang mengalir dan menyebar alami di atas kertas beras antik bertekstur. | *Traditional East Asian sumi-e ink wash painting on textured antique rice paper, expressive calligraphic black brushstroke stickman surrounded by misty mountain ink washes.* |
| **A15** | **Chalkboard** | Estetika papan tulis sekolah hitam/hijau tua dengan coretan kapur putih dan warna pastel kasar lengkap dengan tekstur debu kapur. | *Dusty dark slate classroom chalkboard aesthetic, rough hand-drawn white and pastel yellow chalk stick figures surrounded by chalk diagrams and powdery smudges.* |
| **A16** | **Steampunk** | Karakter stikman berkacamata *goggle* dengan aksesori mekanis kuningan dan roda gigi di dalam bengkel industri penuh uap. | *Steampunk brass workshop filled with turning gears and billowing steam, goggled stickman characters holding brass wrenches under warm tungsten industrial lamps.* |
| **A17** | **Stained Glass** | Komposisi mosaik kaca patri warna-warni dengan sekat timah gelap dan panel kaca bercahaya yang ditembus sinar dari belakang. | *Vibrant backlit stained-glass window mosaic, stickman characters composed of luminous jewel-toned glass segments separated by dark lead lines.* |
| **A18** | **Blueprint** | Gambar teknis arsitektur bergaris putih di atas kertas grid biru *Prussian* lengkap dengan garis ukuran dimensi dan catatan tulisan tangan. | *Architectural white-line technical blueprint on Prussian blue grid paper, stick figures interacting with mechanical diagrams, dimension arrows, and neat annotations.* |
| **A19** | **Glowing Void** | Stikman kosmik yang terbentuk dari partikel bintang bercahaya, rasi bintang, dan debu nebula di ruang angkasa gelap. | *Cosmic stick figures formed from shimmering starlight particles, constellation lines, and glowing violet-blue nebula dust floating in deep dark space.* |
| **A20** | **Ukiyo-e Woodblock** | Gaya cetak cukil kayu tradisional Jepang di atas kertas *washi* dengan palet warna indigo, merah bata (*vermilion*), krem, dan motif ombak klasik. | *Traditional Japanese ukiyo-e woodblock print on textured washi paper, indigo and vermilion palette, stick figures styled like classic travelers near stylized waves.* |
| **A21** | **Art Deco Gatsby** | Estetika glamor tahun 1920-an dengan ornamen geometris emas berkilau di atas latar hitam pekat, lampu sorot teater, dan busana formal era *jazz*. | *Glamorous 1920s Art Deco stage with gleaming gold geometric fan patterns on deep black background, spotlighted stick figures in formal jazz-era attire.* |
| **A22** | **Shadow Puppet / Wayang** | Siluet stikman hitam pekat dengan sendi artikulasi yang tampil di balik layar putih-oranye hangat yang diterangi cahaya lampu. | *Traditional shadow puppet theater screen lit with warm amber backlight, articulated black silhouette stick figures performing dramatic comedic gestures.* |
| **A23** | **Miniature Terrarium / Macro** | Stikman mungil seukuran serangga yang tinggal di dalam terarium kaca atau di atas meja kayu raksasa dengan efek *tilt-shift* (*depth of field* dangkal). | *Macro tilt-shift photography inside a lush glass terrarium, tiny insect-sized stick characters standing beside moss and pebbles with creamy bokeh background.* |
| **A24** | **Graffiti Street Mural** | Seni mural cat semprot (*spray paint*) penuh warna di atas dinding bata kota yang kasar, lengkap dengan lelehan cat dan garis tepi tebal. | *Vibrant urban street-art graffiti mural painted on a rough red brick wall, colorful spray-painted stickman characters with bold outlines and paint drips.* |
| **A25** | **Low-Poly 3D** | Karakter dan lingkungan 3D poli-rendah (*faceted geometric polygons*) dengan pencahayaan *flat-shaded* cerah dan bayangan tajam modern. | *Crisp 3D low-poly faceted geometric scene, stylized angular stick characters in a bright sunlit polygonal park with clean flat-shaded shadows.* |
| **A26** | **Silent Film Era** | Sinema bisu monokrom tahun 1920-an dengan *film grain* berat, goresan seluloid, bingkai vinyet gelap, dan komedi fisik ala Chaplin. | *1920s monochrome silent film aesthetic with heavy celluloid grain, vertical scratches, dark vignette edges, and bowler-hatted stickman doing slapstick comedy.* |
| **A27** | **Psychedelic 60s Poster** | Gaya ilustrasi poster konser tahun 1960-an dengan pola pusaran pelangi kontras tinggi, bentuk organik mengalir, dan gelombang optik. | *1960s psychedelic concert poster art, high-contrast swirling magenta, orange, and turquoise optical waves framing groovy stylized stick figures.* |
| **A28** | **Holographic / Sci-Fi Lab** | Proyeksi hologram stikman transparan berwarna cyan-ungu yang melayang di atas pemancar di dalam laboratorium futuristik steril. | *Sterile futuristic sci-fi laboratory with translucent glowing cyan and violet holographic stick figures projected above a sleek metallic emitter table.* |
| **A29** | **Embroidery / Felt Craft** | Karakter stikman dari kain flanel (*felt*) yang dijahit tangan dengan detail benang sulam warna-warni di atas kanvas kain goni bertekstur. | *Handcrafted felt and embroidery art on textured burlap fabric, stitched wool stickman characters with colorful thread accents and tactile fabric fibers.* |
| **A30** | **Gothic Tim Burton-esque** | Proporsi stikman tinggi dan sangat kurus dengan lingkaran mata lebar ekspresif, pohon melingkar tajam, dan palet abu-abu kebiruan yang jenaka. | *Whimsical gothic animation style, tall lanky stick figures with wide expressive eyes standing beneath twisted spiral trees under a pale blue-gray moonlit sky.* |
| **A31** | **Risograph Print** | Estetika cetak sablon indie modern dengan titik tinta *halftone* kasar dan pergeseran warna cerah (*neon pink, royal blue, yellow*). | *Indie risograph stencil print aesthetic with coarse halftone ink grain and vibrant neon pink, royal blue, and yellow color misregistration layers.* |
| **A32** | **Sand Animation** | Seni lukis pasir di atas meja cahaya kaca (*light table*), tempat karakter stikman dan lanskap dibentuk serta disapu halus menggunakan butiran pasir. | *Illuminated glass light-table sand animation, expressive stick figures and desert dunes sculpted from golden-brown sand grains with soft warm backlighting.* |
| **A33** | **Neon Noir Rain** | Suasana detektif tengah malam yang diguyur hujan deras dengan kilauan papan tanda neon yang memantul di genangan aspal basah. | *Rain-drenched midnight neon noir street, detective stickman under a dark umbrella with glowing red and blue neon signs reflecting in wet asphalt puddles.* |
| **A34** | **Baroque Oil Painting** | Figur stikman berbusana bangsawan klasik di dalam lukisan cat minyak *chiaroscuro* bergaya Renaissance/Baroque berbingkai emas antik. | *Dramatic chiaroscuro Baroque oil painting with visible canvas brushwork and ornate gold frame, stick figures dressed in ruffled aristocratic collars.* |
| **A35** | **Warm Thick-Line 2D Cartoon** | Karakter kartun 2D bergaya *chibi/stylized* dengan kepala membulat sedikit kotak, garis tepi tinta hitam tebal seragam, palet warna hangat (*terracotta, mustard yellow, warm brown, sage green*) dengan *soft-cel shading*, serta latar interior rumah bergaya buku cerita dengan *depth-of-field blur* halus. | *Stylized 2D chibi cartoon character with rounded-square head, bold uniform black ink outlines, warm terracotta and mustard yellow palette, soft-cel shading in a cozy storybook interior.* |
| **A36** | **2.5D Low-Poly Cel-Shaded Toon Hybrid** | Perpaduan karakter & lingkungan 3D *low-poly* berbidang geometris (*faceted geometry*) dengan garis tepi tinta hitam *cel-shaded* 2D yang tegas, bayangan bertingkat (*flat-to-cel shading*), dan sudut kamera isometrik/miring 2.5D. | *2.5D low-poly cel-shaded toon hybrid scene, faceted geometric stick character with crisp black ink toon outlines, cobalt blue hoodie, warm sunlight cel shadows in an isometric geometric park.* |

---

### B. Code Engine Styles (`B1` – `B33`)

| Kode | Nama Gaya | Deskripsi & Karakteristik Visual | Preview Aset & Timeline |
| :--- | :--- | :--- | :--- |
| **B1** | **Minimal Line Art** | Estetika stikman tinta gambar tangan di atas latar bersih dengan pose ekspresif, penanda karakter khas, *callout* teks kinetik, dan mikro-animasi halus. | *Latar putih/gelap bersih + layer vektor tinta hitam + animasi pop-in teks kinetik dan gerakan garis ekspresif.* |
| **B2** | **Colorful Hand-Drawn** | Pewarnaan spidol/buku sketsa bertekstur dengan lingkungan domestik hangat dan gelembung pikiran visual yang melayang. | *Kanvas kertas sketsa + karakter bertekstur spidol warna + ikon pikiran melayang dengan transisi halus.* |
| **B3** | **Retro TV** | Estetika siaran CRT/VHS nostalgia dengan karakter putih membulat, garis pindai (*scanlines*), dan hamparan UI analog. | *Overlay garis scanline CRT + distorsi VHS ringan + karakter putih membulat + indikator timestamp sudut layar.* |
| **B4** | **Survival Thriller** | Pembingkaian tegang kontras tinggi, bayangan dramatis, ritme kepanikan komedi yang dilebih-lebihkan, dan properti skenario bertahan hidup. | *Pencahayaan kontras tajam + kamera shake dramatis + properti senter/peta + ekspresi panik komedi.* |
| **B5** | **Avatar Explainer** | Karakter stikman pembawa acara dan pendamping berulang yang memandu penonton melewati diagram terstruktur, perbandingan, dan edukasi. | *Presenter stikman di sisi layar + panel diagram/grafik terstruktur di tengah + transisi slide edukatif.* |
| **B6** | **Meme Story Animation** | Humor internet bertempo cepat, ekspresi reaksi berlebihan, zoom mendadak (*punchy zooms*), dan isyarat efek suara komedi. | *Cut cepat + punch-in zoom ekstrem pada wajah reaksi + stiker/ikon meme + penanda SFX komedi.* |
| **B7** | **Pixel Theater** | Panggung dan *sprite* seni piksel 16-bit retro dengan transisi adegan teatrikal dan ritme yang selaras dengan musik *chiptune*. | *Panggung tirai piksel 16-bit + sprite stikman animasi frame-by-frame + transisi wipe ala game klasik.* |
| **B8** | **Greek Mythology** | Pilar marmer klasik, nuansa perkamen/terakota, motif daun salam/toga, dan penceritaan mitologi komedi yang epik. | *Latar tekstur perkamen & pilar marmer + stikman berjubah toga dan mahkota daun salam + ornamen klasik.* |
| **B9** | **Whiteboard** | Gaya papan tulis putih interaktif tempat tangan beranimasi menggambar karakter stikman, panah, dan diagram dengan spidol secara bertahap. | *Kanvas papan tulis putih + aset SVG dengan efek stroke-reveal bertahap + ilustrasi tangan memegang spidol.* |
| **B10** | **Comic Panel** | Panel komik/manga hitam-putih tradisional dengan garis kecepatan aksi (*speedlines*), arsiran *screentone*, dan potongan panel dinamis. | *Layout grid panel komik + latar speedlines & halftone dots + karakter hitam-putih berpose dramatis.* |
| **B11** | **Outline Glass** | Seni garis kawat bercahaya (*wireframe*) futuristik dengan aksen sirkuit neon warna-warni di dalam ruang digital gelap. | *Latar grid gelap + karakter garis vektor neon bercahaya (glow shader) + garis sirkuit animasi.* |
| **B12** | **Paper Draft** | Sketsa pensil kasar dan arsiran silang di atas kertas buku catatan bergaris yang kusut lengkap dengan noda hapusan. | *Tekstur kertas buku tulis kusut + garis pensil grafit kasar + efek hapusan pensil antar adegan.* |
| **B13** | **Pixel Adventure** | Tampilan game petualangan retro 8-bit/16-bit dengan *sprite* stikman piksel kotak dan tahapan panggung *platformer* klasik. | *Tilemap platformer 8-bit + sprite stikman melompat/berjalan + elemen HUD skor/nyawa retro.* |
| **B14** | **Flat Office** | Ilustrasi vektor korporat 2D minimalis yang bersih dengan palet warna pastel bersahabat dan ruangan kantor perspektif sederhana. | *Vektor 2D bersih warna pastel + meja kantor & komputer minimalis + animasi karakter berdiskusi.* |
| **B15** | **Infographic** | Gaya presentasi data dinamis yang dilengkapi diagram alur, grafik batang, panah petunjuk, dan ikon statistik beranimasi. | *Latar bersih + grafik batang/pie chart animasi + panah alur + stikman menunjuk poin data utama.* |
| **B16** | **Collage** | Seni *scrapbook* media campuran yang menggabungkan guntingan koran, potongan majalah, dan lapisan tekstur kertas. | *Tumpukan guntingan kertas koran/majalah + karakter stikman bertekstur cetak + animasi stop-motion.* |
| **B17** | **Watercolor** | Ilustrasi stikman cat air *wet-on-wet* yang ekspresif dengan lelehan warna lembut, gradasi halus, dan cipratan cat alami. | *Tekstur kertas cat air + sapuan warna pastel basah + karakter garis tinta tipis di atas gradasi cat.* |
| **B18** | **Retro Sci-Fi** | Estetika retro-futuristik tahun 1970-an dengan nuansa oranye-kuning hangat, tekstur film berpasir, dan karakter berbaju antariksa lawas. | *Palet retro 70-an (oranye, mustard, cokelat) + grain film vintage + stikman memakai helm antariksa bulat.* |
| **B19** | **Isometric Cube World** | Diorama potongan ruangan isometrik 2.5D dengan warna pastel lembut dan pergerakan karakter yang presisi mengikuti grid. | *Potongan ruangan kubus isometrik 2.5D + properti mini rapi + stikman bergerak di atas lantai grid.* |
| **B20** | **Crayon Kids Doodle** | Gambar krayon lilin warna-warni bergaya anak-anak di atas kertas gambar bertekstur lengkap dengan matahari di sudut dan awan sederhana. | *Kertas gambar putih + goresan krayon lilin kasar warna cerah + ikon matahari tersenyum & rumah sederhana.* |
| **B21** | **Terminal / Hacker CLI** | Layar antarmuka baris perintah (*command-line*) hitam dengan teks hijau fosfor bercahaya, figur stikman ASCII/vektor tipis, dan bilah *loading*. | *Latar terminal hitam + teks monospace hijau fosfor + stikman ASCII/vektor + animasi progress bar.* |
| **B22** | **Newspaper Editorial** | Gaya kartun opini koran klasik dengan tekstur kertas koran tua, arsiran garis silang tinta, dan bingkai kolom artikel. | *Kertas koran kekuningan + bingkai kolom editorial + karakter stikman dengan arsiran cross-hatching klasik.* |
| **B23** | **Flat Duotone** | Desain vektor super-bersih yang hanya menggunakan dua warna kontras (misalnya biru tua dan kuning mustard) untuk seluruh elemen. | *Palet ketat 2 warna kontras tinggi + bentuk vektor geometris bersih + ikon pendukung minimalis.* |
| **B24** | **Sticky Note Stop-Motion** | Animasi bergaya *flipbook* yang digambar di atas tumpukan kertas *sticky notes* kuning dan merah muda yang berganti halaman setiap gerakan. | *Tumpukan sticky notes warna-warni di atas meja + animasi pergantian lembar kertas per ketukan aksi.* |
| **B25** | **Glassmorphism UI** | Kartu antarmuka kaca buram (*frosted glass*) modern yang melayang di atas gradasi lembut sementara stikman vektor berinteraksi dengan tombol. | *Latar gradasi lembut + panel kartu kaca buram transparan + stikman menekan tombol dan menggeser grafik.* |
| **B26** | **Noir Detective Board** | Papan investigasi gabus berisi foto polaroid, kliping koran, dan benang merah penghubung petunjuk bersama stikman detektif. | *Papan gabus penuh foto polaroid & catatan + garis benang merah animasi + stikman bertopi detektif.* |
| **B27** | **RPG Dialogue Box** | Antarmuka game RPG klasik dengan kotak dialog berbingkai di bagian bawah layar, bilah HP/mana, dan pose heroik stikman di tengah. | *Bingkai kotak dialog piksel di bawah + bar HP/MP di sudut atas + stikman berpose heroik di tengah layar.* |
| **B28** | **Botanical Sketchbook** | Jurnal penelitian alam dengan sketsa tinta sepia, ilustrasi tanaman/serangga detail di tepi halaman, dan karakter stikman penjelajah. | *Halaman jurnal terbuka + ilustrasi botani tinta sepia + stikman penjelajah membawa kaca pembesar.* |
| **B29** | **Neon Equalizer / Music Viz** | Karakter stikman yang bergerak selaras dengan gelombang spektrum audio bercahaya dan batang *equalizer* beranimasi. | *Latar gelap + batang equalizer neon bergerak mengikuti ritme audio + stikman menari/beraksi di depan spektrum.* |
| **B30** | **Minimalist Line + Spot Color** | Estetika sketsa pensil abu-abu tipis di mana hanya satu properti kunci atau aksesori karakter yang tampil mencolok dalam warna merah atau emas. | *Sketsa pensil abu-abu monokrom + satu objek/aksesori berwarna merah/emas menyala sebagai fokus visual.* |
| **B31** | **Vintage Postcard** | Gaya kartu pos wisata tahun 1950-an dengan tekstur cetak lawas, stempel pos di sudut, warna pudar hangat, dan bingkai putih bergerigi. | *Bingkai kartu pos putih bergerigi + tekstur cetak pudar 1950-an + stempel pos + adegan wisata stikman.* |
| **B32** | **Social Media Feed UI** | Stikman berinteraksi langsung di dalam antarmuka tiruan linimasa media sosial lengkap dengan tombol *like*, komentar melayang, dan notifikasi. | *Antarmuka kartu feed media sosial + animasi ikon hati/komentar melayang + stikman berinteraksi dengan UI.* |
| **B33** | **Geometric Bauhaus** | Komposisi modernis Bauhaus yang tersusun dari lingkaran, segitiga, dan persegi warna primer yang dipadukan dengan figur stikman geometris. | *Komposisi bentuk lingkaran, segitiga, persegi warna merah-biru-kuning + figur stikman geometris minimalis.* |
