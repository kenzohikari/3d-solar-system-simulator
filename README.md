# 🌌 3D Solar System & Milky Way Simulator

🌐 **Language:** **English** | [Bahasa Indonesia](README.id.md)

![Three.js](https://img.shields.io/badge/Three.js-v0.188.0-0a84ff?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-SSAA_2x_%2B_MSAA_4x%2F2x_%2B_Bloom-38bdf8?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Clear_Obsidian_Glass_HUD-1e293b?style=flat-square&logo=tailwindcss&logoColor=white)
![Bilingual](https://img.shields.io/badge/Language-EN%20%2F%20ID-10b981?style=flat-square)
![Video Recorder](https://img.shields.io/badge/Recorder-WebCodecs%20MP4-f43f5e?style=flat-square)

![Heliocentric Mode (0°)](assets/helio.png)
*Heliocentric Mode (`0°`): classic Solar System on a flat ecliptic plane*

![Galactic Helical Mode (60.2°)](assets/helical.png)
*Galactic Helical Mode (`60.2°`): 3D helical trajectories through interstellar space*

![Milky Way Galaxy Map (SBbc)](assets/milkyway.png)
*Milky Way Galaxy Map (`SBbc`): up to 75,000 stars & 7 satellite dwarf galaxies*

An interactive WebGL (**Three.js**) astronomy simulation that visualizes Keplerian orbital mechanics from the Solar System scale up to the Milky Way Galaxy in real time, with full bilingual support (**English / Indonesian**). Features procedural surface textures and atmospheric shaders, a hybrid vector Earth with cyclone clouds and auroras, 8 major planets, 16 dwarf planets, 40 natural satellites, 6 double-tailed comets, 3 interstellar visitors (**1I/ʻOumuamua**, **2I/Borisov**, and **3I/ATLAS**), **12 iconic spacecraft**, thousands of Asteroid Belt and TNO bodies with collision-free clearance zones (including NEAs **101955 Bennu**, **99942 Apophis**, and the binary asteroid **65803 Didymos** with its moon **Dimorphos**, plus ringed Centaurs **10199 Chariklo** and **2060 Chiron**), an **interactive Size Lineup comparison mode**, and a 3D Milky Way Galaxy map.

🔗 [**Live Demo**](https://3d-solar-system-simulator.vercel.app/)

❤️ **Support:** [Saweria (Indonesia)](https://saweria.co/ghifadhil) · [Ko-fi (International)](https://ko-fi.com/ghifadhil)

> [!TIP]
> Select any planet or spacecraft and press **`6`** (or click **Atmosphere**) to view the horizon curvature and atmospheric glow from low orbit, press **`U`** to open the **Size Lineup** comparison mode, double-click/double-tap on any body or deep space for smart zoom, or press **`H`** to enter HUD-free **Cinematic Mode**.

---

## 🚀 Three Cosmic Reference Modes (`M`)

1. **☀️ Heliocentric Mode (0° Ecliptic):** Classic Sun-centered view with a flat ecliptic plane for inspecting orbital resonances, inclinations, sidereal vs. retrograde rotation, eclipses, Perihelion/Aphelion markers, and planetary moon systems.
2. **🌀 Galactic Helical Mode (60.2° Tilt):** Visualizes the Solar System traveling at ~230 km/s through interstellar space, pulling all 8 planets along color-coded 3D cylindrical helical paths (cusp-free at `Helical Speed ≥ 1.0×`), interstellar star streams, an optional vertical galactic oscillation (*Galactic Wave*), and a celestial constellation sphere tilted `60.2°` alongside the ecliptic. When locking onto a target, switching **Heliocentric ↔ Helical** preserves camera focus on that object.
3. **🌌 Milky Way Galaxy Map Mode (SBbc):** Simulates up to 75,000 stars in differential rotation (**clockwise as seen from the North Galactic Pole**, with trailing spiral arms) styled after **ESA/Gaia DR3** (warm cream-gold core & dynamic **`x1` elliptical-orbit Galactic Bar**, bronze-to-slate outer disk gradient, filamentary dust lanes, and 4 balanced *flocculent* spiral arms: *Perseus, Scutum-Centaurus, Sagittarius-Carina, Norma*), *Orion-Cygnus Spur*, *Sagittarius A&#42;*, *Omega Centauri*, **optional *Fermi & eROSITA* gamma-ray/X-ray lobes (*false-color*)**, and 7 satellite dwarf galaxies (*LMC, SMC, Sagittarius dSph, Sculptor, Draco, Ursa Minor, Fornax*) with independent visibility toggles. Returning from Galaxy view restores your last Solar System mode (**Heliocentric** or **Helical**), and that choice is persisted with the session.

> Mode transitions use **Spherical Log-Zoom** and a *sine-Hermite* easing curve synced to exponential scale shifts, with automatic speed damping during high `Time Speed` for smooth, jerk-free camera motion.

---

## ✨ Key Features

* **📏 Interactive Size Lineup Mode (`U`):** Aligns bodies side-by-side at true relative diameters with automatic Earth-ratio badges: choose **With Sun (`25` objects, default: Sun at `109×` Earth + 8 planets + 16 dwarf planets)**, **Planets & Dwarfs (`24`)**, or **8 Planets Only**, complete with *Large ↔ Small* ordering, collision-free *Spherical Log-Zoom* `< Prev / Next >` navigation, smooth cursor/1-finger panning with soft spring bounce, 3/4 studio lighting, and seamless animated enter/exit transitions.
* **🌐 Real-Time Bilingual Support (`EN / ID`), Adaptive HUD & Session Persistence:** Instant switching between **English** and **Bahasa Indonesia** across the colorless **Clear Obsidian Crystal Glass** HUD (*Dark* / *Frosted Light* toggle, **SF Pro / SF Mono** on Apple devices, **Inter / JetBrains Mono** fallback on non-Apple devices), using an **Adaptive Split** layout (left Object Navigator drawer + collapsible pure-GPU `translate3d` Simulation Controls bottom sheet on `≥ 640px`; compact bottom dock + edge-faded horizontal scrollers on `< 640px`), telemetry drawer, 97 Solar System astrophysics entries, 16 galactic entities, 12 constellations, guided cinematic tour narration (113 stops: 98 Solar System + 15 Galaxy), and ranked quick search (`/`) with order-independent token matching, 60 results per page, and a glass **Show More** pill. Language, HUD theme, visual/layer settings (`Ultra SSAA`, borders, REC options), and your **last active session** (mode, last Solar System mode, focused object/constellation, camera angle, time speed / `LIVE` rate) are automatically persisted in `localStorage` (cleared cleanly via **Reset**).
* **🔍 Multi-Tier Anti-Aliasing (`Ultra SSAA 2×`, `4×/2× MSAA`, `GPU AA Lines` & `GLSL fwidth`):** **`Ultra SSAA (2×)` enabled by default** on desktop (`0× MSAA` + gamma-accurate 4-tap RGSS downsample pass up to 4K; **Firefox defaults to `SMAAPass` with SSAA off**, still toggleable), pure **`4× MSAA`** GPU-saver mode on Desktop Chromium when SSAA is disabled, **`2× MSAA`** on mobile Chromium including desktop-site mode within the existing mobile DPR and pixel budgets, automatic `SMAAPass` fallback only for non-MSAA environments, an AA badge that reports the effective SSAA scale after the internal 4096 cap, **screen-space AA GPU quad orbit lines**, in-shader `fwidth()`/`dFdx`/`dFdy` specular AA, plus bottom corner **live AA badge** and dynamic **`IDLE` FPS indicator**.
* **🎨 Object Color Identity & 360° Free Spin:** Every Solar System planet, 5 named Main Belt asteroids + **101955 Bennu** + **99942 Apophis** + **65803 Didymos** + **10199 Chariklo** + **2060 Chiron** + Arrokoth (plus green Trojans), comets, interstellar visitors, 12 spacecraft, 12 constellations, and Milky Way entities carry a distinct accent across **3D labels, navigator dots, and orbit lines** against the colorless HUD glass, paired with a **360° Free Object Spin toggle** in Telemetry, zoom-adaptive **Perihelion / Aphelion** markers, and occlusion-free sunlit tracking for the **Pluto–Charon Barycenter**.
* **🌍 Hybrid Vector + 3D Shader Earth:** Accurate TopoJSON continent and coastline outlines (`countries-110m`, loaded asynchronously with a procedural offline fallback) plus a **Country Borders & Coastlines (Vector) toggle**, day-night terminator dusk band, warm city night lights, ocean sun-glint specular reflection, **3D spherical-noise clouds with fine close-up cumulus/cirrus relief & 4 seasonal tropical cyclone basins over real oceans**, **distance-LOD GPU micro-detail & micro-normal terrain/ocean ripples**, and distance-LOD **Aurora Borealis & Australis**. On mobile, only the Earth albedo and vector atlas use the 1024 texture tier, while night lights, clouds, and roughness stay at 512 with a 256 bump map; the finished vector-atlas bundle is cached in **IndexedDB**, so later reloads start sharp instead of sharpening after entry, with regeneration as fallback if the cache is missing or damaged.
* **🛡️ Resilient Startup & Texture Cache:** A non-module boot watchdog follows startup through scene building and reports CDN, WebGL, or build stalls with an accessible loading status, noscript fallback, and reload recovery, while IndexedDB texture-cache operations use bounded timeouts so blocked storage cannot hang the simulator.
* **☀️ The Sun & 8 Major Planets:** Animated convective plasma photosphere tilted 7.25° with flicker-free analytical corona halo, Mercury surface geology (*Caloris Basin*, *Borealis* plains, *Rupes* scarps, bright-rayed craters), Venus retrograde super-rotating sulfuric cloud layer (~4 days), Mars organic *Valles Marineris* canyon system, *Olympus Mons*, and asymmetric *Planum Boreum* (*Chasma Boreale* & *Olympia Undae*) / *Planum Australe* polar ice caps, **dual-phase periodic zonal jet bands** across all 4 giants (*Jupiter, Saturn, Uranus* with methane wisps, Voyager 2-styled *Neptune* with *Great Dark Spot*, companion cirrus, *Scooter*, and *Dark Spot 2*), *Great Red Spot*, Jupiter polar cyclones, Saturn's north polar hexagon, Keplerian differential ring rotation, and **distance-LOD GPU micro-detail & micro-normal relief** on rocky/icy worlds.
* **🌕 40 Natural Satellites & Analytical Eclipse Shadows:** Includes the Moon (*lunar maria* & Tycho/Copernicus crater rays), Phobos, Deimos, Amalthea plus the 4 Galilean moons, 9 Saturnian moons (including atmospheric Titan, chaotic Hyperion, two-toned Iapetus, and retrograde Phoebe), 5 Uranian moons, 3 Neptunian moons (Proteus, retrograde Triton, and eccentric Nereid), dwarf planet moons (including Varda’s giant, highly inclined Ilmarë), and **Dimorphos** tumbling chaotically around Didymos after NASA’s DART impact, with icy surface differentiation (tectonic arcs, Miranda's *coronae*, triaxial Hiʻiaka), equatorial orbital planes, tidal locking, and real-time eclipse shadows.
* **❄️ 16 Dwarf Planets & Ring Systems:** **Ceres** (NASA Dawn-styled dark regolith, *Kerwan Basin*, *Haulani* rays & smooth *Occator Crater* *Cerealia/Vinalia Faculae*), Orcus (*Anti-Pluto* + Vanth), Pluto (compact binary system around the Pluto–Charon barycenter + Styx, Nix, Kerberos, Hydra), Salacia (+ Actaea), Haumea (rapid 3.9h triaxial ellipsoid + ring & 2 moons), Quaoar (double rings beyond the Roche limit + Weywot), Makemake (+ MK2), Gonggong (+ Xiangliu), Eris (44° inclination + Dysnomia), Sedna, **307261 Máni** *(formerly 2002 MS4, officially named 2025)*, **20000 Varuna** (rapid 6.3h triaxial terracotta Cubewano with a dedicated surface texture, visually distinct from Sedna), **174567 Varda** (moderately red hot classical binary + giant Ilmarë on a 77.4° orbit), **28978 Ixion** (dark 3:2 plutino), **2017 OF201** (extreme ~24,300-year orbit to ~1,635 AU), and **2012 VP113** (inner Oort Cloud sednoid), joined by **double-ringed Centaur 10199 Chariklo**, **triple-ringed asteroid-comet 2060 Chiron**, **Near-Earth Asteroid 101955 Bennu**, **Aten asteroid 99942 Apophis**, and **binary Apollo asteroid 65803 Didymos** with Dimorphos in its equatorial plane.
* **☄️ 6 Double-Tailed Comets & 3 Interstellar Visitors:** *1P/Halley* (162.3° retrograde orbit), *C/1995 O1 (Hale-Bopp)* (89.4° polar orbit), *2P/Encke*, and *67P/Churyumov-Gerasimenko* (bilobed nucleus), plus the hyperbolic interstellar comets **2I/Borisov** (`e = 3.357`, reddish dust) and **3I/ATLAS** (`e = 6.142`, 175.11° retrograde) and the coma-free **1I/ʻOumuamua**, all with luminous coma where applicable plus ion and dust tails that automatically lengthen near perihelion and dedicated **Active Comets** / **Comet Orbits** layer toggles.
* **🛰️ 12 Procedural 3D Spacecraft (ordered Sun-outward):** *Parker Solar Probe* plunging through the corona, **BepiColombo MPO & Mio** in their separated Mercury configuration (separated 9 December 2026, science phase from April 2027), with MPO radiator louver, textured three-panel solar wings and 1.0 m high-gain antenna, plus Mio’s octagonal drum and lattice magnetometer mast, *James Webb Space Telescope (JWST)* with 5-layer Kapton sunshield & 18 gold hexagonal mirrors at L2, **International Space Station (ISS)** in low Earth orbit (`51.64°` prograde West→East) with its 109-m truss, 8 copper-gold solar wings & nadir *Cupola*, **Mars Reconnaissance Orbiter (MRO)** with its 3-m high-gain dish & HiRISE telescope in low polar Mars orbit, **ESA Hera** flying a controlled 13–25 km survey path around Didymos and Dimorphos with AFC cameras, PALT lidar, HyperScout-H, and the Juventas & Milani CubeSats still mounted, *Juno* in Jupiter's polar orbit, *Cassini–Huygens* looping Saturn's rings, plus *New Horizons* (~66.2 AU), *Voyager 2* (~144.5 AU), and *Voyager 1* (~173 AU) cruising into interstellar space.
* **🪨 Smooth `InstancedMesh` Belts & TNOs:** Thousands of objects across the Main Asteroid Belt (including 4 Vesta, 2 Pallas, 3 Juno, 16 Psyche, 10 Hygiea), Jupiter Trojans (L4 & L5), Kuiper Belt (including contact-binary Arrokoth), and Scattered Disc (extending to **2017 OF201**'s ~1,635 AU aphelion) with smooth-normal indexed geometry and **collision-free zones** around the focused target and camera lens.
* **✨ 12 Celestial Constellations:** Real RA/Dec sky projections for *Orion, Ursa Major, Cassiopeia, Crux, Scorpius, Cygnus, Leo, Taurus, Canis Major, Lyra, Aquila,* and *Gemini* that tilt `60.2°` with the ecliptic in Helical mode, clickable for astronomical inspection with `Prev / Next / Exit` navigation.
* **⏱️ Seamless LIVE Ephemeris Sync, Time Control (`Arc Jog-Shuttle`), Cinematic Tour & Cam Bar:** The **LIVE (`REAL RATE`)** button smoothly interpolates all **80 synced bodies** (39 heliocentric bodies: 8 planets, 16 dwarf planets, 11 asteroids/KBOs, and 4 comets; J2000 ephemeris, plus the 3 interstellar visitors placed from their real current distances, the lunar phase, all 35 moons (29 planet and Pluto moons from Phobos to Hydra, plus 6 dwarf-planet moons: Vanth, Actaea, Namaka, Hiʻiaka, Weywot, and Xiangliu), and the perihelion/perijove phases of Parker and Juno), and Earth's UTC day-night rotation to today's real-time sky while advancing all **40 natural satellites and 7 orbiting spacecraft** (`ISS`, `MRO`, `BepiColombo MPO/Mio`, `Parker`, `Juno`, `Cassini`) at their **true sidereal orbital rates** inside the **Time Control** bar, paired with a calm **`2.0 days/sec` (`0.0x`)** default speed, **slow-motion preset pills (`1 min`, `1 hr`, `6 hr`, `1 day`, `2 day`)** + `<< / >>` stepping ladder, a multi-chapter guided camera tour (**98 heliocentric stops** and **15 galaxy stops**, one loop ending at the overview, with screen Wake Lock while it runs), quick search across all bodies, and an expandable pill **Cam Bar** with **6 follow camera presets** (**Day Side** & **Chase** orbit-locked to Sun–object motion, sunlit 3/4 **Cinematic** free-orbit framing, and automatic close-up **Atmosphere** framing for spacecraft).
* **📅 Jump to Event & 📷 Camera Lens (`24-85mm`):** One tap in **Simulation & Time** jumps the clock and camera to five dated sky events with relative date labels, **Mars Opposition** (19 Feb 2027), **Total Solar Eclipse** (2 Aug 2027), **Apophis Close Flyby** (13 Apr 2029), **Jupiter-Saturn Great Conjunction** (31 Oct 2040), and **Halley's Comet Perihelion** (28 Jul 2061), synced through the same LIVE ephemeris path without turning LIVE on, each with its own lead-in and playback rate and the camera focused on the target body. The **Camera Lens** slider in **Layers & Display** sets a full-frame equivalent focal length from `24mm` to `85mm` (default `28mm`, vertical FOV `2*atan(12/f)`), with dolly compensation so subject framing stays put while perspective compression changes, a one-tap reset to `28mm`, and the setting persisted with the session.
* **🧭 IAU Rotation Poles & Prime-Meridian Spin Phase:** All 8 planets and Pluto use measured **IAU WGCCRE pole directions (RA/Dec)**, so ring planes, moon equatorial orbits, and axial tilts sit in their real orientation, and **LIVE mode sets each planet's spin phase from the IAU prime meridian (W = W0 + Wdot × days since J2000)**, putting surface features like the Great Red Spot and Valles Marineris at their true longitude for today's date. Major-moon orbits use real **JPL SSD mean elements**, and asteroid poles come from measurements (**Dawn** for Ceres and Vesta, **OSIRIS-REx** for Bennu, **New Horizons** for Arrokoth, the binary-orbit pole for Didymos, and ring poles for Chariklo and Chiron). In **LIVE** mode, the Moon's orbital node (18.6-year cycle) and perigee (8.85-year cycle) are also computed for today's date.
* **🎬 Full HD WebCodecs Video Clip Recorder (`V`) & 1-Click 3D Photo (`P`) + Anti-Drop Mode:** Capture the 3D canvas cleanly without HUD — either instant **PNG photos** (`Photo` button / `P`) or **MP4 video** (`REC` / `V`, with orbit lines and asteroid belts automatically hidden unless toggled or focusing an asteroid/Kuiper body) in **Screen**, **16:9 Full HD (`1920×1080`)**, or **9:16 Vertical / Reels (`1080×1920`)** at **30 FPS / 60 FPS**, complete with English object-named output files (`<object>-...png` / `.mp4`), **Desktop Web Worker offloading**, hybrid anti-skip *CFR/VFR* VSync pacing, stable **Mobile Main-Thread** even-dimension encoding, and an **Anti-Drop (Lock FPS)** toggle.
* **📏 Interactive 3D Distance & Light-Time Ruler (`X`):** Measure live real-space Keplerian distances (**AU / km**) and one-way light-time between any two Solar System objects (Sun, planets, dwarf planets, 40 moons, comets, interstellar visitors, asteroids, or spacecraft) via header button or Telemetry Drawer, automatically displaying **2-way Round-Trip Signal (RTT)** whenever a spacecraft is selected. Eccentric moons and hosted spacecraft use their real semi-major axis and eccentricity (so Nereid, Juno, and Cassini swing through their full periapsis-to-apoapsis range), and after a **Jump to Event** the interstellar visitors and escape spacecraft are measured at the event epoch.

---

## 🎮 Navigation Controls & Keyboard Shortcuts

> All keyboard shortcuts automatically reactivate after adjusting any control slider without needing to click back onto the canvas first.

| Action | Mouse / Touch | Keyboard Shortcut |
| :--- | :--- | :--- |
| **Orbit Camera** | Left Click / 1-Finger Drag | - |
| **Free Pan** | Right Click • `Shift`/`Space` + Left Click • Middle Click • 2-Finger Drag | `W` `A` `S` `D` / Arrows + `Q` `E` (`+ Shift` 2.5×) |
| **Zoom In / Out** | Mouse Wheel • 2-Finger Pinch • **Double Click / Double Tap** | `+` / `-` |
| **Focus & Track Object** | Click 3D Object / Name Label / Bottom Pill | `1` - `6` (Follow Camera Angles & Atmosphere) |
| **Size Lineup Mode** | **Size Lineup** Switch • Drag Cursor/1-Finger • `<` `>` | `U` |
| **Free Cam Mode** | **Free Cam** Button (1-finger/left-click free pan) | `G` |
| **Center Without Resetting Zoom** | - | `C` / `Home` |
| **Switch Reference Mode** | **Heliocentric / Helical 60° / Milky Way** Button | `M` |
| **Play / Pause Time** | Play/Pause Button | `Space` |
| **Quick Object Search** | **Search** Button | `/` or `Ctrl+K` / `Cmd+K` |
| **3D Distance & Light-Time Ruler** | **Ruler** Button / Telemetry Drawer | `X` |
| **Follow / Release Solar System** | **Follow Solar System** Button (Milky Way Mode) | `F` |
| **Zoom Out / Full View** | **Zoom Out** Button | `R` |
| **Release Focus / Exit Inspection Mode** | **Release** / **Exit** Button | `Esc` |
| **Cinematic Mode (Hide HUD)** | **Cinematic** Button | `H` |
| **Start / Stop Video Recording** | **REC** -> **Start Recording** | `V` |
| **Capture 3D Canvas Photo (PNG)** | **Photo** Button (or **REC** -> **Take Photo**) | `P` |
| **Fullscreen** | **Fullscreen** Button | `L` |
| **Switch Language (`EN / ID`)** | **`ID` / `EN`** Button (top-right) | - |
| **Open Controls & Shortcuts Guide** | `?` Button | `?` |

---

## 💻 Running Locally

This project is a **single-file HTML** application with no build step or local package installation required. However, because it uses `<script type="module">` and the **WebCodecs** recording API, serve it over a local HTTP server (rather than opening directly via `file://`):

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/kenzohikari/3d-solar-system-simulator.git
   cd 3d-solar-system-simulator
   ```
2. **Start a Local HTTP Server** *(pick one)*:
   - **Python 3:**
     ```bash
     python -m http.server 8080
     ```
   - **Node.js:**
     ```bash
     npx serve -p 8080
     ```
   - **VS Code:** Install the **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.
3. **Open in Browser:**
   Visit `http://localhost:8080/` in any modern browser with **WebGL2** support (Chrome, Edge, Brave, Firefox, or Safari).

> [!NOTE]
> An internet connection is required on first load to fetch **Three.js** (`cdn.jsdelivr.net`), **Tailwind CSS**, and TopoJSON coastline/border data (`world-atlas`). After the first successful vector-atlas build, its Earth textures are cached in IndexedDB and remain sharp on later loads even if the TopoJSON border data is unreachable; without that cache, Earth continents automatically fall back to the built-in procedural generator.

---

## 🛠️ Tech Stack

* **Three.js (`v0.188.0`)**: WebGL2 3D rendering, custom GLSL shaders, `InstancedMesh`, anti-flicker dynamic depth buffering, screen-space GPU anti-aliased lines, distance-based LOD, and **`Ultra SSAA (2×)` RGSS (desktop default, except Firefox) + `4× MSAA` desktop / `2× MSAA` mobile including desktop-site mode (SSAA OFF Chromium) + `GLSL fwidth` AA + `SMAAPass` (non-MSAA fallback, Firefox default) + `UnrealBloomPass`**
* **TopoJSON (`world-atlas@2/countries-110m`)**: Earth borders & coastlines with a zero-dependency decoder, IndexedDB-cached vector-atlas textures, and procedural fallback
* **IndexedDB & `localStorage`**: Progressive planet and Earth vector-atlas texture caching with bounded storage timeouts, plus bilingual HUD, layer, and session persistence
* **Tailwind CSS**: Responsive colorless **Clear Obsidian Crystal Glass** HUD (*Dark Obsidian / Frosted Ice Light theme toggle*, *Adaptive Split* layout with pure-GPU `translate3d` collapsible bottom sheet, seamless *inner-hairline* pills & anti-wash-out floating buttons, *Luminous Touch Halo* sliders, *Jelly Stretch* tactile switches, and zero-flicker `0.24s` single-layer glass popups) with native **SF Pro / SF Mono** on Apple devices and **Inter / JetBrains Mono** fallback across Desktop, Mobile Portrait & Landscape
* **WebCodecs (`VideoEncoder` + `mp4-muxer`) & `MediaRecorder`**: Full HD MP4 video recording directly from the WebGL canvas

---

## 📚 Scientific References

* **NASA JPL Solar System Dynamics (SSD) & Horizons:** J2000 orbital elements, rotation periods, axial tilts, and physical parameters for planets, natural satellites, major asteroids, and comets.
* **IAU Working Group on Cartographic Coordinates and Rotational Elements (WGCCRE):** Rotation pole directions (RA/Dec) and prime-meridian elements (W0/Wdot) for the planets and Pluto.
* **IAU Minor Planet Center (MPC):** Dwarf planet and TNO classifications (Plutinos, Cubewanos, Scattered Disc, Sednoids) and confirmed natural satellite counts (Saturn `274`, Uranus `29`, Jupiter `95`).
* **NASA / ESA / JAXA Mission Archives:** Spacecraft geometry specs, trajectories, and current mission status (*Parker Solar Probe, BepiColombo MPO & Mio, JWST, ISS, MRO, Hera, Juno, Cassini–Huygens, New Horizons, Voyager 1 & 2*).
* **GRAVITY Collaboration, Event Horizon Telescope (EHT), Fermi/eROSITA & ESA Gaia:** *Sagittarius A&#42;* mass and event horizon parameters, *SBbc* Milky Way spiral structure, Solar kinematics in the *Orion–Cygnus Spur*, and *Fermi & eROSITA* halo lobes.
* **IAU & Hipparcos–Gaia Star Catalog:** Real sky coordinates (RA/Dec) and apparent magnitudes for the primary stars across all 12 constellations.

> [!NOTE]
> **Visual Scale Note:** For readability within a single 3D viewport, outer orbital distances and extreme eccentricities (such as comets, Sedna, and interstellar probes) are visually compressed, while all telemetry panel figures and diameter ratios in **Size Lineup** mode reflect real astrophysical measurements.
