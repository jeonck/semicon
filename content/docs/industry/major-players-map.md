---
title: Major Players Map
weight: 2
---

No single company builds a modern chip alone — not even the giants. A phone processor passes through design software from one company, silicon wafers from another, lithography tools from another still, and manufacturing at yet another company before it's finished. This page maps out the semiconductor landscape by *role*, so the names you hear in the news (TSMC, Nvidia, ASML, Synopsys...) slot into a coherent picture instead of floating around as disconnected trivia.

## Organizing the landscape by role

Rather than ranking companies, it's more useful to sort them by what part of the chip's journey they occupy — from software that helps design a chip, through manufacturing, to a finished product.

**Foundries** manufacture chips designed by other companies (see [Foundry vs Fabless vs IDM](../foundry-fabless-idm)). As of the mid-2020s, the major players include TSMC (Taiwan), Samsung Foundry (South Korea), GlobalFoundries (United States/multinational), and Intel Foundry (United States), which offers foundry services to outside customers in addition to manufacturing Intel's own designs.

**Fabless designers** create chip designs and outsource manufacturing. This group includes Nvidia (GPUs and AI accelerators), Qualcomm (mobile processors and modems), AMD (CPUs and GPUs), Apple (custom processors for its own devices), and Broadcom (networking and communications chips), among many others.

**Memory makers** specialize in [DRAM](../../memory/dram) and [NAND flash](../../memory/nand-flash) — chips that store data rather than compute with it. Samsung, SK hynix, and Micron are the dominant producers of both memory types, typically operating as IDMs that design and manufacture their own memory chips.

**Equipment makers** build the extraordinarily precise machines that foundries and memory makers use inside their fabs. ASML (Netherlands) is the sole supplier of [EUV lithography](../../advanced/euv-lithography) machines, making it one of the most singularly important companies in the entire industry. Applied Materials, Lam Research (both United States), and Tokyo Electron (Japan) supply much of the [etching, deposition, and ion implantation](../../manufacturing/etching-and-deposition) equipment used throughout the fab.

**EDA (Electronic Design Automation) companies** make the software that fabless and IDM companies use to actually design chips — everything from [RTL description](../../chip-design/design-flow-rtl-to-gdsii) through simulation, [synthesis, and place-and-route](../../chip-design/eda-tools). Synopsys and Cadence are the two dominant EDA vendors; without their tools, designing a modern multi-billion-transistor chip by hand would be essentially impossible.

<div class="analogy-box"><span class="analogy-title">🧩 Think of it like…</span> building a skyscraper. The architects (fabless designers) draw the blueprints using specialized software (EDA tools). The blueprints get sent to a construction company (the foundry) that actually pours concrete and raises steel. But that construction company can't do its job without cranes, cement mixers, and precision surveying equipment built by entirely separate machinery manufacturers (equipment makers). No single company in this chain builds a skyscraper alone — and no single company builds a modern chip alone either.</div>

## The ecosystem, mapped

```mermaid
flowchart TB
    EDA["EDA software<br/>Synopsys, Cadence"] --> Fabless["Fabless designers<br/>Nvidia, Qualcomm, AMD,<br/>Apple, Broadcom"]
    Fabless -->|design files| Foundry["Foundries<br/>TSMC, Samsung Foundry,<br/>GlobalFoundries, Intel Foundry"]
    Equip["Equipment makers<br/>ASML, Applied Materials,<br/>Lam Research, Tokyo Electron"] -->|tools & machines| Foundry
    Foundry -->|finished chips| Product["End products"]
    Memory["Memory makers<br/>Samsung, SK hynix, Micron"] -->|DRAM & NAND| Product
```

{{< callout type="info" >}}
This map describes roles, not a ranking or a complete list — there are many more companies at every layer, including smaller foundries, regional equipment suppliers, and specialty design houses. Company positions and market conditions also shift over time; treat specific names here as illustrative of each category as of the mid-2020s, not a permanent scoreboard.
{{< /callout >}}

## Why this structure exists

Each of these roles requires such a different kind of expertise and capital investment that specialization made economic sense. Designing a chip is primarily an exercise in engineering talent and software tooling. Building an EUV lithography machine — a device that focuses light at a 13.5-nanometer wavelength with sub-atomic precision — is an entirely different discipline involving optics, plasma physics, and precision mechanics developed over decades by essentially one company. Running a fab profitably requires enormous, sustained capital investment and manufacturing process discipline. It's rare for any single organization to excel at all of these simultaneously, so the industry has sorted itself into specialists who trade with each other.

This also explains why the industry is described as having "chokepoints": because a handful of companies (like ASML for EUV tools, or TSMC for leading-edge manufacturing) sit in irreplaceable positions within an otherwise globally distributed chain. The [global supply chain](../global-supply-chain) page explores this idea further.

## Key takeaways

- The chip industry is organized by role: EDA software, fabless design, foundry manufacturing, memory production, and equipment supply.
- Foundries (TSMC, Samsung Foundry, GlobalFoundries, Intel Foundry) manufacture chips; fabless companies (Nvidia, Qualcomm, AMD, Apple, Broadcom) design them.
- Memory makers (Samsung, SK hynix, Micron) specialize in DRAM and NAND flash rather than logic chips.
- Equipment makers (ASML, Applied Materials, Lam Research, Tokyo Electron) build the machines fabs depend on — ASML alone supplies EUV lithography tools.
- EDA companies (Synopsys, Cadence) provide the design software without which modern chip design would not be practical.
- See [Foundry vs Fabless vs IDM](../foundry-fabless-idm) for the business-model distinctions behind this map, and [EDA Tools](../../chip-design/eda-tools) for what design software actually does.
