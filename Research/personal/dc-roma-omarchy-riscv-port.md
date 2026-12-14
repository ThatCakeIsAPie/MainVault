---
title: Project Idea — DC-ROMA RISC-V Board + Omarchy Port
created: 2026-12-14
updated: 2026-12-14
type: concept
tags: [hardware, software, open-source]
sources: [raw/documents/deepcomputing-dc-roma-riscv-mainboard-iii-2026-12-14.md]
confidence: medium
---

# Project Idea — DC-ROMA RISC-V Board + Omarchy Port

**Lyle's idea (2026-12-14):** "Next project idea: getting this and working on the omarchy port." This is Lyle's own project note, not an outside claim. ^[raw/documents/deepcomputing-dc-roma-riscv-mainboard-iii-2026-12-14.md]

**Lyle's pick (2026-12-14):** the **Basic / 16GB RAM / No SSD board at $699**. He already owns a **Framework Laptop 13**, so the plan is to put the board in his own laptop rather than buy a laptop bundle.

## The board

DeepComputing **DC-ROMA RISC-V Mainboard III**, a RISC-V mainboard for the **Framework Laptop 13**. ^[raw/documents/deepcomputing-dc-roma-riscv-mainboard-iii-2026-12-14.md]

- **Linked variant:** Basic / 16GB RAM / No SSD, **$699**. Basic comes with the board, a Framework & Cooler Master case (desktop-style, not a laptop), a debug expansion card, and a Wi-Fi module and antenna.
- **Other bundles:** Standard from $899 (same case, plus 1TB SSD, HDMI and USB-C cards). Pro from $1,499 (includes a Framework Laptop 13 2nd Gen).
- **Chip:** SpacemiT K3, 8-core RVA23 CPU up to 2.5GHz, plus an 8-core AI CPU, up to 60 TOPS.
- **Memory / storage:** 16GB or 32GB LPDDR5; M.2 2280 SSD slot and microSD.
- **OS shipped:** Ubuntu Desktop 26.04, which the seller calls "for RISC-V developer usage and is not production-ready."
- **Availability:** listed as **pre-order**; ship date not stated. Shipping and customs extra.

## Omarchy on RISC-V: where it stands

- A **community port exists**: [AFOliveira/omarchy-riscv](https://github.com/AFOliveira/omarchy-riscv) by Afonso Oliveira. On 2026-09-11 DHH replied "Already there!" when asked about Omarchy on RISC-V.
- It runs on a **SpacemiT K3** board (the same chip as the DC-ROMA), on a cloud-allocated K3 Com260, not the Framework mainboard.
- It uses community **Arch Linux RISC-V** (not an official Arch architecture), Omarchy v3.8.4 plus port changes, a patched U-Boot, and Hyprland.
- **Not ready to install easily:** it is "not a flashable image" and "not a fresh-board unattended installer." Setup scripts assume the tested board.
- **Unfinished (per the repo):** GPU clock scaling on Arch's kernel, a mainline display driver, audio/camera, install on another board, and the normal upstream Omarchy upgrade path.

## Open questions

- Will the community port run on the DC-ROMA mainboard, and drive the Framework screen, keyboard and battery?
- Is there a newer official Omarchy RISC-V effort since September?
- Why does this project catch his eye, and how does it fit his current season?

## Related

- [[lyle-cole]] — Lyle's technical profile and side projects.
- [[faleth/process/unified-memory-inference-budget-dgx-spark-strix-halo-2026]] — another hardware side interest of Lyle's (DGX Spark).
