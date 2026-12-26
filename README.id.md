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

Simulasi astronomi interaktif berbasis WebGL (**Three.js**) yang memvisualisasikan mekanika orbit Keplerian dari skala Tata Surya hingga struktur Galaksi Bima Sakti secara *real-time* dalam dua bahasa (**Indonesia / English**). Dilengkapi tekstur permukaan dan *shader* atmosfer prosedural, Bumi hybrid vektor dengan awan siklon & aurora, 8 planet utama, 16 planet katai, 40 satelit alami, 4 komet berekor ganda, 3 pengunjung antarbintang (**1I/ʻOumuamua**, **2I/Borisov**, dan **3I/ATLAS**), **12 wahana antariksa ikonik**, ribuan objek sabuk asteroid & TNO dengan zona bebas tabrakan (termasuk NEA **101955 Bennu** & **99942 Apophis**, asteroid biner **65803 Didymos** bersama **Dimorphos**, serta Centaur bercincin **10199 Chariklo** & **2060 Chiron**), **mode Perbandingan Ukuran (*Size Lineup*) interaktif**, serta peta 3D Galaksi Bima Sakti.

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

* **📏 Mode Perbandingan Ukuran / *Size Lineup* (`U`):** Menjajarkan diameter sejajar berdasar skala asli dengan rasio ukuran terhadap Bumi (*badge* otomatis): pilihan **Dengan Matahari (`25` objek, default: Matahari `109×` Bumi + 8 planet + 16 planet katai)**, **Planet & Katai (`24`)**, serta **8 Planet Saja**, lengkap dengan urutan *Besar ↔ Kecil*, navigasi `< Prev / Next >` berbasis *Spherical Log-Zoom* anti-tabrakan, geser bebas kursor/1 jari dengan efek *spring bounce* halus, pencahayaan studio 3/4 + kemunculan Matahari lembut, serta transisi masuk/keluar *seamless* kembali ke mode sebelumnya.
* **🌐 Dukungan Dwibahasa Real-Time (`ID / EN`), HUD Adaptif & Simpan Sesi Otomatis:** Pengalih bahasa instan antara **Bahasa Indonesia** dan **English** di antarmuka **Clear Obsidian Crystal Glass** tanpa tint warna (*Dark* / *Frosted Light*, **SF Pro / SF Mono** native di Apple dengan *fallback* **Inter / JetBrains Mono** di perangkat non-Apple), memakai tata letak **Adaptive Split** (*drawer* Navigasi Objek kiri + *bottom sheet* Kontrol Simulasi pure-GPU `translate3d` pada `≥ 640px`; dock bawah ringkas + pudar tepi *scroll* dua arah pada `< 640px`), panel telemetri, 97 entri katalog Tata Surya termasuk satelit, 16 entitas galaksi, 12 rasi bintang, tur sinematik (106 pemberhentian: 95 Tata Surya + 11 Galaksi), dan pencarian cepat (`/`) untuk 125 entri. Bahasa, tema HUD, seluruh setelan visual/*layer* (`Ultra SSAA`, batas vektor, opsi REC), serta **sesi terakhir** (mode aktif, objek/rasi fokus, sudut kamera, & kecepatan waktu / `LIVE`) tersimpan otomatis di `localStorage` (dan bersih kembali lewat tombol **Reset**).
* **🔍 Anti-Aliasing Bertingkat (`Ultra SSAA 2×`, `4× MSAA`, `GPU AA Lines` & `GLSL fwidth`):** **Default aktif `Ultra SSAA (2×)`** di desktop (`0× MSAA` + *4-tap RGSS downsample pass* gamma-akurat hingga 4K; **Firefox default `SMAAPass` dengan SSAA mati**, tetap bisa diaktifkan manual), mode hemat GPU **`4× MSAA` murni** di Desktop Chromium saat SSAA dimatikan, *fallback* `SMAAPass` otomatis untuk browser non-MSAA, garis orbit berbasis **quad GPU *screen-space* anti-aliased**, serta *in-shader* `fwidth()`/`dFdx`/`dFdy` specular AA, **filtering tekstur anisotropik 16× di desktop dan mobile** (dibatasi kemampuan GPU), lengkap dengan **indikator AA** di pojok kanan bawah dan badge **`IDLE` FPS** dinamis.
* **🎨 Identitas Warna Objek & Putar Bebas 360°:** Setiap objek Tata Surya, 5 asteroid utama + **101955 Bennu** + **99942 Apophis** + **65803 Didymos** + **10199 Chariklo** + **2060 Chiron** + Arrokoth (dengan Trojan tetap hijau), komet, 3 pengunjung antarbintang, 12 wahana, 12 rasi bintang, dan entitas Bima Sakti memiliki warna unik pada **label 3D, titik navigasi, dan garis orbit** di atas kaca HUD yang netral (*colorless*), dilengkapi **toggle Putar Objek Bebas 360°** di panel Telemetri serta penanda **Perihelion / Aphelion** dan **Barisenter Pluto–Charon** anti-oklusi.
* **🌍 Bumi Detail Hybrid (Vektor + Shader 3D):** Peta benua & garis pantai presisi berbasis TopoJSON (`countries-110m`, asinkron dengan *fallback* prosedural saat *offline*) lengkap dengan **toggle Batas Negara & Pantai (Vektor)** di panel Telemetri, siklus siang-malam dengan pita senja terminator, lampu kota keemasan, pantulan *sun-glint* samudra, **awan *3D spherical noise* berdetail kumulus/sirus halus dengan 4 cekungan siklon tropis musiman di samudra nyata**, ***distance-LOD GPU micro-detail & micro-normal* daratan/riak laut**, serta **Aurora Borealis & Australis** di kutub berbasis LOD jarak kamera agar tetap ringan.
* **☀️ Matahari & 7 Planet Utama Lainnya:** *Shader* plasma konvektif beranimasi dengan kemiringan sumbu 7,25° pada Matahari dan korona bola analitik bebas *flicker*, fitur geologi Merkurius (*Caloris Basin*, dataran *Borealis*, tebing *Rupes*, & kawah bercahaya), dek awan asam sulfat Venus bersuper-rotasi *retrograde* (~4 hari), ngarai *Valles Marineris* Mars organik, *Olympus Mons* & tudung es kutub *Planum Boreum* (*Chasma Boreale* & *Olympia Undae*) serta *Planum Australe* asimetris, **pita angin jet zonal *dual-phase* bebas distorsi** pada 4 planet raksasa (*Jupiter, Saturnus, Uranus* dengan badai metana, serta *Neptunus* bergaya Voyager 2 dengan *Great Dark Spot*, sirus pendamping, *Scooter*, & *Dark Spot 2*), *Great Red Spot*, siklon kutub Jupiter, heksagon kutub utara Saturnus, rotasi diferensial Keplerian pada cincin Saturnus, serta ***distance-LOD GPU micro-detail & micro-normal* relief** untuk dunia berbatu/es.
* **🌕 40 Satelit Alami & Bayangan Gerhana Analitik:** Mencakup Bulan (*lunar maria* & sinar kawah Tycho/Copernicus), Phobos, Deimos, **Dimorphos** (target tumbukan DART yang mengorbit Didymos), Amalthea plus 4 satelit Galilea, 9 satelit Saturnus (termasuk Titan beratmosfer, Hyperion yang rotasinya kacau, Iapetus dua warna, dan Phoebe *retrograde*), 5 satelit Uranus, 3 satelit Neptunus (Proteus, Triton *retrograde*, dan Nereid yang eksentrik), serta satelit planet katai (termasuk Ilmarë raksasa Varda yang berorbit sangat miring 77,4°) dengan diferensiasi fitur permukaan es (busur tektonik, *coronae* Miranda, rekonstruksi triaksial Hiʻiaka), bidang orbit ekuatorial, penguncian pasang surut (*tidal locking*), dan bayangan gerhana *real-time*.
* **❄️ 16 Planet Katai & Sistem Cincinnya:** **Ceres** (regolith gelap ala NASA Dawn, *Kerwan Basin*, ejekta *Haulani*, & Kawah *Occator* *Cerealia/Vinalia Faculae* halus), Orcus (*Anti-Pluto* + Vanth), Pluto (dengan 5 satelit: Charon, Styx, Nix, Kerberos, Hydra), Salacia (+ Actaea), Haumea (elipsoid triaksial berotasi 3,9 jam + cincin & 2 satelit), Quaoar (sistem cincin ganda di luar batas Roche + Weywot), Makemake (+ MK2), Gonggong (+ Xiangliu), Eris (inklinasi 44° + Dysnomia), Sedna, **307261 Máni** *(dulu 2002 MS4, resmi dinamai 2025)*, **20000 Varuna** (Cubewano merah berotasi cepat 6,3 jam), **174567 Varda** (biner klasik panas merah moderat + Ilmarë raksasa berorbit 77,4°), **28978 Ixion** (plutino gelap resonan 3:2), **2017 OF201** (orbit ekstrem ~24.300 tahun hingga ~1.635 SA), serta **2012 VP113** (sednoid Awan Oort dalam), bersama **Centaur bercincin ganda 10199 Chariklo**, **asteroid-komet bercincin tiga 2060 Chiron**, **NEA 101955 Bennu**, **asteroid Aten 99942 Apophis**, dan **asteroid dekat Bumi biner 65803 Didymos** bersama Dimorphos dan wahana Hera milik ESA.
* **☄️ 4 Komet Ikonik Berekor Ganda Dinamis & 3 Pengunjung Antarbintang:** *1P/Halley* (orbit *retrograde* 162,3°), *C/1995 O1 (Hale-Bopp)* (orbit polar 89,4°), *2P/Encke*, dan *67P/Churyumov-Gerasimenko* (inti berlobus ganda) dengan koma bercahaya serta ekor ion biru dan ekor debu yang memanjang otomatis saat mendekati perihelion, ditemani tiga pengunjung antarbintang terkonfirmasi pada lintasan hiperbolik: *1I/ʻOumuamua* (berputar jungkir balik, berbentuk pipih seperti pancake, dan tanpa koma), *2I/Borisov* (komet aktif kaya karbon monoksida), dan *3I/ATLAS* (koma didominasi karbon dioksida dengan jet sempit mengarah ke Matahari / anti-ekor).
* **🛰️ 12 Wahana Antariksa Ikonik (3D Prosedural, terurut dari Matahari):** *Parker Solar Probe* menembus korona, **BepiColombo (MPO)** berbalut keramik putih & **BepiColombo Mio (MMO)** oktagonal berputar di orbit polar Merkurius, *James Webb Space Telescope (JWST)* dengan 5 lapis perisai Kapton & 18 cermin emas di L2, **International Space Station (ISS)** di orbit rendah Bumi (`51,64°` prograde Barat→Timur) dengan rangka 109 m, 8 sayap surya tembaga-emas & kubah *Cupola*, **Mars Reconnaissance Orbiter (MRO)** dengan antena 3 m & teleskop HiRISE di orbit polar Mars, **Hera milik ESA** yang terbang mengikuti busur hiperbolik *bowtie* 13–25 km dari Didymos untuk memeriksa lokasi tumbukan DART bersama CubeSat Juventas & Milani, *Juno* pada orbit polar Jupiter, *Cassini–Huygens* mengitari cincin Saturnus, serta *New Horizons* (~66,2 SA), *Voyager 2* (~144,5 SA), dan *Voyager 1* (~173 SA) menuju ruang antarbintang.
* **🪨 Populasi Sabuk & TNO (`InstancedMesh` Halus):** Simulasi hingga 9.800 objek Sabuk Asteroid Utama (termasuk 4 Vesta, 2 Pallas, 3 Juno, 16 Psyche, 10 Hygiea), Trojan Jupiter (L4 & L5), Sabuk Kuiper (termasuk objek kontak-biner Arrokoth), dan *Scattered Disc* (membentang hingga aphelion **2017 OF201** ~1.635 SA) dengan geometri terindeks *smooth normals* serta **zona bebas tabrakan** di sekitar objek fokus & lensa kamera.
* **✨ 12 Rasi Bintang Bola Langit:** Proyeksi koordinat langit nyata (RA/Dec) untuk *Orion, Ursa Major, Cassiopeia, Crux, Scorpius, Cygnus, Leo, Taurus, Canis Major, Lyra, Aquila,* dan *Gemini* yang ikut berotasi `60,2°` di mode Heliks, lengkap dengan warna khas tiap rasi yang dapat diklik untuk inspeksi astronomi beserta navigasi `Prev / Next / Exit`.
* **⏱️ Sinkronisasi LIVE Real-Time, Simulasi Waktu (`Arc Jog-Shuttle`), Tur Sinematik & Cam Bar:** Tombol **LIVE (`REAL RATE`)** meluncurkan 77 objek tersinkron (39 objek heliosentris: 8 planet + 16 planet katai + 11 asteroid/KBO + 4 komet; efemeris J2000, ditambah fase Bulan, 35 fase satelit (29 satelit planet dan Pluto dari Phobos sampai Hydra, plus 6 satelit planet katai: Vanth, Actaea, Namaka, Hiʻiaka, Weywot, dan Xiangliu), serta fase perihelion/perijove Parker dan Juno), dan rotasi siang-malam Bumi (UTC) ke posisi langit saat ini sekaligus menggerakkan seluruh **40 satelit alami & 7 wahana pengorbit** (`ISS`, `MRO`, `BepiColombo MPO/Mio`, `Parker`, `Juno`, `Cassini`) pada **laju orbit sideris nyatanya**, dengan Hera mengikuti busur *bowtie* di Didymos, di dalam bilah **Simulasi Waktu / Time Control**, disertai *default* laju **`2,0 hari/dtk` (`0.0x`)**, **chip laju lambat (`1 mnt`, `1 jam`, `6 jam`, `1 hari`, `2 hari`)** + tangga kontrol `<< / >>`, tur kamera otomatis lintas bab, pencarian cepat, dan kapsul **Cam Bar** dengan **6 *preset* sudut kamera pelacakan** (**Sisi Siang** & **Belakang** terkunci mengikuti orbit Matahari, **Sinematik** 3/4 sisi siang bebas rotasi, serta fokus **Atmosfer** otomatis untuk wahana).
* **🧭 Kutub Rotasi IAU & Fase Spin Meridian Utama:** Kedelapan planet dan Pluto memakai **arah kutub terukur IAU WGCCRE (RA/Dec)**, jadi bidang cincin, orbit ekuatorial satelit, dan kemiringan sumbu berada di orientasi aslinya, dan **mode LIVE mengatur fase spin tiap planet dari meridian utama IAU (W = W0 + Wdot × hari sejak J2000)**, menempatkan fitur permukaan seperti Great Red Spot dan Valles Marineris di bujur sebenarnya untuk tanggal hari ini. Orbit satelit-satelit utama memakai **elemen rata-rata asli JPL SSD**, dan kutub asteroid berasal dari pengukuran (**Dawn** untuk Ceres dan Vesta, **OSIRIS-REx** untuk Bennu, **New Horizons** untuk Arrokoth, kutub cincin untuk Chariklo dan Chiron).
* **🎬 Perekam Klip Video Full HD WebCodecs (`V`) & Foto Kanvas 3D 1-Klik (`P`) + Mode Anti-Drop:** Tangkap kanvas 3D langsung tanpa HUD — baik **foto PNG instan** (tombol **Foto** / `P`) maupun **video MP4** (**REC** / `V`, dengan garis orbit & *noise* sabuk asteroid otomatis tersembunyi kecuali diaktifkan atau saat memfokuskan asteroid/Kuiper) dalam format **Screen (`Layar Penuh`)**, **16:9 Full HD (`1920×1080`)**, atau **9:16 Vertikal / Reels (`1080×1920`)** pada **30 FPS / 60 FPS** dengan penamaan file otomatis berbahasa Inggris sesuai objek (`<object>-...png` / `.mp4`), **Desktop Web Worker offload**, pacing VSync hybrid *CFR/VFR* anti-skip, kompatibilitas *Mobile Main-Thread* (*even-dimension crop*), dan opsi **Anti-Drop (Kunci FPS)**.
* **📏 Penggaris Jarak & Waktu Cahaya 3D (`X`):** Ukur jarak fisika nyata (**SA / km**) dan waktu tempuh cahaya 1 arah secara *real-time* antara 2 objek Tata Surya mana saja (Matahari, planet, planet katai, 40 satelit, komet, pengunjung antarbintang, asteroid, maupun wahana) dari tombol header atau panel Telemetri, lengkap dengan **sinyal pulang-pergi (RTT)** otomatis saat melibatkan wahana antariksa.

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

* **Three.js (`v0.187.0`)**: Rendering 3D WebGL2, *custom GLSL shaders*, `InstancedMesh`, *depth-buffer* dinamis *anti-flicker*, garis *screen-space* GPU anti-aliased, LOD berbasis jarak kamera, serta post-processing **`Ultra SSAA (2×)` RGSS (default desktop, kecuali Firefox) + `4× MSAA` (SSAA OFF Chromium) + `GLSL fwidth` AA + `SMAAPass` (non-MSAA, default Firefox) + filtering tekstur anisotropik 16× + `UnrealBloomPass`**
* **TopoJSON (`world-atlas@2/countries-110m`)**: Data batas negara & garis pantai Bumi dengan decoder *zero-dependency* dan *fallback* prosedural
* **Tailwind CSS**: Tata letak antarmuka HUD responsif bergaya **Clear Obsidian Crystal Glass** (*tema Gelap Obsidian / Terang Frosted Ice*, tata letak *Adaptive Split* dengan *bottom sheet* pure-GPU `translate3d`, tepian pill *inner-hairline* anti-*wash-out*, slider *Luminous Touch Halo*, sakelar *Jelly Stretch* taktil, serta animasi popup 1-lapis `0.24s` bebas *flicker*) memakai **SF Pro / SF Mono** native di Apple dan *fallback* **Inter / JetBrains Mono** di Desktop, Mobile Portrait & Landscape
* **WebCodecs (`VideoEncoder` + `mp4-muxer`) & `MediaRecorder`**: Perekaman video MP4 langsung dari kanvas WebGL beresolusi Full HD

---

## 📚 Referensi Ilmiah

* **NASA JPL Solar System Dynamics (SSD) & Horizons:** Elemen orbit J2000, periode rotasi, kemiringan sumbu, serta parameter fisik planet, satelit alami, asteroid utama, dan komet.
* **IAU Working Group on Cartographic Coordinates and Rotational Elements (WGCCRE):** Arah kutub rotasi (RA/Dec) dan elemen meridian utama (W0/Wdot) untuk planet dan Pluto.
* **IAU Minor Planet Center (MPC):** Klasifikasi planet katai/TNO (termasuk grup Plutino, Cubewano, Scattered Disc, dan Sednoid) pembaruan jumlah satelit resmi (Saturnus `274`, Uranus `29`, Jupiter `95`), serta elemen orbit hiperbolik pengunjung antarbintang 1I/ʻOumuamua, 2I/Borisov, dan 3I/ATLAS.
* **NASA / ESA / JAXA Mission Archives:** Data teknis wahana, lintasan, dan status misi terkini (*Parker Solar Probe, BepiColombo MPO & Mio, JWST, ISS, MRO, Hera, Juno, Cassini–Huygens, New Horizons, Voyager 1 & 2*), ditambah hasil tumbukan DART milik NASA pada sistem Didymos–Dimorphos.
* **GRAVITY Collaboration, Event Horizon Telescope (EHT), Fermi/eROSITA & ESA Gaia:** Parameter massa dan horizon peristiwa *Sagittarius A\**, struktur spiral *SBbc* Bima Sakti, kinematika Matahari di *Orion–Cygnus Spur*, serta lobus *Fermi & eROSITA*.
* **IAU & Katalog Hipparcos–Gaia:** Proyeksi koordinat langit (RA/Dec) dan magnitudo tampak bintang-bintang utama pada 12 rasi bintang.

> [!NOTE]
> **Catatan Skala Visual:** Demi keterbacaan di satu kanvas 3D, jarak orbit luar, eksentrisitas ekstrem, serta lintasan hiperbolik antarbintang (seperti komet, Sedna, 1I/ʻOumuamua, 2I/Borisov, 3I/ATLAS, dan wahana antar-bintang) dikompresi secara visual, sedangkan seluruh angka pada panel telemetri dan rasio diameter di mode **Perbandingan Ukuran (*Size Lineup*)** merujuk pada data astrofisika sebenarnya.
