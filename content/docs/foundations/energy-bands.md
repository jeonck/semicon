---
title: Energy Bands
weight: 3
---

Why does pure silicon conduct a little, but not a lot? Why does copper conduct freely, and glass barely at all? The valence-electron picture from the last page gives an intuitive answer, but physicists have a more precise tool for it: the **energy band model**. It explains, with an actual number you can calculate, exactly how "hard to free" an electron is in any given material.

## From single atoms to bands

In an isolated atom, electrons can only occupy specific, sharply defined energy levels — like rungs on a ladder. But in a solid crystal, atoms are packed closely together and their electron energy levels interact and blur into continuous ranges called **energy bands**, separated by ranges of energy that are completely off-limits, called **band gaps**.

Two bands matter most for conduction:

- The **valence band** — the range of energies where electrons are bound to atoms, still participating in chemical bonds. Electrons here cannot move freely through the crystal.
- The **conduction band** — a higher range of energies where electrons are no longer tied to any particular atom. Electrons here are free to roam through the crystal and carry electric current.

Between them sits the **band gap**: a forbidden zone of energies that no electron can occupy. To conduct, an electron in the valence band must gain enough energy to leap entirely across this gap into the conduction band. How wide that gap is determines how easy or hard that leap is — and that single number determines whether a material is a conductor, semiconductor, or insulator.

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> two floors of a parking garage connected only by a very tall jump — no ramp, no stairs. Cars parked on the lower floor (valence band) are stuck unless they get enough of a boost to clear the jump onto the upper floor (conduction band), and only cars on the upper floor are free to drive around and go anywhere (carry current). A short jump (small band gap) means cars make it up there all the time. A wall too tall to ever jump (huge band gap) means almost none ever do.</div>

## Comparing the three material types

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 600 320" xmlns="http://www.w3.org/2000/svg">
  <!-- Conductor -->
  <rect x="40" y="160" width="140" height="100" fill="#93c5fd" stroke="#1e293b" stroke-width="1.5"/>
  <rect x="40" y="60" width="140" height="110" fill="#fca5a5" stroke="#1e293b" stroke-width="1.5" opacity="0.85"/>
  <text x="110" y="115" text-anchor="middle" font-size="12" fill="#1e293b">bands overlap</text>
  <text x="110" y="290" text-anchor="middle" font-size="14" fill="#1e293b" font-weight="700">Conductor</text>
  <text x="110" y="305" text-anchor="middle" font-size="11" fill="#475569">e.g. copper</text>

  <!-- Semiconductor -->
  <rect x="230" y="190" width="140" height="70" fill="#93c5fd" stroke="#1e293b" stroke-width="1.5"/>
  <rect x="230" y="60" width="140" height="90" fill="#fca5a5" stroke="#1e293b" stroke-width="1.5"/>
  <rect x="230" y="150" width="140" height="40" fill="#e2e8f0" stroke="#1e293b" stroke-width="1" stroke-dasharray="3,3"/>
  <text x="300" y="174" text-anchor="middle" font-size="11" fill="#1e293b" font-weight="700">gap ≈ 1.12 eV</text>
  <text x="300" y="290" text-anchor="middle" font-size="14" fill="#1e293b" font-weight="700">Semiconductor</text>
  <text x="300" y="305" text-anchor="middle" font-size="11" fill="#475569">silicon</text>

  <!-- Insulator -->
  <rect x="420" y="230" width="140" height="30" fill="#93c5fd" stroke="#1e293b" stroke-width="1.5"/>
  <rect x="420" y="60" width="140" height="30" fill="#fca5a5" stroke="#1e293b" stroke-width="1.5"/>
  <rect x="420" y="90" width="140" height="140" fill="#e2e8f0" stroke="#1e293b" stroke-width="1" stroke-dasharray="3,3"/>
  <text x="490" y="164" text-anchor="middle" font-size="11" fill="#1e293b" font-weight="700">gap ≈ 9 eV</text>
  <text x="490" y="290" text-anchor="middle" font-size="14" fill="#1e293b" font-weight="700">Insulator</text>
  <text x="490" y="305" text-anchor="middle" font-size="11" fill="#475569">silicon dioxide</text>

  <!-- Shared labels -->
  <text x="15" y="55" font-size="11" fill="#b91c1c" font-weight="700" transform="rotate(0)">↑ higher energy</text>
  <text x="185" y="90" font-size="10" fill="#991b1b">conduction band</text>
  <text x="185" y="255" font-size="10" fill="#1e3a8a">valence band</text>
</svg>
</div>

The pattern across the three diagrams:

- **Conductors** have overlapping (or touching) valence and conduction bands — electrons sit in the conduction band with no jump required at all, so current flows with almost no resistance.
- **Semiconductors** have a small but nonzero gap. At room temperature, some electrons pick up just enough thermal energy to hop across, so there's a modest, controllable population of free carriers.
- **Insulators** have a huge gap — so wide that essentially no electron at normal temperatures can ever pick up enough energy to cross it, so almost no current flows.

## Silicon's band gap: the number that makes everything work

Silicon's band gap is about **1.12 electron-volts (eV)** at room temperature. An electron-volt is just a convenient unit of energy for atomic-scale physics — one electron-volt is the energy a single electron gains crossing a 1-volt potential difference.

$$
E_g(\text{Si}) \approx 1.12\ \text{eV} \quad \text{(at 300 K)}
$$

For comparison:

| Material | Band gap | Behavior |
|---|---|---|
| Copper (conductor) | ~0 eV (bands overlap) | Conducts freely at all temperatures |
| Silicon (semiconductor) | 1.12 eV | Weak conductor, highly tunable |
| Germanium (semiconductor) | 0.67 eV | Similar to silicon, more temperature-sensitive |
| Silicon dioxide (insulator) | ~9 eV | Essentially never conducts |

This 1.12 eV gap is the "sweet spot" that makes silicon so useful: it's small enough that engineers can push electrons across it on purpose (with heat, light, or — most importantly — doping), but large enough that silicon doesn't uncontrollably conduct all the time on its own.

## Why this matters for doping

Crossing the full band gap by thermal energy alone is relatively rare at room temperature — that's why pure silicon is a weak conductor. But if you introduce impurity atoms with a spare electron (or a spare hole), those atoms create new, much shallower energy levels sitting just inside the band gap, very close to the conduction band (or valence band). Electrons can hop that short remaining distance far more easily than crossing the full 1.12 eV gap. This is exactly the mechanism behind doping, covered next in [Doping: N-Type and P-Type](../doping-n-type-p-type).

## Key takeaways

- Electrons in a solid occupy energy bands, separated by forbidden band gaps.
- The valence band holds bound electrons; the conduction band holds free, current-carrying electrons.
- Band gap size determines material behavior: ~0 eV for conductors, a small gap (~1 eV) for semiconductors, and a large gap (~9 eV) for insulators.
- Silicon's band gap is about 1.12 eV — small enough to control, large enough not to run away uncontrolled.
- Doping works by adding energy levels inside the gap, close to the existing bands, making it far easier for carriers to reach the conduction band or valence band. See [Doping: N-Type and P-Type](../doping-n-type-p-type).
- The next practical device built on this idea is the [PN Junction Diode](../../devices/pn-junction-diode).
