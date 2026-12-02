# Pencil Whip (ME2804)

An open-world driving game in the style of the classic crime sandbox games (original world, characters and art), teaching:
Aircraft Maintenance · Certificate of Release to Service (CRS) · Certificate of Maintenance Review (CMR) · Technical Log.
Content comes from slides 64–73, 99–104, 110, 116, 121, 125 and 127 of the ME2804 deck.

## How it plays
- Explore Vista Bay Airport on foot or in any vehicle (`F` to get in, or to take one; `W A S D` drive, `Space` handbrake).
- **Run**: hold `Shift` on foot to sprint (on touch: push the stick fully or hold **RUN**). Sprinting drains the stamina bar above the radar; run it empty and you're winded until it recovers.
- **Fly**: walk up to any of the four aircraft and press `F`. `Shift`/`E` throttle up, `Q` throttle down, `S` (or `↑`) pitch up, `W` (or `↓`) pitch down – like pushing and pulling a joystick – `A`/`D` bank and steer, `Space` wheel brakes. Reach take-off speed on the long open apron or the runway, then hold `S` to pull up. (Throttle isn't on Ctrl because Ctrl+W would close the browser tab.) The light aircraft 9V-VBX is cleared to fly; taking an airliner adds ★★ heat. Land gently (wings level, slow descent) or you crash and wake up at the Training Centre.
- **Parachute**: press `F` in the air (above 15 m) to bail out, and `F` again to open the parachute (it opens by itself at 45 m). Steer with `A`/`D`, glide faster or slower with `W`/`S`. The abandoned aircraft crashes and is back on its stand a few seconds later. On touch: stick to climb/dive and bank, throttle is automatic (hold BRAKE to slow), ENTER/EXIT to bail out and open the chute.
- **Helicopters**: two helicopters wait on helipads (GA apron and next to the Training Centre). Press `F` to board and let the rotor spin up, then `↑`/`Space` climb, `↓`/`Shift` descend, `W`/`S` fly forward/back, `A`/`D` turn, `←`/`→` strafe. Land gently on the ground or on any rooftop; hit something hard or come down too fast and you crash. `F` in the air bails out with the parachute. On touch: stick to fly and turn, ▲ UP / ▼ DOWN buttons to climb and descend.
- Aircraft are grounded while you're on a mission.
- Walk or drive into a contact's coloured marker on the radar to start a mission. There are 5 contacts and 9 missions: each mission's cutscene teaches the rules, then you drive to objectives, chase down Pencil Whip vehicles and answer checks (quizzes, select-all, sort).
- **★ Heat**: taking occupied vehicles, hitting pedestrians, ramming inspectors or making a wrong call sends CAAS inspectors after you. Lose them by staying out of sight, or clear your heat at the pink **R** Records Desk by answering a question. If they box you in, you're busted and sent to the Training Centre for a refresher.
- Every fact you learn goes into the **Notebook** (`N`). 12 hidden logbook pages add more.
- Finish all 9 missions to open the **Licence Board** exam (10 questions, 8 to pass) and earn a certificate.
- Progress is saved in `localStorage`.

## Design Cay (second island)
East of Vista Bay, across a bridge (or fly there by plane or helicopter), **Design Cay** teaches SAR Part 21 design approvals from slides 81–89:
- **T – Dr. Lena Ortiz, Type Certification**: the Design → Production → Flight Test sequence, who issues a TC (State of Design), and CAAS letters of acceptance.
- **S – Marco Lim, STC Mod Hangar**: major vs minor design changes, what an STC is, who issues it (State of Registry), DOA, and data kept for the life of the product.
- **P – Priya Nair, STSO Parts Plant**: STSO approval for articles installed on aircraft, DOA or design configuration control, POA and CAAS(AW)95, and data kept for 2 years after production stops.
- Six missions (sequencing, blind collect, sort, chases off the island), four more hidden logbook pages, and a **Design Board** exam with its own certificate once all six are done. The island's missions are available from the start.

## Compliance Key (third island)
South of Design Cay, across a second bridge (or by air), **Compliance Key** covers slides 87–96, 115 and 132–134:
- **M – Hana Yusof, Repair Design Office**: approved procedures in the SRM/AMM, when a repair becomes a repair design, minor repair designs approved by DOA holders vs major ones only by the Authority.
- **D – Victor Tan, DOA Design House**: who must hold DOA, DOA privileges, design signatories, and Singapore's DOA/POA/SAR-145 numbers.
- **F – Grace Lee, POA Factory**: POA or a letter of agreement for production, the DOA link, CAAS(AW)95 (vs a distributor's CAAS(AW)96).
- **A – Inspector Ravi, SB/AD Bulletin Centre**: who issues Service Bulletins (optional), Airworthiness Directives (mandatory, SAR Part 39), how an AD can mandate an SB, and the 2011 B737-300 lap-joint case study with the parked 9V-VBF.
- Eight missions, four more hidden logbook pages, and a **Compliance Board** exam with its own certificate once all eight are done. Available from the start.

## Licence Lagoon (fourth island)
East of Compliance Key, across a third bridge (or by air – there's a helicopter, 9V-HVC, on the island), **Licence Lagoon** covers **SAR Part 66 – Aircraft Maintenance Licensing**, slides 97–113:
- **E – Evan Koh, Licence Category School**: Cat A / B1 / B2 / C, sub-categories (A1–A4, B1.1–B1.4), B1 vs B2 on avionics, Cat A limited to endorsed tasks you personally performed.
- **G – Gopal Singh, CAAS Licensing Office**: applying (21+, English, a demonstrated need, knowledge and experience), 2-year validity, renewing 1–3 months before expiry, lapsed licences (under/over 24 months, M09 & M10), no back-dating.
- **J – Jasmine Wong, SAR-147 Training School**: aircraft (engine) type ratings, certifying only on endorsed types, who gives Cat A task, type theory and type practical training.
- **V – Vikram Das, Certifying Staff Centre**: who needs an AML, why an AML alone isn't enough (SAR-145 certification authorisation, 6 months in 2 years), and staying within the licence's limits.
- Eight missions, four more hidden logbook pages, and a **Part 66 Board** exam with its own certificate once all eight are done. Available from the start.

## Graphics
- Day–night cycle (one game hour every 30 seconds) with a sunset sky, stars, lit windows, street lamps and headlights at night; the clock is under your cash.
- Real-time shadows, glossy reflective car paint and glass, animated sea, tyre smoke and skid marks, crash dust, curbs, crossings, shop fronts and rooftop billboards.
- **Graphics: High / Low** in the pause menu. Low turns off shadows and uses a lower resolution; it's the default on phones and tablets.

## Files
- `content.js` – facts, contacts, missions and exam questions (edit here to change content)
- `game.js` – world, driving, traffic, pedestrians, heat/inspectors, missions, HUD
- uses `../game/three.min.js` (three.js r128, MIT)
