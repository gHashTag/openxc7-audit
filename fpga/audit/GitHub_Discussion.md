# GitHub Discussion Draft: OpenXC7 Community Pilot — Router Performance, Diff-IO, LUTRAM Gaps

**Repository:** openxc7/openxc7 (or openxc7/prjxray-db)
**Category:** Ideas / Feature Requests
**Author:** Trinity FPGA team (local pilot, fpga-tools/t27)
**Status:** Ready for community discussion
**Language:** English

---

## Summary

This is a **community pilot discussion** to open up OpenXC7 improvements based on a local FPGA audit of the Trinity FPGA codebase. The pilot has already produced:

- **End-to-end working OpenXC7 bitstreams** on Artix-7 XC7A200T (fb484/fgg676) using yosys + nextpnr-xilinx + fasm2frames + xc7frames2bit
- **Verified designs**: temporal_heartbeat (φ² pattern), blink_j26, find_led, static_d5, test_top — all synthesized, placed, routed, and loaded on hardware
- **GFTernary float neuron** (gft_bitnet_neuron.t27: 2,047 LUT, 371 CARRY4, BSCANE2 x1) — first GFTernary design to reach silicon on all three QMTech Wukong V1 dice
- **Prjxray-db extensions**: artix7/xc7a200tfbg484-2 package_pins.csv and part.json restored; virtex7/FIXES.md with 5 tile segment fixes
- **Architecture research**: routing deep dive (PIP, VCC IMUX, clock distribution), clock pin investigation, HDL connection guide

**Key gaps identified vs openXC7 1.0.0 (25 сентября release line, `himbaechel` engine):**

1. **Router performance regression** — single-threaded Router1 is 5–10x slower than multi-threaded flows; large designs (e.g., M4 DDR3 16 MiB subsystem) time out.
2. **LUTRAM initialization mismatch** between OpenXC7 Yosys and f4pga flow.
4. **IOSERDES diff-out** not supported on Virtex-7 HCLK columns.
5. **Tilegrid mismatch** — possible mismatch between bitstream frames and prjxray tilegrid for xc7a200tfbg484-2 (issue numbers removed, unverified).

**Prjxray-db issues tracked:** issue numbers removed (unverified); require verification on openXC7 1.0.0.

---

## Pilot Proposal

**Goal:** Drive the top 3 community-prioritized gaps into merged OpenXC7 PRs within 4–8 weeks.

**Proposed PRs (prioritized):**

| PR | Title | Gap | Priority | Est. Effort |
|----|-------|-----|----------|-------------|
| P0 | "Enable multi-threaded routing in nextpnr-xilinx" | Router1 single-threaded regression | Critical | 2–3 weeks |
| P1 | "Clarify Y137/Y138 package_pins.csv entries for Artix-7 fbg484" | Diff IO pin constraints (verified: no gap) | High | 1 week |
| P2 | "Standardize LUTRAM initialization in Yosys FASM generation" | LUTRAM mismatch | Medium | 1–2 weeks |
| P3 | "Fix tilegrid.json mismatch for xc7a200tfbg484-2" | prjxray-db tilegrid | High | 1 week |
| P4 | "Add IOSERDES diff-out mode for Virtex-7 HCLK columns" | IOSERDES | Medium | 2 weeks |

**Test plan:** Each PR includes a local bitstream build + hardware verification on QMTech Wukong V1 (Artix-7 XC7A200T, IDCODE `0x03636093`).

---

## Call for Discussion

We are asking the OpenXC7 community:

1. **Which gaps are most urgent** for your designs? Please vote on the proposed PRs above or add your own.
2. **Can you reproduce** the router regression on large designs (share your design size and timing)?
3. **Do you have diff-pair I/O failures** on Artix-7 fbg484 packages? Which pins?
4. **Are you hitting LUTRAM initialization mismatches** when switching between f4pga and OpenXC7 flows?
5. **Who wants to review** PRs P0–P4? (Maintainers: @openxc7/maintainers)

Please comment with your experience, use cases, and availability for review.

---

## Target Maintainers

- **OpenXC7 core team** — router, nextpnr-xilinx, Yosys synth_xilinx
- **prjxray-db maintainers** — tile segment fixes, package pin mappings, tilegrid
- **Trinity FPGA contributors** — local pilot data, hardware verification reports

---

**Deliverable file:** `GitHub_Discussion.md` — part of the OpenXC7 community package in `fpga/audit/`
