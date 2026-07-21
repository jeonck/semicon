---
title: Emerging Memory
weight: 4
---

Every memory type covered so far forces a trade-off: [SRAM](../sram) is fast but volatile and expensive per bit, [DRAM](../dram) is denser but volatile and needs constant refresh, and [NAND flash](../nand-flash) is non-volatile but comparatively slow to write and wears out after enough erase cycles. For decades, researchers have chased a "universal memory" that would be fast like SRAM, dense and cheap like DRAM, and non-volatile like flash, all at once. Nobody has fully gotten there yet, but a few technologies have moved from lab curiosity to real (if still niche) products.

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> the difference between a whiteboard (SRAM: instant to write and read, but wipes clean the moment you lose power to the room), a notepad you must keep re-tracing in pencil every few seconds or the graphite fades (DRAM), and a stone tablet (flash: permanent, but slow and laborious to carve, and you can only re-carve a section a limited number of times). Emerging memory technologies are attempts to build "magic paper" — durable like stone, but as quick and effortless to write as a whiteboard.

</div>

## MRAM: storing bits as magnetism

**MRAM** (Magnetoresistive RAM) stores a bit not as charge but as the magnetic orientation of a tiny nanoscale structure called a magnetic tunnel junction — one thin magnetic layer's polarity is fixed as a reference, while a second layer's polarity can be flipped to represent 0 or 1. Reading the cell measures its electrical resistance, which differs depending on whether the two magnetic layers are aligned or opposed. Because magnetism doesn't need continuous power to persist, MRAM is non-volatile, and because flipping a magnetic layer is fast and doesn't involve the slow charge-tunneling of flash, MRAM can approach SRAM-like speeds. It's already shipping in niche roles — embedded memory in some microcontrollers and industrial applications — but hasn't scaled to the density needed to challenge DRAM or flash for bulk storage.

## ReRAM: building and breaking a filament

**ReRAM** (Resistive RAM) stores a bit as the resistance state of a thin insulating layer sandwiched between two electrodes. Applying a voltage can form a microscopic conductive filament (of, say, oxygen vacancies) through the insulator, dropping its resistance to represent one state; a reverse voltage can partially dissolve the filament, raising the resistance to represent the other. ReRAM cells are structurally simple and can be built in dense, stacked 3D arrays, and are attractive for in-memory computing research (since resistance naturally suits some analog-style computation), but consistency of the filament formation process across billions of cells remains a manufacturing challenge.

## PCM: melting and freezing to remember

**PCM** (Phase-Change Memory) stores a bit in the physical structure of a chalcogenide material (commonly a germanium-antimony-tellurium alloy) that can exist in two distinct phases: an ordered, crystalline phase with low electrical resistance, or a disordered, amorphous phase with high resistance. A current pulse heats the material past its melting point; cooling it slowly leaves it crystalline, cooling it quickly "freezes in" the disordered amorphous state. Intel and Micron's 3D XPoint (marketed as Optane) was a commercial PCM-based product that sat deliberately between DRAM and flash in both speed and price, though Intel discontinued the product line in 2022 — a reminder that being technically clever isn't sufficient without a durable place in the market.

<div class="formula-box">

$$\text{Ideal memory} = \text{speed}_{SRAM} + \text{density}_{DRAM} + \text{non-volatility}_{flash}$$

</div>

This isn't a real formula with units — it's shorthand for the target every emerging memory technology is chasing, and so far each one gets close on some terms while compromising on others. MRAM leans toward speed and non-volatility but lags on density; ReRAM and PCM lean toward density and non-volatility but haven't matched SRAM or DRAM on raw speed and endurance.

{{< callout type="info" >}}
"Non-volatile" and "fast" pulling in the same direction matters most for one particular use: if working memory could survive a power loss, a computer could resume instantly instead of rebooting, and idle power could drop close to zero — a long-standing goal called "instant-on, zero-standby-power" computing.
{{< /callout >}}

## Key takeaways

- Emerging memory technologies (MRAM, ReRAM, PCM) all target the same gap: something as fast as [SRAM](../sram), as dense as [DRAM](../dram), and as non-volatile as [NAND flash](../nand-flash).
- MRAM stores bits magnetically, ReRAM stores bits as a resistive filament's state, and PCM stores bits as a material's crystalline versus amorphous phase.
- Each has shipped in real products in niche roles, but none has yet displaced SRAM, DRAM, or flash at scale — the field remains genuinely "emerging."
- These ideas connect to the broader theme of [Moore's Law and scaling](../../chip-design/moores-law-and-scaling): as shrinking transistors gets harder, new physical mechanisms for storing information become more attractive.
