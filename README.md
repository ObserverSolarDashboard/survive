# Grid Down — Survival Operations Field Guide

A comprehensive, standalone HTML emergency preparedness dashboard designed for grid-down scenarios. Built with Davidson Disaster Cycle and ECDO (Earth Crustal Displacement Object) frameworks overlaid on all planning decisions.

**Target Regions:** Boise ID Foothills · Prescott AZ Foothills · Reno NV Foothills (2,000–4,000 ft elevation)

---

## Features

- **Single-file HTML** — no server, no dependencies, works completely offline after first load
- **Dark / Light mode** — toggle in toolbar, preference saves to localStorage and restores on reload
- **Font size control** — S / M / L / XL scaling for all text
- **Full PDF export** — one button opens every tab, every accordion, and every location panel before triggering the browser print/save dialog — the entire guide in one PDF
- **Expandable accordion sections** — concise summaries with detailed step-by-step how-to guidance inside each section
- **Embedded field references** — key protocols from "Where There Is No Doctor", "Ditch Medicine", and "Where There Is No Dentist" are written directly into the guide — no external links required
- **Novice-friendly** — step-by-step instructions written for someone with no prior training in any domain
- **Fluoride-free** — all dental protocols use natural alternatives: baking soda, xylitol, activated charcoal, neem, coconut oil

---

## Tabs & Content

### 💧 Water
- Rainwater capture system (roof selection, first-flush diverters, pre-tank filtration)
- Underground cistern installation step-by-step
- Hand-pump well systems (Simple Pump, Bison Pump, sand-point driven wells)
- Well shocking and annual maintenance procedure
- Purification methods (Berkey ceramic, UV SteriPen, boiling/rocket stove, SODIS solar)
- Regional field notes and action items for Boise ID, Prescott AZ, and Reno NV foothills

### 🩺 Medical
- **Proactive dental care** — natural brushing (baking soda, xylitol, neem, activated charcoal), oil pulling, remineralization, pre-event dental work checklist — no fluoride
- **Burn prevention** — safe cooking setup, fire circle rules, fuel storage, protective clothing protocols
- **Infection prevention** — hand hygiene without running water (tippy-tap), latrine construction, kitchen sanitation, wound monitoring
- Hemorrhage control (tourniquet step-by-step, wound packing, chest seals)
- Wound care, suturing technique, infection recognition
- Burn assessment (Rule of Nines) and Silvadene treatment
- Dental emergency treatment (abscess antibiotics, I&D drainage, nerve block, extraction step-by-step)
- Emergency childbirth — all 3 stages with postpartum hemorrhage protocol
- Radiation exposure (nuclear, CME/geomagnetic, dirty bomb) + Potassium Iodide protocol
- Electrical shock scene safety and post-shock monitoring
- Volcanic ash response (regional risk for all 3 locations, respiratory/eye treatment, roof collapse)
- Full pharmaceutical cache with fish antibiotic equivalents
- **Embedded field references:**
  - "Where There Is No Doctor" — ABCDE primary survey, shock treatment, ORT formula, fever management, CPR for adults/children/infants
  - "Ditch Medicine" (Coffee) — wound closure decisions, simple interrupted suture step-by-step, abscess I&D
  - "Where There Is No Dentist" (Dickson) — dental exam guide, temporary fillings, lost crown re-cementation, abscess drainage

### 🌾 Food & Calories
- Long-term storage (Heaven's Harvest / LDS protocol, 25–30 year shelf life items)
- Protein/fat priority strategy with anti-rabbit-starvation guidance
- Animal processing guides with full dispatch, skinning, gutting, and preservation steps for: chicken, rabbit, goat, pig
- Dangerous berry species ID guide for western highlands (8 toxic species with appearance and toxicity detail)
- Heirloom seed storage and selection
- Elevation planting guide for 2,000–4,000 ft (short-season varieties, frost dates)

### 🛡 Security
- Observation post siting, no-electricity OP equipment, physical hide construction
- OPSEC — pre-event social media audit, light/sound/smell discipline, cover story development, gray man property
- Perimeter systems — tripwire alarms, thorny barrier planting, hog panel + concertina wire, structure hardening
- Patrol doctrine — rotation math, route randomization with die-roll system, radio protocol, challenge/response, duress word
- Offense vs. defense doctrine — full two-column strategic framework with fire-and-movement, defense in depth, fallback planning
- Community defense — checkpoint design, skills inventory, mutual aid, refugee policy

### ⚙ Tactical Gear
- Firearms by role with ammo stockpile targets and training requirements
- Body armor and plate carriers
- Load-bearing gear, patrol packs, holsters, boots
- Communications gear (Baofeng radios, shortwave, solar charging, thermal night vision, binoculars, signal mirrors, Geiger counters)
- Navigation (topographic maps, compass, GPS with Faraday storage for EMP/CME protection)
- Tools grid: cutting, digging, rope/rigging, repair, fire starting, hygiene and sanitation
- Guard dog breed selection and veterinary supply list

---

## Frameworks Applied

- **Ben Davidson's Solar Micronova / Disaster Cycle** — Suspicious0bservers
- **ECDO (Earth Crustal Displacement Object) Theory** — The Ethical Skeptic

These frameworks inform risk weighting for location selection, water system redundancy, food storage duration targets, geological/geomagnetic considerations, and the post-event agricultural impact sections. The practical content is actionable regardless of which risk framework you subscribe to.

---

## Usage

### View in Browser
Open `survival-v5.html` directly in any modern web browser. No internet connection required after the Google Fonts initial load (fonts fall back gracefully if offline).

### Export Full PDF
1. Open the file in Chrome, Firefox, or Safari
2. Click **⬇ Export Full PDF** in the toolbar
3. The guide automatically expands all sections, shows all tabs, and opens the print dialog
4. In the print dialog: select **Save as PDF**, set paper size to **Letter** or **A4**, set margins to **Minimum** or **None**, enable **Background graphics**

> **Tip for best PDF quality:** Use Chrome or Edge. In the print dialog, set "More settings → Background graphics" to enabled for colored headers and banners to print correctly.

### Host on GitHub Pages
1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, root directory
4. Your guide will be live at `https://yourusername.github.io/repo-name/survival-v5.html`

### Push via Command Line
```bash
git init
git add .
git commit -m "Initial commit — Grid Down Survival Operations Guide v5"
git remote add origin https://github.com/yourusername/grid-down-guide.git
git push -u origin main
```

---

## Design Notes

- **Fonts:** IBM Plex Sans + IBM Plex Mono (same as the Real Estate Scouting Guide and Off-Grid Farm Dashboard)
- **Color system:** Consistent green / amber / red / blue / purple semantic color coding across all sections
- **No fluoride** in any dental protocol — natural alternatives only (baking soda, xylitol, neem, activated charcoal, oil pulling)
- **No external links** to PDFs or references — all key content is embedded directly in the guide

---

## Reference Sources (Embedded)

| Guide | Embedded Sections |
|-------|------------------|
| Where There Is No Doctor (Werner) | ABCDE survey, shock, ORT, fever, CPR |
| Where There Is No Dentist (Dickson) | Exam, fillings, crowns, abscess I&D |
| Ditch Medicine (Coffee) | Wound closure decisions, suturing, surgical I&D |
| Emergency Childbirth (White) | All 3 stages + postpartum hemorrhage |
| TCCC Manual | Stop the Bleed, tourniquet, wound packing, chest seals |

---

## Key Supply Sources

| Category | Source |
|----------|--------|
| Freeze-dried food | Heaven's Harvest, Thrive Life |
| Bulk grains/legumes | LDS Home Storage Centers (Bishop's Storehouse) |
| Heirloom seeds | Baker Creek Heirloom Seeds, Seed Savers Exchange, Territorial Seed |
| Fish antibiotics | Thomas Labs (Fish Mox, Fish Doxy, Fish Zole, Fish Flex, Fish Flox) |
| Hand pumps | Simple Pump (simplepump.com), Bison Pump |
| Potassium Iodide | IOSAT brand — FDA-approved only |
| Tactical medical | North American Rescue, Refuge Medical |
| Natural dental | Xylitol crystals, neem powder, activated charcoal powder, baking soda |

---

## Disclaimer

This document is for educational preparedness planning purposes only. Medical procedures described require proper training — consult qualified medical professionals and take hands-on courses (TCCC, WFR, Wilderness First Aid) before relying on any technique described here. Firearms laws vary by jurisdiction. Always comply with applicable laws and regulations.

---

## License

MIT License — use, share, and modify freely. Attribution appreciated but not required.


A comprehensive, standalone HTML emergency preparedness dashboard designed for grid-down scenarios. Built with Davidson Disaster Cycle and ECDO (Earth Crustal Displacement Object) frameworks overlaid on all planning decisions.

**Target Regions:** Boise ID Foothills · Prescott AZ Foothills · Reno NV Foothills (2,000–4,000 ft elevation)

---

## Features

- **Single-file HTML** — no server, no dependencies, works completely offline
- **Dark / Light mode** — toggle in toolbar, preference saves to localStorage
- **Font size control** — S / M / L / XL scaling for readability
- **PDF export** — one-click expands all sections and triggers browser print/save
- **Expandable accordion sections** — concise summaries with detailed how-to guidance inside
- **Novice-friendly** — step-by-step instructions written for someone with no prior training

---

## Tabs & Content

### 💧 Water
- Rainwater capture system (roof selection, first-flush diverters, pre-tank filtration)
- Underground cistern installation
- Hand-pump well systems (Simple Pump, Bison Pump, sand-point wells)
- Well shocking and maintenance
- Purification methods (Berkey ceramic, UV, boiling, SODIS solar)
- Regional field notes for Boise ID, Prescott AZ, and Reno NV foothills

### 🩺 Medical
- **Proactive care:** Dental hygiene protocol, burn prevention, infection prevention and sanitation
- Hemorrhage control (tourniquet, wound packing, chest seals)
- Wound care and suturing technique
- Burn assessment and Silvadene treatment protocol
- Dental emergency treatment (abscess, nerve block, extraction)
- Emergency childbirth — all 3 stages with postpartum hemorrhage management
- Radiation exposure (nuclear, CME/geomagnetic, dirty bomb) + KI protocol
- Electrical shock response and post-shock monitoring
- Volcanic ash event response (relevant to all 3 target regions)
- Full pharmaceutical cache with fish antibiotic equivalents

### 🌾 Food & Calories
- Long-term storage system (Heaven's Harvest / LDS protocol, 25–30 year shelf life items)
- Protein/fat priority strategy (anti-rabbit-starvation)
- Animal processing guides: chicken, rabbit, goat, pig (dispatch, skinning, gutting, preservation)
- Dangerous berry species ID guide for western highlands (8 species with appearance + toxicity)
- Heirloom seed storage and selection (Baker Creek, Seed Savers Exchange)
- Elevation planting guide for 2,000–4,000 ft (short-season varieties, frost dates)

### 🛡 Security
- Observation post siting and no-electricity OP equipment
- OPSEC (operational security) — pre-event audit, light/sound/smell discipline, gray man property
- Perimeter systems — passive early warning, physical barriers, structure hardening
- Patrol doctrine — rotation math, route randomization, radio protocol, challenge/response
- Offense vs. defense doctrine — two-column strategic framework
- Community and street defense — checkpoint design, mutual aid, refugee policy

### ⚙ Tactical Gear
- Firearms selection by role with ammunition stockpile targets
- Body armor and plate carriers
- Load-bearing gear and patrol packs
- Communications gear (Baofeng radios, shortwave, solar charging, thermal night vision)
- Navigation (topographic maps, compass, GPS + Faraday storage)
- Tools — cutting, digging, rope, repair, fire starting, hygiene
- Guard dog breed selection and veterinary supplies

---

## Frameworks

This guide applies two preparedness frameworks to all location and planning decisions:

- **Ben Davidson's Solar Micronova / Disaster Cycle** — Ben Davidson, Suspicious0bservers
- **ECDO (Earth Crustal Displacement Object) Theory** — The Ethical Skeptic

These frameworks inform risk weighting for location selection, water system redundancy, food storage duration targets, and geological/geomagnetic considerations. Both are treated as background context — the practical content is actionable regardless of which risk framework you use.

---

## Usage

### View in Browser
Open `survival-v4.html` directly in any modern web browser. No internet connection required after the Google Fonts initial load (fonts fall back gracefully offline).

### Export to PDF
1. Open the file in Chrome, Firefox, or Safari
2. Click **⬇ Export PDF** in the toolbar
3. In the print dialog, select **Save as PDF**
4. All accordion sections open automatically before printing

### Host on GitHub Pages
1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, root directory
4. Your guide will be live at `https://yourusername.github.io/repo-name/survival-v4.html`

---

## Reference Library (Print These)

| Title | Author | Notes |
|-------|--------|-------|
| Where There Is No Doctor | David Werner | Primary medical reference |
| Where There Is No Dentist | Murray Dickson | Free PDF — print and laminate key pages |
| Ditch Medicine | Hugh Coffee | Surgical field manual |
| Wilderness Medicine (5th Ed.) | Paul Auerbach | Comprehensive reference |
| Emergency Childbirth | Gregory White | Free PDF — field obstetrics |
| Tactical Combat Casualty Care Manual | NAEMSP | Stop the Bleed protocols |

---

## Key Supply Sources

| Category | Source |
|----------|--------|
| Freeze-dried food | Heaven's Harvest, Thrive Life |
| Bulk grains/legumes | LDS Home Storage Centers (Bishop's Storehouse) |
| Heirloom seeds | Baker Creek Heirloom Seeds, Seed Savers Exchange, Territorial Seed |
| Fish antibiotics | Thomas Labs (Fish Mox, Fish Doxy, Fish Zole, Fish Flex) |
| Hand pumps | Simple Pump (simplepump.com), Bison Pump |
| Potassium Iodide | IOSAT brand (FDA-approved only) |
| Tactical medical | North American Rescue, Refuge Medical |

---

## Disclaimer

This document is for educational preparedness planning purposes only. Medical procedures described require proper training — consult qualified medical professionals and take hands-on courses (TCCC, WFR, Wilderness First Aid) before relying on any technique described here. Firearms laws vary by jurisdiction. Always comply with applicable laws and regulations.

---

## License

MIT License — use, share, and modify freely. Attribution appreciated but not required.
