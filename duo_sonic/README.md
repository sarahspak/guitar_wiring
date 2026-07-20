# Duo-Sonic → Fralin Mustang Pickup Swap

Wiring documentation for replacing a **Fender Duo-Sonic (SS)**'s factory single-coils with a pair of **Lindy Fralin Mustang single-coils**, plus an optional tone-cap upgrade to an **Orange Drop 715P (.022 µF / 200 V)**:

- **Neck:** Lindy Fralin Mustang (replaces the stock Duo-Sonic single-coil)
- **Bridge:** Lindy Fralin Mustang, the set's ~10% hotter wind (replaces the stock Duo-Sonic single-coil)

The stock control layout is kept as-is: 3-way toggle, master volume, master tone. The whole swap is **four pickup joints** — each pickup's hot at the toggle (NECK/BRIDGE lugs) and its ground on the volume-pot casing — plus the cap's two joints if you take the optional step.

## Files

| File | Description |
|------|-------------|
| [`duosonic_swap_guide.html`](duosonic_swap_guide.html) | Interactive step-by-step swap guide — remove/install checklists with per-step wire highlighting, before/after comparison, switch-position signal paths, and a wire color decoder. Open in any browser. |
| [`duosonic_stock_wiring.svg`](duosonic_stock_wiring.svg) | Factory wiring diagram — stock pickups with white (hot) + bare (ground) leads. |
| [`duosonic_fralin_mustang.svg`](duosonic_fralin_mustang.svg) | Target wiring diagram — Fralin Mustangs (white hot / black ground) with the optional Orange Drop 715P tone cap. |

Both diagrams are drawn from the **back of the pickguard**.

## Key wiring notes

- The toggle, both pots, jack, string ground, and shielding all stay soldered — only the four pickup joints move (plus, optionally, the tone cap's two).
- The stock pickups run **white hot / bare ground**; the Fralins run **white hot / black ground** on cloth push-back leads. Both generations use white for hot — solder by destination lug, never by color.
- Fralin Mustang sets are wound **RW/RP**, so the middle position stays hum-canceling. A thin, quacky middle means one pickup's leads got swapped during install — flip hot and ground on ONE pickup.
- The flatwork's triangular tab (where the leads terminate) isn't electrical. Point it the way the stock pickups' lead ends pointed (vintage convention: toward the bridge); the real constraints are screw-hole alignment, rout clearance, and lead exit toward the wire channel.
- The set's hotter pickup goes at the **bridge**.
- The Orange Drop 715P swap is same-value / same-joints, non-polarized, and entirely optional — it's much bulkier than the stock ceramic disc, so test-fit and dress the stiff leads clear of the pot casings.
