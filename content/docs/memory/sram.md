---
title: SRAM
weight: 1
---

Somewhere on every processor is a small pool of memory so fast it can keep up with the CPU's core running at full speed — that's SRAM (Static Random-Access Memory), used to build the L1/L2/L3 cache that sits between the processor and main memory. It's also the most expensive memory per bit, because each single bit takes six transistors to store, and it's a beautifully direct application of the feedback trick from [From Gates to Circuits](../../digital-logic/from-gates-to-circuits).

## The 6-transistor cell

An SRAM cell is built from two [CMOS](../../digital-logic/cmos-logic) inverters cross-coupled — the output of each feeds the input of the other, exactly like the SR latch you saw earlier, just built from inverters instead of NOR gates. That loop, on its own, is a bistable circuit: it settles into one of exactly two stable states (Q=1/Q̄=0, or Q=0/Q̄=1) and stays there indefinitely as long as power is applied. Two more transistors, called **access transistors**, connect the loop to the outside world only when a **word line** is activated, letting a **bit line** pair read or write the stored value.

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 560 340" xmlns="http://www.w3.org/2000/svg">
  <text x="280" y="25" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="bold">6-Transistor SRAM Cell</text>

  <!-- Inverter 1 -->
  <rect x="140" y="60" width="100" height="60" rx="8" fill="#93c5fd" stroke="#1e40af" stroke-width="2"/>
  <text x="190" y="95" text-anchor="middle" font-size="13" fill="#1e293b" font-weight="bold">Inverter 1</text>

  <!-- Inverter 2 -->
  <rect x="320" y="60" width="100" height="60" rx="8" fill="#86efac" stroke="#15803d" stroke-width="2"/>
  <text x="370" y="95" text-anchor="middle" font-size="13" fill="#1e293b" font-weight="bold">Inverter 2</text>

  <!-- cross couple: inv1 out -> inv2 in -->
  <line x1="240" y1="80" x2="280" y2="80" stroke="#1e293b" stroke-width="2"/>
  <line x1="280" y1="80" x2="280" y2="35" stroke="#1e293b" stroke-width="2"/>
  <line x1="280" y1="35" x2="320" y2="35" stroke="#1e293b" stroke-width="2"/>
  <line x1="320" y1="35" x2="320" y2="80" stroke="#1e293b" stroke-width="2"/>
  <text x="290" y="50" font-size="11" fill="#1e293b">Q</text>

  <!-- cross couple: inv2 out -> inv1 in -->
  <line x1="420" y1="100" x2="450" y2="100" stroke="#1e293b" stroke-width="2"/>
  <line x1="450" y1="100" x2="450" y2="140" stroke="#1e293b" stroke-width="2"/>
  <line x1="450" y1="140" x2="110" y2="140" stroke="#1e293b" stroke-width="2"/>
  <line x1="110" y1="140" x2="110" y2="100" stroke="#1e293b" stroke-width="2"/>
  <line x1="110" y1="100" x2="140" y2="100" stroke="#1e293b" stroke-width="2"/>
  <text x="430" y="130" font-size="11" fill="#1e293b">Q̄</text>

  <!-- access transistor left -->
  <rect x="75" y="170" width="70" height="45" rx="6" fill="#fca5a5" stroke="#b91c1c" stroke-width="2"/>
  <text x="110" y="197" text-anchor="middle" font-size="12" fill="#1e293b">Access</text>
  <line x1="110" y1="140" x2="110" y2="170" stroke="#1e293b" stroke-width="2"/>

  <!-- access transistor right -->
  <rect x="415" y="170" width="70" height="45" rx="6" fill="#fca5a5" stroke="#b91c1c" stroke-width="2"/>
  <text x="450" y="197" text-anchor="middle" font-size="12" fill="#1e293b">Access</text>
  <line x1="450" y1="140" x2="450" y2="170" stroke="#1e293b" stroke-width="2"/>

  <!-- word line -->
  <line x1="30" y1="192" x2="560" y2="192" stroke="#f59e0b" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="20" y="196" text-anchor="end" font-size="12" fill="#b45309">WL</text>

  <!-- bit lines -->
  <line x1="110" y1="215" x2="110" y2="300" stroke="#1e293b" stroke-width="2"/>
  <text x="110" y="315" text-anchor="middle" font-size="12" fill="#1e293b">BL</text>

  <line x1="450" y1="215" x2="450" y2="300" stroke="#1e293b" stroke-width="2"/>
  <text x="450" y="315" text-anchor="middle" font-size="12" fill="#1e293b">BL̄</text>

  <text x="280" y="260" text-anchor="middle" font-size="11" fill="#475569">4 transistors (2 inverters) hold the bit; 2 access</text>
  <text x="280" y="275" text-anchor="middle" font-size="11" fill="#475569">transistors connect it to the bit lines when WL is high</text>
</svg>
</div>

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> two people arguing, each one shouting the exact opposite of whatever the other just said. Left alone, they'll settle into a stable back-and-forth — one always says "yes," the other always says "no" — and they'll keep doing it forever without anyone reminding them. To find out which one is currently saying "yes," you just open a door (the access transistor) and listen; you don't have to interrupt or restart their argument to read it.</div>

## Reading and writing

To **read** a bit, the word line is raised, connecting both inverter outputs to the bit line pair. Sensing circuitry outside the cell detects a tiny voltage difference between BL and BL̄ and amplifies it into a clean 0 or 1. To **write** a bit, external drivers force strong opposite voltages onto BL and BL̄ while the word line is raised — strong enough to overpower the cell's own feedback loop and flip it into the new state, after which the loop happily holds the new value on its own.

## Why SRAM is fast, big, and power-hungry — but needs no refresh

Because the stored bit lives in an active feedback loop of transistors rather than in a leaky capacitor, SRAM has one major advantage over its counterpart [DRAM](../dram): it is **static** — it holds its value as long as power is supplied, with no periodic refresh required, hence the name. That stability, combined with the fact that reading doesn't disturb the stored value, is what makes SRAM fast enough to keep pace with a CPU core running at multiple gigahertz.

The cost is size and power: six transistors per bit is a lot of silicon area compared to DRAM's one transistor and one capacitor, so SRAM is far more expensive per bit and used sparingly — for the small, blazing-fast cache tiers, not for a computer's multi-gigabyte main memory pool.

<div class="formula-box">

$$\text{Area}_{cell} \approx 6 \times \text{Area}_{transistor}$$

</div>

This rough relationship is why cache capacity on a chip is measured in kilobytes to a few tens of megabytes, while main memory (built from DRAM) is measured in gigabytes on the very same manufacturing process.

## Key takeaways

- An SRAM cell is two cross-coupled [CMOS inverters](../../digital-logic/cmos-logic) (4 transistors) plus 2 access transistors gated by a word line, connecting to a bit line pair.
- The cross-coupled loop is bistable — it holds one of two stable states indefinitely with power applied, needing no refresh.
- Six transistors per bit makes SRAM large and costly per bit, but its speed and stability make it the standard choice for CPU cache.
- Compare this directly with [DRAM](../dram), which trades SRAM's stability for a much smaller, cheaper cell that must be periodically refreshed.
