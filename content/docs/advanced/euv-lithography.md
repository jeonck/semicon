---
title: EUV Lithography
weight: 3
---

To print the microscopic circuit patterns on today's most advanced chips, the industry had to build machines that manipulate light with a wavelength of just 13.5 nanometers — light so extreme that it's absorbed by ordinary air, glass, and even the lenses that every other kind of optical system relies on. Getting that light to reliably and repeatably print billions of transistor-scale features, at industrial scale, is one of the hardest engineering problems humanity has ever solved for a commercial product. That technology is called **Extreme Ultraviolet (EUV) lithography**.

## A quick refresher on why lithography needs shorter wavelengths

[Photolithography](../../manufacturing/photolithography) works much like a very precise film-projector: light shines through a patterned mask (or stencil) and exposes a light-sensitive chemical coating on the wafer below, transferring the mask's pattern. A fundamental rule of optics is that you cannot reliably print a feature much smaller than the wavelength of light you're using — trying to draw a fine hairline with a fat marker just produces a smudge. As transistor features shrank past what visible or ordinary ultraviolet light could resolve, the industry kept engineering cleverer tricks to stretch older, longer-wavelength light (193nm, from an "ArF" laser) further than it should reasonably go — multiple exposure passes, immersion techniques, and computational corrections. Eventually, though, those tricks ran out of headroom, and the only real fix left was to use dramatically shorter-wavelength light: EUV, at 13.5nm — about 14 times shorter than the 193nm light it's gradually replacing at the most demanding layers.

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> trying to write increasingly tiny text. A fat felt-tip marker (longer wavelength light) can only make blobby, imprecise letters no matter how careful your hand is. To write genuinely tiny, sharp text, you eventually need a much finer pen tip (shorter wavelength light) — not just a steadier hand. EUV is chipmaking's finest pen tip yet.</div>

## Why EUV needs a completely different kind of machine

Here's the catch: 13.5nm light isn't just "more extreme ultraviolet." It behaves almost like X-rays. It gets absorbed by nearly everything, including ordinary glass lenses and even normal air. That single fact forces a complete redesign of the optical system:

- **No lenses — mirrors instead.** Since EUV light is absorbed rather than transmitted by glass, it's impossible to focus or direct it with conventional refractive lenses the way a camera or telescope does. EUV systems instead use a series of extraordinarily precise curved mirrors to reflect and focus the light, bouncing it through the machine step by step until it reaches the wafer.
- **Those mirrors have to be near-perfect.** Each mirror is coated with dozens of alternating ultra-thin layers of two materials (typically molybdenum and silicon) that are tuned to reflect EUV light through constructive interference, since ordinary reflective coatings don't work well at this wavelength either. Surface imperfections on these mirrors have to be controlled to a level smaller than the width of a single atom, because at 13.5nm, even atomic-scale bumps distort the image.
- **The whole optical path must be in a vacuum.** Ordinary air absorbs EUV light almost completely, so the entire journey — from light source to wafer — has to happen inside a vacuum chamber, adding enormous engineering complexity to what was already a fantastically difficult machine.
- **Generating the light itself is a small industrial process on its own.** EUV light is produced by firing a high-power laser at microscopic droplets of molten tin, tens of thousands of times per second, vaporizing each droplet into a plasma hot enough to emit 13.5nm light. Capturing enough of that light efficiently, without destroying the surrounding optics, took over a decade of dedicated development.

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 600 320" xmlns="http://www.w3.org/2000/svg">
  <text x="300" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="#1e293b">EUV Optical Path — All Mirrors, No Lenses</text>

  <circle cx="50" cy="150" r="22" fill="#fca5a5" stroke="#ef4444" stroke-width="2"/>
  <text x="50" y="188" text-anchor="middle" font-size="10" fill="#1e293b">Tin droplet</text>
  <text x="50" y="200" text-anchor="middle" font-size="10" fill="#1e293b">+ laser → plasma</text>
  <text x="50" y="212" text-anchor="middle" font-size="10" fill="#1e293b">(13.5nm light)</text>

  <path d="M75 150 L150 90" stroke="#f59e0b" stroke-width="2.5" fill="none"/>
  <rect x="145" y="70" width="12" height="45" fill="#94a3b8" stroke="#475569" transform="rotate(20 151 92)"/>
  <text x="180" y="70" text-anchor="middle" font-size="9" fill="#1e293b">Collector mirror</text>

  <path d="M155 95 L230 150" stroke="#f59e0b" stroke-width="2.5" fill="none"/>
  <rect x="225" y="130" width="10" height="40" fill="#94a3b8" stroke="#475569" transform="rotate(-25 230 150)"/>
  <text x="255" y="135" text-anchor="middle" font-size="9" fill="#1e293b">Illumination mirrors</text>

  <rect x="270" y="140" width="30" height="20" fill="#1e293b"/>
  <text x="285" y="130" text-anchor="middle" font-size="9" fill="#1e293b">Mask (reticle)</text>

  <path d="M300 150 L370 100" stroke="#f59e0b" stroke-width="2.5" fill="none"/>
  <rect x="365" y="80" width="10" height="40" fill="#94a3b8" stroke="#475569" transform="rotate(25 370 100)"/>

  <path d="M373 102 L450 150" stroke="#f59e0b" stroke-width="2.5" fill="none"/>
  <rect x="445" y="130" width="10" height="40" fill="#94a3b8" stroke="#475569" transform="rotate(-25 450 150)"/>
  <text x="410" y="70" text-anchor="middle" font-size="9" fill="#1e293b">Projection mirrors</text>

  <path d="M450 150 L520 210" stroke="#f59e0b" stroke-width="2.5" fill="none"/>
  <rect x="480" y="230" width="90" height="18" fill="#cbd5e1" stroke="#94a3b8"/>
  <text x="525" y="270" text-anchor="middle" font-size="10" fill="#1e293b">Silicon wafer</text>
  <text x="525" y="284" text-anchor="middle" font-size="9" fill="#64748b">(pattern exposed)</text>

  <text x="300" y="300" text-anchor="middle" font-size="10" fill="#64748b">Entire path travels through a vacuum — ordinary air absorbs EUV light</text>
</svg>
</div>

## Why this was such a hard problem

EUV lithography took roughly three decades from early research concepts to reliable factory use, and for good reason: it required simultaneous breakthroughs in laser physics, plasma generation, mirror coating science, vacuum engineering, and contamination control (since even microscopic tin debris from the plasma source can damage the delicate mirrors over time). It's genuinely one of the most complex pieces of manufacturing equipment ever built — a single EUV machine can cost well over $150 million, and only one company in the world currently manufactures them for commercial use.

{{< callout type="info" >}}
Because EUV machines are so expensive and complex to build, access to them has become a genuine bottleneck and strategic chokepoint in the global chip industry — a theme explored further in [Global Supply Chain](../../industry/global-supply-chain).
{{< /callout >}}

## What EUV made possible

Without EUV, continuing to shrink transistor features at the pace the industry needed would have required stacking an ever-growing number of multi-pass exposures using older 193nm light — a slower, more expensive, and more error-prone approach. EUV let the industry print the finest features in a single exposure again, supporting the continued transistor density gains discussed in [Moore's Law and Scaling](../../chip-design/moores-law-and-scaling) and enabling the tight fin and metal pitches that define modern process nodes (see [What Does "7nm" Actually Mean?](../../chip-design/what-does-7nm-mean)).

## Key takeaways

- EUV lithography uses 13.5nm-wavelength light, about 14 times shorter than the 193nm light used in older lithography systems.
- Because EUV light is absorbed by glass and air, EUV systems use precisely coated mirrors instead of lenses, and the entire optical path runs through a vacuum.
- EUV light is generated by vaporizing tin droplets into plasma with a high-power laser, tens of thousands of times per second.
- Mirror surfaces must be controlled to sub-atomic precision, since even tiny imperfections distort a 13.5nm image.
- EUV took decades to develop and remains extremely expensive, but it's what allows the industry to keep printing ever-finer circuit patterns in a single exposure.
