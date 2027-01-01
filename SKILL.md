---
name: flat-animasi
description: Buat animasi HTML mandiri (Canvas 2D / SVG) yang dapat langsung dibuka di Gemini Canvas (web_code_canvas) dengan pilihan 37 style visual dari katalog referensi, alur interaktif bertahap (bahasa, rekomendasi 10 judul, resolusi, 37 style, naskah TTS + rekomendasi suara & style Gemini 3.8 Flash siap salin), sinkronisasi file audio pengguna, tombol render/ekspor video langsung ke MP4, tombol download thumbnail PNG/JPG, serta paket metadata YouTube siap salin di akhir. Gunakan setiap kali pengguna meminta animasi gaya flat-animasi atau salah satu dari 37 style tersebut, atau menggunakan perintah /flat-animasi.
---

# Flat Animasi

Skill ini memandu pembuatan video animasi HTML mandiri (Canvas 2D / SVG / WebGL) berbasis audio voice-over (TTS) menggunakan seluruh **37 style visual** (29 style dasar dari katalog referensi + 8 gaya tambahan hasil arsip `style animas.zip`), lengkap dengan aplikasi pratinjau interaktif yang langsung terbuka di Gemini Canvas (`web_code_canvas`), tombol render/ekspor video ke format **MP4**, tombol **Download Thumbnail**, serta paket **Metadata YouTube siap salin** di akhir alur.

## Kapan Menggunakan Skill Ini

- Pengguna meminta membuat animasi dengan perintah `/flat-animasi` atau menyebut nama `flat-animasi`.
- Pengguna meminta animasi menggunakan salah satu dari 37 style visual yang ada di dalam skill ini (`flat-kartun`, `kartun-garis`, `papercut`, `origami`, `stop-motion`, `diorama-lowpoly`, `voxel-blok`, `avatar-blok`, `pixel-art`, `synthwave`, `glitch-crt`, `liquid`, `kinetic-typography`, `ikon-offset`, `papan-tulis`, `grafik-data`, `swiss-grid`, `terminal-kode`, `siluet`, `matematika`, `kolase-dokumenter`, `peta-perjalanan`, `panel-komik`, `isometrik-garis`, `siaran-retro`, `flat-sains`, `memphis`, `isometrik-pastel`, `manga`, `jam-kosmik-kertas`, `blok-kota-3d`, `rumah-gadang-3d`, `kertas-sobek-dongeng`, `iris-fisika`, `horor-jam-dua`, `iklan-produk-sobok`, atau `struk-infografis`).
- Pengguna meminta pembuatan video explainer, cerita visual, atau infografis animasi berbasis HTML/SVG/Canvas.

## Alur Kerja Interaktif (Wajib Diikuti Secara Bertahap)

Jangan langsung menghasilkan kode animasi di awal. Ikuti urutan langkah interaktif berikut **satu per satu** (tunggu jawaban pengguna pada setiap langkah sebelum lanjut ke langkah berikutnya):

### Langkah 1: Pilihan Bahasa Animasi

Tanyakan terlebih dahulu kepada pengguna bahasa apa yang ingin digunakan untuk animasi:

- **Bahasa Indonesia**
- **Bahasa Inggris (English)**

### Langkah 2: Pilihan Judul Konten

Setelah bahasa dipilih, tanyakan kepada pengguna apakah ingin:

1. **Direkomendasikan 10 judul konten** menarik sesuai bahasa yang dipilih, **atau**
2. **Mengisi/menentukan judul konten sendiri**?

*(Jika pengguna meminta rekomendasi, sajikan 10 ide judul konten yang kuat dan relevan untuk video pendek/explainer dalam bahasa yang dipilih, lalu tunggu pengguna memilih salah satu atau menuliskan judulnya).*

### Langkah 3: Pertanyaan Satu per Satu (Resolusi -> Style -> Naskah TTS)

Setelah judul konten terpilih, ajukan pertanyaan **satu per satu** secara berurutan (jangan digabung dalam satu pesan):

1. **Pertanyaan 3A (Resolusi):** Tanyakan resolusi / rasio layar yang diinginkan:
   - `9:16` (Vertikal 1080×1920 untuk Shorts/Reels/TikTok)
   - `16:9` (Layar lebar 1920×1080 untuk YouTube/presentasi)
2. **Pertanyaan 3B (Style Animasi):** Setelah resolusi dijawab, tampilkan **seluruh 37 pilihan style animasi** yang ada beserta penjelasan singkat masing-masing agar pengguna bisa langsung memilih (tandai 3-4 style yang paling direkomendasikan untuk judul konten tersebut):
   - **01. `flat-kartun`** - Kartun datar warna lembut dengan karakter kepala besar berbentuk kurva tanpa sudut lurus; cocok untuk explainer santai.
   - **02. `kartun-garis`** - Gambar tangan bergaris cokelat dengan karakter stickman ekspresif; cocok untuk cerita dan humor.
   - **03. `papercut`** - Lapisan kertas guntingan bertumpuk dengan bayangan hangat; cocok untuk dongeng, budaya, dan satwa.
   - **04. `origami`** - Dunia kertas lipat bersegi monokrom dengan sisi terang-gelap; cocok untuk alam dan lingkungan.
   - **05. `stop-motion`** - Seperti boneka plastisin yang digerakkan patah-patah; lucu dan terasa buatan tangan.
   - **06. `diorama-lowpoly`** - Miniatur bersegi dari sudut atas seperti maket; cocok untuk lokasi, perjalanan, dan peta.
   - **07. `voxel-blok`** - Dunia kubus-kubus kecil bertekstur piksel ala game; seru untuk penonton muda dan topik game.
   - **08. `avatar-blok`** - Karakter berbadan kotak warna cerah seperti mainan plastik; ceria untuk penonton muda.
   - **09. `pixel-art`** - Gambar piksel ala game retro 8-bit/16-bit; cocok untuk nostalgia dan humor.
   - **10. `synthwave`** - Neon ungu-magenta ala tahun 80-an dengan grid menuju horizon; cocok untuk teknologi dan musik.
   - **11. `glitch-crt`** - Layar TV tabung rusak yang berkedip dengan scanline; cocok untuk teknologi, misteri, dan siber.
   - **12. `liquid`** - Gumpalan cairan organik yang menyatu dan memisah (metaball); cocok untuk kesehatan dan topik kreatif.
   - **13. `kinetic-typography`** - Kata-kata raksasa dinamis yang muncul mengikuti suara; cocok untuk kutipan, pengumuman, dan naskah padat.
   - **14. `ikon-offset`** - Ikon datar bergaris tebal dengan bayangan solid di kertas berpetak; tegas seperti panduan darurat atau berita.
   - **15. `papan-tulis`** - Spidol hitam di papan putih dengan gambar dan panah tergambar otomatis; cocok untuk edukasi dan langkah demi langkah.
   - **16. `grafik-data`** - Grafik editorial bergerak (batang, garis waktu, angka); cocok saat data dan angka menjadi inti cerita.
   - **17. `swiss-grid`** - Warna primer (merah, biru, kuning, hitam) di atas grid terlihat dengan angka raksasa; cocok untuk prinsip dan perbandingan.
   - **18. `terminal-kode`** - Jendela editor dan terminal gelap dengan kode terketik sendiri; cocok untuk topik AI, koding, dan software.
   - **19. `siluet`** - Bentuk gelap orang dan tempat di depan langit senja/malam dengan satu cahaya aksen; cocok untuk cerita menyentuh dan sejarah.
   - **20. `matematika`** - Goresan biru, kuning, dan teal di latar gelap dengan rumus dan kurva tergambar otomatis; cocok untuk sains eksak dan statistik.
   - **21. `kolase-dokumenter`** - Meja penuh potongan kertas, kliping, dan stabilo dengan kamera mendekat ke bukti; cocok untuk investigasi dan sejarah.
   - **22. `peta-perjalanan`** - Peta bergaya dengan rute tergambar, pin berdenyut, dan kamera terbang antar lokasi; cocok untuk geografi dan perjalanan.
   - **23. `panel-komik`** - Garis hitam tebal, warna cerah, arsir titik halftone, balon bicara, dan kata bunyi; cocok untuk cerita bertokoh.
   - **24. `isometrik-garis`** - Gambar teknik isometrik bergaris neon terang di latar gelap; cocok untuk sistem, alur, dan logistik.
   - **25. `siaran-retro`** - Grafis TV 80-90an dengan judul krom, panel timbul, dan teks berjalan; cocok untuk nostalgia dan sejarah teknologi.
   - **26. `flat-sains`** - Bentuk gemuk tanpa garis tepi dengan gradasi kaya di latar luar angkasa dan tokoh bermata besar; cocok untuk sains pop.
   - **27. `memphis`** - Pastel bertabrakan dengan warna primer, garis tebal, bayangan keras, dan coretan 80-an; cocok untuk listicle ceria.
   - **28. `isometrik-pastel`** - Maket isometrik warna pastel dengan aksen koral dan orang-orang kecil; cocok untuk alur proses dan sistem.
   - **29. `manga`** - Halaman manga hitam-putih dengan panel miring, garis fokus, screentone, dan kata bunyi; cocok untuk cerita dramatis dan mitos vs fakta.
   - **30. `jam-kosmik-kertas`** - Jam busur kosmik bergaya kertas berlapis dengan tepi bergerigi halus dan line boil deterministik; cocok untuk astronomi, skala waktu, dan sains semesta.
   - **31. `blok-kota-3d`** - Kota 3D blok ramai pada malam hari dengan pencahayaan gedung dan pergerakan kamera deterministik; cocok untuk kisah urban, kehidupan sehari-hari, dan dinamika kota.
   - **32. `rumah-gadang-3d`** - Diorama arsitektur 3D interaktif yang menyorot struktur dan ketahanan gempa; cocok untuk budaya nusantara, arsitektur, dan simulasi struktur.
   - **33. `kertas-sobek-dongeng`** - Narasi fabel/cerita rakyat dengan potongan kertas sobek berlapis dan karakter ekspresif; cocok untuk dongeng anak dan cerita moral.
   - **34. `iris-fisika`** - Simulasi fisika mekanis roda bilah (iris) yang membelah dan memantulkan bola/partikel; cocok untuk eksperimen fisika, kinematika, dan simulasi.
   - **35. `horor-jam-dua`** - Atmosfer gelap bernuansa lentera/kayu tua dengan retakan, debu jatuh, dan getaran ketukan deterministik; cocok untuk cerita misteri dan horor.
   - **36. `iklan-produk-sobok`** - Potongan foto produk dengan sobekan kertas tepi putih, sapuan cahaya jendela, dan animasi pantulan pegas; cocok untuk promosi produk dan iklan kreatif.
   - **37. `struk-infografis`** - Infografis kertas struk/nota editorial dengan goresan pena terukur dan angka kalkulasi; cocok untuk finansial pribadi, pengeluaran, dan bedah biaya.
3. **Pertanyaan 3C (Pembuatan Naskah TTS):** Setelah style dijawab, konfirmasikan pembuatan naskah TTS sesuai judul konten (atau langsung lanjut menyajikan naskah TTS pada Langkah 4 jika pengguna sudah menyetujui/meminta).

### Langkah 4: Naskah Narasi TTS + Rekomendasi Suara & Style (Gemini 3.8 Flash)

Susun naskah narasi TTS yang terbagi per adegan dalam bahasa pilihan pengguna, lalu tampilkan dalam **kotak kode siap salin (copy-paste)** beserta:

1. **Rekomendasi Pengaturan Suara (Gemini 3.8 Flash TTS):**
   - **Voice Name / Karakter Suara** (misalnya: *Puck* untuk santai/enerjik, *Kore* untuk jernih/informatif, *Charon* untuk dalam/serius, *Aoede* untuk hangat/bercerita — sesuaikan dengan topik & bahasa).
   - **Style / Speaking Direction Prompt (Siap Copy):** Instruksi gaya bicara spesifik dalam blok kode terpisah agar pengguna tinggal salin ke generator suara Gemini 3.8 Flash (contoh: intonasi, tempo, emosi, dan jeda antar-kalimat).
2. **Naskah Narasi TTS (Siap Copy):** Teks bersih tanpa tag yang mengganggu pembacaan suara, dilengkapi rincian pembagian adegan di bawahnya.
3. **Instruksi Lanjut:** Minta pengguna **menyematkan/mengunggah file suara (audio MP3/WAV/OGG/M4A)** hasil TTS tersebut di pesan berikutnya agar animasi dapat disinkronkan secara presisi dengan durasi dan ritme audio.

### Langkah 5: Sinkronisasi Audio, Render HTML di Gemini Canvas, Tombol Download Thumbnail & Metadata Siap Salin

Setelah pengguna menyematkan/mengunggah file suara (atau mengonfirmasi lanjut menggunakan estimasi waktu jika tidak mengunggah audio):

1. **Sinkronisasi Audio:**
   - Analisis durasi dan segmen jeda/kalimat dari file audio yang diunggah pengguna (jika tersedia) agar pergantian adegan dan kemunculan subtitle/visual tepat mengikuti suara.
   - Di dalam aplikasi HTML, sematkan audio tersebut (baik melalui data URI / URL blob / `<input type="file">` cadangan agar audio tetap bisa diputar dan direkam langsung bersama visual).
2. **Buka Langsung di Gemini Canvas:**
   - Wajib gunakan alat **`web_code_canvas:generate_web_app`** (`language: "HTML"`) untuk merender aplikasi animasi HTML mandiri tersebut sehingga langsung terbuka dan dapat diputar interaktif di panel Canvas Gemini.
3. **Fitur Wajib di Dalam Aplikasi HTML:**
   - **Kanvas Deterministik (`<canvas>` 2D):** Ukuran asli `1080×1920` (untuk `9:16`) atau `1920×1080` (untuk `16:9`), dirender responsif menyesuaikan layar dengan waktu deterministik `t` (dalam detik).
   - **Kontrol Pemutar Lengkap:** Tombol **Play / Pause**, **Restart (↻)**, slider **Scrubber waktu**, indikator waktu berjalan (`00.0 / XX.Xs`), dan tombol **Unggah Audio Pengganti** (untuk fleksibilitas jika pengguna ingin mengganti file suara langsung di Canvas).
   - **Tombol Download Thumbnail:** Sertakan tombol **"Download Thumbnail"** yang merender dan mengunduh gambar sampul beresolusi tinggi (`.png`) sesuai rasio layar (`1080×1920` untuk `9:16` atau `1920×1080` untuk `16:9`), menampilkan frame visual terbaik dari animasi lengkap dengan judul konten yang mencolok, kontras tinggi, dan estetika style terpilih.
   - **Tombol Render / Ekspor ke MP4:** Sertakan tombol **"Render & Download MP4"** yang berfungsi nyata di browser:
     - Menggabungkan aliran video dari `canvas.captureStream(30)` dan aliran audio dari `<audio>` melalui `AudioContext` (`createMediaElementSource` -> `MediaStreamDestination`) ke dalam `MediaRecorder` (`video/mp4;codecs=avc1,mp4a.40.2` dengan fallback otomatis `video/mp4` / `video/webm` yang dikonversi/diunduh sebagai file `.mp4` jika dukungan codec browser terbatas).
     - Menampilkan status progres rendering secara real-time (persentase & waktu berjalan) dari `t = 0` hingga akhir durasi, lalu otomatis mengunduh file hasil render `.mp4` ke perangkat pengguna.
4. **Metadata YouTube Siap Salin (Wajib Ditampilkan di Akhir Respons Chat):**
   - Setelah merender aplikasi di Canvas, sertakan blok metadata SEO lengkap dalam bahasa pilihan pengguna (masing-masing dalam kotak kode siap salin/copy-paste) agar pengguna tinggal menempelkannya ke YouTube Studio / TikTok / Reels:
     - **Judul Video (Title):** Judul yang memancing klik (*click-worthy* & SEO-friendly).
     - **Deskripsi Video (Description):** Ringkasan menarik konten, *call-to-action*, dan daftar *hashtag* relevan (`#Shorts` jika `9:16`).
     - **Tags / Kata Kunci (Comma-separated):** Daftar 12-15 kata kunci relevan dipisahkan koma untuk kolom Tags YouTube Studio.

---

## Katalog Lengkap 37 Style Animasi

### 1. `flat-kartun` (Berat: ringan)
- **Deskripsi:** Kartun datar warna lembut dengan karakter kepala besar berbentuk kurva (tanpa sudut lurus) dan pose luwes, seperti video explainer edukasi. Cocok untuk penjelasan santai.
- **Gerak khas:** Pop & overshoot (`scale` 0.6 -> 1.07 -> 1.0), pernapasan halus, ayunan tangan dari sendi bahu, zoom kamera pelan `1 -> 1.045`.
- **Palet:** Latar abu-biru lembut `#8e9ba5` / `#b9c3c9`, lantai `#c9cfd2`, kulit `#f6dcbc`, rambut `#2b2b2b`, aksen jenuh sedang (`#5cc3c8` teal, `#c2452d` merah bata, `#e6c24a` kuning). Tanpa gradasi pada objek. Warna bayangan tiap bagian = warna aslinya dikalikan `0,82` (`gelap(hex)`), bukan abu-abu atau hitam.

### 2. `kartun-garis` (Berat: ringan)
- **Deskripsi:** Gambar tangan bergaris cokelat dengan karakter stickman ekspresif. Cocok untuk cerita dan humor.
- **Gerak khas:** Pose ke pose dengan sedikit overshoot (`ease.back`), tangan melambai rotasi dari bahu, gemetar kecil saat panik. Kamera diam, cukup zoom pelan `1 -> 1,04`.
- **Palet:** Garis `#4a3223`, latar pasir/krem `#e9cfa3` `#dcc08f`, bayangan `#c9a876`, kepala putih `#fbf8f2`, aksen kecil (`#9fd3ea` biru tetes keringat, `#8a5a35` kayu). Cahaya jendela = poligon krem terang opasitas `0,35`.

### 3. `papercut` (Berat: ringan)
- **Deskripsi:** Lapisan kertas guntingan bertumpuk dengan bayangan (`feDropShadow`). Terasa hangat, cocok untuk dongeng, budaya, dan satwa.
- **Gerak khas:** Masuk dengan geser dari bawah plus sedikit overshoot (`ease.back`), jangan memudar. Lapisan muncul berurutan dari belakang ke depan (jeda `0,1-0,15` dtk).
- **Palet:** 5-7 warna datar harmonis (`#2e2a6b` indigo, `#f4e3c1` krem, `#6b2d5c` ungu tua, `#b5432c` merah bata, `#f2a65a` jingga). Tanpa gradasi pada lapisan. Latar langit satu warna.

### 4. `origami` (Berat: ringan-sedang)
- **Deskripsi:** Dunia dari kertas lipat bersegi dengan sisi terang-gelap. Tenang dan elegan, cocok untuk alam dan lingkungan.
- **Gerak khas:** Objek "terlipat terbuka" (`scaleY` dari 0 di garis alas, `ease.back`), burung kertas mengepak dengan interpolasi titik sayap, pohon bergoyang rotasi `±1°`, kamera parallax pelan.
- **Palet:** Monokrom satu keluarga warna (contoh biru: `#e8eef2` langit, `#b9cfe0` `#8fb2cc` `#6a92b3` `#3f6a8f` sisi gunung, `#f4f7f9` puncak), aksen cokelat batang `#7a5838`. Boleh ganti keluarga warna (hijau, jingga) sesuai topik, tetap 4-6 tingkat terang.

### 5. `stop-motion` (Berat: sedang)
- **Deskripsi:** Seperti boneka plastisin yang digerakkan patah-patah (`steps(5,end)` + filter tekstur kain/wobble). Lucu dan terasa buatan tangan.
- **Gerak khas:** Karakter melompat dengan squash and stretch (`scaleX/scaleY` berlawanan), anticipation sebelum bergerak, jeda diam 2-3 langkah.
- **Palet:** Warna jenuh lembut seperti tanah liat (`#e8795c` `#d9573b` terakota, `#8fd1b0` `#a6e0c2` mint, `#f3c94c` `#f8da7a` kuning mentega), latar tekstur kertas atau kain (`#f3e6cf`, `#d8c3a0`).

### 6. `diorama-lowpoly` (Berat: berat)
- **Deskripsi:** Miniatur bersegi dari sudut atas, seperti maket. Cocok untuk lokasi, perjalanan, dan peta.
- **Gerak khas:** Kendaraan bergerak sepanjang sumbu x atau y (posisi = fungsi `t`, lalu `iso`), kamera geser pelan dengan mengubah `ISO.ox`/`ISO.oy` per adegan, pohon bergoyang kecil (skew), awan bayangan lewat pelan.
- **Palet:** Rumput `#c9c25a` `#a8a548`, pohon `#3f8a55` `#2f6b43` `#235236`, jalan `#8d9092` dengan marka putih, kayu `#8a5a35`, aksen kendaraan `#d4572f`, langit/kabut hangat `#e8ecd6`. Setiap warna punya 3 versi: atas (terang), kiri (sedang), kanan (gelap).

### 7. `voxel-blok` (Berat: berat)
- **Deskripsi:** Dunia dari kubus-kubus kecil bertekstur piksel. Seru untuk anak muda dan topik game.
- **Gerak khas:** Blok muncul satu per satu dari atas (`z` turun dengan `ease.bounce`, jeda `0,03` dtk per blok), karakter berjalan dengan ayunan tangan/kaki (rotasi grup `±25°` dari sendi), kamera geser per blok.
- **Palet:** Rumput `#6dbb47` (atas) dengan sisi tanah `#8a5a35` `#6f4729`, batu `#9a9a9a`, kayu `#a0703f`, daun `#3f8f3a`, air `#3f7fd6`, langit `#8ecbff`. Tiap warna 3 tingkat (atas terang, kiri sedang, kanan gelap).

### 8. `avatar-blok` (Berat: ringan-sedang)
- **Deskripsi:** Karakter berbadan kotak dengan warna cerah seperti mainan plastik. Ceria, cocok untuk penonton muda.
- **Gerak khas:** Gerak kaku khas mainan: lengan berayun lurus (rotasi `±30°`), lompat dengan squash kecil, berputar `90°` patah. Teks layar besar tebal dengan outline gelap.
- **Palet:** Warna cerah mengilap: oranye `#f08a24`, biru `#2f7fd1`, merah `#d8432f`, hijau `#4fae5a`, ungu `#8a5cc7`, putih `#f2f3f3`, abu lantai `#a3a2a5`. Kulit beragam (`#f2c9a0`, `#d9a374`, `#a8714a`, `#6e4a32`). Latar langit cerah `#9fd6ff` atau ruangan warna polos.

### 9. `pixel-art` (Berat: ringan)
- **Deskripsi:** Gambar piksel ala game jadul (`imageSmoothingEnabled = false`). Nostalgia dan humor.
- **Gerak khas:** Langkah 8-12 per detik, kamera bergeser per piksel, transisi dengan tirai kotak (dither/mosaic).
- **Palet:** 8-16 warna tetap (mis. palet PICO-8 atau Sweetie 16: `#1a1c2c`, `#29366f`, `#3b5dc9`, `#333c57`, `#f4f4f4`, `#ffcd75`, `#ef7d57`, `#b13e53`). Jangan keluar dari palet.

### 10. `synthwave` (Berat: sedang)
- **Deskripsi:** Neon ungu-magenta ala 80-an dengan grid menuju horizon. Cocok untuk teknologi dan musik.
- **Gerak khas:** Grid maju stabil, matahari naik pelan, teks masuk dengan flicker neon (opasitas `0/1` pada beberapa langkah deterministik lalu stabil).
- **Palet:** Ungu tua `#1a0b3b` / `#0d0524`, magenta `#ff2e97`, cyan `#00e5ff`, kuning-jingga `#ffe14d` untuk matahari. Teks putih dengan glow.

### 11. `glitch-crt` (Berat: sedang)
- **Deskripsi:** Layar TV tabung yang rusak dan berkedip dengan scanline dan vignette. Cocok untuk teknologi, misteri, dan siber.
- **Gerak khas:** Teks masuk dengan "terketik" per huruf lalu glitch singkat; layar berkedip kecil di awal adegan.
- **Palet:** Latar hampir hitam `#06080a`, teks putih, kanal merah `#ff004d` dan cyan `#00f0ff` untuk pemisahan warna (chromatic aberration).

### 12. `liquid` (Berat: sedang)
- **Deskripsi:** Gumpalan cairan yang menyatu dan memisah (efek metaball / blur-contrast). Abstrak, cocok untuk kesehatan dan topik kreatif.
- **Gerak khas:** Gumpalan tumbuh dari satu titik (`r` naik), pecah jadi beberapa, lalu menyatu membentuk bentuk (lingkaran, hati, ikon sederhana).
- **Palet:** 2-3 warna berdekatan (`#ff6f61` koral, `#ff3d8b` magenta, `#ffb36b` oranye) di atas latar gelap `#2a1420` atau krem.

### 13. `kinetic-typography` (Berat: ringan)
- **Deskripsi:** Kata-kata besar yang muncul mengikuti suara. Cocok untuk kutipan, pengumuman, dan naskah padat.
- **Gerak khas:** Kata kunci mendarat dengan bounce kecil, adegan berganti dengan geser atau wipe warna.
- **Palet:** Latar polos satu warna per adegan (`#ff5a3c` kontras tinggi), teks 1-2 warna (`#fff`, `#1b1b1b`), satu warna aksen untuk kata kunci (`#ffd02e`).

### 14. `ikon-offset` (Berat: ringan)
- **Deskripsi:** Ikon datar bergaris tebal dengan bayangan solid di kertas berpetak, satu warna utama, caption per kata. Tegas seperti panduan darurat atau infografik berita.
- **Gerak khas:** Kamera bergeser ke bagian papan yang masih kosong di tiap pergantian adegan.
- **Teknik:** Semua gambar berupa path ber-stroke bulat 5-7 px yang tergambar bertahap dari `prog`. Urutan mengajar: gambar -> label -> panah.
- **Palet:** Papan `#fbfbf8`, spidol `#1b1b1b`, 1-2 aksen (`#e4572e`, `#2e86de`).

### 15. `papan-tulis` (Berat: ringan)
- **Deskripsi:** Spidol hitam di papan putih, gambar dan panah tergambar sendiri sesuai urutan penjelasan. Cocok untuk pelatihan, konsep, dan langkah demi langkah.
- **Gerak khas:** Kamera bergeser ke bagian papan yang masih kosong di tiap pergantian adegan.
- **Teknik:** Path ber-stroke bulat 4-7 px tergambar bertahap. Teks bergaya tulisan tangan (`"Comic Sans MS","Segoe Print",cursive`) muncul per huruf.
- **Palet:** Papan `#fbfbf8` bingkai `#c9c9c9`, spidol `#1b1b1b`, aksen `#e4572e` dan `#2e86de`.

### 16. `grafik-data` (Berat: ringan-sedang)
- **Deskripsi:** Grafik editorial yang bergerak: batang berurutan, garis waktu, penghitung angka. Cocok kalau angkanya adalah ceritanya.
- **Gerak khas:** Satu grafik per adegan; sorot satu perubahan kunci tepat saat kata kuncinya diucapkan.
- **Teknik:** Batang peringkat, garis waktu tergambar bertahap, penghitung angka (`Math.round(lerp(...))`), grid titik 10x10, donut, callout.
- **Palet:** Latar tenang `#f6f4ef` atau `#101418`; satu warna sorot `#e4572e`, sisanya abu-abu (`#6b685f`, `#c9c6bd`, `#1b1b1b`).

### 17. `swiss-grid` (Berat: ringan)
- **Deskripsi:** Merah, biru, kuning, hitam di atas grid yang terlihat, dengan angka raksasa dan bentuk geometris. Cocok untuk prinsip, kerangka, dan perbandingan.
- **Gerak khas:** Geser tegas sepanjang garis grid dengan `ease.inOut` sekitar `0,4` dtk, tanpa pantulan; tata letak membangun ulang di tiap adegan.
- **Teknik:** Grid 12 kolom terlihat sebagai garis tipis; lingkaran, bujur sangkar, dan batang; angka raksasa dan teks sans tebal rata kiri terkunci ke kolom (Helvetica, Arial).
- **Palet:** Merah `#e63322`, biru `#1d4e9e`, kuning `#f6c700`, hitam `#1b1b1b`, putih gading `#f4f1ea`.

### 18. `terminal-kode` (Berat: ringan)
- **Deskripsi:** Jendela editor dan terminal gelap dengan kode yang terketik sendiri. Cocok untuk topik AI, koding, dan perangkat lunak.
- **Gerak khas:** Ketik, jeda, hasil muncul; pindah jendela dengan geser.
- **Teknik:** Jendela editor/terminal dengan bilah judul tiga titik (`#ff5f56`, `#ffbd2e`, `#27c93f`) dan font monospace. Teks terketik lewat `slice(0, Math.floor(prog*len))`; kursor berkedip dari `Math.floor(t*2)%2`. Baris diff berubah dari gagal ke lulus.
- **Palet:** Latar `#05070a`, jendela `#0d1117`, kata kunci `#ff7b72`, nama `#79c0ff`, string `#a5d6ff`, komentar `#8b949e`, diff hijau `#2ea043` dan merah `#f85149`.

### 19. `siluet` (Berat: ringan-sedang)
- **Deskripsi:** Bentuk gelap orang dan tempat di depan langit fajar, senja, atau malam, dengan satu cahaya aksen. Cocok untuk cerita yang menyentuh, sejarah, dan alam.
- **Gerak khas:** Warna langit berpindah lewat `lerp` mengikuti cerita; lapisan melayang pelan; gerak kecil seperti burung atau rumput.
- **Teknik:** 3-5 lapis parallax berisi orang, tempat, dan benda sebagai siluet tanpa detail dalam. Cahaya aksen (jendela, lentera, matahari) dari radial gradient.
- **Palet:** Bentuk gelap pekat `#14121f` dan `#2a1d3f`; langit gradasi (`#3a1f5a` -> `#ff5e8a` -> `#ff9a76`); satu cahaya aksen hangat `#ffd27a`.

### 20. `matematika` (Berat: ringan-sedang)
- **Deskripsi:** Goresan biru, kuning, dan teal di latar gelap: rumus tersusun sepotong demi sepotong dan kurva tergambar sendiri. Cocok untuk matematika, fisika, dan statistik.
- **Gerak khas:** Suku berpindah tempat saat rumus diubah; bentuk bergeser untuk membuktikan sesuatu; satu warna untuk satu makna sepanjang video.
- **Teknik:** Rumus serif miring (sub, sup, pecahan) dengan tiap suku elemen tersendiri. Kurva diplot dari fungsi dan tergambar bertahap. Sumbu dan grid tipis.
- **Palet:** Latar `#12151c`, biru `#58c4dd`, kuning `#f4d35e`, teal `#5cd0b3`, putih.

### 21. `kolase-dokumenter` (Berat: sedang)
- **Deskripsi:** Meja penuh potongan kertas, kliping, dan stabilo, kamera mendekat ke bukti. Cocok untuk isu terkini, sejarah, dan "kenapa ini terjadi".
- **Gerak khas:** Potongan jatuh dengan rotasi kecil dan `ease.back`; kamera mendekat pelan (skala `1` ke `1,08`) ke bukti.
- **Teknik:** Potongan kertas bertepi sobek; kliping berisi judul asli dari naskah dan blok garis abu sebagai teks tiruan; stabilo melebar di belakang teks; lingkaran spidol merah.
- **Palet:** Meja kraft `#c9a77a`, kertas gading `#fff8e7` / `#f3ead4`, stabilo `#ffe14d`, spidol merah `#d7263d`, tinta hitam `#1b1b1b`.

### 22. `peta-perjalanan` (Berat: sedang)
- **Deskripsi:** Peta bergaya dengan rute yang tergambar, pin berdenyut, dan kamera terbang antar lokasi. Cocok untuk geografi, sebaran, dan perjalanan.
- **Gerak khas:** Kamera terbang antar lokasi lewat `lerp` transform grup peta.
- **Teknik:** Peta digambar sendiri sebagai garis besar wilayah dengan label nama. Rute tergambar bertahap dengan penanda bergerak. Pin berdenyut, callout bergaris, ikon kompas.
- **Palet:** Laut `#cfe3ea`, darat `#efe6d2`, garis pantai `#b9a98a`, rute `#d9482b`, pin gelap `#2d3a4a`.

### 23. `panel-komik` (Berat: sedang)
- **Deskripsi:** Garis hitam tebal, warna cerah, arsir titik, balon bicara, dan kata bunyi. Cocok untuk cerita bertokoh dan sebelum-sesudah.
- **Gerak khas:** Panel meluncur masuk, balon muncul dengan `ease.back`, kamera berpindah dari panel ke panel.
- **Teknik:** Panel ber-clip; arsir titik (halftone); balon bicara (elips berekor) dengan teks kapital; kata bunyi di dalam bentuk bintang bergerigi (`BAM!`, `APA?!`).
- **Palet:** Garis hitam 7-8 px `#111`, warna datar cerah (`#ffd23f`, `#ee4266`, `#3bceac`, `#540d6e`), halaman putih gading `#fff8e7`.

### 24. `isometrik-garis` (Berat: sedang)
- **Deskripsi:** Gambar teknik isometrik bergaris terang di latar gelap, tergambar garis demi garis lalu bagiannya bergerak. Cocok untuk sistem, alur, dan logistik.
- **Gerak khas:** Setelah tergambar, bagiannya hidup: paket menyusuri rute, kendaraan berjalan, bilah progres terisi.
- **Teknik:** Proyeksi manual `iso(x,y,z) = [(x-y)*0.866, (x+y)*0.5 - z]`. Bangunan dan mesin berupa kotak iso dari tiga sisi, tergambar garis demi garis.
- **Palet:** Latar `#0f1720`, garis `#7dd3fc` 2-3 px, aksen `#fbbf24`.

### 25. `siaran-retro` (Berat: sedang)
- **Deskripsi:** Grafis TV 80-90an: judul krom, panel timbul, teks berjalan, dilihat lewat layar tabung. Cocok untuk nostalgia, sejarah teknologi, dan budaya.
- **Gerak khas:** Gambar stabil dan rapi; goyang tracking sekitar `0,3` dtk hanya di pergantian adegan.
- **Teknik:** Kartu judul krom, panel timbul, teks berjalan (`translateX` dari `t`), lapisan layar tabung: scanline, vignette, pemisahan warna 1-2 px.
- **Palet:** Biru tua `#0b1d4a`, ungu `#4a2d8a`, jingga `#ff7a2e`, magenta `#ff3d9a`, kuning `#ffd27a`, putih; teks krom dari gradien linear bertingkat.

### 26. `flat-sains` (Berat: sedang)
- **Deskripsi:** Bentuk gemuk tanpa garis tepi dengan gradasi kaya dan cahaya lembut di latar luar angkasa, dengan tokoh bulat bermata besar. Cocok untuk sains pop dan "cara kerja".
- **Gerak khas:** Masuk dengan pantulan lembut, mengambang pelan, cahaya berdenyut.
- **Teknik:** Canvas 2D tanpa garis tepi. Bentuk dasar "bola": gradasi radial/linear tiga warna dari arah cahaya kiri-atas, bayangan sabit datar bertingkat di sisi gelap. Latar gradasi luar angkasa, cahaya nebula, bintang berkelip dengan parallax. Label pil putih membulat, panah kurva titik-titik.
- **Palet:** Langit `#090b2c` ke `#18134f` ke `#3a1a6c`; objek kuning `#ffd23f`, merah muda `#ff5d8f`, hijau `#38e08e`, cyan `#56e8ff`.

### 27. `memphis` (Berat: ringan-sedang)
- **Deskripsi:** Pastel bertabrakan dengan warna primer, garis hitam tebal, bayangan keras, coretan zigzag dan konfeti ala desain 80-an. Cocok untuk listicle ceria.
- **Gerak khas:** Patah-patah 12 langkah per detik (`Math.floor(t*12)/12`); bentuk muncul satu per satu dengan `ease.back`; coretan tergambar bertahap; squash dan stretch.
- **Teknik:** Setiap bentuk = isi datar + garis hitam tebal + bayangan keras (salinan hitam/warna yang digeser tanpa blur). Dekor: coretan bergelombang, zigzag, grid titik, segitiga konfeti.
- **Palet:** Pastel `#f9c3d2`, `#a9e5d0`, `#cbb8f4`, `#fff0a6`, krem `#fff8ec`; primer magenta `#ff4f9b`, biru `#2b62ff`, kuning `#ffd02e`, teal `#00b2a0`, merah `#ff5a3c`; hitam `#111`.

### 28. `isometrik-pastel` (Berat: sedang)
- **Deskripsi:** Maket isometrik berwarna pastel dengan satu aksen koral dan orang-orang kecil, ditelusuri kamera dari ujung ke ujung. Cocok untuk alur proses dan sistem.
- **Gerak khas:** Ubin naik ke layar, benda muncul satu per satu dengan pantulan, lalu hidup: lampu berkedip, kipas berputar, kubus data mengalir, orang berjalan.
- **Teknik:** Proyeksi isometrik 30 derajat `iso(x,y,z) = [(x-y)*0.866, (x+y)*0.5 - z]`. Kotak tiga sisi dengan tiga nada dari satu warna (atas terang, kiri sedang, kanan gelap). Urutan gambar dari belakang ke depan menurut `x+y`. Orang kecil untuk skala.
- **Palet:** Pastel `#dbe3f6`, `#aab6e8`, `#8fd9bd`, `#ffd9cf`; satu aksen koral `#ff6b5b`; mint `#3ccf9a`; tinta `#2d3058`.

### 29. `manga` (Berat: sedang)
- **Deskripsi:** Halaman manga hitam-putih: panel miring, garis fokus, screentone, kata bunyi. Cocok untuk cerita dramatis dan mitos vs fakta.
- **Gerak khas:** Panel menghantam masuk berurutan sesuai arah baca (`slam`) dengan getar kamera singkat, patah-patah 12 langkah per detik.
- **Teknik:** Panel bercelah miring. Garis tinta kuas menipis di ujung. Garis fokus radial yang bergetar tiap dua langkah pada 12 fps. Screentone dari pattern titik/garis 45 derajat. Kata bunyi tebal miring dengan tepi putih (pakai kata bunyi Indonesia seperti `DUAR`, `DEG`, `KLIK`, `ZAAAN!` kecuali diminta katakana).
- **Palet:** Hitam `#111` dan putih `#fff` saja, dengan abu-abu hanya dari screentone.

### 30. `jam-kosmik-kertas` (Berat: sedang)
- **Deskripsi:** Jam busur kosmik bergaya kertas berlapis dengan tepi bergerigi halus dan line boil deterministik; cocok untuk astronomi, skala waktu, dan sains semesta.
- **Gerak khas:** Jarum/busur waktu berputar deterministik sesuai `t`, line boil berganti tiap ~0,25 dtk, dan kamera melakukan transisi halus antar fase waktu.
- **Teknik:** Canvas 2D dengan poligon kertas bertepi bergerigi halus, lapisan biru-teal kosmik, dan kalkulasi posisi deterministik berbasis waktu `t`.
- **Palet:** Biru kosmik `#081226`, `#1a3157`, `#3b76a6`, teal `#1e7c7a`, biru muda `#7fb0c9`, aksen hangat `#f7a24a`.

### 31. `blok-kota-3d` (Berat: berat)
- **Deskripsi:** Kota 3D blok ramai pada malam hari dengan pencahayaan gedung dan pergerakan kamera deterministik; cocok untuk kisah urban, kehidupan sehari-hari, dan dinamika kota.
- **Gerak khas:** Pergerakan kamera dan aktivitas kota dihitung deterministik dari `t` dengan seed tetap tanpa `Math.random` di jalur render.
- **Teknik:** Renderer 3D/Canvas deterministik (`renderAt(t)`) untuk adegan gedung, jalan, dan suasana malam hari.
- **Palet:** Latar malam nila/ungu gelap `#15163a` dengan sorotan cahaya jendela dan jalan kota.

### 32. `rumah-gadang-3d` (Berat: berat)
- **Deskripsi:** Diorama arsitektur 3D interaktif yang menyorot struktur dan ketahanan gempa; cocok untuk budaya nusantara, arsitektur, dan simulasi struktur.
- **Gerak khas:** Simulasi getaran/struktur dan sudut pandang diorama berjalan deterministik berdasarkan waktu `t`.
- **Teknik:** Model diorama arsitektur dengan pencahayaan hangat dan pergerakan kamera/struktur yang dapat di-scrub sesuai `t`.
- **Palet:** Nuansa kayu, tanah, dan pencahayaan hangat dengan latar gelap `#2a2622`.

### 33. `kertas-sobek-dongeng` (Berat: sedang)
- **Deskripsi:** Narasi fabel/cerita rakyat dengan potongan kertas sobek berlapis dan karakter ekspresif; cocok untuk dongeng anak dan cerita moral.
- **Gerak khas:** Karakter dan potongan kertas sobek muncul serta bergerak deterministik mengikuti alur cerita (`renderAt(t)`).
- **Teknik:** Canvas 2D dengan lapisan kertas bertekstur sobek, strip teks buram agar latar tidak bocor, dan karakter pencerita.
- **Palet:** Biru laut/malam `#0f1f30`, `#24476b`, `#30587f`, jingga/terakota `#f2a65a`, `#d9774a`, `#8e4a3c`.

### 34. `iris-fisika` (Berat: ringan-sedang)
- **Deskripsi:** Simulasi fisika mekanis roda bilah (iris) yang membelah dan memantulkan bola/partikel; cocok untuk eksperimen fisika, kinematika, dan simulasi.
- **Gerak khas:** Kinematika bilah iris membuka/menutup dan partikel/bola membelah serta memantul berdasarkan simulasi deterministik `renderAt(t)`.
- **Teknik:** Canvas 2D dengan simulasi berbasis seed tetap dan pembacaan snapshot pada detik `t`.
- **Palet:** Latar gelap `#0a0a0c` / `#09090b` dengan warna bola/partikel kontras (`#ff4fa3`, `#ffd21f`, `#2f6bff`, `#ff3b3b`, `#2fd25a`, `#22d3ee`).

### 35. `horor-jam-dua` (Berat: sedang)
- **Deskripsi:** Atmosfer gelap bernuansa lentera/kayu tua dengan retakan, debu jatuh, dan getaran ketukan deterministik; cocok untuk cerita misteri dan horor.
- **Gerak khas:** Retakan merambat, debu jatuh pasca-ketukan, dan getaran redaman eksponensial (`amp * e^(-14d) * sin(60d)`) yang deterministik.
- **Teknik:** Canvas 2D dengan tekstur dinding/kayu berlapis, retakan bercabang, partikel debu, dan pencahayaan hangat redup.
- **Palet:** Gelap `#0c1315`, cokelat kayu `#3a2a1c`, `#8b6b45`, abu `#5b6264`, cahaya lentera `#f29a3a` / `#ffc77a`.

### 36. `iklan-produk-sobok` (Berat: sedang)
- **Deskripsi:** Potongan foto produk dengan sobekan kertas tepi putih, sapuan cahaya jendela, dan animasi pantulan pegas; cocok untuk promosi produk dan iklan kreatif.
- **Gerak khas:** Elemen produk dan label masuk dengan pegas/pantulan serta gravitasi deterministik, disertai sapuan cahaya jendela dan kilau.
- **Teknik:** Canvas 2D dengan potongan tepi kertas bergerigi, pemetaan silinder/label, efek cahaya bergerak, dan kontrol `renderAt(t)`.
- **Palet:** Merah `#d7261e`, krem `#fff4e6`, kuning `#ffc83d`, hijau `#2e9e4f`, cokelat hangat `#5a2f14` / `#1a0f08`.

### 37. `struk-infografis` (Berat: ringan)
- **Deskripsi:** Infografis kertas struk/nota editorial dengan goresan pena terukur dan angka kalkulasi; cocok untuk finansial pribadi, pengeluaran, dan bedah biaya.
- **Gerak khas:** Garis struk, goresan pena, dan angka muncul bertahap secara deterministik sesuai waktu `t`.
- **Teknik:** Canvas 2D dengan kertas struk di atas meja dan goresan pena deterministik.
- **Palet:** Kertas krem `#fdf9ed` / `#f6f4e7`, meja `#e0d6bb`, tinta `#1d1d1b`, kuning `#f6d77a`, hijau `#2e9e5b`, merah `#c1272d`.
