# Design record — Apache 3800 cyberdeck panels

Everything an agent or collaborator needs to continue the design: what was
decided, why, where every number came from, what is still open. Keep it
current — append to the decision log when you change something.

Coordinates: mm, origin at the centre of the case opening, **−Y = front
(handle)**, **+Y = hinge**, +X = right. Numbers below are for the current
`config.scad` defaults.

---

## 1. Hardware (decided by the owner)

| Item | Choice | Status |
|---|---|---|
| Case | Harbor Freight **Apache 3800** (item 63927) | owned |
| Screen | **VILVA V156F1** 15.6" FHD portable monitor ([amazon.com/dp/B0BTSFVMLV](https://www.amazon.com/dp/B0BTSFVMLV)), USB-C + mini-HDMI | model known (2026-10-05); preset `vilva15.6` from the listing — **not measured yet** |
| Keyboard | **Logitech K400 Plus** (keyboard + touchpad, wireless, 2×AA) | decided; modelled from a STEP |
| Base mounting | **Printables 1478000 "Apache 3800 Panel Bracket"** (4-piece ring, M3 heat-set inserts) | owner has the STEP + a Bambu `.3mf` for it |
| Printing | **owner has no 3D printer** — order from a print service (material/service not chosen) | tile limit `bed = [256, 256]` → lid panel split into 2 × 2 tiles |
| Base plate | **flat 1/8" 5052 aluminium**, one piece, cut by **SendCutSend** from `cut/base_plate.step` / `.dxf`; **raw finish** (no paint/anodize/powder coat); 1:1 Cricut mock-up from `cut/base_plate.svg` first | owner's choice 2026-10-30; printed faceplate archived |
| Computers | **Raspberry Pi 2B + Pi Zero 2 W + Pico W** (all 5 V, micro-USB power) | owner 2026-10-30; **Zero 2 W = SDR node** (plan 2026-10-30, §1.1); Pi 2B = main console; Pico W = power/shutdown helper (DIY pack) |
| Battery | **4 × 58E 21700 (bought 2026-12-03; assumed Samsung INR21700-58E — confirm brand), 4S1P (series, 12–16.8 V), in a cell holder** (fast USB-C PD charging) (no spot welding). ~68 Wh at 5 V → ~7 h typical; ~1.5–2 h charge on a 65 W PD charger | owner 2026-12-03 (was 50E, 1S4P); power boards not chosen; **don't design the bay without asking** |
| I/O boards / hub | **not chosen** | don't assume; ask |
| SDR | **RTL-SDR Blog V4** on the Zero 2 W, antenna on an SMA bulkhead in the plate | owner plan 2026-10-30 |

### 1.1 Zero 2 W — SDR node (owner's plan, 2026-10-30)

**Role.** Runs the radio full-time, separate from the Pi 2B: RTL-SDR on the
Zero, decoding locally — dump1090 (aircraft, 1090 MHz), rtl_433 (sensors,
433.92 MHz), Direwolf (APRS, 144.39 MHz in North America) — plus rtl_tcp to
stream raw IQ. The Pi 2B stays free for console work; the radio keeps running
through a Pi reboot or a later main-board swap.

**Hardware.** RTL-SDR Blog V4 on the Zero's **data** micro-USB (short OTG
adapter). Coax pigtail → **SMA female bulkhead in the aluminium plate**
(`ports` entry `sma` at (90, 106), 6.5 mm hole) so antennas screw on from
outside and come off for transport. Zero sits under the plate near the hub,
with some airflow.

**Power.** DIY pack: its own 5 V module off the terminal block. Power-bank
plan: one hub port → the Zero's **power** micro-USB (data port stays for the
SDR). Budget **~0.7–0.8 A / 3.5–4 W** (Zero 2 W decoding ~0.3–0.5 A + V4
~0.3 A) — the plan's "about half an amp / 2–3 W" is optimistic; use a port
rated ≥ 1 A. (Estimates — measure with the USB power meter.)

**Link to the Pi 2B: GPIO UART, 3 wires, TX/RX crossed.** Pi pin 8 (TXD) →
Zero pin 10 (RXD); Pi pin 10 → Zero pin 8; pin 6 ↔ pin 6 (GND). Both 3.3 V
logic — no level shifter.
- Zero `config.txt`: `enable_uart=1`, `dtoverlay=disable-bt` (puts the good
  PL011 UART on GPIO14/15); also `sudo systemctl disable hciuart`. Serial
  login shell **on**.
- Pi 2B: serial login shell **off**, serial hardware **on** (no Bluetooth on
  the 2B, so no overlay needed).
- Use: `screen /dev/serial0 115200` on the Pi → Zero's console.
- Carries the console + decoded text output (small). Raw rtl_tcp is far too
  much for 115200 baud → goes over **Wi-Fi** instead: home network, or the
  Zero as a small access point in the field, at ~1 MS/s.
- Why not USB gadget mode: it needs the Zero's only data port, which the SDR
  uses.

**Shutdown (DIY plan).** Pico W pulls the Zero's GPIO3 (pin 5) low →
`dtoverlay=gpio-shutdown` (GPIO3 is its default; no clash with the UART pins;
GPIO3 is also I²C SCL, so no I²C on the Zero). Drive it **open-drain style**
(Pico pin as input normally, output-low only to trigger) and share ground
with the Zero. A low on GPIO3 also wakes a halted Pi.

**Review notes / open points**
- **One dongle = one frequency.** dump1090, rtl_433, Direwolf and rtl_tcp each
  need the RTL-SDR exclusively and listen on different bands, so they can't
  all run at once. Options: (a) one decoder at a time, switched by systemd
  service / a small script (simplest, no hardware); (b) scheduled
  time-sharing; (c) a second (third) dongle — but the Zero has one data
  port, so that needs a powered hub and more power. **Owner to choose.**
- Antenna: no single antenna is good on 144 / 433 / 1090 MHz — a
  telescopic/dipole kit or per-band antennas on the SMA.
- The Zero's Wi-Fi sits **under the aluminium plate**; the plate shadows it
  upward (the plastic case passes RF). Test range; if weak, keep the Zero
  near the plate edge or away from the plate's centre.
- Heat: the V4 runs warm; it and the Zero share the under-plate space with
  the battery — keep them off the cells, near the vent.
- SMA bulkhead hole position is a placeholder; check the part's thread
  length covers the 3.175 mm plate (+ washer, nut).

## 2. Case

Harbor Freight spec: inside 383 × 271 mm at the rim (15.063" × 10.688"), lid
depth 44 mm (1.75"), base depth 108 mm (4.25"). Front = handle side, hinge at
the back.

**Source ranking (owner, 2026-10-06):** 1. the Printables bracket STEP
(photos show it fitted in real cases) → **380 × 270 mm, R17 corners**
(fillet centres ±173, ±118), used for both halves; 2. the Harbor Freight spec
→ lid depth **44**; 3. a third-party case CAD from the web (`Lid.step`, see
`ref/apache-3800-case.md`, low trust) → only what 1 and 2 don't cover, tagged
`MEASURE`: walls lean in **0.03 mm per mm**, **≈R21 rounded corner** where the
lid walls meet the floor (starts ~28 mm down; 16 mm wide at the floor),
gasket groove in the top of the wall with nothing sticking into the cavity.
It disagrees with 1/2 on corner radius (R20) and lid depth (46.5).

Unmeasured (tagged `MEASURE`): `lid_panel_drop` (how far below the lid rim the
screen panel face sits; the CAD shows no gasket lip inside, so 6 is a free
choice), `base_panel_drop` (where the brackets end up below the base rim).

## 3. Lid — screen panel

Files: `parts/lid_panel.scad`, `parts/screen_retainer.scad`, `parts/lid_bracket.scad`.

- **Panel**: 377.3 × 267.3 mm, R15.6, 6 mm thick (`case_in − 2·(panel_gap +
  lid_draft_inset)`; the draft inset is the wall lean at the panel's back face).
- **Monitor**: VILVA V156F1 (`vilva15.6`). Listing: 14.48 × 8.85 × 0.30" →
  **367.8 × 224.8 × 7.6 mm** (photos say 0.19" = 4.8 mm at the thin edge, so
  7.6 is the thickest point), 1.68–1.88 lb, 1920 × 1080 IPS → standard 15.6"
  active area 344.2 × 193.6. Thin top/side bezels, thick bottom chin: picture
  centre estimated **+10 mm** above the shell centre from product photos.
  **Controls are on both short edges** (manual's "Function Keys & Ports"
  diagram): one edge has mini-HDMI + 2 × USB-C; the other has the 3.5 mm
  jack, OTG USB, the **multi-function wheel** (push up = brightness, press =
  menu), a power LED and the **power button**. Both groups sit in the thick
  chin end; rough diagram reading: wheel ≈ 49 mm, power ≈ 68 mm from the
  bottom edge. Which edge is left/right is not confirmed. (Earlier notes said
  "all on the right" — wrong.)
- **Window**: active area + 0.5 mm/side = **345.2 × 194.6 mm**, centred at
  (0, +10). 45° × 2 mm bevel on the viewing side.
- **Monitor retention**: 8 bosses on the panel back, **all on the long edges**
  (4 per edge at x = ±46, ±137.9, y = ±116.9), height = monitor thickness +
  0.5 mm foam shim, M3 heat-set insert each. 8 flat clips (`screen_retainer`)
  screw on and overlap the monitor shell by 4 mm. No short-edge bosses: the
  368 mm shell leaves only ~4.7 mm per side inside the 377 mm panel. Even count
  keeps x = 0 free for the seam. If the shell is wedge-shaped (4.8 → 7.6 mm),
  the thin-edge clips need extra foam.
- **Mounting**: 8 countersunk M3 holes (`lid_mount_holes`, y = ±127.9) — 4
  per long wall at x = ±50, ±150 — onto **8 printed posts** (`lid_post()` in
  `lib/common.scad`, exported as `lid_bracket`): 18 × 12 × **32 mm** (lid
  depth − drop − panel). The posts **sit on the floor fillet** (their bottom is
  cut to the R21 curve with a 0.3 mm glue gap) with the back face 0.3 mm off
  the wall — they cannot reach the flat floor, the fillet fills the bottom
  16 mm next to the wall. Sized for the 44 mm spec depth: if the lid is
  really 46.5 deep (case CAD), they hang up to 2.5 mm above the fillet and
  the wall screw / glue holds them — so they fit either way. Inserts: top (panel screw) and **back face** (screw
  sideways through the 5.5 mm lid wall), and/or VHB/epoxy on the back. Fit
  order: screw the panel onto the posts, set it in the lid, then fix the posts. The former 4 end-wall posts
  (x = ±184.5, y = ±90) were dropped: they sat under the monitor. Holes avoid
  the seams (x = 0, y = 0) and the bosses.
- **Fit checks** (`lid_panel.scad` asserts — the render stops with a message):
  every boss inside the panel, no boss on a lid post, no lid post under the
  monitor, monitor inside the leaning lid walls (echo `LID monitor-to-wall
  gap`). Current margins: boss edge ↔ post 1.0 mm; monitor end ↔ lid wall
  **5.5 mm**, top/bottom 22 mm. Also checked visually against the
  third-party lid CAD (sections through a post and the monitor end).
- **Finger notch** (owner's choice, 2026-10-06) for the power button and
  brightness wheel: an open slot in the panel's end (`lid_notches`, default
  right end, 35–80 mm up from the monitor's bottom edge = 45 mm long). It
  reaches 3 mm over the monitor bezel (`notch_over`) and runs out through the
  panel edge into the 5.5 mm wall gap, R3 corners; ~6 mm of panel stays beside
  the window bevel. Use a fingertip/nail on the wheel and button. Which end
  and where are **rough** (manual diagram) — measure and move it. An assert
  stops the render if a notch runs past the monitor's end. Panel frame: +y is
  up on the open screen, so "bottom" = −y.
- Both monitor ends sit behind the panel, 5.5 mm from the wall; the cables need **very low-profile right-angle plugs** (5.5 mm is
  less than most right-angle USB-C heads) that turn back toward the lid
  floor (~24 mm free behind the monitor).

Presets in `screen_presets` (all approximate): `7`, `10.1`, `13.3`, `15.6`
(bare panels), `travel15.6`, `travel14` (generic travel monitors),
`vilva15.6` (the owner's, default) and `custom`. Format
`[module_w, module_h, module_t, active_w, active_h, active_off_x, active_off_y]`.

## 4. Base — keyboard / ports plate (aluminium)

File: `parts/base_plate_metal.scad` (2D → `cut/base_plate.svg`; `scripts/cut_files.py` → clean `.dxf` + `.step`).
Cut shapes (`base_cutouts_2d()`, `used_mount_holes`) live in
`lib/common.scad`, shared with the archived printed faceplate
(`archive/base_faceplate/`, 6 mm, tiled, countersunk).

### 4.1 Plate and the Printables bracket ring

- **Plate**: `base_plate = [378, 268, 16]` → ~1 mm gap to the 380 × 270 R17 walls
  at bracket height, `base_metal_t` = 3.175 mm (1/8") aluminium, one piece —
  bracket tops **3/4" (19.05 mm) below the rim** (= 5/8" drop + 1/8" plate;
  was 22 mm with the 6 mm printed plate). The drop is set in inches
  (`base_panel_drop_in`) for marking the case. Plain Ø3.4 clearance holes, M3 button heads (no
  countersinks: cheaper to cut, and 1/8" is thin for an M3 countersink).
  Edge material at the outermost holes ≈ 4.3 mm (> 1× thickness).
- **Bracket ring** (from `ref/apache-3800-panel-bracket-v8.step`, see
  `ref/printables-bracket.md`): four bodies — Front (x −120…120, y −135…−123),
  Back (mirror), two L-shaped end pieces wrapping the corners (x ±115…±190).
  17 mm tall; the plate rests on the 12 mm-wide top face (inner faces at
  y = ±123 and x = ±178); a 5 mm strip continues down the wall with
  horizontal Ø4 holes (screws into the case wall).
- **16 insert positions** (`base_mount_holes`): Front/Back y = ∓128 at
  x = −70, 0, 70; ends at (±140, ±128) and (±183, −85 / 0 / 85).
  **14 are used**: `used_mount_holes` auto-skips any hole that would land
  within ~6 mm of the keyboard slot, which drops the two middle end-bracket
  holes (±183, 0) since the slot became full keyboard width.

### 4.2 Keyboard: K400 Plus, sits on top

Measured from the GrabCAD STEP (see `ref/k400-plus.md`):

| Feature | Value |
|---|---|
| Outline at widest shell edge | 355 × 140 mm (spec 354.3 × 139.9 × 23.5) |
| Keys | stand ~2 mm above the frame top |
| Flat underside | 12 mm below frame top — rests on the plate |
| Battery hump | 8 mm below the flat underside (20 below frame top), along the back edge — faces **+Y** (hinge) |
| Hump footprint at the plate top | full width ±177.4 × 38.5 mm from the back edge (front blends in with a large fillet; at the plate underside, 6 mm down: ±174.3 × 30.3). Back corners R≈15 in plan. From cross-sections of the STL |
| Touchpad | right side |

Design (owner's choice: keyboard flat on the plate, minimal hole — keeps the
plate simple, e.g. for a possible future aluminium plate; **don't start
aluminium work until asked**):
- Keyboard centred at `kb_offset = (0, −40)` → occupies y −110…+30.
- **Hump slot** 357 × 40.5 mm (footprint + 1 mm/side), **R6** corners,
  centred (0, 10.75) → y −9.5…31. The hump hangs ~4.8 mm below the
  underside of the 3.175 mm aluminium plate (~2 mm with the old 6 mm plate). Fit checked against the real model (keyboard ∩ plate = empty):
  clears up to ~R10 and still clears with the slot 0.5 mm smaller per side
  at R6; R13+ hits the front corners. The slot also
  locates the keyboard; velcro dots optional. Lift off to use wirelessly /
  change batteries.
- **Lid clearance**: keyboard top (keys) stands 14 mm above the plate. With
  the plate 5/8" (15.9 mm) down the keys are ~2 mm below the base rim; the lid panel
  face is 6 mm below the lid rim → **~8 mm** clearance closed. (At the old
  10 mm drop it would have been only 2 mm.) Brackets must be installed so
  the plate top is at that depth.
- The slot leaves ~10.5 mm of plate at each end beside it; the strip behind
  the slot is tied to the back tiles by the y = 44 seam screws.

### 4.3 Ports, vent

`ports` (type, x, y, rot) on a row at **y = 106**: 2× USB-A, USB-C, HDMI, RJ45,
12 mm and 16 mm round (switch / LED / GX16). Sizes in `port_types` are
**generic panel-mount extension guesses** — measure the real parts. One vent
grille `[110, 76, 120, 26]` (2.5 mm slots @ 6 mm) between the seam band and
the port row. Port/vent placement is placeholder until the owner picks
internals.

**Battery charge input**: [Adafruit 4218](https://www.adafruit.com/product/4218)
USB-C round panel-mount extension (`usbc_round`, 22 mm hole = 21.5 min +
0.5 print clearance) at **(−160, 106)** — back-left corner, left end of the
port row. Its nut (~29.5 mm OD) on the back stays ~3 mm clear of the left end
bracket (inner face x = −178), ~2 mm of the back bracket (y = 123), ~8 mm of
the USB-A at −120, and clear of the bracket screws (−140, 128) / (−183, 85);
panel limit 16 mm (plate is 3.175).
Back side is a 30 cm USB-C cable to the (not yet designed) battery.
Spec in `ref/adafruit-4218.md`.

**SDR antenna**: SMA female bulkhead (`sma`, 6.5 mm hole for the 1/4"-36
thread) at **(90, 106)** on the port row, between the RJ45 and the 12 mm
hole — ~30 mm from the back-bracket screw (70, 128), clear of the vent
(y ≤ 89). Placeholder until the Zero 2 W is placed (§1.1).

## 5. Printing: tiles and lap joints

`lib/common.scad` splits any panel larger than `bed − bed_margin` into tiles
(`auto_split` picks the orientation needing fewer tiles; seams can be forced
with `lid_split_x/y`, `base_split_x/y` lists).

- **Half-lap joint**: in a `lap_w` = 20 mm band at each seam, the back half
  (z < t/2) belongs to the left/lower tile and the front half to the
  right/upper tile (`tile_mask` shifts the seam ±lap/2 per layer). Visible
  face shows one clean line.
- **Seam screws**: M3 countersunk from the front + hex-nut pocket on the back,
  spaced ~`seam_hole_pitch` along each seam, always including one
  `seam_edge_inset` from each panel edge, minus any in a keep-out
  (windows, cutouts, mount holes, bosses, the lid monitor's footprint — the
  back-side nut would hold the monitor off the panel). A mount screw
  landing in a lap band clamps it instead.
- Current layout: **lid** 2 × 2, seams x = 0 / y = 0, **2 seam screws**, both
  on x = 0 at y = ±123.5. The y = 0 seam has **none** (window in the middle,
  monitor over both ends) — it is glue-only; each tile is still screwed to its
  own 2 lid posts. **Base**: one aluminium sheet, no tiles (the archived
  printed faceplate was 2 × 2, seams x = 0 / y = 44, 9 seam screws).
  Glue the laps.
- Tiles export as `stl/<part>_tile_<i>_<j>.stl` (i along X, j along Y,
  0 = negative side). Print front-face-down for the best visible surface.

## 6. Hardware list (current design)

- M3 heat-set inserts (Ø4 hole, 5.7 mm): 8 (screen bosses) + 16 (lid posts,
  top + bottom) + 14 for the Printables brackets (2 of its 16 positions unused).
- M3 countersunk screws: 8 lid mount, 2 lid seam (M3 × 10 mm, seams need
  nuts). M3 button heads: 14 base mount (aluminium plate, ~M3 × 8) + 8 for
  clips; lid-post fixing screws if not glued.
- M3 hex nuts: 2 (lid seams).
- Base plate: 1/8" 5052 aluminium, cut from `cut/base_plate.step` / `.dxf`.
- Velcro dots for the keyboard (optional).
- Foam tape (0.5 mm) for the monitor shim. Glue (e.g. CA/epoxy) for laps.

## 7. Measured vs. assumed

| Value | Source | Confidence |
|---|---|---|
| Case rim interior, depths | Harbor Freight spec | good |
| Interior at bracket height 380 × 270 R17 | bracket STEP | good |
| Bracket insert positions, heights | bracket STEP | good (as designed; real install may vary) |
| K400 outline / underside profile | GrabCAD STEP + Logitech spec | good |
| Monitor shell 367.8 × 224.8 × 7.6 | VILVA Amazon listing (B0BTSFVMLV) | listing only — **measure** |
| Monitor picture offset +10 mm, port side | product photos | **estimated** |
| Port sizes | generic | **assumed** |
| USB-C charge port hole (Adafruit 4218) | Adafruit spec | good (not test-fitted) |
| `lid_panel_drop`, `base_panel_drop` | guesses | **assumed** |
| Lid wall lean 0.03/mm, floor fillet R21 | third-party case CAD (`Lid.step`) | **low** — measure |
| Lid depth 44 | HF spec (case CAD says 46.5) | **assumed** — posts work for both |
| VILVA control layout (two edges, wheel/power positions) | manual diagram | layout good, positions **rough** |

## 8. Open questions / next steps

0. **Finger notch position** — confirm on the real VILVA which end has the
   power button + wheel and how far up from the bottom edge they are; edit
   `lid_notches`. If the notch is too tight for a fingertip, options are a
   wider `notch_over` (thins the strip beside the window) or shifting the
   monitor toward the other end (`screen_offset`), if the port end allows.
1. **Measure the VILVA when it arrives** — shell w × h (listing: 367.8 ×
   224.8), thickness at top and bottom edge (wedge?), picture w × h and its
   distance from the bottom/top shell edge; update `vilva15.6`. If the real
   shell is ≤ ~355 mm wide, end-wall posts and short-edge clips could return.
2. ~~K400 end-bracket clearance~~ — gone: keyboard now sits on top of the plate.
3. **Internals** — computers chosen (Pi 2B, Zero 2 W, Pico W) and battery
   cells chosen (4 × 21700 in series = 4S, holder) — see the decision log
   2026-10-30. Zero 2 W role planned (SDR node, §1.1 — choose how the one dongle is shared). Still open: Pi 2B / Pico W details; the battery/power boards (4S
   balancing BMS, 4S USB-C PD charge board — PD in ~60 W, pass-through, maybe PD
   out — buck 5 V ≥ 5 A out; check the Adafruit 4218 extension is rated
   20 V / ≥ 3 A for PD charging); HDMI switch (Pi 2B full HDMI + Zero mini-HDMI → the VILVA's
   one mini-HDMI); keyboard receiver sharing (USB switch?); cable routing
   between lid and base; hub. Ports/vent positions follow from this. Ask
   before designing the battery bay or the new bracket/access scheme.
4. **Measure** `lid_panel_drop`, real port hardware; confirm the brackets can
   be installed with the plate top 5/8" below the rim (`base_panel_drop_in`),
   i.e. bracket tops 3/4" below it with the 1/8" aluminium plate.
7. **Cricut mock-up of the base plate** — cut `cut/base_plate.svg` 1:1, check
   holes over the bracket inserts, hump in the slot, ports, then order the
   DXF in aluminium. Fold any fixes into `config.scad` first.
5. Seam strength — lid now has only 2 seam screws and the y = 0 seam is
   glue-only. Options if it feels weak: flush nut pockets so screws can sit
   under the monitor, or a glued backing strip across the side frames.
6. ~~Repo license~~ — MIT chosen (see decision log).

## 9. Decision log

All 2026-10-05.

- Project scaffolded: OpenSCAD, config-first, lid screen panel + base
  faceplate, 2×2 lap-jointed tiles for a 256 bed.
- Printables bracket STEP parsed → base hole pattern, case R17 / 380 × 270.
  Bracket credited (owner confirmed CC BY 4.0); STEP added to `ref/`.
- Screen → portable travel monitor; `travel15.6` default; short-edge bosses 2
  per side; lid mount holes moved off seams; seam screws gained edge-inset +
  keep-outs.
- Keyboard → K400 Plus, **drop-in flush on hangers** (owner chose over
  "sits on top" and "just a hole"). Opening moved to (0, −40); base seam forced
  to y = 44; ports to y = 106; end-bracket holes beside the opening skipped.
- Plate outline set to 378 × 268 R16 (1 mm wall gap all round).
- Owner asked for bracket "inner-lip" fit checks/gauges, then **asked to remove
  them** — don't re-add.
- OpenSCAD dev build (Manifold) adopted: export ~35 min → ~10 s.
- Repo made **public**; commits use the GitHub noreply email; work lives on
  `main`.
- Licensed **MIT** (© MosheWelcher); third-party bracket STEP excluded
  (CC BY 4.0), listed in `NOTICE`.
- Keyboard mount changed: K400 now **sits flat on top of the plate**; only a
  347 × 35 mm slot for its battery hump. Hangers, the big opening and the
  hole-skipping beside it removed (all 16 bracket holes used again).
  `base_panel_drop` 10 → 16 mm so the closed lid clears the keys (~8 mm).
  Reason: simpler flat plate, possibly aluminium (heat sink) later — owner
  said **not to start aluminium work yet**.
- Panels thickened **4 → 6 mm** (lid + base; owner found 4 mm too thin):
  ~3.4× stiffer, lap halves 3 + 3 mm, lid posts now 32 mm. The base plate top
  stays 16 mm below the rim, so the brackets install 2 mm lower (tops 22 mm
  below the rim) and keyboard height / ~8 mm lid clearance are unchanged.
  Aluminium heat-sink plate discussed: ~3 mm 5052/6061 *if* done later
  (not started).
- Real K400 model added to the previews (`k400_preview()`; STEP → STL with
  gmsh into the ignored `ref/local/`). Visual check: keyboard sits flat on the
  plate, hump in the slot with ~1.4 mm front / ~1 mm rear clearance, ~11.5 mm
  of plate either side. **(Wrong — see next entry.)**
- Hump slot corrected and rounded (owner asked for rounder corners and a
  verified fit). Cross-sections of the real model through the plate showed
  the old 347 × 35 slot did **not** fit: the K400's thick back runs the full
  width (±177.4 at the plate top) and blends forward with a fillet to
  y ≈ −8.5, so the keyboard would have sat on the slot edges. Slot now from
  the model + 1 mm: `kb_hump_size = [355, 38.5]` → 357 × 40.5, R6 (owner
  chose R6 over R10, the largest that clears). Fit checked by intersecting the
  model with the plate (empty, also with 0.5 mm extra margin). Cost: the two
  middle end-bracket holes (±183, 0) are auto-skipped → 14 of 16 used; seam
  screws unchanged (9).
- **USB-C battery charge port** added (owner's pick: Adafruit 4218 round
  panel-mount extension): new port type `usbc_round` (Ø22), placed at
  (80, 106) on the port row. Only the battery *input* — the battery itself
  is still unspecified (ask before designing a bay). Seam screws unchanged.
- USB-C charge port moved to the **back-left corner** (−160, 106) at the
  owner's request ("top left" read as hinge side, left).
- **Monitor chosen: VILVA V156F1** (owner sent amazon.com/dp/B0BTSFVMLV).
  New preset `vilva15.6` = 367.8 × 224.8 × 7.6, picture offset +10 (listing +
  photos; not measured). 11 mm wider than the generic preset, so: clip bosses
  moved to the long edges only (4 + 4), the 4 end-wall lid posts dropped
  (12 → 8), monitor footprint added to the lid seam-screw keep-outs (removes
  the y = 0 seam screws — they would have pressed the nut into the monitor;
  the old 357 mm preset already overlapped by ~4 mm), and fit-check asserts
  added to `lid_panel.scad`.

2026-10-06:

- **Lid checked against the real case CAD** (owner's Apache 3800 FreeCAD/STEP
  model; `ref/apache-3800-case.md`). The monitor fits (5.5 mm per end, 22 mm
  top/bottom), but the old lid panel (381 × 269 R16) was ~1.6 mm too long with
  too-tight corners, and the lid posts ran into the wall and up to ~11 mm into
  the wall-to-floor fillet (and were 2.5 mm short of the real floor). Fixed:
  case numbers from the CAD (380 × 270, R20, depth 46.5, wall lean 0.03/mm,
  fillet R21) → panel 377.3 × 267.3 R18.6; posts 18 × 12 × 34.5, bottom cut to
  the fillet, back insert for a screw through the wall; new monitor-in-lid
  assert. Base geometry unchanged.
- **Source ranking set by the owner**: the Printables bracket STEP (seen
  installed in real cases) outranks the downloaded case CAD ("from random
  joe"). Corner radius back to **R17** (bracket; CAD said R20) → panel
  R15.6; lid depth back to the HF spec **44** (CAD said 46.5) → posts 32 mm,
  still cut for the fillet so they fit a deeper lid too. CAD-only values
  (wall lean, fillet) tagged `MEASURE`.
- **Finger notch** for the monitor's power button + brightness wheel (owner
  chose it over printed button extenders and "no access"): `lid_notches`
  `[[1, 35, 80]]`, 3 mm over the bezel, open into the wall gap. Seam screws
  keep out of it. Position from the manual diagram — measure.
- VILVA manual read: controls are split over both short edges (power +
  wheel on one), not all on the right. They are not reachable once mounted —
  open question 0.
- **2026-10-30 — no home printer.** The owner does not own a 3D printer;
  the earlier "Bambu X1C" note was wrong and is removed. Parts will be
  ordered from a print service. JLC3DP refused FDM ABS (its minimum part
  size, 30 × 30 × 10 mm, rules out the 6 mm plates and 2.5 mm clips).
  Material/service still open; `bed` kept at 256 × 256 (geometry unchanged).
- **2026-10-30 — base plate → aluminium.** After pricing (SLS nylon ≈ $130
  for everything vs. ~$60–120 for a cut aluminium sheet) the owner chose a
  flat **1/8" 5052 aluminium** base plate, one piece (no tiles/seams), plain
  M3 clearance holes. New `parts/base_plate_metal.scad` exports
  `cut/base_plate.dxf` (cutting service) and `cut/base_plate.svg` (mm, 1:1)
  so the owner can cut a **Cricut** card/chipboard mock-up and test-fit first.
  Cut shapes moved to `lib/common.scad` (`base_cutouts_2d`,
  `used_mount_holes`) — unchanged geometry. The printed faceplate (.scad,
  STLs, preview) moved to `archive/base_faceplate/` at the owner's request.
  Lid stays printed.
- **2026-10-30 — clean cut files.** SendCutSend: "unable to quote your
  drawing for any of our services" on OpenSCAD's DXF (R10 header but R14
  LWPOLYLINE entities, no units — most likely read as inches, i.e. 378 × 268
  *inches*, over every size limit). New `scripts/cut_files.py` (run by
  `export.sh`) rewrites it as plain R12 with closed POLYLINEs and
  `$INSUNITS` = mm, and writes `cut/base_plate.step` (gmsh extrude to
  `base_metal_t`, mm). Checked: strict ezdxf read, 0 audit errors, 52 closed
  outlines, 378.000 × 268.000; STEP = 1 solid, volume = area × 3.175 exactly.
  Outlines copied point for point — no geometry change.
- **2026-10-30 — supplier + finish.** SendCutSend quoted the new files and
  came out much cheaper than the alternatives priced (owner) → supplier for
  the base plate. Painting / coating was too expensive → **raw aluminium,
  no finish**. Deburring is the one add-on worth considering (sharp edges
  near the hands).
- **2026-10-30 — computers + battery cells (owner).** Computers: Raspberry
  Pi 2B, Pi Zero 2 W and Pico W — everything incl. the VILVA monitor runs on
  5 V. Battery: 4 × 21700 (maybe 6 later) in a cell holder, no spot welding.
  Recommended wiring 1S4P (parallel, ~3.6 V) + one 5 V boost/charge board,
  since nothing needs >5 V. Budget (estimates; monitor ~6 W from its manual,
  input 5 V 3 A / 9 V 2 A / PD): typical ~9–10 W, peak ~15 W → ~70 Wh
  nominal, ~6 h typical. 6 cells ≈ 105 Wh = over the 100 Wh airline carry-on
  limit (5 cells stays under). Space under the plate ≈ 88 mm
  (108 − 16 − 3.2). Owner also wants easier access to the guts (current
  14-screw plate) and may design an own bracket ring, using the Printables
  STEP only as case reference — on hold until the owner says go.
- **2026-10-30 — cells: Samsung 50E (owner); runtime estimate.** Datasheet:
  4900 mAh min, 3.6 V nominal, 2.5 V cutoff, ≥ 9.8 A continuous. 4 cells =
  70.6 Wh → ~68 Wh to a ~3.0 V board cutoff → **~59 Wh at 5 V** (boost
  85–90 %). Runtime: monitor + Pi 2B (+ Pico W) ~8.5 W → ~7 h; everything
  on, light use ~10 W → **~6 h**; everything loaded, bright screen ~15 W →
  ~4 h; headless, screen off ~4 W → ~15 h. Peak per-cell current ~1.2 A
  (far under 9.8 A). Expect ~20 % less after a few hundred cycles, less in
  the cold. 6 cells → ~89 Wh at 5 V (~9 h) but ~106 Wh pack = over the
  100 Wh airline limit. Loads other than the monitor (~6 W, its manual) are
  estimates — measure with a USB-C power meter and redo.
- **2026-10-30 — Zero 2 W = SDR node (owner's plan).** RTL-SDR Blog V4 on
  the Zero's data port, decoders local, console + decoded text to the Pi 2B
  over a 3-wire GPIO UART, raw rtl_tcp over Wi-Fi, Pico W triggers
  gpio-shutdown on GPIO3. Details + review notes in §1.1. Added an **SMA
  bulkhead hole** (6.5 mm, `sma` at (90, 106)) to the plate. Flagged: one
  dongle can only run one decoder at a time; power closer to 0.7–0.8 A than
  0.5 A; Wi-Fi under the aluminium plate.
- **2026-12-03 — cells bought: 4 × 58E (owner).** Replaces the 50E plan.
  "58E" is ambiguous: **Samsung INR21700-58E** (5330 mAh min, 10.7 A
  continuous, retailer/nkon data) or **EVE 58E** (~5700 mAh, 16.8 A) —
  assumed Samsung, owner to confirm from the wrap. Samsung: 4 cells ≈ 76.8 Wh
  nominal → **~64 Wh at 5 V** → ~7.5 h at 8.5 W, **~6.5 h at 10 W**, ~4.3 h
  at 15 W (EVE ≈ +8 %). Per-cell peak ~1.5 A, far under rating. Airline:
  4 cells fine; 5 Samsung ≈ 96 Wh (under 100 Wh); 6 is over (and 5 EVE is
  over too). Power-system parts still to choose — shopping list given to
  the owner: multimeter — check all 4 cells are within ~0.1 V before wiring
  in parallel (cell-to-cell current ≈ ΔV / ~0.05 Ω, so 0.5 V ≈ 10 A); if one
  is further off, equalize + to + through a ~1–2 Ω ≥ 2 W resistor (− to −
  direct wire; 10 Ω is too slow), hours to overnight, until within 0.05 V
  (owner declined a standalone charger, 2026-12-03); 4 × 21700 holder, 1S BMS ≥ 10 A, inline fuse
  + main switch, USB-C 1S charger (pass-through/power-path preferred),
  5 V boost ≥ 5 A (or a ~3 A power-bank board + feed the monitor from its
  own PD), short thick cables, USB-C power meter.
- **2026-12-03 — pack wiring changed to 4S (owner: "go with 4S").** Reason:
  fastest charging. 1S chargers top out ~3–5 A (~12–20 W in → 4–7 h);
  4S + USB-C PD board + 65 W charger → ~45–55 W in → **~1.5–2 h** (check the
  58E's max charge rate on Samsung's datasheet; ~0.5–0.7C typical for this
  class). Also gives easy high-power PD out (≤ 65–100 W) and replaces the
  5 V 5 A boost with a common, efficient buck (~92 %): ~74 Wh to 3.0 V/cell
  → **~68 Wh at 5 V** → ~7 h at 10 W, ~4.5 h at 15 W; ~1.3 A in the wires.
  Accepted costs: 4S balancing BMS with a wire per cell; 4S PD charge board
  (e.g. IP2368-class); cells only in groups of 4 (8 = 4S2P ≈ 154 Wh, over
  the 100 Wh airline limit); 5 V USB chargers won't charge it. Still match
  all 4 cells (multimeter, resistor method above) before building — the
  BMS balances only slowly. Supersedes the 1S shopping list in the entry
  above. New list: multimeter, 4-cell 21700 holder (series), 4S balancing
  BMS ≥ 10 A, inline fuse + main switch, 4S USB-C PD charge board,
  12–17 V → 5 V ≥ 5 A buck, thick short 5 V cables, USB-C power meter.
- **Deck height in inches** (owner's request, 2026-10-30, to help mounting
  the brackets): `base_panel_drop_in = 5/8` in `config.scad`, converted to mm
  (`base_panel_drop`) for the models; everything else stays mm. 16 → 15.875 mm
  (0.1 mm lower, ~same lid clearance); bracket tops land on exactly **3/4"**
  below the rim (`base_bracket_drop`, echoed in inches by
  `parts/base_plate_metal.scad`). Plate outline/holes and cut files unchanged.
