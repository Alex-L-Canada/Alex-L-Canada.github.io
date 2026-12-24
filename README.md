# Alex-L-Canada.github.io
# Sovereign — An Interactive World, Canadian & American History Explorable

## What This Explorable Is

**Sovereign** is an interactive historical strategy and history-learning explorable spanning **1500 to 2026**. Step into the command room of a nation on a zoomable, pannable antique world map, advance day-by-day through real history, and experience how major wars, revolutions, diplomatic treaties, and domestic reforms shaped the modern world.

### Key Features
- **Three Playable Modes:**
  - **World History Campaign (7 Eras, 1500–2026):** Lead up to **12 world nations** across the *Early Modern Era*, *Age of Revolution & Empire*, *High Imperial & Industrial Age*, *World War I & Interwar*, *World War II*, *Cold War & Decolonization*, and *Post–Cold War to Today*. Only nations that existed in your chosen era are playable, and only involved or allied nations display labels on the map.
  - **🍁 Canadian History: Worlds Collide (1534–2026):** A full playable campaign from Indigenous nations of Turtle Island, Jacques Cartier, Samuel de Champlain, and the Great Peace of Montreal (1701) through the Plains of Abraham, War of 1812, Confederation, Vimy Ridge, Juno Beach, Medicare, Nunavut, and 2026.
  - **🇺🇸 American History: The American Experiment (1565–2026):** A full playable campaign from Indigenous civilizations, St. Augustine (1565), and Jamestown (1607) through the Revolution, Constitution, War of 1812, Civil War, Reconstruction, World Wars, Civil Rights, Apollo 11, 9/11, Artemis II, and America's 250th Semiquincentennial (2026).
- **Decisions vs. Real History:** Pause on documented turning points, make a leadership choice, and compare your decision side-by-side with **How History Solved It** inside the 3-tab **Historical Library** (*Chronicle*, *Era Events*, and *Full Nation*).
- **Diplomatic & War Council (Talk to Leaders & Generals):** Click any active country on the map—or click **Ask General**—to speak directly with era- and year-accurate **Country Leaders** and **Military Generals**. Ask quick questions like *"How will we do?"* (with a live readiness meter based on your national upgrades and upcoming crises) or type your own questions.
- **Randomized Citizen Q&As & National Upgrades:** As time advances, everyday citizens randomly ask era-specific history questions with your General giving the historical answer, and War Council check-ins let you upgrade **Soldiers**, **Infrastructure**, **Money**, and **Resources** with era-specific strategic feedback.

---

## Built With

- **HTML5** — semantic layout, accessible dialogs, and interactive controls
- **CSS3** — custom antique parchment & brass dark-mode styling, responsive layout, and animations
- **Vanilla JavaScript (ES6+)** — game loop, timeline engine, interactive map controls, citizen Q&A system, and diplomatic Q&A engine
- **Inline SVG** — 185-country antique world map rendered in a Miller cylindrical projection with custom filters, graticules, mountain ranges, compass rose, and alliance routes
- **Zero external JavaScript libraries or backend frameworks** — 100% static client-side web code

### Project Files
- `index.html` — main multi-file entry point
- `styles.css` — full stylesheet
- `data.js` — eras, countries, alliances, timeline wars/crises, citizen Q&As, and investment prompts
- `nation-history-data.js` — domestic history archive across all 12 playable nations
- `world-map-data.js` — pre-projected SVG country shapes, capitals, and mountain coordinates
- `diplomacy.js` — era/year-accurate Leader & General personas, bilateral history, readiness evaluator, and Q&A engine
- `game.js` — core simulation, map interaction, live clock, library, and Diplomatic Council UI controller
- `assets/` — officer portrait SVG and rustic ambient backdrop images
- `sovereign-standalone.html` — self-contained single-file bundle with all CSS, JS, and images inlined

---

## How to Run It

No build tools, package installs, or backend server are required.

### Option 1: Play Live on GitHub Pages
Open the repository's published GitHub Pages link in any modern desktop or mobile browser (Chrome, Edge, Firefox, or Safari).

### Option 2: Run Locally (Single Standalone File)
1. Download `sovereign-standalone.html` (or `index.html` if renamed in your repo).
2. Double-click it to open it directly in your browser.

### Option 3: Run Locally (Multi-File Source)
1. Clone or download this repository, keeping all files and the `assets/` folder in the same directory:
   ```bash
   git clone <your-repo-url>
   ```
2. Open `index.html` directly in your browser, or run a local static server (such as the VS Code **Live Server** extension or `npx serve`).

---

## Credits & Attributions

### Libraries & Code
- **No third-party JS/CSS libraries** were used; all game logic, styling, and UI components were written in vanilla HTML, CSS, and JavaScript (developed with AI-assisted coding).

### Geographic Data
- **World Map Country Boundaries:** Derived from **[Natural Earth](https://www.naturalearthdata.com/)** 1:50m Cultural Vectors (`ne_50m_admin_0_countries`), released in the **Public Domain**, pre-projected to SVG paths in `world-map-data.js`.

### Historical Sources & Reference Material
- Reference books and historical PDFs accessed via the **[Internet Archive](https://archive.org/)**, including:
  - **OpenStax**, *World History, Volume 2: from 1400* (Ann Kordas, Ryan J. Lynch, Brooke Nelson, Julie Tatlock) — licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
  - **OpenStax**, *U.S. History* (P. Scott Corbett, Volker Janssen, John M. Lund, Todd Pfannestiel, Sylvie Waskiewicz, Paul Vickery) — licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
  - **Facts On File**, *Encyclopedia of World History* (Marsha E. Ackermann, Michael J. Schroeder, Janice J. Terry, Jiu-Hwa Lo Upshur, Mark F. Whitters).
- **CBC**, *Canada: The Story of Us* — Episode 1, *"Worlds Collide"* (thematic inspiration for early Canadian history), supplemented by *The Story Of Canada* (1534–2026) and *Comprehensive American History (Parts 1–4)* study compilations.

### Visual Assets & Typography
- `assets/commander-portrait.svg` — custom vector officer portrait SVG created for this project.
- `assets/bg-war-rustic-day.jpg` & `assets/bg-war-rustic.jpg` — AI-generated rustic parchment war-room background artwork.
- **Typography & Flags** — standard system fonts (`Georgia`, `Times New Roman`, system UI sans-serif) and standard Unicode flag/symbol emojis provided by the user's operating system.
