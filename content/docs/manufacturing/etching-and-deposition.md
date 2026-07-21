---
title: Etching and Deposition
weight: 4
---

Once photolithography has printed a pattern in resist, something physical has to actually happen to the wafer underneath — material has to either be removed or added. Every structure on a chip, from a transistor's gate to the trench that will later hold a copper wire, is built from just two fundamental moves repeated over and over: **etching** (cutting material away) and **deposition** (building material up). This page covers both.

## Two opposite moves, one goal: shaping layers

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> sculpting versus 3D printing. Etching is a sculptor with a chisel, working from a solid block and carving away everything that isn't part of the final shape. Deposition is a 3D printer, building a shape up from nothing by laying down material layer by layer. A chip is made by switching between these two approaches dozens of times, using the resist pattern from photolithography as the guide for exactly where each move should happen.</div>

## Etching: taking material away

Etching removes material from areas left exposed by the patterned photoresist (or by a hard mask made from a previously deposited layer). There are two broad families:

- **Wet etching** uses liquid chemicals that dissolve the target material through a chemical reaction. It's simple and cheap, but it etches roughly equally in all directions (**isotropic**), which undercuts material sideways beneath the resist edge — fine for older, larger features, but too imprecise for modern nanometer-scale patterns.
- **Dry etching (plasma etching)** uses a chemically reactive gas turned into an ionized plasma inside a vacuum chamber. Electric fields accelerate ions to strike the wafer nearly straight down, combining chemical reaction with physical bombardment. This produces highly **anisotropic** etching — it cuts almost straight down and barely sideways — which is essential for the tall, narrow, precisely-shaped features on modern chips.

The tradeoff is control versus cost and complexity: wet etch is cheap and high-throughput but geometrically sloppy; dry etch is expensive and slow but can carve nearly vertical walls with nanometer precision.

Engineers quantify how "straight-down" an etch is with an anisotropy factor:

<div class="formula-box">

$$A = 1 - \frac{R_{\text{lateral}}}{R_{\text{vertical}}}$$

</div>

Here $R_{\text{lateral}}$ is how fast the etch eats sideways under the mask, and $R_{\text{vertical}}$ is how fast it eats straight down. Purely isotropic wet etching has $R_{\text{lateral}} \approx R_{\text{vertical}}$, so $A \approx 0$; a perfectly anisotropic dry etch has almost no sideways etching, so $A$ approaches 1. Modern nanometer-scale features need $A$ very close to 1, which is exactly why plasma etching dominates leading-edge fabrication.

## Deposition: building material up

Deposition lays down a new thin film across the wafer — sometimes everywhere, sometimes selectively. The two dominant techniques:

- **Chemical Vapor Deposition (CVD)** — gaseous chemical precursors are introduced into a chamber, where they react (often with heat or plasma assistance) directly on the wafer's surface, leaving behind a solid film and releasing byproduct gases that get pumped away. CVD is good at coating even complex, uneven surfaces evenly (good "step coverage"), and is used heavily for insulating layers like silicon dioxide and silicon nitride.
- **Physical Vapor Deposition (PVD)** — a solid source material (often a metal) is physically knocked loose — commonly by bombarding it with ions in a process called **sputtering** — and the dislodged atoms travel through vacuum and condense onto the wafer. PVD is a purely physical, line-of-sight process, often used for metal seed layers and certain barrier films.

Both families have many specialized variants (plasma-enhanced CVD, atomic layer deposition for atom-by-atom precision, evaporation, and more), but the core idea in each case is the same: add a controlled, thin, uniform layer of a specific material across the wafer.

## A wafer cross-section during processing

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 620 340" xmlns="http://www.w3.org/2000/svg">
  <text x="310" y="24" text-anchor="middle" font-size="16" font-weight="bold" fill="#1e293b">Etching vs. Deposition (cross-section)</text>

  <!-- LEFT: Etching -->
  <text x="150" y="55" text-anchor="middle" font-size="13" font-weight="bold" fill="#1e293b">Dry (plasma) etch</text>
  <rect x="60" y="200" width="180" height="40" fill="#86efac"/>
  <text x="150" y="315" text-anchor="middle" font-size="11" fill="#1e293b">silicon wafer</text>
  <!-- film layer with trench -->
  <rect x="60" y="170" width="60" height="30" fill="#93c5fd"/>
  <rect x="160" y="170" width="80" height="30" fill="#93c5fd"/>
  <!-- resist remaining -->
  <rect x="60" y="150" width="60" height="20" fill="#fca5a5"/>
  <rect x="160" y="150" width="80" height="20" fill="#fca5a5"/>
  <!-- ion arrows straight down into gap -->
  <line x1="130" y1="80" x2="130" y2="145" stroke="#f59e0b" stroke-width="2"/>
  <line x1="140" y1="80" x2="140" y2="145" stroke="#f59e0b" stroke-width="2"/>
  <line x1="150" y1="80" x2="150" y2="145" stroke="#f59e0b" stroke-width="2"/>
  <text x="150" y="70" text-anchor="middle" font-size="11" fill="#b45309">plasma ions ↓</text>
  <text x="150" y="260" text-anchor="middle" font-size="10" fill="#475569">narrow, vertical trench</text>
  <text x="150" y="273" text-anchor="middle" font-size="10" fill="#475569">(anisotropic — straight walls)</text>

  <!-- divider -->
  <line x1="310" y1="45" x2="310" y2="320" stroke="#cbd5e1" stroke-width="1" stroke-dasharray="4,4"/>

  <!-- RIGHT: Deposition -->
  <text x="470" y="55" text-anchor="middle" font-size="13" font-weight="bold" fill="#1e293b">CVD / PVD deposition</text>
  <rect x="380" y="200" width="180" height="40" fill="#86efac"/>
  <text x="470" y="315" text-anchor="middle" font-size="11" fill="#1e293b">silicon wafer</text>
  <!-- uneven existing topography -->
  <rect x="380" y="185" width="60" height="15" fill="#93c5fd"/>
  <rect x="480" y="185" width="80" height="15" fill="#93c5fd"/>
  <!-- new conformal film draped over topography -->
  <path d="M380,185 L380,175 L440,175 L440,185 L480,185 L480,175 L560,175 L560,185"
        fill="none" stroke="#fbbf24" stroke-width="6" stroke-linejoin="round"/>
  <!-- deposition arrows from above, all directions -->
  <line x1="400" y1="90" x2="410" y2="150" stroke="#f59e0b" stroke-width="2"/>
  <line x1="440" y1="90" x2="440" y2="150" stroke="#f59e0b" stroke-width="2"/>
  <line x1="470" y1="90" x2="460" y2="150" stroke="#f59e0b" stroke-width="2"/>
  <line x1="500" y1="90" x2="490" y2="150" stroke="#f59e0b" stroke-width="2"/>
  <line x1="540" y1="90" x2="530" y2="150" stroke="#f59e0b" stroke-width="2"/>
  <text x="470" y="80" text-anchor="middle" font-size="11" fill="#b45309">vapor / sputtered atoms</text>
  <text x="470" y="260" text-anchor="middle" font-size="10" fill="#475569">new film (orange) coats</text>
  <text x="470" y="273" text-anchor="middle" font-size="10" fill="#475569">existing topography</text>
</svg>
</div>

## Why the cycle repeats

A single chip layer often goes through: lithography (pattern resist) → etch (transfer pattern into an underlying film, or into the silicon itself) → strip resist → deposit (fill the etched features or add the next film) → possibly polish flat → repeat. This pattern — [Photolithography](../photolithography), then a shaping step, then on to the next layer — is why chip fabrication takes so many process steps, as introduced in [From Sand to Chip](../overview-sand-to-chip). Later, when metal wiring layers are built, this etch/deposit cycle takes on a specific, famous form called the damascene process, covered in [Metallization and Interconnects](../metallization-interconnects).

{{< callout type="info" >}}
Deposited films frequently end up with uneven, bumpy surfaces after several layers stack up. A process called **Chemical-Mechanical Planarization (CMP)** — essentially a precision polishing step using an abrasive slurry — flattens the wafer back to a mirror finish before the next lithography step, since lithography needs a flat surface to stay in focus.
{{< /callout >}}

## Key takeaways

- Etching removes material (wet etch: cheap but etches sideways too; dry/plasma etch: precise, nearly vertical cuts).
- Deposition adds material (CVD: chemical reaction forms a film on the surface; PVD/sputtering: physically knocked-loose atoms condense onto the wafer).
- These two opposite operations, guided by the resist pattern from photolithography, are how every structure on a chip is physically shaped.
- The lithography → etch/deposit → planarize cycle repeats for essentially every layer of a chip, which is a major reason chip fabrication involves so many steps.
