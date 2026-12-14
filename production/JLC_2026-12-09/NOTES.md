# DCDCv9-3 ordering files (2026-12-09)

Generated from the saved `DCDCv9-3.kicad_pcb` and schematic. Placement uses the JLC Fabrication Toolkit's logic. Every footprint origin sits on its pad centre, so no offsets are needed.

| File | What it is |
|---|---|
| `DCDCv9-3_JLC_BOM.csv` | JLC PCBA, both sides: 151 parts, 61 lines (37 top, 114 bottom) |
| `DCDCv9-3_JLC_CPL.csv` | Placement for exactly those 151 parts |
| `DCDCv9-3_Mouser_DigiKey_BOM.csv` | Hand-fitted parts from Mouser/DigiKey: 30 parts, 20 lines |
| `DCDCv9-3_Wurth_BOM.csv` | Hand-fitted parts from Würth (sponsor): 5 parts, 3 lines. Drop-in replacements for L1, L3 and J2/J4/J8 |

**Quantities in both hand-fit lists are per board**, so multiply by your build count.

Every schematic part is in exactly one file, or is listed under "Not ordered" below. All through-hole parts are on the two hand-fit lists (C3 is the only other THT footprint, and it's do-not-populate).

Taken off JLC by choice and moved to the hand list:
- **Q10, Q11** (SiC FETs, TO-263-7, bottom)
- **C20–C24** (10 µF 1210, bottom): packed too tightly for JLC, so hand-solder them

**PCB fab files: `gerber_to_order/DCDCv9-3_86.0125x57.605mm_for_JLCPCB.zip` (exported 2026-12-10 00:58).** I checked the gerbers in it directly:
- **Passed:** the outline is closed, at 86.01 × 57.61 mm.
- **Passed:** copper sits 0.3 mm or more from every edge (zones run at 0.3 mm; your choice). The exceptions are the author's own C34–C37 pads and their B.Cu pour, at 0.195–0.2 mm.
- **Passed:** J3's peg hole now clears copper by 0.19 mm on every layer.
- **Passed:** the paste layers are identical to the earlier export, and so are the drill files. So no part has moved, and these BOM/CPL files still match.
- **Problem:** this export was plotted with drill marks on.
  - The outline layer has a 0.35 mm dot at each of the 48 component holes, plus T1's three plated slots drawn at full size. JLC reads closed shapes on the outline layer as cutouts, so T1's slots could be milled unplated.
  - The copper layers also have dots at hole centres. Those are drilled away, but they invite a query from JLC.
  - A plain KiCad export of the saved board, with or without the plugin, comes out clean. Set Plot → Drill marks to **None**, re-export, and check the outline layer in GerbView: it should show only the outline and the five slots.
- **Not yet saved:** the gerbers come from the board open in KiCad; the files on disk (23:31) still have the old zone fill and no rules file. Save it so the board matches what's ordered.
- J3's `Manufacturer_Part_Number` field says CL21B225KBYNNWE, which is a 2.2 µF capacitor part number left over from a copy-paste. The BOM already uses 206832-0201.
- `production/gerber_to_order/` (12:40) is the old export. Don't use it.

Pre-fab check of the saved board (2026-12-09 23:31):
- ERC: no errors.
- DRC errors left are the author's own net-ties (NT1/NT2) and the GND zone overlap.
- HV-to-LV gaps are unchanged: 4.50 / 4.85 / 4.50 / 4.60 mm.
- No unconnected items.
- Smallest features are well within JLC 4-layer limits: 0.25 mm track, 0.4/0.8 mm via, 0.8 mm hole, 0.2 mm ring.
- Zone edge distance: you chose 0.3 mm, the original author's rule. I also tested 0.5 mm, which is fine too. Pulling the HV zones back 1.2 mm or more breaks +HV connections around C1.

## Second reflow: parts hanging upside down

Check used: component weight / wetted pad area ≤ 30 g/in² (0.0465 g/mm²), the usual guideline for a part staying on by surface tension alone. I applied it to **both sides**, so you can reflow either side face-down. LCSC's listed weights include packaging, so I didn't use them.

Every JLC part passes. The closest are listed below; everything else is under 40 %.

| Part | Weight used | Pad area | % of limit | Side |
|---|---|---|---|---|
| RV1 PVG3 trimmer | 0.157 g (worst listed) | 4.7 mm² | ~72 % | top |
| U9 ACPL-217 (SO-4) | ~0.1 g (est., no published figure) | 3.5 mm² | ~62 % | bottom |
| RV2 PVG5 trimmer | 0.2 g | 7.4 mm² | ~58 % | top |
| U11 UCC21520 (SOIC-16W) | ~0.45 g (est.) | 19.3 mm² | ~50 % | bottom |
| F2 0154 fuse block | 0.56 g (worst listed) | 32.3 mm² | ~37 % | top |
| F3 2410 fuse | 0.12 g (schematic note) | 12.1 mm² | ~21 % | bottom |

The guideline doesn't cover knocks. Move the board flat and support it by its edges.

## JLC BOM: substitutions and stock (LCSC, 2026-12-09)

| Refs | LCSC | Note |
|---|---|---|
| U11 | C601651 | UCC21520DWR: same part, reel packaging. C200361 is out of stock |
| R1, R71 | C4055836 | Same Bourns CHV2512 100 MΩ series. **Check JLC doesn't swap it for a 100 mΩ part (build note 260208)** |
| R64 | C141684 | 820 k 1 % YAGEO. The old number is out of stock |
| R32, R42 | C137258 | 4.7 Ω 1 % YAGEO. The old number is out of stock |
| R56, R58 | C17903 | 10 Ω. The old JLC BOM wrongly had these on the 4.7 Ω part |
| D11, D12, D14 | C24643891 | VS-E7FX0212**H**M3/I, the automotive-grade version |
| TH2 | C143724 | TFPT0603L1001**F**V, 1 % grade (the schematic's DV is 0.5 %) |
| F3 | C3164946 | 0679L9200-**05** vs schematic -01. Check the suffix |
| U13 | C2157241 | ZXRE330**E**SA-7, a looser grade. The schematic says accuracy isn't critical |

**Low stock.** Number of boards the LCSC stock covers, in brackets:
- U5/U8: 8 (4)
- U13: 9
- RV2: 28
- D11/12/14: 61
- R1/R71: 97
- D8/15/16: 123

If JLC is short, delete that line and buy the schematic MPN from Mouser instead.

**Check in JLC's preview:** LED polarity (D1, D3–D7), plus the orientation of U5/U8, D11/12/14, RV1/RV2, F2 and F3. None of these were in the old placement file, so their rotations haven't been checked on a real order.

## Mouser / DigiKey BOM notes

- **J1, J3, J9:** the schematic has no part numbers. These came from each symbol's datasheet link: Molex 200241-1132 (Mega-Fit 2-circuit), 206832-0201 (Micro-Fit+ 2-circuit) and 216571-3003 (Micro-Fit+ 3-circuit).
- **J3** stays a Molex Micro-Fit+ 206832-0201 and is fitted (decided 2026-12-10).
- **J9's footprint has no hole for pin 2**, so clip the middle pin off before fitting.
- **U3:** MP4581GN-P instead of the unavailable MP4541, per build note 260516.
- **C20–C24:** the schematic's GRM32ER71J106MA12L (63 V X7R). GRM32EC72A106KE05L (100 V X7S) fits too.
- **T1 cores:** one set is T1.1 (ungapped N97) plus T1.2 (1 mm gap, N27). The T1 symbol repeats T1.1's number and isn't counted again. The author's own BOM ordered three halves.
- **C34–C37 (C_res):** read build note 260730 first. KEMET's RMS current rating at 117 kHz now puts four of these 21 % under the worst-case resonant current.
- **F1.1/F1.2 clips:** the author's notice 260812 says F1 sits too close to RV1. The low-profile 01220090Z clip (untested) is the suggested fix.

## Würth options for the hand list

**Decision (2026-12-09):** only the three drop-ins are taken (L1, L3, J2/J4/J8, now in `DCDCv9-3_Wurth_BOM.csv`). Everything else stays on the schematic parts. The schematic still names the Abracon and Molex parts, so update L1, L3, J2, J4 and J8 there if you want it to match.

Already Würth, but ordered from Mouser: **L2** (7443091100).

| Refs | Würth part | Verdict |
|---|---|---|
| L1 | WE-MAPI 74438357047 (4.7 µH) | **Drop-in.** Same 1.9 mm pad gap as the ASPI-4030S land pattern (Würth's IPC pattern: 1.2 mm pads, 4.3 mm span vs 1.1 mm / 4.1 mm). Body 4.1 × 4.1 × 3.1 mm vs 4.0 × 4.0 × 3.0. Better: Isat(30 %) 8.2 A vs 2.9 A, rated 5.1 A vs 2.0 A, DCR 40 vs 60 mΩ |
| L3 | WE-MAPI 74438357100 (10 µH) | **Drop-in.** Isat(30 %) 5.95 A vs 1.95 A, rated 3.05 A vs 1.5 A, DCR 101 vs 100 mΩ. 80 V max operating voltage; U3's input is under 60 V by design (the original MP4541 is a 60 V part) |
| J2, J4, J8 | WR-PHD 61300211121 | **Drop-in.** Same 2.54 mm 1×2 straight gold-plated header. Rated 3 A vs 4 A for the Molex KK |
| C34–C37 | WCAP-CSMH 885342009007 | Same on paper (5.6 nF ±5 %, 1 kV, C0G, 1210). **Don't swap blind:** these are the caps in build note 260730, and what matters is RMS current at ~117 kHz. Ask Würth for that figure |
| C20–C24 | none | Würth's 10 µF 1210 stops at 50 V (885012209073); its 100 V 10 µF is 2220. A 50 V part keeps less capacitance at the secondary's voltage |
| C1 | WCAP-FTDB, maybe | The DC-link range covers 27.5 mm pitch, but I couldn't confirm a 2 µF ≥ 700 V part, and its body is 11 mm wide vs the 9.2 mm outline on the board |
| C11, C13 | none | Würth's 2200 µF 35 V parts are 16 mm diameter, 7.5 mm pitch; the footprint is 12.5 mm / 5 mm |
| U1 | keep RECOM | RP-1212S is listed at 5.2 kVDC isolation and sits on the HV/LV barrier. The Würth 1 W isolated modules I found are 1–4 kV |
| J1, J3, J9 | none | WR-MPC3 is Micro-Fit 3.0-style; Molex says Micro-Fit+ doesn't mate with Micro-Fit 3.0. No Würth 5.7 mm Mega-Fit equivalent found |

No Würth option: Q3, Q4, Q10, Q11, U3, F1 and its clips, the ETD39 cores, TH1, C4 (Y1 disc) and C_start1 (3.8 V hybrid supercap).

## Not ordered

| Item | Why |
|---|---|
| T1.3–T1.5 litz wire | eBay |
| M1 fan | Amazon |
| Coil former | FDM printed (it isn't in the schematic anyway) |
| C3, and C2, C7, C10, C38, R3, R4, R14, R20 | Do not populate |
| JP1 | Solder jumper |
| T1 symbol | Duplicate of T1.1 |

Mating housings and crimp terminals for J1, J3 and J9 aren't in the schematic, and neither are ETD39 core clamps. Add them separately if you need them.
