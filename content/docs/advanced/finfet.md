---
title: FinFET
weight: 1
---

For about forty years, every transistor in every chip was "planar" — built flat, like a pancake, on the surface of the silicon wafer. Then, in the mid-2000s to early 2010s, the industry did something radical: it stood the transistor's channel up on its edge, turning it into a thin vertical fin, and wrapped the gate around three of its four sides. That change — the FinFET — is one of the single biggest structural shifts in transistor history, and it's the reason chips kept getting smaller and more efficient well past the point where flat transistors had run out of room.

## The problem FinFETs were built to solve

A [MOSFET](../../devices/mosfet) works by using a gate to control whether current can flow between a source and a drain, through a channel underneath the gate. In a traditional planar transistor, the gate sits directly on top of a flat channel, controlling it from exactly one side. As transistors shrank generation after generation, that single point of control became a serious liability: the channel got so short that the gate increasingly struggled to shut off current flow completely, even in the "off" state. Current would leak through the channel anyway — a problem called short-channel leakage — wasting power and generating unwanted heat across billions of transistors.

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> trying to pinch a garden hose shut. If you press down on the hose from just one side (planar gate, one-sided control), a determined trickle of water can still squeeze past underneath, especially as the hose gets thinner and floppier. But if you wrap your entire hand around the hose from three sides, you get a much firmer, more complete shutoff. A FinFET's gate wraps around the channel from three directions instead of one, giving it dramatically better grip on when current flows and when it doesn't.</div>

## What actually changed: the channel becomes a fin

The core idea of a FinFET is simple to state, even though it took years of engineering to manufacture reliably: instead of laying the channel flat on the wafer surface, you etch it into a thin vertical ridge — the "fin" — standing up out of the silicon. The gate material is then deposited over the top of the fin and down both of its sides, wrapping around three of the fin's four faces (the bottom stays attached to the substrate). This gives the gate far more surface area of contact with the channel, and control from three directions instead of one.

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 600 300" xmlns="http://www.w3.org/2000/svg">
  <text x="150" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="#1e293b">Planar MOSFET</text>
  <text x="150" y="42" text-anchor="middle" font-size="11" fill="#64748b">(cut along current flow: source → drain)</text>

  <rect x="20" y="200" width="260" height="60" fill="#cbd5e1" stroke="#94a3b8"/>
  <text x="150" y="285" text-anchor="middle" font-size="11" fill="#1e293b">Substrate</text>

  <rect x="40" y="170" width="60" height="30" fill="#93c5fd" stroke="#3b82f6"/>
  <text x="70" y="190" text-anchor="middle" font-size="10" fill="#1e293b">Source</text>

  <rect x="200" y="170" width="60" height="30" fill="#93c5fd" stroke="#3b82f6"/>
  <text x="230" y="190" text-anchor="middle" font-size="10" fill="#1e293b">Drain</text>

  <rect x="100" y="170" width="100" height="30" fill="#fca5a5" stroke="#ef4444"/>
  <text x="150" y="190" text-anchor="middle" font-size="10" fill="#1e293b">Channel</text>

  <rect x="100" y="163" width="100" height="7" fill="#475569"/>
  <rect x="90" y="120" width="120" height="43" fill="#86efac" stroke="#22c55e"/>
  <text x="150" y="145" text-anchor="middle" font-size="11" fill="#1e293b">Gate</text>

  <line x1="150" y1="118" x2="150" y2="95" stroke="#ef4444" stroke-width="2" marker-end="url(#arrow1)"/>
  <text x="150" y="88" text-anchor="middle" font-size="10" fill="#ef4444">control from 1 side (top)</text>

  <text x="450" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="#1e293b">FinFET</text>
  <text x="450" y="42" text-anchor="middle" font-size="11" fill="#64748b">(cut across the fin, through the channel)</text>

  <rect x="330" y="200" width="240" height="60" fill="#cbd5e1" stroke="#94a3b8"/>
  <text x="450" y="285" text-anchor="middle" font-size="11" fill="#1e293b">Substrate</text>

  <rect x="425" y="110" width="10" height="90" fill="#475569"/>
  <rect x="435" y="110" width="30" height="90" fill="#fca5a5" stroke="#ef4444"/>
  <rect x="465" y="110" width="10" height="90" fill="#475569"/>
  <text x="450" y="105" text-anchor="middle" font-size="10" fill="#1e293b">Fin (channel)</text>

  <path d="M 410 200 L 410 100 Q 410 90 420 90 L 480 90 Q 490 90 490 100 L 490 200 L 475 200 L 475 100 L 425 100 L 425 200 Z" fill="#86efac" fill-opacity="0.85" stroke="#22c55e" stroke-width="1.5"/>
  <text x="450" y="230" text-anchor="middle" font-size="11" fill="#1e293b">Gate</text>

  <line x1="450" y1="88" x2="450" y2="65" stroke="#ef4444" stroke-width="2" marker-end="url(#arrow1)"/>
  <text x="450" y="58" text-anchor="middle" font-size="10" fill="#ef4444">wraps 3 sides: top + 2 sidewalls</text>

  <defs>
    <marker id="arrow1" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto">
      <path d="M0,0 L8,4 L0,8 Z" fill="#ef4444"/>
    </marker>
  </defs>
</svg>
</div>

Note that the two cross-sections above are cut in different directions, which is standard practice when illustrating FinFETs: the planar view is cut *along* the direction current flows (source to drain), while the FinFET view is cut *across* the fin, at the channel, to show how the gate wraps around it. The fin's source and drain sit further along its length, outside this particular slice.

## Why three-sided control matters so much

The technical term for how completely a gate controls its channel is **electrostatic control**. More contact area between gate and channel means the gate's electric field dominates the channel more thoroughly, which produces two big benefits: the transistor switches off far more completely when it should be off (less leakage, less wasted power), and it can be made shorter without losing that control — which is exactly what's needed to keep shrinking transistors generation after generation. FinFETs became standard across the industry starting around the 22nm/14nm process generations (see [What Does "7nm" Actually Mean?](../../chip-design/what-does-7nm-mean) for why those node names don't map directly to a physical measurement) and remained the dominant transistor architecture for roughly a decade.

{{< callout type="info" >}}
FinFETs aren't just theoretically better — they were a manufacturing triumph. Etching thousands of perfectly uniform, nanometer-precision vertical fins across an entire wafer, repeatably, was a major achievement that required advances across lithography, etching, and deposition (see [Etching and Deposition](../../manufacturing/etching-and-deposition)).
{{< /callout >}}

## The next step: going all the way around

FinFETs wrap the gate around three sides, but the bottom of the fin still connects to the substrate, leaving one side uncontrolled. The natural next step — controlling all four sides — is exactly what [Gate-All-Around transistors](../gate-all-around) do, and it's where the industry has been transitioning as FinFETs themselves start to reach their own scaling limits.

## Key takeaways

- Planar transistors control their channel from only one side (the top), which becomes a leakage problem as channels get shorter.
- FinFETs stand the channel up as a vertical "fin" and wrap the gate around three sides — top and both sidewalls — giving much stronger electrostatic control.
- Better control means less current leakage when the transistor is off, and the ability to keep shrinking transistors without losing that control.
- FinFETs became the industry-standard transistor structure starting around the 22nm/14nm generations.
- The FinFET's remaining limitation — an uncontrolled fourth side at the fin's base — is what led to the development of gate-all-around transistors.
