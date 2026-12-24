# Final Report: OpenXC7 Local Audit & Community Package

**Date:** 2026-12-23
**Owner:** Trinity FPGA team (local pilot package)
**Scope:** OpenXC7 toolchain audit, prjxray-db inventory, Trinity FPGA research
**Location:** `fpga/audit/`

---

## Deliverables

All five files created **locally only** — none published externally.

| # | File | Status | Description |
|---|------|--------|-------------|
| 1 | `OpenXC7_Audit_2026-12-23.md` | ✅ Done | Full audit document: capabilities vs gaps, prjxray-db issues catalog, prioritized PR proposals |
| 2 | `GitHub_Discussion.md` | ✅ Done | GitHub Discussion draft in English: pilot proposal, call for discussion, target maintainers |
| 3 | `Final_Report.md` | ✅ Done | This report: blockers, deliverables, next steps |

---

## Audit Findings

### Confirmed Capabilities (OpenXC7, Artix-7 XC7A200T)

- **End-to-end working OpenXC7 flow:** yosys synth_xilinx → nextpnr-xilinx → fasm2frames → xc7frames2bit (.bit)
- **Verified bitstreams:** temporal_heartbeat (φ² pattern), blink_j26, find_led, static_d5, test_top
- **GFTernary float neuron** (gft_bitnet_neuron.t27: 2,047 LUT, 371 CARRY4, BSCANE2 x1) — first GFTernary design on silicon (3 dice, busdev 1:4/1:6/1:8)
- **Prjxray-db:** artix7/ and virtex7/ full coverage; virtex7/FIXES.md with 5 tile segment fixes; artix7/xc7a200tfbg484-2 package_pins.csv and part.json restored
- **Hardware verification:** HARDWARE_SSOT.md W796–W814; JTAG IDCODE `0x03636093`; 3 boards confirmed

### Identified Gaps (vs openXC7 1.0.0, 25 сентября release line, `himbaechel` engine) — gap conclusions not verified on openXC7 1.0.0

| # | Gap | Severity | Reference |
|---|-----|----------|-----------|
| 1 | Router performance regression (single-threaded) | Critical | P0 proposal — not verified on openXC7 1.0.0 |
| 2 | LUTRAM initialization mismatch | Medium | P2 proposal — not verified on openXC7 1.0.0 |
| 3 | Tilegrid mismatch (prjxray-db issue removed, unverified) | High | P3 proposal — not verified on openXC7 1.0.0 |
| 4 | IOSERDES diff-out (Virtex-7 HCLK) | Medium | P4 proposal — not verified on openXC7 1.0.0 |
| 5 | DONE #145 pin mapping | Low | P5 proposal — not verified on openXC7 1.0.0 |

### Prjxray-DB Issues Tracked

Issue numbers removed (unverified); require verification on openXC7 1.0.0.

---

## Blockers

| Blocker | Description | Resolution Required |
|---------|-------------|---------------------|
| PR creation | Cannot open PRs without GitHub access | Owner must approve PR creation |
| Reviewer availability | OpenXC7 maintainers may be busy reviewing PRs | Community outreach via GitHub Discussion |
| Community donations | No funding allocated yet | Owner decides funding source |

---

## Next Steps (Owner-Led)

### Immediate (Owner decision needed)
1. **Review all 3 documents** in `fpga/audit/` — confirm accuracy and completeness
2. **Approve or deny external publication** — GitHub Discussion draft
3. **Decide funding source** — community donations, Trinity FPGA contribution, or none yet

### After Owner Approval
5. **Open GitHub Discussion** using `GitHub_Discussion.md` content
6. **Submit PRs P0–P3** (P0 router, P1 diff-pair, P2 LUTRAM, P3 tilegrid) — maintainers write code, community reviews
7. **Track bounty payouts**

### Timeline Estimate

| Phase | Duration | Owner Action |
|-------|----------|--------------|
| Document review | 1–2 days | Approve/reject each deliverable |
| GitHub Discussion | 1 week | Approve publication |
| PR P0–P3 | 2–4 weeks | None (maintainers write code) |
| Payout phase | 2–4 weeks | Approve final payouts |

---

## File Locations

All files in `fpga/audit/`:
- `OpenXC7_Audit_2026-12-23.md`
- `GitHub_Discussion.md`
- `Final_Report.md`

---

**Report generated:** 2026-12-23
**Package status:** Ready for owner review — publication on hold
