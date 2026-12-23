# 🌌 3D Solar System & Milky Way Simulator

🌐 **Language:** **English** | [Bahasa Indonesia](README.id.md)

![Three.js](https://img.shields.io/badge/Three.js-v0.187.0-0a84ff?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-SSAA_2x_%2B_4x_MSAA_%2B_Bloom-38bdf8?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Clear_Obsidian_Glass_HUD-1e293b?style=flat-square&logo=tailwindcss&logoColor=white)
![Bilingual](https://img.shields.io/badge/Language-EN%20%2F%20ID-10b981?style=flat-square)
![Video Recorder](https://img.shields.io/badge/Recorder-WebCodecs%20MP4-f43f5e?style=flat-square)

![Heliocentric Mode (0°)](assets/helio.png)
*Heliocentric Mode (`0°`): classic Solar System on a flat ecliptic plane*

![Galactic Helical Mode (60.2°)](assets/helical.png)
*Galactic Helical Mode (`60.2°`): 3D helical trajectories through interstellar space*

![Milky Way Galaxy Map (SBbc)](assets/milkyway.png)
*Milky Way Galaxy Map (`SBbc`): up to 75,000 stars & 7 satellite dwarf galaxies*

An interactive **Three.js** (WebGL) simulation of Keplerian orbital mechanics, from the Solar System up to the Milky Way, in **English** or **Indonesian**.

It includes 8 planets, 16 dwarf planets, 39 natural satellites, 4 double-tailed comets, **11 spacecraft**, the interstellar object **1I/ʻOumuamua**, and thousands of asteroid and trans-Neptunian bodies, among them **99942 Apophis**, **101955 Bennu**, **2060 Chiron**, and the double-ringed **10199 Chariklo**. Surfaces and atmospheres are generated with shaders, and Earth has vector coastlines, cyclone clouds, and auroras. You can also compare sizes side by side in **Size Lineup** mode or explore a 3D map of the galaxy.

🔗 [**Live Demo**](https://3d-solar-system-simulator.vercel.app/)

> [!TIP]
> Select any planet or spacecraft and press **`6`** (or click **Atmosphere**) to view the horizon curvature and atmospheric glow from low orbit, press **`U`** to open the **Size Lineup** comparison mode, double-click/double-tap on any body or deep space for smart zoom, or press **`H`** to enter HUD-free **Cinematic Mode**.

---

## 🚀 Three Cosmic Reference Modes (`M`)

1. **☀️ Heliocentric Mode (0° Ecliptic):** Classic Sun-centered view with a flat ecliptic plane for inspecting orbital resonances, inclinations, sidereal vs. retrograde rotation, eclipses, Perihelion/Aphelion markers, and planetary moon systems.
2. **🌀 Galactic Helical Mode (60.2° Tilt):** Visualizes the Solar System traveling at ~230 km/s through interstellar space, pulling all 8 planets along color-coded 3D cylindrical helical paths (cusp-free at `Helical Speed ≥ 1.0×`), interstellar star streams, an optional vertical galactic oscillation (*Galactic Wave*), and a celestial constellation sphere tilted `60.2°` alongside the ecliptic. When locking onto a target, switching **Heliocentric ↔ Helical** preserves camera focus on that object.
3. **🌌 Milky Way Galaxy Map Mode (SBbc):** Simulates up to 75,000 stars in differential rotation (**clockwise as seen from the North Galactic Pole**, with trailing spiral arms) styled after **ESA/Gaia DR3** (warm cream-gold core & dynamic **`x1` elliptical-orbit Galactic Bar**, bronze-to-slate outer disk gradient, filamentary dust lanes, and 4 balanced *flocculent* spiral arms: *Perseus, Scutum-Centaurus, Sagittarius-Carina, Norma*), *Orion-Cygnus Spur*, *Sagittarius A\**, *Omega Centauri*, **optional *Fermi & eROSITA* gamma-ray/X-ray lobes (*false-color*)**, and 7 satellite dwarf galaxies (*LMC, SMC, Sagittarius dSph, Sculptor, Draco, Ursa Minor, Fornax*) with independent visibility toggles.

> Mode transitions use **Spherical Log-Zoom** and a *sine-Hermite* easing curve synced to exponential scale shifts, with automatic speed damping during high `Time Speed` for smooth, jerk-free camera motion.

---

## ✨ Key Features

### 📏 Size Lineup (`U`)
- Puts bodies side by side at true relative diameters, with Earth-ratio badges.
- Three presets: With Sun (25 objects: the Sun at 109× Earth, 8 planets, 16 dwarf planets), Planets & Dwarfs (24), and 8 Planets.
- Sort large to small, step through with Prev and Next, or drag to pan.

### 🌐 Interface and Languages
- Switch between English and Indonesian at any time, with a dark or light theme.
- The layout adapts to the screen: side drawer and bottom sheet on wide screens, compact dock on phones.
- The telemetry panel covers 92 planets, moons and smaller bodies, 16 galactic entities and 12 constellations.
- Search with `/`. Your settings and last session are saved in the browser, and Reset clears them.

### 🔍 Anti-Aliasing
- Ultra SSAA (2×) is on by default on desktop. Firefox uses SMAA instead, though you can still turn SSAA on.
- With SSAA off, desktop Chromium falls back to 4× MSAA to save GPU power.
- Badges in the bottom corner show the active mode and frame rate.

### 🎨 Colors and Inspection
- Planets, notable asteroids, comets, spacecraft and constellations each have their own color for labels, dots and orbit lines.
- Spin any focused object freely, and see where its perihelion and aphelion are.
- The Pluto-Charon barycenter can be selected on its own.

### 🌍 Earth
- Vector coastlines and country borders that you can toggle.
- Day and night terminator, city lights, sun glint on the ocean and auroras at both poles.
- 3D noise clouds with four seasonal cyclone basins, plus extra surface detail up close.

### ☀️ Sun and Planets
- An animated plasma Sun with a corona.
- Surface features such as Mercury's Caloris Basin, Mars' Valles Marineris and Olympus Mons, and both Martian polar caps.
- Venus has a fast retrograde cloud layer. The giant planets have moving cloud bands, including Jupiter's Great Red Spot and Saturn's polar hexagon.

### 🌕 39 Natural Satellites
- The Moon, Phobos, Deimos, the four Galilean moons and Amalthea.
- 9 Saturnian moons (including Titan, Iapetus with its ridge, Hyperion and Phoebe), 5 Uranian and 3 Neptunian moons.
- Moons of dwarf planets, including Ilmarë and Hiʻiaka.
- Tidal locking and real-time eclipse shadows.

### ❄️ 16 Dwarf Planets
- Ceres, Orcus, Pluto, Salacia, Haumea, Quaoar, Makemake, Gonggong, Eris and Sedna.
- 307261 Máni (formerly 2002 MS4, named in 2025), 20000 Varuna, 2017 OF201, 174567 Varda, 28978 Ixion and 2012 VP113.
- Also in the scene: Centaurs 2060 Chiron and 10199 Chariklo, and near-Earth asteroids 99942 Apophis and 101955 Bennu.

### ☄️ Comets and 1I/ʻOumuamua
- Halley, Hale-Bopp, Encke and 67P/Churyumov-Gerasimenko, with tails that grow near perihelion.
- 1I/ʻOumuamua, the first confirmed interstellar object, on its hyperbolic path (e = 1.201, perihelion 0.255 AU, inclination 122.74°).

### 🛰️ 11 Spacecraft
- From the Sun outward: Parker Solar Probe, BepiColombo (MPO and Mio), JWST, ISS, Mars Reconnaissance Orbiter, Juno, Cassini-Huygens, New Horizons, Voyager 2 and Voyager 1.

### 🪨 Belts and Constellations
- Thousands of objects in the asteroid belt, Jupiter Trojans, Kuiper Belt and Scattered Disc, kept clear of the camera and your target.
- 12 clickable constellations at their real sky coordinates.

### ⏱️ Time, Tour and Camera
- LIVE mode moves the Solar System to today's sky, with real orbital speeds for all 39 moons and 7 orbiting spacecraft.
- The default speed is 2 days per second, with slow presets from 1 minute to 2 days.
- A guided tour with 101 stops (90 Solar System, 11 Galaxy).
- Six follow-camera angles, including a low-orbit atmosphere view.

### 🎬 Photo and Video
- Take a PNG photo with `P` or record MP4 video with `V`, without the interface in the frame.
- Choose full screen, 1920×1080 or 1080×1920, at 30 or 60 FPS.
- Anti-Drop locks the frame rate while recording.

### 📐 Distance Ruler (`X`)
- Measures distance and light travel time between any two objects in the Solar System.
- For spacecraft, it also shows the round-trip signal time.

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
> An internet connection is required on first load to fetch **Three.js** (`cdn.jsdelivr.net`), **Tailwind CSS**, and TopoJSON coastline/border data (`world-atlas`). If the vector map data is unreachable, Earth continents automatically fall back to the built-in procedural generator.

---

## 🛠️ Tech Stack

* **Three.js (`v0.187.0`)**: WebGL2 3D rendering, custom GLSL shaders, `InstancedMesh`, anti-flicker dynamic depth buffering, screen-space GPU anti-aliased lines, distance-based LOD, and **`Ultra SSAA (2×)` RGSS (desktop default, except Firefox) + `4× MSAA` (SSAA OFF Chromium) + `GLSL fwidth` AA + `SMAAPass` (non-MSAA, Firefox default) + `UnrealBloomPass`**
* **TopoJSON (`world-atlas@2/countries-110m`)**: Earth borders & coastlines with a zero-dependency decoder and procedural fallback
* **Tailwind CSS**: Responsive colorless **Clear Obsidian Crystal Glass** HUD (*Dark Obsidian / Frosted Ice Light theme toggle*, *Adaptive Split* layout with pure-GPU `translate3d` collapsible bottom sheet, seamless *inner-hairline* pills & anti-wash-out floating buttons, *Luminous Touch Halo* sliders, *Jelly Stretch* tactile switches, and zero-flicker `0.24s` single-layer glass popups) with native **SF Pro / SF Mono** on Apple devices and **Inter / JetBrains Mono** fallback across Desktop, Mobile Portrait & Landscape
* **WebCodecs (`VideoEncoder` + `mp4-muxer`) & `MediaRecorder`**: Full HD MP4 video recording directly from the WebGL canvas
* **Rendering details**: 4-tap RGSS downsample up to 4K, screen-space anti-aliased orbit lines, `fwidth()` specular AA, GPU `translate3d` bottom sheet
* **Recording details**: Web Worker offloading on desktop, hybrid CFR/VFR frame pacing, even-dimension main-thread encoding on mobile

---

## 📚 Scientific References

* **NASA JPL Solar System Dynamics (SSD) & Horizons:** J2000 orbital elements, rotation periods, axial tilts, and physical parameters for planets, natural satellites, major asteroids, and comets.
* **IAU Minor Planet Center (MPC):** Dwarf planet and TNO classifications (Plutinos, Cubewanos, Scattered Disc, Sednoids) and confirmed natural satellite counts (Saturn `274`, Uranus `29`, Jupiter `95`).
* **NASA / ESA / JAXA Mission Archives:** Spacecraft geometry specs, trajectories, and current mission status (*Parker Solar Probe, BepiColombo MPO & Mio, JWST, ISS, MRO, Juno, Cassini–Huygens, New Horizons, Voyager 1 & 2*).
* **GRAVITY Collaboration, Event Horizon Telescope (EHT), Fermi/eROSITA & ESA Gaia:** *Sagittarius A\** mass and event horizon parameters, *SBbc* Milky Way spiral structure, Solar kinematics in the *Orion–Cygnus Spur*, and *Fermi & eROSITA* halo lobes.
* **IAU & Hipparcos–Gaia Star Catalog:** Real sky coordinates (RA/Dec) and apparent magnitudes for the primary stars across all 12 constellations.

> [!NOTE]
> **Visual Scale Note:** For readability within a single 3D viewport, outer orbital distances and extreme eccentricities (such as comets, Sedna, and interstellar probes) are visually compressed, while all telemetry panel figures and diameter ratios in **Size Lineup** mode reflect real astrophysical measurements.
