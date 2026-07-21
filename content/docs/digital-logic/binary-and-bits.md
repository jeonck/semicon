---
title: Binary and Bits
weight: 1
---

Every photo, song, and video game on your phone — all of it, no exceptions — is stored as an enormous string of just two symbols: 0 and 1. That sounds like a strange way to represent something as rich as a photograph of your dog, but it turns out that "only two options" is exactly what makes electronics reliable, cheap, and fast enough to build a modern computer.

## Why only two symbols?

A [MOSFET switch](../../devices/transistor-as-a-switch) is either conducting or it isn't — there's no natural "half on" state that a circuit can hold onto reliably. Electrical noise, tiny voltage wobbles, and manufacturing variation all make it hard to distinguish, say, 10 different voltage levels cleanly. But distinguishing just *two* — "high voltage" versus "low voltage" — is easy even in a noisy, imperfect wire. Engineers picked two states because two states are almost impossible to get wrong.

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> a light switch on a wall. You can tell instantly whether it's up or down, even in a dim room, even if the switch is a little worn. Now imagine a dimmer switch with ten brightness settings — in poor light, is it set to 6 or 7? That ambiguity is exactly the problem chip designers avoid by sticking to just "on" and "off."</div>

Each 0 or 1 is called a **bit** (short for "binary digit") — the smallest possible unit of information a computer can store or move. Group 8 bits together and you get a **byte**, the unit typically used to represent one character of text or one small number. A kilobyte, megabyte, and gigabyte are just 1,024 bytes, 1,024 kilobytes, and 1,024 megabytes respectively (computers count in powers of two, since that's what falls naturally out of binary digits).

## Counting in binary

We're used to counting in base 10 (decimal), where each digit position represents a power of ten: ones, tens, hundreds, and so on. Binary works exactly the same way, except each position represents a power of two.

<div class="formula-box">

$$N = \sum_{i=0}^{n-1} b_i \cdot 2^i$$

</div>

Here $N$ is the decimal value, $b_i$ is the bit in position $i$ (either 0 or 1), and $2^i$ is the place value of that position — 1, 2, 4, 8, 16, and so on, doubling each time you move left. So the binary number `1011` means: one 8, zero 4s, one 2, one 1 — that's $8 + 0 + 2 + 1 = 11$ in decimal.

```mermaid
flowchart LR
    subgraph Binary["Binary: 1 0 1 1"]
    direction LR
    b3["1<br/>(2³ = 8)"] --- b2["0<br/>(2² = 4)"] --- b1["1<br/>(2¹ = 2)"] --- b0["1<br/>(2⁰ = 1)"]
    end
    Binary --> Sum["8 + 0 + 2 + 1 = 11 (decimal)"]
```

Counting up in binary looks unfamiliar at first, but it's mechanical once you see the pattern:

| Decimal | Binary | Decimal | Binary |
|---|---|---|---|
| 0 | 0000 | 8 | 1000 |
| 1 | 0001 | 9 | 1001 |
| 2 | 0010 | 10 | 1010 |
| 3 | 0011 | 11 | 1011 |
| 4 | 0100 | 12 | 1100 |
| 5 | 0101 | 13 | 1101 |
| 6 | 0110 | 14 | 1110 |
| 7 | 0111 | 15 | 1111 |

Just like a car odometer rolls "9" over to "10", a binary digit rolls "1" over to "0" and carries into the next position — it just happens after every 2 instead of every 10.

{{< callout type="info" >}}
With $n$ bits you can represent $2^n$ distinct values. That's why an 8-bit byte can hold 256 different values (0 through 255), and why a 32-bit number tops out around 4.3 billion — a limit that mattered a lot before 64-bit computing became standard.
{{< /callout >}}

## From bits to voltage

Inside a real chip, a bit isn't an abstract symbol — it's a voltage on a wire. A typical modern chip might treat anything above roughly 0.7 of its supply voltage as a logical "1" and anything below roughly 0.3 of it as a logical "0", leaving a deliberate no-man's-land in between that a well-designed circuit should never sit in for long. That mapping — voltage in, clean binary digit out — is what lets a physical device (the transistor) implement an abstract idea (a bit). Everything you'll see in the [logic gates](../logic-gates) and [CMOS logic](../cmos-logic) pages builds directly on this: gates take voltages representing bits as input and produce a voltage representing a new bit as output.

<div class="diagram" style="background:#f8fafc;border:1px solid #e2e8f0;border-radius:0.75rem;padding:1.5rem;">
<svg viewBox="0 0 600 220" xmlns="http://www.w3.org/2000/svg">
  <text x="300" y="25" text-anchor="middle" font-size="16" fill="#1e293b" font-weight="bold">Voltage on a wire, over time</text>
  <line x1="60" y1="180" x2="560" y2="180" stroke="#94a3b8" stroke-width="2"/>
  <line x1="60" y1="180" x2="60" y2="40" stroke="#94a3b8" stroke-width="2"/>
  <text x="30" y="60" font-size="12" fill="#1e293b">Vdd</text>
  <text x="30" y="175" font-size="12" fill="#1e293b">0V</text>
  <rect x="90" y="145" width="20" height="220" fill="#fca5a5" opacity="0.3"/>
  <polyline points="90,60 90,60 150,60 150,160 250,160 250,60 350,60 350,160 450,160 450,60 530,60" fill="none" stroke="#1d4ed8" stroke-width="3"/>
  <text x="115" y="75" font-size="13" fill="#1e293b" text-anchor="middle">1</text>
  <text x="195" y="175" font-size="13" fill="#1e293b" text-anchor="middle">0</text>
  <text x="295" y="75" font-size="13" fill="#1e293b" text-anchor="middle">1</text>
  <text x="395" y="175" font-size="13" fill="#1e293b" text-anchor="middle">0</text>
  <text x="490" y="75" font-size="13" fill="#1e293b" text-anchor="middle">1</text>
  <rect x="60" y="90" width="500" height="30" fill="#fca5a5" opacity="0.15"/>
  <text x="565" y="108" font-size="10" fill="#b91c1c">forbidden zone</text>
</svg>
</div>

## Key takeaways

- Computers use binary (0/1) because two clearly separated voltage states are far more reliable to detect than many close-together levels.
- A bit is one binary digit; 8 bits make a byte; larger units (KB, MB, GB) scale by powers of 1,024.
- Any binary number can be converted to decimal by summing $b_i \cdot 2^i$ over each bit position.
- On a real chip, a bit is physically represented as a high or low voltage, which a [transistor switch](../../devices/transistor-as-a-switch) can read and act on.

Continue to [Logic Gates](../logic-gates) to see how these bits get combined and transformed, or jump back to [the MOSFET](../../devices/mosfet) to review the physical switch underneath it all.
