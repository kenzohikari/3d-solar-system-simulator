# 🌌 Simulator Tata Surya & Bima Sakti 3D

🌐 **Bahasa:** [English](README.md) | **Bahasa Indonesia**

![Three.js](https://img.shields.io/badge/Three.js-v0.187.0-0a84ff?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-SSAA_2x_%2B_4x_MSAA_%2B_Bloom-38bdf8?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Clear_Obsidian_Glass_HUD-1e293b?style=flat-square&logo=tailwindcss&logoColor=white)
![Bilingual](https://img.shields.io/badge/Language-ID%20%2F%20EN-10b981?style=flat-square)
![Video Recorder](https://img.shields.io/badge/Recorder-WebCodecs%20MP4-f43f5e?style=flat-square)

![Mode Heliosentris (0°)](assets/helio.png)
*Mode Heliosentris (`0°`): Tata Surya klasik dengan bidang ekliptika datar*

![Mode Heliks Galaktik (60,2°)](assets/helical.png)
*Mode Heliks Galaktik (`60,2°`): lintasan pusaran heliks 3D melintasi ruang antarbintang*

![Peta Galaksi Bima Sakti (SBbc)](assets/milkyway.png)
*Peta Galaksi Bima Sakti (`SBbc`): hingga 75.000 bintang & 7 galaksi satelit*

Simulasi interaktif berbasis **Three.js** (WebGL) tentang mekanika orbit Kepler, dari Tata Surya sampai Galaksi Bima Sakti, dalam **Bahasa Indonesia** atau **English**.

Isinya 8 planet, 16 planet katai, 39 satelit alami, 4 komet berekor ganda, **11 wahana antariksa**, objek antarbintang **1I/ʻOumuamua**, serta ribuan asteroid dan objek trans-Neptunus, termasuk **99942 Apophis**, **101955 Bennu**, **2060 Chiron**, dan **10199 Chariklo** yang bercincin ganda. Permukaan dan atmosfernya dibuat dengan shader, dan Bumi dilengkapi garis pantai vektor, awan siklon, serta aurora. Kamu juga bisa membandingkan ukuran lewat **Size Lineup** atau menjelajahi peta galaksi 3D.

🔗 [**Live Demo**](https://3d-solar-system-simulator.vercel.app/)

> [!TIP]
> Pilih planet atau wahana mana saja lalu tekan **`6`** (atau klik **Atmosfer**) untuk mengintip lengkung cakrawala & atmosfer dari orbit rendah, tekan **`U`** untuk membuka **Mode Perbandingan Ukuran (*Size Lineup*)**, klik ganda (*double click/tap*) pada objek atau ruang angkasa untuk *zoom* cerdas, atau tekan **`H`** untuk masuk ke **Mode Sinematik** tanpa HUD.

---

## 🚀 Tiga Mode Referensi Kosmik (`M`)

1. **☀️ Mode Heliosentris (Ekliptika 0°):** Tampilan klasik berpusat pada Matahari dengan bidang ekliptika datar untuk mengamati resonansi orbit, inklinasi, rotasi sideris maupun *retrograde*, gerhana, penanda Perihelion/Aphelion, dan sistem satelit tiap planet.
2. **🌀 Mode Heliks Galaktik (Kemiringan 60,2°):** Memvisualisasikan pergerakan Tata Surya yang melaju ~230 km/detik melintasi ruang antarbintang, menarik seluruh 8 planet dalam lintasan pusaran heliks silindris 3D berwarna (bebas ujung lancip/*cusp-free* pada `Helical Speed ≥ 1,0×`), arus bintang antarbintang, opsi osilasi vertikal galaktik (*Galactic Wave*), serta bola rasi bintang yang ikut miring `60,2°` sejajar bidang ekliptika. Saat mengunci objek, pindah **Heliosentris ↔ Heliks** tetap mempertahankan fokus kamera pada objek tersebut.
3. **🌌 Mode Peta Galaksi Bima Sakti (SBbc):** Simulasi hingga 75.000 bintang yang berotasi diferensial (**searah jarum jam dilihat dari Kutub Utara Galaksi**, dengan lengan spiral *trailing*) bergaya visual **ESA/Gaia DR3** (inti krem-emas & bintang ***Galactic Bar* berorbit elips `x1` dinamis**, gradasi cakram hangat ke kelabu-perak lembut, filamen pita debu, serta 4 lengan spiral *flocculent* seimbang: *Perseus, Scutum-Centaurus, Sagittarius-Carina, Norma*), *Orion-Cygnus Spur*, *Sagittarius A\**, gugus bola *Omega Centauri*, **lobus sinar-gamma/sinar-X *Fermi & eROSITA* (*false-color*)**, serta 7 galaksi satelit (*LMC, SMC, Sagitarius, Sculptor, Draco, Ursa Minor, Fornax*) dengan kontrol tampil/sembunyi terpisah.

> Transisi antar mode menggunakan **Spherical Log-Zoom**, kurva *sine-Hermite* yang sinkron dengan skala eksponensial, serta redaman kecepatan otomatis saat `Time Speed` tinggi agar perpindahan tetap mulus tanpa sentakan.

---

## ✨ Fitur Utama

### 📏 Size Lineup (`U`)
- Menjajarkan benda langit sesuai skala diameter aslinya, lengkap dengan rasio terhadap Bumi.
- Ada tiga pilihan: Dengan Matahari (25 objek: Matahari 109× Bumi, 8 planet, 16 planet katai), Planet & Katai (24), dan 8 Planet.
- Urutkan dari besar ke kecil, pindah lewat Prev dan Next, atau geser langsung.

### 🌐 Tampilan dan Bahasa
- Bisa ganti Indonesia atau English kapan saja, dengan tema gelap atau terang.
- Tata letaknya menyesuaikan layar: panel samping dan panel bawah di layar lebar, dock ringkas di HP.
- Panel telemetri memuat 92 planet, satelit, dan benda kecil, 16 objek galaksi, serta 12 rasi bintang.
- Cari objek dengan `/`. Setelan dan sesi terakhir tersimpan di browser, dan bisa dihapus lewat Reset.

### 🔍 Anti-Aliasing
- Ultra SSAA (2×) aktif secara default di desktop. Firefox memakai SMAA, tapi SSAA tetap bisa dinyalakan.
- Kalau SSAA dimatikan, Chromium desktop pindah ke 4× MSAA supaya GPU lebih ringan.
- Indikator di pojok bawah menunjukkan mode yang aktif dan frame rate.

### 🎨 Warna dan Inspeksi
- Planet, asteroid penting, komet, wahana, dan rasi punya warna sendiri di label, titik navigasi, dan garis orbit.
- Objek yang sedang difokuskan bisa diputar bebas, dengan penanda perihelion dan aphelion.
- Barisenter Pluto-Charon bisa dipilih tersendiri.

### 🌍 Bumi
- Garis pantai dan batas negara berbentuk vektor yang bisa dimatikan.
- Batas siang dan malam, lampu kota, pantulan Matahari di laut, serta aurora di kedua kutub.
- Awan 3D dengan empat wilayah siklon musiman, plus detail permukaan tambahan saat didekati.

### ☀️ Matahari dan Planet
- Matahari dengan plasma beranimasi dan korona.
- Bentang alam seperti Caloris Basin di Merkurius, Valles Marineris dan Olympus Mons di Mars, serta kedua tudung es kutubnya.
- Venus punya lapisan awan cepat yang berputar terbalik. Planet raksasa punya pita awan yang bergerak, termasuk Bintik Merah Besar Jupiter dan heksagon kutub Saturnus.

### 🌕 39 Satelit Alami
- Bulan, Phobos, Deimos, empat satelit Galilea, dan Amalthea.
- 9 satelit Saturnus (termasuk Titan, Iapetus dengan punggungannya, Hyperion, dan Phoebe), 5 satelit Uranus, dan 3 satelit Neptunus.
- Satelit planet katai, termasuk Ilmarë dan Hiʻiaka.
- Penguncian pasang surut dan bayangan gerhana real-time.

### ❄️ 16 Planet Katai
- Ceres, Orcus, Pluto, Salacia, Haumea, Quaoar, Makemake, Gonggong, Eris, dan Sedna.
- 307261 Máni (dulu 2002 MS4, diberi nama pada 2025), 20000 Varuna, 2017 OF201, 174567 Varda, 28978 Ixion, dan 2012 VP113.
- Ada juga Centaur 2060 Chiron dan 10199 Chariklo, serta asteroid dekat Bumi 99942 Apophis dan 101955 Bennu.

### ☄️ Komet dan 1I/ʻOumuamua
- Halley, Hale-Bopp, Encke, dan 67P/Churyumov-Gerasimenko, dengan ekor yang memanjang saat mendekati perihelion.
- 1I/ʻOumuamua, objek antarbintang pertama yang terkonfirmasi, di lintasan hiperboliknya (e = 1,201, perihelion 0,255 SA, inklinasi 122,74°).

### 🛰️ 11 Wahana Antariksa
- Urut dari Matahari: Parker Solar Probe, BepiColombo (MPO dan Mio), JWST, ISS, Mars Reconnaissance Orbiter, Juno, Cassini-Huygens, New Horizons, Voyager 2, dan Voyager 1.

### 🪨 Sabuk dan Rasi Bintang
- Ribuan objek di sabuk asteroid, Trojan Jupiter, Sabuk Kuiper, dan Scattered Disc, yang tidak menabrak kamera atau target.
- 12 rasi bintang yang bisa diklik, di koordinat langit aslinya.

### ⏱️ Waktu, Tur, dan Kamera
- Mode LIVE memindahkan Tata Surya ke posisi langit hari ini, dengan laju orbit asli untuk 39 satelit dan 7 wahana pengorbit.
- Kecepatan default 2 hari per detik, dengan pilihan lambat dari 1 menit sampai 2 hari.
- Tur terpandu berisi 101 pemberhentian (90 Tata Surya, 11 Galaksi).
- Enam sudut kamera pelacakan, termasuk pandangan atmosfer dari orbit rendah.

### 🎬 Foto dan Video
- Ambil foto PNG dengan `P` atau rekam video MP4 dengan `V`, tanpa tampilan antarmuka di hasilnya.
- Pilih layar penuh, 1920×1080, atau 1080×1920, pada 30 atau 60 FPS.
- Anti-Drop mengunci frame rate selama merekam.

### 📐 Penggaris Jarak (`X`)
- Mengukur jarak dan waktu tempuh cahaya antara dua objek mana pun di Tata Surya.
- Untuk wahana, waktu sinyal pulang-pergi juga ditampilkan.

---

## 🎮 Kontrol Navigasi & Pintasan Keyboard

> Semua pintasan keyboard langsung aktif kembali secara otomatis setelah menggeser *slider* di panel kontrol tanpa perlu mengklik layar terlebih dahulu.

| Aksi | Mouse / Layar Sentuh | Pintasan Keyboard |
| :--- | :--- | :--- |
| **Putar Kamera (Orbit)** | Klik Kiri / Geser 1 Jari | - |
| **Geser Bebas (Pan)** | Klik Kanan • `Shift`/`Spasi` + Klik Kiri • Klik Tengah • 2 Jari | `W` `A` `S` `D` / Panah + `Q` `E` (+ `Shift` 2,5×) |
| **Zoom Dekat / Jauh** | Scroll Mouse • Cubit 2 Jari • **Double Klik / Double Tap** | `+` / `-` |
| **Fokus & Lacak Objek** | Klik Objek 3D / Label Nama / Pil Bawah | `1` - `6` (Ubah Sudut Kamera Follow & Atmosfer) |
| **Mode Perbandingan Ukuran (*Size Lineup*)** | Switch **Perbandingan Ukuran** • Geser Kursor/1 Jari • `<` `>` | `U` |
| **Mode Free Cam** | Tombol **Free Cam** (geser bebas 1 jari/klik kiri) | `G` |
| **Pusatkan Tanpa Reset Zoom** | - | `C` / `Home` |
| **Ganti Mode Referensi** | Tombol **Heliosentris / Heliks 60° / Bima Sakti** | `M` |
| **Jeda / Lanjutkan Waktu** | Tombol Play/Pause | `Spasi` |
| **Pencarian Cepat Objek** | Tombol **Cari / Search** | `/` atau `Ctrl+K` / `Cmd+K` |
| **Penggaris Jarak & Waktu Cahaya** | Tombol **Ukur / Ruler** / Panel Telemetri | `X` |
| **Ikuti / Lepas Tata Surya** | Tombol **Ikuti Tata Surya** (Mode Bima Sakti) | `F` |
| **Zoom Out / Tampilan Penuh** | Tombol **Zoom Out** | `R` |
| **Lepas Fokus / Keluar Mode Inspeksi** | Tombol **Release** / **Exit** / **Keluar** | `Esc` |
| **Mode Sinematik (Sembunyi HUD)** | Tombol **Sinematik / Cinematic** | `H` |
| **Mulai / Hentikan Rekam Video** | Tombol **REC** -> **Mulai Rekam** | `V` |
| **Ambil Foto Kanvas 3D (PNG)** | Tombol **Foto** (atau **REC** -> **Ambil Foto**) | `P` |
| **Layar Penuh (Fullscreen)** | Tombol **Layar Penuh / Fullscreen** | `L` |
| **Ganti Bahasa (`ID / EN`)** | Tombol **`ID` / `EN`** di pojok kanan atas | - |
| **Buka Panduan Kontrol** | Tombol `?` | `?` |

---

## 💻 Cara Menjalankan Secara Lokal

Proyek ini berbentuk **single-file HTML** tanpa proses *build* atau instalasi dependensi lokal. Namun, karena memakai `<script type="module">` dan API perekam **WebCodecs**, jalankan melalui server HTTP lokal (bukan klik dua kali via `file://`) dengan salah satu cara berikut:

1. **Unduh / Clone Repositori:**
   ```bash
   git clone https://github.com/kenzohikari/3d-solar-system-simulator.git
   cd 3d-solar-system-simulator
   ```
2. **Jalankan Server HTTP Lokal** *(pilih salah satu)*:
   - **Python 3:**
     ```bash
     python -m http.server 8080
     ```
   - **Node.js:**
     ```bash
     npx serve -p 8080
     ```
   - **VS Code:** Instal ekstensi **Live Server**, lalu klik kanan pada `index.html` -> **Open with Live Server**.
3. **Buka di Browser:**
   Akses `http://localhost:8080/` di browser modern yang mendukung **WebGL2** (Chrome, Edge, Brave, Firefox, atau Safari).

> [!NOTE]
> Memerlukan koneksi internet pada pemuatan pertama untuk mengambil modul **Three.js** (`cdn.jsdelivr.net`), **Tailwind CSS**, dan data batas negara TopoJSON (`world-atlas`). Jika data peta vektor tidak terjangkau, bentuk benua otomatis beralih ke generator prosedural *offline*.

---

## 🛠️ Teknologi yang Digunakan

* **Three.js (`v0.187.0`)**: Rendering 3D WebGL2, *custom GLSL shaders*, `InstancedMesh`, *depth-buffer* dinamis *anti-flicker*, garis *screen-space* GPU anti-aliased, LOD berbasis jarak kamera, serta post-processing **`Ultra SSAA (2×)` RGSS (default desktop, kecuali Firefox) + `4× MSAA` (SSAA OFF Chromium) + `GLSL fwidth` AA + `SMAAPass` (non-MSAA, default Firefox) + `UnrealBloomPass`**
* **TopoJSON (`world-atlas@2/countries-110m`)**: Data batas negara & garis pantai Bumi dengan decoder *zero-dependency* dan *fallback* prosedural
* **Tailwind CSS**: Tata letak antarmuka HUD responsif bergaya **Clear Obsidian Crystal Glass** (*tema Gelap Obsidian / Terang Frosted Ice*, tata letak *Adaptive Split* dengan *bottom sheet* pure-GPU `translate3d`, tepian pill *inner-hairline* anti-*wash-out*, slider *Luminous Touch Halo*, sakelar *Jelly Stretch* taktil, serta animasi popup 1-lapis `0.24s` bebas *flicker*) memakai **SF Pro / SF Mono** native di Apple dan *fallback* **Inter / JetBrains Mono** di Desktop, Mobile Portrait & Landscape
* **WebCodecs (`VideoEncoder` + `mp4-muxer`) & `MediaRecorder`**: Perekaman video MP4 langsung dari kanvas WebGL beresolusi Full HD
* **Detail rendering**: downsample RGSS 4-tap hingga 4K, garis orbit anti-aliased di *screen-space*, specular AA dengan `fwidth()`, *bottom sheet* GPU `translate3d`
* **Detail perekaman**: Web Worker di desktop, pacing frame hybrid CFR/VFR, encoding *main-thread* berdimensi genap di HP

---

## 📚 Referensi Ilmiah

* **NASA JPL Solar System Dynamics (SSD) & Horizons:** Elemen orbit J2000, periode rotasi, kemiringan sumbu, serta parameter fisik planet, satelit alami, asteroid utama, dan komet.
* **IAU Minor Planet Center (MPC):** Klasifikasi planet katai/TNO (termasuk grup Plutino, Cubewano, Scattered Disc, dan Sednoid) serta pembaruan jumlah satelit resmi (Saturnus `274`, Uranus `29`, Jupiter `95`).
* **NASA / ESA / JAXA Mission Archives:** Data teknis wahana, lintasan, dan status misi terkini (*Parker Solar Probe, BepiColombo MPO & Mio, JWST, ISS, MRO, Juno, Cassini–Huygens, New Horizons, Voyager 1 & 2*).
* **GRAVITY Collaboration, Event Horizon Telescope (EHT), Fermi/eROSITA & ESA Gaia:** Parameter massa dan horizon peristiwa *Sagittarius A\**, struktur spiral *SBbc* Bima Sakti, kinematika Matahari di *Orion–Cygnus Spur*, serta lobus *Fermi & eROSITA*.
* **IAU & Katalog Hipparcos–Gaia:** Proyeksi koordinat langit (RA/Dec) dan magnitudo tampak bintang-bintang utama pada 12 rasi bintang.

> [!NOTE]
> **Catatan Skala Visual:** Demi keterbacaan di satu kanvas 3D, jarak orbit luar serta eksentrisitas ekstrem (seperti komet, Sedna, dan wahana antar-bintang) dikompresi secara visual, sedangkan seluruh angka pada panel telemetri dan rasio diameter di mode **Perbandingan Ukuran (*Size Lineup*)** merujuk pada data astrofisika sebenarnya.
