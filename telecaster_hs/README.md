# Telecaster HS → HH Pickup Swap

Wiring documentation for converting a **Fender American Performer Telecaster Hum** (HS) from its factory pickups to a dual-humbucker set:

- **Neck:** Seymour Duncan SH-1n '59 Model (replaces the Fender DoubleTap™ humbucker)
- **Bridge:** DiMarzio DP318 Super Distortion T (replaces the Fender Yosemite™ single-coil)

The stock control layout is kept as-is: 500K master volume, 3-way lever switch, and the 250K Greasebucket push-pull tone pot. After the swap, pulling the tone knob splits **both** humbuckers (factory behavior split the neck only).

## Files

| File | Description |
|------|-------------|
| [`tele_rewire_guide.html`](tele_rewire_guide.html) | Interactive step-by-step rewire guide — remove/install checklists with per-step wire highlighting, before/after comparison, switch-position signal paths, and a wire color decoder for all three brands. Open in any browser. |
| [`tele_hs_wiring.svg`](tele_hs_wiring.svg) | Factory HS wiring diagram, verified against Fender Service Manual PR5237 Rev. A (model 011512XXXX). |
| [`tele_hh_duncan_dimarzio.svg`](tele_hh_duncan_dimarzio.svg) | Target HH wiring diagram for the Duncan '59 + Super Distortion T conversion. |

Both diagrams are drawn from the **back of the control plate**.

## Key wiring notes

- The switch, pots, Greasebucket network, and output jack all stay soldered — only pickup wires and two harness wires are touched.
- Wire color codes differ per brand: Duncan's hot is **black**, DiMarzio's hot is **red**, and each brand ties a different pair for the series link. Never copy lug positions by wire color between brands.
- If position 2 hums with both coils split, swap one pickup's series-link polarity.
