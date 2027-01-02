# 🌌 Simulator Tata Surya & Galaksi Bima Sakti 3D

🌐 **Bahasa:** [English](README.md) | **Bahasa Indonesia**

![Three.js](https://img.shields.io/badge/Three.js-v0.188.0-0a84ff?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-SSAA_2x_%2B_MSAA_4x%2F2x_%2B_Bloom-38bdf8?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Clear_Obsidian_Glass_HUD-1e293b?style=flat-square&logo=tailwindcss&logoColor=white)
![Bilingual](https://img.shields.io/badge/Language-EN%20%2F%20ID-10b981?style=flat-square)
![Video Recorder](https://img.shields.io/badge/Recorder-WebCodecs%20MP4-f43f5e?style=flat-square)

![Mode Heliosentris (0°)](assets/helio.png)
*Mode Heliosentris (`0°`): tata surya klasik di bidang ekliptika yang datar*

![Mode Heliks Galaksi (60.2°)](assets/helical.png)
*Mode Heliks Galaksi (`60.2°`): lintasan heliks 3D menembus ruang antarbintang*

![Peta Galaksi Bima Sakti (SBbc)](assets/milkyway.png)
*Peta Galaksi Bima Sakti (`SBbc`): sampai 75.000 bintang & 7 galaksi katai satelit*

Simulasi astronomi WebGL interaktif (**Three.js**) yang memvisualkan mekanika orbit Kepler dari skala Tata Surya sampai Galaksi Bima Sakti secara real time, dengan dukungan dua bahasa penuh (**Inggris / Indonesia**). Fiturnya meliputi tekstur permukaan prosedural dan shader atmosfer, Bumi vektor hibrida dengan awan siklon dan aurora, 8 planet utama, 16 planet katai, 40 satelit alami, 6 komet berekor ganda, 3 pengunjung antarbintang (**1I/ʻOumuamua**, **2I/Borisov**, dan **3I/ATLAS**), **12 wahana ikonik**, ribuan benda Sabuk Asteroid dan TNO dengan zona bebas tabrakan (termasuk NEA **101955 Bennu**, **99942 Apophis**, dan asteroid biner **65803 Didymos** dengan bulannya **Dimorphos**, plus Centaur bercincin **10199 Chariklo** dan **2060 Chiron**), **mode perbandingan Size Lineup interaktif**, dan peta 3D Galaksi Bima Sakti.

🔗 [**Demo Langsung**](https://3d-solar-system-simulator.vercel.app/)

❤️ **Dukung:** [Saweria (Indonesia)](https://saweria.co/ghifadhil) · [Ko-fi (Internasional)](https://ko-fi.com/ghifadhil)

> [!TIP]
> Pilih planet atau wahana apa pun lalu tekan **`6`** (atau klik **Atmosfer**) buat melihat kelengkungan horizon dan pijar atmosfer dari orbit rendah, tekan **`U`** buat membuka mode perbandingan **Size Lineup**, klik dua kali / ketuk dua kali benda apa pun atau ruang kosong buat zoom pintar, atau tekan **`H`** buat masuk **Mode Sinematik** tanpa HUD.

---

## 🚀 Tiga Mode Referensi Kosmik (`M`)

1. **☀️ Mode Heliosentris (Ekliptika 0°):** Tampilan klasik berpusat di Matahari dengan bidang ekliptika datar buat memeriksa resonansi orbit, inklinasi, rotasi sideris vs retrograde, gerhana, penanda Perihelion/Aphelion, dan sistem bulan planet.
2. **🌀 Mode Heliks Galaksi (Kemiringan 60.2°):** Memvisualkan Tata Surya yang melaju ~230 km/detik menembus ruang antarbintang, menarik 8 planet mengikuti jalur heliks silindris 3D berkode warna (bebas cusp di `Kecepatan Heliks ≥ 1.0×`), aliran bintang antarbintang, osilasi vertikal galaksi opsional (*Galactic Wave*), dan bola rasi bintang yang miring `60.2°` mengikuti ekliptika. Saat mengunci target, pindah **Heliosentris ↔ Heliks** tetap menjaga fokus kamera di objek itu.
3. **🌌 Mode Peta Galaksi Bima Sakti (SBbc):** Mensimulasikan sampai 75.000 bintang dalam rotasi diferensial (**searah jarum jam dilihat dari Kutub Galaksi Utara**, dengan lengan spiral trailing) bergaya **ESA/Gaia DR3** (inti krem-emas hangat & **Palang Galaksi orbit elips `x1` dinamis**, gradien cakram luar perunggu ke slate, jalur debu berfilamen, dan 4 lengan spiral *flocculent* seimbang: *Perseus, Scutum-Centaurus, Sagittarius-Carina, Norma*), *Orion-Cygnus Spur*, *Sagittarius A&#42;*, *Omega Centauri*, **lobus sinar gamma/X-ray *Fermi & eROSITA* opsional (*false-color*)**, dan 7 galaksi katai satelit (*LMC, SMC, Sagittarius dSph, Sculptor, Draco, Ursa Minor, Fornax*) dengan toggle visibilitas masing-masing. Balik dari mode Galaksi akan memulihkan mode Tata Surya terakhir kamu (**Heliosentris** atau **Heliks**), dan pilihan itu tersimpan bareng sesi.

> Transisi mode memakai **Spherical Log-Zoom** dan kurva easing *sine-Hermite* yang sinkron dengan pergeseran skala eksponensial, dengan peredaman kecepatan otomatis saat `Kecepatan Waktu` tinggi biar gerakan kamera mulus tanpa patah-patah.

---

## ✨ Fitur Utama

* **📏 Mode Size Lineup Interaktif (`U`):** Menjajarkan benda berdampingan dengan diameter relatif sebenarnya plus badge rasio Bumi otomatis: pilih **Dengan Matahari (`25` objek, default: Matahari `109×` Bumi + 8 planet + 16 planet katai)**, **Planet & Katai (`24`)**, atau **8 Planet Saja**, lengkap dengan urutan *Besar ↔ Kecil*, navigasi *Spherical Log-Zoom* `< Prev / Next >` bebas tabrakan, geser kursor/1 jari mulus dengan pantulan pegas lembut, pencahayaan studio 3/4, dan transisi masuk/keluar beranimasi yang mulus.
* **🌐 Dukungan Dua Bahasa Real-Time (`EN / ID`), HUD Adaptif & Penyimpanan Sesi:** Pindah instan antara **Inggris** dan **Bahasa Indonesia** di seluruh HUD kaca **Clear Obsidian Crystal Glass** tanpa warna (toggle *Gelap* / *Terang Frosted*, **SF Pro / SF Mono** di perangkat Apple, fallback **Inter / JetBrains Mono** di perangkat non-Apple), memakai layout **Adaptive Split** (drawer Navigator Objek di kiri + bottom sheet Kontrol Simulasi `translate3d` GPU murni yang bisa dilipat di `≥ 640px`; dock bawah ringkas + scroller horizontal bertepi pudar di `< 640px`), drawer telemetri, 97 entri astrofisika Tata Surya, 16 entitas galaksi, 12 rasi bintang, narasi tur sinematik terpandu (113 pemberhentian: 98 Tata Surya + 15 Galaksi), dan pencarian cepat berperingkat (`/`) dengan pencocokan token urutan bebas, 60 hasil per halaman, dan pill kaca **Tampilkan Lagi**. Bahasa, tema HUD, pengaturan visual/layer (`Ultra SSAA`, border, opsi REC), dan **sesi aktif terakhir** kamu (mode, mode Tata Surya terakhir, objek/rasi yang difokuskan, sudut kamera, kecepatan waktu / laju `LIVE`) otomatis tersimpan di `localStorage` (dibersihkan rapi lewat **Reset**).
* **🔍 Anti-Aliasing Multi-Tingkat (`Ultra SSAA 2×`, `4×/2× MSAA`, `GPU AA Lines` & `GLSL fwidth`):** **`Ultra SSAA (2×)` aktif secara default** di desktop (`0× MSAA` + pass downsample RGSS 4-tap akurat gamma sampai 4K; **Firefox default ke `SMAAPass` dengan SSAA mati**, tetap bisa di-toggle), mode hemat GPU **`4× MSAA`** murni di Desktop Chromium saat SSAA dimatikan, **`2× MSAA`** di Chromium mobile termasuk mode desktop site dalam batas DPR dan budget piksel mobile yang sama, fallback `SMAAPass` otomatis cuma buat lingkungan non-MSAA, badge AA yang nunjukin skala SSAA efektif setelah cap internal 4096, **garis orbit quad GPU anti-aliased screen-space**, AA specular `fwidth()`/`dFdx`/`dFdy` di dalam shader, plus **badge AA live** di pojok bawah dan indikator **`IDLE` FPS dinamis**.
* **🎨 Identitas Warna Objek & Putaran Bebas 360°:** Setiap planet Tata Surya, 5 asteroid Sabuk Utama bernama + **101955 Bennu** + **99942 Apophis** + **65803 Didymos** + **10199 Chariklo** + **2060 Chiron** + Arrokoth (plus Trojan hijau), komet, pengunjung antarbintang, 12 wahana, 12 rasi bintang, dan entitas Bima Sakti punya aksen khas di **label 3D, titik navigator, dan garis orbit** melawan kaca HUD tanpa warna, dipasangkan dengan **toggle Putaran Objek Bebas 360°** di Telemetri, penanda **Perihelion / Aphelion** adaptif zoom, dan pelacakan sisi terang tanpa oklusi buat **Barisenter Pluto–Charon**.
* **🌍 Bumi Hibrida Vektor + Shader 3D:** Garis besar benua dan pantai TopoJSON yang akurat (`countries-110m`, dimuat asinkron dengan fallback prosedural offline) plus **toggle Batas Negara & Garis Pantai (Vektor)**, pita senja terminator siang-malam, lampu kota malam yang hangat, pantulan specular kilau Matahari di laut, **awan noise sferis 3D dengan relief cumulus/cirrus halus jarak dekat & 4 cekungan siklon tropis musiman di atas laut sebenarnya**, **detail mikro GPU LOD jarak & riak terrain/laut micro-normal**, dan **Aurora Borealis & Australis** LOD jarak. Di mobile, cuma albedo Bumi dan atlas vektor yang memakai tier tekstur 1024, sedangkan lampu malam, awan, dan roughness tetap 512 dengan bump map 256; bundle atlas vektor yang sudah jadi disimpan di **IndexedDB**, jadi reload berikutnya langsung tajam dari awal dan ga menajam setelah masuk, dengan regenerasi sebagai fallback kalau cache-nya hilang atau rusak.
* **🛡️ Startup Tahan Gangguan & Cache Tekstur:** Watchdog boot non-module mengikuti startup sampai pembangunan scene dan melaporkan macetnya CDN, WebGL, atau build dengan status loading aksesibel, fallback noscript, dan pemulihan reload, sedangkan operasi cache tekstur IndexedDB memakai timeout terbatas biar storage yang terblokir ga menggantung simulator.
* **☀️ Matahari & 8 Planet Utama:** Fotosfer plasma konvektif beranimasi miring 7.25° dengan halo korona analitis bebas kedip, geologi permukaan Merkurius (*Cekungan Caloris*, dataran *Borealis*, tebing *Rupes*, kawah sinar terang), lapisan awan sulfat super-rotasi retrograde Venus (~4 hari), sistem ngarai organik *Valles Marineris* di Mars, *Olympus Mons*, dan tudung es kutub asimetris *Planum Boreum* (*Chasma Boreale* & *Olympia Undae*) / *Planum Australe*, **pita jet zonal periodik dua fase** di 4 raksasa (*Jupiter, Saturnus, Uranus* dengan wisps metana, *Neptunus* bergaya Voyager 2 dengan *Great Dark Spot*, cirrus pendamping, *Scooter*, dan *Dark Spot 2*), *Great Red Spot*, siklon kutub Jupiter, heksagon kutub utara Saturnus, rotasi cincin diferensial Kepler, dan **detail mikro GPU LOD jarak & relief micro-normal** di dunia berbatu/beres.
* **🌕 40 Satelit Alami & Bayangan Gerhana Analitis:** Meliputi Bulan (*maria* bulan & sinar kawah Tycho/Copernicus), Phobos, Deimos, Amalthea plus 4 bulan Galilean, 9 bulan Saturnus (termasuk Titan beratmosfer, Hyperion kacau, Iapetus dua warna, dan Phoebe retrograde), 5 bulan Uranus, 3 bulan Neptunus (Proteus, Triton retrograde, dan Nereid eksentrik), bulan planet katai (termasuk Ilmarë raksasa Varda yang sangat miring), dan **Dimorphos** yang berguling kacau mengelilingi Didymos setelah tumbukan DART NASA, dengan diferensiasi permukaan es (busur tektonik, *coronae* Miranda, Hiʻiaka triaksial), bidang orbit ekuatorial, penguncian pasang surut, dan bayangan gerhana real-time.
* **❄️ 16 Planet Katai & Sistem Cincin:** **Ceres** (regolit gelap bergaya NASA Dawn, *Cekungan Kerwan*, sinar *Haulani* & *Kawah Occator* mulus *Cerealia/Vinalia Faculae*), Orcus (*Anti-Pluto* + Vanth), Pluto (sistem biner ringkas mengelilingi barisenter Pluto–Charon + Styx, Nix, Kerberos, Hydra), Salacia (+ Actaea), Haumea (elipsoid triaksial cepat 3.9 jam + cincin & 2 bulan), Quaoar (cincin ganda di luar batas Roche + Weywot), Makemake (+ MK2), Gonggong (+ Xiangliu), Eris (inklinasi 44° + Dysnomia), Sedna, **307261 Máni** *(sebelumnya 2002 MS4, resmi dinamai 2025)*, **20000 Varuna** (Cubewano terracotta triaksial cepat 6.3 jam dengan tekstur permukaan khusus, beda jelas dari Sedna), **174567 Varda** (biner klasik panas merah sedang + Ilmarë raksasa di orbit 77.4°), **28978 Ixion** (plutino 3:2 gelap), **2017 OF201** (orbit ekstrem ~24.300 tahun sampai ~1.635 SA), dan **2012 VP113** (sednoid Awan Oort dalam), ditemani **Centaur bercincin ganda 10199 Chariklo**, **asteroid-komet bercincin tiga 2060 Chiron**, **Asteroid Dekat Bumi 101955 Bennu**, **asteroid Aten 99942 Apophis**, dan **asteroid Apollo biner 65803 Didymos** dengan Dimorphos di bidang ekuatorialnya.
* **☄️ 6 Komet Berekor Ganda & 3 Pengunjung Antarbintang:** *1P/Halley* (orbit retrograde 162.3°), *C/1995 O1 (Hale-Bopp)* (orbit polar 89.4°), *2P/Encke*, dan *67P/Churyumov-Gerasimenko* (inti bilobus), plus komet antarbintang hiperbolik **2I/Borisov** (`e = 3.357`, debu kemerahan) dan **3I/ATLAS** (`e = 6.142`, retrograde 175.11°) dan **1I/ʻOumuamua** tanpa koma, semuanya dengan koma bercahaya bila ada plus ekor ion dan debu yang otomatis memanjang dekat perihelion dan toggle layer khusus **Komet Aktif** / **Orbit Komet**.
* **🛰️ 12 Wahana 3D Prosedural (urut dari Matahari ke luar):** *Parker Solar Probe* menembus korona, **BepiColombo MPO & Mio** dalam konfigurasi terpisah di Merkurius (berpisah 9 Desember 2026, fase sains mulai April 2027), dengan radiator louver MPO, sayap surya tiga panel bertekstur dan antena high-gain 1,0 m, plus drum oktagonal Mio dan mast lattice magnetometer, *James Webb Space Telescope (JWST)* dengan pelindung Matahari Kapton 5 lapis & 18 cermin heksagonal emas di L2, **Stasiun Luar Angkasa Internasional (ISS)** di orbit rendah Bumi (`51.64°` prograde Barat→Timur) dengan truss 109 m, 8 sayap surya tembaga-emas & *Cupola* nadir, **Mars Reconnaissance Orbiter (MRO)** dengan piringan high-gain 3 m & teleskop HiRISE di orbit polar rendah Mars, **ESA Hera** terbang di jalur survei terkendali 13–25 km mengelilingi Didymos dan Dimorphos dengan kamera AFC, lidar PALT, HyperScout-H, dan CubeSat Juventas & Milani yang masih terpasang, *Juno* di orbit polar Jupiter, *Cassini–Huygens* mengelilingi cincin Saturnus, plus *New Horizons* (~66.2 SA), *Voyager 2* (~144.5 SA), dan *Voyager 1* (~173 SA) melaju ke ruang antarbintang.
* **🪨 Sabuk & TNO `InstancedMesh` Mulus:** Ribuan objek di Sabuk Asteroid Utama (termasuk 4 Vesta, 2 Pallas, 3 Juno, 16 Psyche, 10 Hygiea), Trojan Jupiter (L4 & L5), Sabuk Kuiper (termasuk Arrokoth biner kontak), dan Piringan Tersebar (membentang sampai aphelion ~1.635 SA **2017 OF201**) dengan geometri terindeks normal mulus dan **zona bebas tabrakan** di sekitar target fokus dan lensa kamera.
* **✨ 12 Rasi Bintang:** Proyeksi langit RA/Dec sebenarnya buat *Orion, Ursa Major, Cassiopeia, Crux, Scorpius, Cygnus, Leo, Taurus, Canis Major, Lyra, Aquila,* dan *Gemini* yang miring `60.2°` mengikuti ekliptika di mode Heliks, bisa diklik buat inspeksi astronomi dengan navigasi `Prev / Next / Exit`.
* **⏱️ Sinkronisasi Efemeris LIVE Mulus, Kontrol Waktu (`Arc Jog-Shuttle`), Tur Sinematik & Cam Bar:** Tombol **LIVE (`LAJU NYATA`)** menginterpolasi mulus semua **80 benda tersinkron** (39 benda heliosentris: 8 planet, 16 planet katai, 11 asteroid/KBO, dan 4 komet; efemeris J2000, plus 3 pengunjung antarbintang yang ditempatkan dari jarak aslinya hari ini, fase bulan, semua 35 bulan (29 bulan planet dan Pluto dari Phobos sampai Hydra, plus 6 bulan planet katai: Vanth, Actaea, Namaka, Hiʻiaka, Weywot, dan Xiangliu), dan fase perihelion/perijove Parker dan Juno), dan rotasi siang-malam UTC Bumi ke langit real-time hari ini sambil memajukan semua **40 satelit alami dan 7 wahana pengorbit** (`ISS`, `MRO`, `BepiColombo MPO/Mio`, `Parker`, `Juno`, `Cassini`) pada **laju orbit sideris sebenarnya** di dalam bar **Kontrol Waktu**, dipasangkan dengan kecepatan default tenang **`2.0 hari/detik` (`0.0x`)**, **pill preset gerak lambat (`1 mnt`, `1 jam`, `6 jam`, `1 hari`, `2 hari`)** + tangga langkah `<< / >>`, tur kamera terpandu multi-bab (**98 stop heliosentris** dan **15 stop galaksi**, sekali puteran berhenti di overview, dengan Wake Lock layar selama tur jalan), pencarian cepat semua benda, dan **Cam Bar** pill yang bisa diperluas dengan **6 preset kamera pengikut** (**Sisi Siang** & **Kejar** terkunci orbit ke gerak Matahari–objek, framing bebas orbit **Sinematik** 3/4 sisi terang, dan framing jarak dekat **Atmosfer** otomatis buat wahana).
* **📅 Lompat ke Event & 📷 Lensa Kamera (`24-85mm`):** Sekali ketuk di **Simulasi & Waktu** langsung melompatkan jam dan kamera ke lima event langit bertanggal lengkap dengan label tanggal relatif, **Oposisi Mars** (19 Feb 2027), **Gerhana Matahari Total** (2 Agu 2027), **Apophis Lewat Dekat Bumi** (13 Apr 2029), **Konjungsi Agung Jupiter-Saturnus** (31 Okt 2040), dan **Perihelion Komet Halley** (28 Jul 2061), disinkronkan lewat jalur efemeris LIVE yang sama tanpa menyalakan LIVE, masing-masing dengan lead-in dan laju putar sendiri dan kamera fokus ke benda targetnya. Slider **Lensa Kamera** di **Lapisan & Tampilan** mengatur focal length setara full-frame dari `24mm` sampai `85mm` (default `28mm`, FOV vertikal `2*atan(12/f)`), dengan kompensasi dolly biar framing subjek tetap sama sementara kompresi perspektifnya berubah, reset sekali ketuk ke `28mm`, dan pengaturannya tersimpan bareng sesi.
* **🧭 Kutub Rotasi IAU & Fase Putaran Meridian Utama:** Semua 8 planet dan Pluto memakai **arah kutub IAU WGCCRE terukur (RA/Dec)**, jadi bidang cincin, orbit ekuatorial bulan, dan kemiringan sumbu duduk di orientasi sebenarnya, dan **mode LIVE mengatur fase putaran tiap planet dari meridian utama IAU (W = W0 + Wdot × hari sejak J2000)**, menempatkan fitur permukaan kayak Great Red Spot dan Valles Marineris di bujur sebenarnya buat tanggal hari ini. Orbit bulan utama memakai **elemen rata-rata JPL SSD sebenarnya**, dan kutub asteroid berasal dari pengukuran (**Dawn** buat Ceres dan Vesta, **OSIRIS-REx** buat Bennu, **New Horizons** buat Arrokoth, kutub orbit biner buat Didymos, dan kutub cincin buat Chariklo dan Chiron). Di mode **LIVE**, node orbit Bulan (siklus 18.6 tahun) dan perigee (siklus 8.85 tahun) juga dihitung buat tanggal hari ini.
* **🎬 Perekam Klip Video WebCodecs Full HD (`V`) & Foto 3D 1-Klik (`P`) + Mode Anti-Drop:** Tangkap kanvas 3D bersih tanpa HUD, entah **foto PNG** instan (tombol `Foto` / `P`) atau **video MP4** (`REC` / `V`, dengan garis orbit dan sabuk asteroid otomatis disembunyikan kecuali di-toggle atau lagi fokus asteroid/benda Kuiper) dalam **Layar**, **16:9 Full HD (`1920×1080`)**, atau **9:16 Vertikal / Reels (`1080×1920`)** di **30 FPS / 60 FPS**, lengkap dengan nama file keluaran Inggris berbasis objek (`<objek>-...png` / `.mp4`), **offloading Web Worker Desktop**, pacing VSync hibrida anti-skip *CFR/VFR*, encoding dimensi genap stabil **Main-Thread Mobile**, dan toggle **Anti-Drop (Kunci FPS)**.
* **📏 Penggaris Jarak & Waktu Cahaya 3D Interaktif (`X`):** Ukur jarak Kepler ruang nyata live (**SA / km**) dan waktu cahaya satu arah antara dua objek Tata Surya apa pun (Matahari, planet, planet katai, 40 bulan, komet, pengunjung antarbintang, asteroid, atau wahana) lewat tombol header atau Drawer Telemetri, otomatis menampilkan **Sinyal Pulang-Pergi 2 Arah (RTT)** setiap kali wahana dipilih. Bulan dan wahana pengorbit yang eksentrik memakai sumbu semi-mayor dan eksentrisitas aslinya (jadi Nereid, Juno, dan Cassini bergerak di rentang periapsis sampai apoapsis penuhnya), dan sesudah **Lompat ke Event** pengunjung antarbintang dan wahana escape diukur di epoch eventnya.

---

## 🎮 Kontrol Navigasi & Shortcut Keyboard

> Semua shortcut keyboard otomatis aktif lagi setelah mengatur slider kontrol apa pun tanpa perlu klik balik ke kanvas dulu.

| Aksi | Mouse / Sentuh | Shortcut Keyboard |
| :--- | :--- | :--- |
| **Orbit Kamera** | Klik Kiri / Seret 1 Jari | - |
| **Geser Bebas** | Klik Kanan • `Shift`/`Space` + Klik Kiri • Klik Tengah • Seret 2 Jari | `W` `A` `S` `D` / Panah + `Q` `E` (`+ Shift` 2.5×) |
| **Zoom Masuk / Keluar** | Roda Mouse • Cubit 2 Jari • **Klik Dua Kali / Ketuk Dua Kali** | `+` / `-` |
| **Fokus & Lacak Objek** | Klik Objek 3D / Label Nama / Pill Bawah | `1` - `6` (Sudut Kamera Pengikut & Atmosfer) |
| **Mode Size Lineup** | Switch **Size Lineup** • Seret Kursor/1 Jari • `<` `>` | `U` |
| **Mode Kamera Bebas** | Tombol **Kamera Bebas** (geser bebas 1 jari/klik kiri) | `G` |
| **Tengahkan Tanpa Reset Zoom** | - | `C` / `Home` |
| **Ganti Mode Referensi** | Tombol **Heliosentris / Heliks 60° / Bima Sakti** | `M` |
| **Putar / Jeda Waktu** | Tombol Putar/Jeda | `Space` |
| **Pencarian Objek Cepat** | Tombol **Cari** | `/` atau `Ctrl+K` / `Cmd+K` |
| **Penggaris Jarak & Waktu Cahaya 3D** | Tombol **Penggaris** / Drawer Telemetri | `X` |
| **Ikuti / Lepas Tata Surya** | Tombol **Ikuti Tata Surya** (Mode Bima Sakti) | `F` |
| **Zoom Keluar / Tampilan Penuh** | Tombol **Zoom Keluar** | `R` |
| **Lepas Fokus / Keluar Mode Inspeksi** | Tombol **Lepas** / **Keluar** | `Esc` |
| **Mode Sinematik (Sembunyikan HUD)** | Tombol **Sinematik** | `H` |
| **Mulai / Berhenti Rekam Video** | **REC** -> **Mulai Rekam** | `V` |
| **Ambil Foto Kanvas 3D (PNG)** | Tombol **Foto** (atau **REC** -> **Ambil Foto**) | `P` |
| **Layar Penuh** | Tombol **Layar Penuh** | `L` |
| **Ganti Bahasa (`EN / ID`)** | Tombol **`ID` / `EN`** (kanan atas) | - |
| **Buka Panduan Kontrol & Shortcut** | Tombol `?` | `?` |

---

## 💻 Menjalankan Secara Lokal

Proyek ini aplikasi **HTML satu file** tanpa langkah build atau instalasi paket lokal. Tapi karena memakai `<script type="module">` dan API perekaman **WebCodecs**, sajikan lewat server HTTP lokal (jangan dibuka langsung via `file://`):

1. **Clone Repositori:**
   ```bash
   git clone https://github.com/kenzohikari/3d-solar-system-simulator.git
   cd 3d-solar-system-simulator
   ```
2. **Mulai Server HTTP Lokal** *(pilih satu)*:
   - **Python 3:**
     ```bash
     python -m http.server 8080
     ```
   - **Node.js:**
     ```bash
     npx serve -p 8080
     ```
   - **VS Code:** Install ekstensi **Live Server**, klik kanan `index.html`, lalu pilih **Open with Live Server**.
3. **Buka di Browser:**
   Kunjungi `http://localhost:8080/` di browser modern apa pun yang mendukung **WebGL2** (Chrome, Edge, Brave, Firefox, atau Safari).

> [!NOTE]
> Koneksi internet diperlukan saat muat pertama buat mengambil **Three.js** (`cdn.jsdelivr.net`), **Tailwind CSS**, dan data garis pantai/batas TopoJSON (`world-atlas`). Setelah atlas vektor pertama kali berhasil dibangun, tekstur Buminya disimpan di IndexedDB dan tetap tajam di muatan berikutnya walau data batas TopoJSON ga terjangkau; tanpa cache itu, benua Bumi otomatis fallback ke generator prosedural bawaan.

---

## 🛠️ Teknologi yang Dipakai

* **Three.js (`v0.188.0`)**: Rendering 3D WebGL2, shader GLSL kustom, `InstancedMesh`, buffering kedalaman dinamis anti-kedip, garis GPU anti-aliased screen-space, LOD berbasis jarak, dan **`Ultra SSAA (2×)` RGSS (default desktop, kecuali Firefox) + `4× MSAA` desktop / `2× MSAA` mobile termasuk mode desktop site (SSAA MATI Chromium) + AA `GLSL fwidth` + `SMAAPass` (fallback non-MSAA, default Firefox) + `UnrealBloomPass`**
* **TopoJSON (`world-atlas@2/countries-110m`)**: Batas & garis pantai Bumi dengan decoder tanpa dependensi, tekstur atlas vektor yang di-cache IndexedDB, dan fallback prosedural
* **IndexedDB & `localStorage`**: Cache tekstur planet progresif dan atlas vektor Bumi dengan timeout storage terbatas, plus penyimpanan HUD dua bahasa, layer, dan sesi
* **Tailwind CSS**: HUD kaca **Clear Obsidian Crystal Glass** tanpa warna yang responsif (toggle tema *Dark Obsidian / Frosted Ice Light*, layout *Adaptive Split* dengan bottom sheet `translate3d` GPU murni yang bisa dilipat, pill *inner-hairline* mulus & tombol melayang anti-wash-out, slider *Luminous Touch Halo*, switch sentuh *Jelly Stretch*, dan popup kaca satu lapis `0.24s` bebas kedip) dengan **SF Pro / SF Mono** native di perangkat Apple dan fallback **Inter / JetBrains Mono** di Desktop, Mobile Portrait & Landscape
* **WebCodecs (`VideoEncoder` + `mp4-muxer`) & `MediaRecorder`**: Perekaman video MP4 Full HD langsung dari kanvas WebGL

---

## 📚 Referensi Ilmiah

* **NASA JPL Solar System Dynamics (SSD) & Horizons:** Elemen orbit J2000, periode rotasi, kemiringan sumbu, dan parameter fisik planet, satelit alami, asteroid utama, dan komet.
* **IAU Working Group on Cartographic Coordinates and Rotational Elements (WGCCRE):** Arah kutub rotasi (RA/Dec) dan elemen meridian utama (W0/Wdot) planet dan Pluto.
* **IAU Minor Planet Center (MPC):** Klasifikasi planet katai dan TNO (Plutino, Cubewano, Piringan Tersebar, Sednoid) dan jumlah satelit alami terkonfirmasi (Saturnus `274`, Uranus `29`, Jupiter `95`).
* **Arsip Misi NASA / ESA / JAXA:** Spesifikasi geometri wahana, lintasan, dan status misi saat ini (*Parker Solar Probe, BepiColombo MPO & Mio, JWST, ISS, MRO, Hera, Juno, Cassini–Huygens, New Horizons, Voyager 1 & 2*).
* **Kolaborasi GRAVITY, Event Horizon Telescope (EHT), Fermi/eROSITA & ESA Gaia:** Massa dan parameter horizon peristiwa *Sagittarius A&#42;*, struktur spiral *SBbc* Bima Sakti, kinematika Matahari di *Orion–Cygnus Spur*, dan lobus halo *Fermi & eROSITA*.
* **IAU & Katalog Bintang Hipparcos–Gaia:** Koordinat langit sebenarnya (RA/Dec) dan magnitudo semu bintang utama di semua 12 rasi bintang.

> [!NOTE]
> **Catatan Skala Visual:** Biar terbaca dalam satu viewport 3D, jarak orbit luar dan eksentrisitas ekstrem (kayak komet, Sedna, dan wahana antarbintang) dikompresi secara visual, sedangkan semua angka panel telemetri dan rasio diameter di mode **Size Lineup** mencerminkan pengukuran astrofisika sebenarnya.
