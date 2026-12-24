# OpenXC7 Audit (Public Release)

This repository holds the public audit documentation for the OpenXC7 open-source FPGA toolchain, prepared by the Trinity FPGA team as a local pilot package.

## Contents

| File | Description |
|------|-------------|
| `fpga/audit/OpenXC7_Audit_2026-12-23.md` | Full audit document: local capabilities vs OpenXC7 gaps, prjxray-db inventory, prioritized PR proposals |
| `fpga/audit/Final_Report.md` | Deliverables, blockers, next steps, timeline estimate |
| `fpga/audit/GitHub_Discussion.md` | GitHub Discussion draft (English): pilot proposal, call for discussion, target maintainers |

## Audit Scope

- OpenXC7 toolchain: `yosys synth_xilinx → nextpnr-xilinx → fasm2frames → xc7frames2bit (.bit)` on Artix-7 XC7A200T (fb484/fgg676)
- Prjxray-DB: `artix7/` and `virtex7/` device coverage, package pins, tilegrid
- Trinity FPGA pilot projects: M3 HDMI, M4 DDR3, routing deep dive
- Verified bitstreams: `temporal_heartbeat`, `blink_j26`, `find_led`, `static_d5`, `test_top`
- GFTernary float neuron (`gft_bitnet_neuron.t27`) — 2,047 LUT, 371 CARRY4

## Identified Gaps (vs openXC7 1.0.0)

All gap conclusions are local observations against the `yosys + nextpnr-xilinx + prjxray` flow — **not verified** against an `openXC7 1.0.0` `himbaechel`-engine build:

| # | Gap | Severity | Reference |
|---|-----|----------|-----------|
| 1 | Router performance regression (single-threaded) | Critical | P0 proposal |
| 2 | LUTRAM initialization mismatch | Medium | P2 proposal |
| 3 | Tilegrid mismatch (prjxray-db) | High | P3 proposal |
| 4 | IOSERDES diff-out (Virtex-7 HCLK) | Medium | P4 proposal |
| 5 | DONE #145 pin mapping | Low | P5 proposal |

## Proposed PRs (prioritized)

| PR | Title | Gap | Priority | Est. Effort |
|----|-------|-----|----------|-------------|
| P0 | "Enable multi-threaded routing in nextpnr-xilinx" | Router1 single-threaded regression | Critical | 2–3 weeks |
| P1 | "Clarify Y137/Y138 package_pins.csv entries for Artix-7 fbg484" | Diff IO pin constraints (verified: no gap) | High | 1 week |
| P2 | "Standardize LUTRAM initialization in Yosys FASM generation" | LUTRAM mismatch | Medium | 1–2 weeks |
| P3 | "Fix tilegrid.json mismatch for xc7a200tfbg484-2" | prjxray-db tilegrid | High | 1 week |
| P4 | "Add IOSERDES diff-out mode for Virtex-7 HCLK columns" | IOSERDES | Medium | 2 weeks |

Each PR includes a local bitstream build + hardware verification on QMTech Wukong V1 (Artix-7 XC7A200T, IDCODE `0x03636093`).

## What's NOT in this release

The following documents were prepared locally but **excluded from this public branch**:

- `fpga/audit/Bounty_Board.md` — bounty board template (P0–P5 tasks, budgets, acceptance criteria)
- `fpga/audit/Smart_Contract.md` — smart contract sketch for verification-based payouts

## Next Steps

1. Review all audit documents for accuracy and completeness.
2. Open the GitHub Discussion using the content in `fpga/audit/GitHub_Discussion.md`.
3. Submit PRs P0–P3 to the OpenXC7 repositories.
4. Track community engagement via GitHub Discussion.

## Branch

`audit/openxc7-audit-public`

---

*Prepared 2026-12-23 by the Trinity FPGA team. All gap conclusions remain local observations pending verification on openXC7 1.0.0.*
