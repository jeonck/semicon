---
title: DRAM
weight: 2
---

Every gigabyte of "RAM" in your laptop or phone's main memory spec sheet is DRAM (Dynamic Random-Access Memory) — and the reason it can be so cheap and so dense, packing billions of bits onto a small chip, is that each bit is stored in the simplest possible circuit: just one transistor and one capacitor. The catch is right there in the name: it's *dynamic*, meaning the stored charge constantly leaks away and has to be topped up thousands of times per second or the data is lost.

## The 1T1C cell

Each DRAM bit is stored as an electric charge sitting on a tiny **capacitor** — think of it as a microscopic bucket that can hold electrons. A single **access transistor** acts as a gate to that bucket: when its word line is raised, the transistor connects the capacitor to a bit line, letting the outside world either dump charge in (write a 1), drain it out (write a 0), or measure how much is there (read the bit).

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 480 300" xmlns="http://www.w3.org/2000/svg">
  <text x="240" y="25" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="bold">1-Transistor 1-Capacitor DRAM Cell</text>

  <!-- bit line -->
  <line x1="120" y1="50" x2="120" y2="110" stroke="#1e293b" stroke-width="2"/>
  <text x="120" y="40" text-anchor="middle" font-size="12" fill="#1e293b">BL</text>

  <!-- access transistor -->
  <rect x="75" y="110" width="90" height="55" rx="8" fill="#fca5a5" stroke="#b91c1c" stroke-width="2"/>
  <text x="120" y="142" text-anchor="middle" font-size="13" fill="#1e293b" font-weight="bold">Access</text>
  <text x="120" y="157" text-anchor="middle" font-size="11" fill="#1e293b">transistor</text>

  <!-- word line -->
  <line x1="20" y1="137" x2="75" y2="137" stroke="#f59e0b" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="15" y="141" text-anchor="end" font-size="12" fill="#b45309">WL</text>

  <!-- wire to capacitor -->
  <line x1="120" y1="165" x2="120" y2="210" stroke="#1e293b" stroke-width="2"/>

  <!-- capacitor symbol -->
  <rect x="70" y="210" width="100" height="70" rx="10" fill="#93c5fd" stroke="#1e40af" stroke-width="2"/>
  <text x="120" y="240" text-anchor="middle" font-size="13" fill="#1e293b" font-weight="bold">Capacitor</text>
  <text x="120" y="257" text-anchor="middle" font-size="11" fill="#1e293b">(charge = bit)</text>

  <!-- plate to ground -->
  <line x1="120" y1="280" x2="120" y2="280" stroke="#1e293b" stroke-width="2"/>
  <text x="120" y="295" text-anchor="middle" font-size="11" fill="#475569">other plate tied to a fixed reference voltage</text>

  <!-- leakage arrow -->
  <path d="M 200 245 Q 260 200 200 165" fill="none" stroke="#dc2626" stroke-width="2" stroke-dasharray="5,3" marker-end="url(#arrow)"/>
  <defs>
    <marker id="arrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L6,3 L0,6 Z" fill="#dc2626"/>
    </marker>
  </defs>
  <text x="280" y="220" font-size="12" fill="#b91c1c">charge leaks</text>
  <text x="280" y="235" font-size="12" fill="#b91c1c">away over time</text>
</svg>
</div>

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> a tiny paper cup of water (the capacitor) representing a "1" when full and a "0" when empty, with a valve (the transistor) controlling access to it. The trouble is, paper cups leak — water seeps out slowly no matter what you do. If nobody ever comes back to top off a "full" cup, it eventually looks just as empty as a "0" cup, and the information is lost. So every cup has to be revisited and refilled, over and over, thousands of times a second, whether or not anyone's actually reading from it.</div>

## Why it needs refreshing

A capacitor is not a perfect vault — its charge inevitably leaks away through tiny imperfect insulation and through the access transistor itself, even while it's switched off. Left alone, a "1" would gradually drift down toward "0" and become unreadable within a matter of milliseconds. To prevent this, a DRAM controller performs a **refresh** operation: it periodically reads each row of cells and immediately writes the same value straight back, restoring the charge to full strength before it decays too far to distinguish from a 0.

<div class="formula-box">

$$t_{refresh} = \frac{t_{REF}}{N_{rows}}$$

</div>

A typical DRAM chip specifies a full-array refresh interval $t_{REF}$ of around 64 milliseconds, during which every row (of, say, 8,192 rows, $N_{rows}$) must be refreshed once. That works out to roughly $64\text{ms} / 8192 \approx 7.8\ \mu s$ between individual row refreshes — a constant, largely invisible background task the memory controller performs continuously, even when the computer is otherwise idle, which is part of why DRAM burns a small but nonzero amount of power just sitting there holding data.

{{< callout type="info" >}}
Reading a DRAM cell is itself destructive — pulling charge out onto the bit line to sense it also drains the capacitor. That's why every DRAM read is immediately followed by a write-back of the same value, quietly folding a "refresh" into the read operation itself.
{{< /callout >}}

## Why it's dense, cheap, and the default for main memory

Compared to [SRAM's](../sram) six transistors per bit, DRAM's single transistor plus a compact capacitor lets manufacturers pack vastly more bits into the same silicon area — which is exactly why your main memory is measured in gigabytes while your CPU cache is measured in megabytes. The tradeoff is speed and complexity: DRAM access is slower than SRAM (the capacitor must be sensed and immediately refreshed on every read) and requires that constant background refresh machinery. That's the fundamental engineering trade running through all of memory design — SRAM trades density for speed and simplicity, DRAM trades speed for density and cost.

## Key takeaways

- A DRAM cell stores one bit as charge on a capacitor, accessed through a single transistor gated by a word line.
- Capacitor charge leaks away over time, so DRAM must be periodically refreshed — reading a row and writing its value straight back — typically within tens of milliseconds per row.
- Reading a DRAM cell is destructive, so every read is paired with a write-back that doubles as a refresh.
- One transistor and one capacitor per bit makes DRAM far denser and cheaper than [SRAM](../sram), which is why DRAM is used for main memory while SRAM is reserved for cache.
