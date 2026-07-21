---
title: CMOS Logic
weight: 3
---

Knowing that a [MOSFET](../../devices/mosfet) is a voltage-controlled switch, and that a [logic gate](../logic-gates) needs to implement a truth table, leaves one big question: how do you actually wire transistors together to make a gate? The answer used in essentially every modern chip is called **CMOS** — Complementary Metal-Oxide-Semiconductor — and its central trick is pairing up two *opposite* kinds of transistor so that, in a steady state, current almost never flows straight through the circuit.

## Two transistor types, working as a team

CMOS uses two flavors of MOSFET with opposite behavior:

- An **NMOS** transistor turns ON when its gate voltage is HIGH, and acts like a closed switch connecting its terminal toward ground (0V).
- A **PMOS** transistor turns ON when its gate voltage is LOW, and acts like a closed switch connecting its terminal toward the supply voltage (Vdd).

Because they respond oppositely to the same input signal, one is always trying to do the opposite of the other — hence "complementary."

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> a see-saw with two valves, one at the top connected to a water tank (Vdd) and one at the bottom connected to a drain (ground). Push the see-saw one way and the top valve opens while the bottom one seals shut — water flows in, filling the pipe to "full" (logic 1). Push it the other way and the bottom valve opens while the top seals shut — water drains out to "empty" (logic 0). Crucially, the see-saw is built so the two valves are never open at the same time, so water never just gushes straight from tank to drain, wasting energy.</div>

## The CMOS inverter

The simplest CMOS gate is the inverter (NOT gate): one PMOS on top acting as a "pull-up" to Vdd, and one NMOS on the bottom acting as a "pull-down" to ground, with both gates tied to the same input and both drains tied together to form the output.

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 420 420" xmlns="http://www.w3.org/2000/svg">
  <text x="210" y="25" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="bold">CMOS Inverter</text>

  <!-- Vdd rail -->
  <line x1="80" y1="55" x2="340" y2="55" stroke="#1e293b" stroke-width="2"/>
  <text x="210" y="45" text-anchor="middle" font-size="13" fill="#1e293b">Vdd</text>

  <!-- PMOS -->
  <rect x="160" y="70" width="100" height="70" rx="8" fill="#93c5fd" stroke="#1e40af" stroke-width="2"/>
  <text x="210" y="100" text-anchor="middle" font-size="14" fill="#1e293b" font-weight="bold">PMOS</text>
  <text x="210" y="120" text-anchor="middle" font-size="11" fill="#1e293b">pull-up</text>
  <line x1="210" y1="55" x2="210" y2="70" stroke="#1e293b" stroke-width="2"/>

  <!-- input to gate of PMOS -->
  <line x1="60" y1="105" x2="160" y2="105" stroke="#1e293b" stroke-width="2"/>

  <!-- middle wire PMOS to NMOS (output node) -->
  <line x1="210" y1="140" x2="210" y2="230" stroke="#1e293b" stroke-width="2"/>
  <circle cx="210" cy="185" r="4" fill="#1e293b"/>
  <line x1="210" y1="185" x2="340" y2="185" stroke="#1e293b" stroke-width="2"/>
  <text x="350" y="190" font-size="13" fill="#1e293b">OUT</text>

  <!-- NMOS -->
  <rect x="160" y="230" width="100" height="70" rx="8" fill="#fca5a5" stroke="#b91c1c" stroke-width="2"/>
  <text x="210" y="260" text-anchor="middle" font-size="14" fill="#1e293b" font-weight="bold">NMOS</text>
  <text x="210" y="280" text-anchor="middle" font-size="11" fill="#1e293b">pull-down</text>

  <!-- input to gate of NMOS -->
  <line x1="60" y1="265" x2="160" y2="265" stroke="#1e293b" stroke-width="2"/>
  <line x1="60" y1="105" x2="60" y2="265" stroke="#1e293b" stroke-width="2"/>
  <circle cx="60" cy="185" r="4" fill="#1e293b"/>
  <line x1="60" y1="185" x2="30" y2="185" stroke="#1e293b" stroke-width="2"/>
  <text x="15" y="190" text-anchor="end" font-size="13" fill="#1e293b">IN</text>

  <!-- ground rail -->
  <line x1="210" y1="300" x2="210" y2="330" stroke="#1e293b" stroke-width="2"/>
  <line x1="160" y1="330" x2="260" y2="330" stroke="#1e293b" stroke-width="2"/>
  <line x1="175" y1="338" x2="245" y2="338" stroke="#1e293b" stroke-width="2"/>
  <line x1="190" y1="346" x2="230" y2="346" stroke="#1e293b" stroke-width="2"/>
  <text x="210" y="365" text-anchor="middle" font-size="13" fill="#1e293b">GND</text>

  <text x="210" y="400" text-anchor="middle" font-size="12" fill="#475569">IN = 0 → PMOS on, NMOS off → OUT = 1  |  IN = 1 → PMOS off, NMOS on → OUT = 0</text>
</svg>
</div>

Trace through both cases:

- **Input = 0 (low):** The PMOS gate sees a low voltage, so it turns ON, connecting the output to Vdd. The NMOS gate also sees a low voltage, so it turns OFF, disconnecting the output from ground. Output is pulled to Vdd — logic 1.
- **Input = 1 (high):** The PMOS turns OFF (disconnecting Vdd), and the NMOS turns ON (connecting to ground). Output is pulled to ground — logic 0.

In both cases, exactly one transistor is ON and one is OFF — never both ON, never both OFF. That's the whole trick.

## Building a NAND gate

The same pattern extends to more complex gates. A two-input CMOS NAND gate uses two NMOS transistors in **series** between the output and ground, and two PMOS transistors in **parallel** between Vdd and the output:

```mermaid
flowchart TB
    Vdd["Vdd"] --> P1["PMOS A (parallel)"]
    Vdd --> P2["PMOS B (parallel)"]
    P1 --> OUT["OUT"]
    P2 --> OUT
    OUT --> N1["NMOS A"]
    N1 --> N2["NMOS B (series)"]
    N2 --> GND["GND"]
```

The output only gets pulled down to 0 when *both* NMOS transistors are ON — meaning both A and B are 1, since a series chain only conducts when every link conducts. If either A or B is 0, at least one PMOS (in the parallel pair) turns ON and pulls the output back up to 1. That's exactly the NAND truth table from the [logic gates](../logic-gates) page, built directly out of switch topology rather than being "programmed" in any software sense.

## Why CMOS barely draws power when idle

This complementary pull-up/pull-down structure is the reason CMOS became the dominant technology for digital chips: in a steady logic state (not switching), one transistor in each pair is always fully OFF, which means essentially no current path exists from Vdd straight down to ground. A MOSFET that's OFF has an extremely high resistance, so the leftover "leakage" current is tiny (though not exactly zero — leakage is a real concern at the tiny transistor sizes discussed in [What Does "7nm" Mean?](../../chip-design/what-does-7nm-mean)).

Power is mainly consumed at the *moment* a gate switches — charging or discharging the tiny capacitance of the output wire:

<div class="formula-box">

$$P_{dynamic} = \alpha \cdot C \cdot V^2 \cdot f$$

</div>

Here $\alpha$ is the fraction of gates switching in a given cycle (activity factor), $C$ is the capacitance being charged or discharged, $V$ is the supply voltage, and $f$ is the clock frequency. This formula is central to chip design: it's why lowering the supply voltage has an outsized effect on power (it appears squared), and why every chip generation fights to shrink $C$ and $V$.

## Key takeaways

- CMOS pairs an NMOS pull-down with a PMOS pull-up, driven by the same input, so exactly one of the two is always ON.
- A CMOS inverter is the simplest case; a CMOS NAND gate generalizes it with NMOS in series (pull-down network) and PMOS in parallel (pull-up network).
- Because one transistor is always OFF in steady state, CMOS gates draw very little static current — power is dominated by the act of switching, following $P = \alpha C V^2 f$.
- This series/parallel switch-network idea is how every gate from [Logic Gates](../logic-gates) gets physically realized in silicon, and it's the building block used in [From Gates to Circuits](../from-gates-to-circuits).
