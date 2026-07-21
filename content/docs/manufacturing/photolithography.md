---
title: Photolithography
weight: 3
---

If chip manufacturing has a single signature move, it's this one: printing an entire circuit pattern — millions of shapes, some just a few dozen atoms wide — onto a wafer using light, the same way a photograph is developed from a negative. Photolithography is repeated dozens of times per chip, once for nearly every layer, and its precision limits are one of the biggest reasons chip progress has gotten so hard in recent years.

## The core idea: printing with light

Photolithography works like a very precise combination of photography and stencil-making. A light-sensitive chemical coating captures a pattern when exposed to light, and then a chemical "developer" washes away the parts that were (or weren't) exposed, leaving the pattern behind in solid form.

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> making a batch of custom stencils using sunlight and photo paper instead of scissors. You lay a master stencil (the mask) over light-sensitive paper (photoresist), shine a bright light through it, and only the exposed areas change chemically. Wash the paper in the right chemical, and you're left with a perfect copy of the master stencil's pattern — repeatable, in seconds, at a size and precision no pair of scissors could ever match.</div>

## The photolithography sequence

1. **Coat** — the wafer is spun at high speed while a drop of liquid **photoresist** is applied, spreading it into an extremely thin, uniform film across the whole surface (spin-coating).
2. **Align and expose** — the wafer is loaded into a machine called a **stepper** or **scanner**, which aligns a **mask** (also called a reticle) — a glass plate carrying the circuit pattern for this layer — precisely over the wafer, then shines ultraviolet light through it. The light passes through clear areas of the mask and is blocked by opaque areas, projecting the pattern onto the photoresist, typically shrunk down by a lens (commonly 4:1).
3. **Develop** — a chemical developer is applied. Depending on the type of photoresist, either the exposed regions or the unexposed regions dissolve away, leaving a solid resist pattern that matches (or inverts) the mask pattern.
4. **Inspect** — the pattern is checked under a microscope or with automated optical/electron-beam inspection before the wafer is allowed to continue to etching or deposition.

```mermaid
flowchart LR
    A["Bare or coated wafer"] --> B["Spin-coat photoresist"]
    B --> C["Align mask/reticle,<br/>expose with UV light"]
    C --> D["Develop:<br/>dissolve exposed or unexposed resist"]
    D --> E["Resist pattern<br/>on wafer"]
    E --> F["Etch or implant<br/>through resist openings"]
    F --> G["Strip remaining resist"]
```

## What the exposure setup looks like

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 600 320" xmlns="http://www.w3.org/2000/svg">
  <text x="300" y="25" text-anchor="middle" font-size="16" font-weight="bold" fill="#1e293b">Photolithography Exposure (simplified)</text>

  <!-- UV light source arrows -->
  <text x="300" y="50" text-anchor="middle" font-size="12" fill="#1e293b">UV light source</text>
  <line x1="220" y1="60" x2="220" y2="95" stroke="#f59e0b" stroke-width="3"/>
  <line x1="260" y1="60" x2="260" y2="95" stroke="#f59e0b" stroke-width="3"/>
  <line x1="300" y1="60" x2="300" y2="95" stroke="#f59e0b" stroke-width="3"/>
  <line x1="340" y1="60" x2="340" y2="95" stroke="#f59e0b" stroke-width="3"/>
  <line x1="380" y1="60" x2="380" y2="95" stroke="#f59e0b" stroke-width="3"/>

  <!-- Mask -->
  <rect x="150" y="95" width="300" height="18" fill="#94a3b8"/>
  <rect x="150" y="95" width="60" height="18" fill="#1e293b"/>
  <rect x="260" y="95" width="40" height="18" fill="#1e293b"/>
  <rect x="360" y="95" width="70" height="18" fill="#1e293b"/>
  <text x="470" y="108" font-size="12" fill="#1e293b">Mask (reticle)</text>

  <!-- Lens -->
  <ellipse cx="300" cy="145" rx="90" ry="14" fill="#bfdbfe" stroke="#3b82f6" stroke-width="1.5"/>
  <text x="470" y="150" font-size="12" fill="#1e293b">Reduction lens</text>

  <!-- Converging light lines to show shrink -->
  <line x1="210" y1="113" x2="255" y2="185" stroke="#f59e0b" stroke-width="2"/>
  <line x1="270" y1="113" x2="285" y2="185" stroke="#f59e0b" stroke-width="2"/>
  <line x1="300" y1="113" x2="300" y2="185" stroke="#f59e0b" stroke-width="2"/>
  <line x1="360" y1="113" x2="315" y2="185" stroke="#f59e0b" stroke-width="2"/>
  <line x1="430" y1="113" x2="345" y2="185" stroke="#f59e0b" stroke-width="2"/>

  <!-- Photoresist and wafer -->
  <rect x="200" y="185" width="200" height="14" fill="#fca5a5"/>
  <text x="470" y="196" font-size="12" fill="#1e293b">Photoresist</text>
  <rect x="200" y="199" width="200" height="30" fill="#86efac"/>
  <text x="470" y="219" font-size="12" fill="#1e293b">Silicon wafer</text>

  <!-- Exposed spots highlighted -->
  <rect x="245" y="185" width="10" height="14" fill="#ef4444"/>
  <rect x="298" y="185" width="4" height="14" fill="#ef4444"/>
  <rect x="345" y="185" width="10" height="14" fill="#ef4444"/>

  <text x="300" y="260" text-anchor="middle" font-size="12" fill="#475569">Pattern is shrunk (e.g. 4:1) and projected onto resist —</text>
  <text x="300" y="278" text-anchor="middle" font-size="12" fill="#475569">exposed regions (red) become soluble or insoluble depending on resist type</text>
</svg>
</div>

## The resolution limit: why smaller features get so hard

Light can't be focused into an infinitely sharp point — it diffracts, spreading out slightly as it passes through any small opening. That diffraction sets a hard physical floor on how small a feature photolithography can print, described by a version of the Rayleigh criterion:

<div class="formula-box">

$$\text{Resolution} = k_1 \cdot \frac{\lambda}{NA}$$

</div>

Here, $\lambda$ is the wavelength of the light used, $NA$ is the numerical aperture of the lens (roughly, how wide a cone of light it can gather and focus — bigger is better), and $k_1$ is a process-dependent factor (always greater than roughly 0.25) that captures how cleverly the exposure is engineered. Smaller resolution numbers are better — they mean finer features.

This formula explains almost the entire history of lithography technology: to print smaller transistors, engineers have spent decades pushing $\lambda$ down (moving from visible light, to UV, to deep-UV lasers at 193 nm, and eventually to 13.5 nm extreme ultraviolet light), pushing $NA$ up (better lenses), and pushing $k_1$ down (clever tricks like multiple-patterning, where one layer is split across several exposures). The most advanced modern lithography uses EUV light and is involved enough to deserve its own page — see [EUV Lithography](../../advanced/euv-lithography) for that deep dive.

{{< callout type="info" >}}
Photoresist comes in two flavors: **positive resist**, where exposed regions become soluble and wash away (leaving resist where the mask was opaque), and **negative resist**, where exposed regions become insoluble and stay behind. Which one is used changes whether the mask pattern is copied directly or inverted onto the wafer.
{{< /callout >}}

## What happens after developing

The developed resist pattern isn't the final structure — it's a stencil for the next step. Wherever resist has been removed, the wafer surface underneath is exposed and can be etched away or have dopant ions implanted into it, while resist-covered areas are protected. Once that next step is done, the remaining resist is stripped off entirely, ready for the next lithography cycle on the next layer. See [Etching and Deposition](../etching-and-deposition) and [Ion Implantation and Doping](../ion-implantation-doping) for what typically happens right after this step.

## Key takeaways

- Photolithography prints a circuit pattern onto a wafer by exposing light-sensitive photoresist through a patterned mask, then chemically developing it — much like photography.
- The sequence is coat, expose, develop, inspect, and it repeats for nearly every layer of a chip.
- Resolution is fundamentally limited by light diffraction: $\text{Resolution} = k_1 \cdot \lambda / NA$, so shrinking wavelength and improving lens aperture are the main levers for finer features.
- The developed resist acts as a protective stencil for the etching, deposition, or implantation step that follows.
