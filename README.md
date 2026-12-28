# OHQS HOA / Condo ARC Three-Bid Compliance & Board Submittal Packet Studio

**Live Static Utility:** [instabids.github.io/ohqs-hoa-arc-3-bid-packet-studio](https://instabids.github.io/ohqs-hoa-arc-3-bid-packet-studio/)

Zero-dependency, zero-cookie, zero-fetch client-side **HOA / Condo Architectural Review Committee (ARC) Three-Bid Compliance & Board Submittal Packet Studio** built on the bundled **Open Home Quote Standard (OHQS `v1.16.0`)** — covering all **91 published residential trade scope packs** (`89` live 5-module trade packs) and **77 published flagship municipal permit overlays across 45 U.S. states + Washington, D.C. (`63` cities)**.

## What It Does

- **Board-Ready ARC Packet Builder:** Capture association/community reference, lot or common-area label, target review meeting date, exterior finish/color palette reference, and staging/work-hour notes offline in memory.
- **Scope-Locked Three-Bid RFP Generator (`Bidder A`, `Bidder B`, `Bidder C`):** Toggle bundled OHQS `v1.16.0` physical scope items, site measurements, and exclusions — plus add custom architectural requirements — to emit three identical written RFP invitation blocks so every bidder quotes the exact same scope.
- **ARC Finish, Drawing & Photo-Proof Submittal Checklist:** Track baseline elevation photos, manufacturer cut-sheets, color swatches, property/setback sketches, neighbor/staging notices, and municipal permit checks before submitting to the board.
- **Local Municipal `.gov` Permit-Rule Callout:** View building department details, ordinance/packet citations, verbatim public-record quotes, SHA-256 capture digests, official source links, and verbatim informational disclaimers across all 77 published overlays.
- **Offline Exports:** Print / Save PDF (`@media print`), Download Board ARC + 3-Bid RFP Markdown (`.md`), and Download Structured JSON (`.json`).

## Strict Product & Privacy Boundaries

- **Zero invented prices or fee estimates:** This utility builds physical scope sheets, architectural submittal checklists, and blank written RFP templates only. Contractors provide their own pricing directly in writing.
- **Zero telemetry, zero cookies, zero browser storage, zero runtime fetches:** Runs 100% locally in your browser using bundled OHQS `v1.16.0` data (`site/arc-data.js`) with DOM-safe `createElement` / `textContent` rendering (zero `innerHTML`).
- **Pre-pick anonymity & informational-only permit notes:** Uses anonymous `Bidder A / Bidder B / Bidder C` slots and displays verbatim non-legal-advice disclaimers on every municipal overlay.

## Canonical Resources on `instabids.ai`

- [HOA Three-Bid RFP & Scope Comparison Kit](https://instabids.ai/us/tools/hoa-three-bid-rfp-and-scope-comparison-kit)
- [Property Managers & HOA Hub](https://instabids.ai/us/property-managers)
- [Contractor Bid-Sheet Builder](https://instabids.ai/us/scope-checklists/contractor-bid-sheet-builder)
- [U.S. Building Permits Reference Hub](https://instabids.ai/us/building-permits)
- [OHQS Coverage Matrix](https://instabids.ai/us/scope-checklists/coverage)

## Local Refresh & Validation

```bash
python3 scripts/sync_arc_data.py
python3 tests/validate_arc_studio.py
```

## License

- Software, HTML, CSS, JavaScript, and tooling: [MIT License](LICENSE) — © InstaBids Labs, Inc.
- Bundled OHQS `v1.16.0` trade scope packs & municipal permit overlays: **CC BY 4.0** — see [DATA-LICENSE.md](DATA-LICENSE.md).
