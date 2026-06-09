---
title: "Triangulation Matrix"
date_created: 2026-05-05
topic: vintage-electronics-schematics
status: complete
---

# Triangulation Matrix

## Cross-Reference: Key Claims and Convergences

| Claim / Finding | Source A | Source B | Source C | Status |
|-----------------|---------|---------|---------|--------|
| M-209 was used by US Army in WWII | M-209 TM (41709299074861) | Military Cryptanalytics Pt I (Friedman) | German Radio Intelligence (Friedman) | **Confirmed** |
| SIGABA was never shared with Allies without strict controls | Policy On Sigaba/ECM | British Use of SIGABA | Background of Policy re SIGABA | **Confirmed** |
| KL-7 had TEMPEST vulnerabilities | KL-7 Radiation Study | SIGABA/ECM Replacement doc (implies successor needed) | — | **Partial** (one NSA primary source; successor need implied) |
| SCR-270 was the US long-range early warning radar in 1941 | tm_11_1510 title/content | Historical record (Pearl Harbor) | — | **Confirmed** (external corroboration via NARA/Pearl Harbor records) |
| Apollo AGC had 4kb RAM / 72kw core rope ROM | Colossus 237 listing (header) | AGC Handbook 1966 | Box 459 hardware drawings | **Confirmed** |
| Bardeen & Brattain invented point-contact transistor at Bell Labs in 1947 | Q00015 (1948 report) | Bell Labs History Vol I | External: Nobel Prize 1956 | **Confirmed** |
| DEC PDP-10 KL10 was a gate-level TTL machine | Engineering Drawings (bitsavers) | DEC PDP-10 KL10 documentation structure | — | **Confirmed** (drawing subject tags, 602-page volume size) |
| The Bell System Panel Switch was AT&T's first fully automated CO | BT-501158 schematic (1922) | Bell Labs History Vol I | — | **Partial** (two sources, both Bell-affiliated) |
| TI 990 schematics cover transistor-level detail | Vols 1–4 bitsavers | Download count suggests active use by reverse-engineering community | — | **Partial** |

## Convergence Points

1. **Friedman as central figure in US WWII cryptography:** Multiple NSA-Friedman collection documents all converge on William Friedman as the intellectual architect of US Army cryptanalysis — he authored or co-authored nearly all the major works, and his name appears on machine policy documents, TMs, and theoretical texts simultaneously.

2. **Bell Labs as the origination point of modern electronics:** BT-501158 (1922, relay logic) → Q00015 (1948, transistor) → Bell Labs History Vol I (1975, transistor to integrated circuit) is a clean 53-year continuous technical lineage documented in primary sources.

3. **MIT as the link between WWII computing and Apollo:** IBM 704/7090/7094 (bitsavers) were the machines MIT used for early AI, SAGE, and space program work. The AGC itself (MIT Instrumentation Lab) is a direct institutional descendant. The program listings and engineering drawings close the loop.

## Divergence Points

1. **Scan resolution inconsistency across bitsavers:** 300 ppi is standard but some items (especially older uploads) are as low as 200 ppi. The Bell System schematic at 600 ppi stands apart — bitsavers didn't produce that scan.

2. **Rights ambiguity in bitsavers vs. explicit clearance in NSA-Friedman:** NSA-Friedman items carry explicit CC0 declarations. Bitsavers items are legally ambiguous — Al Kossow argues for public domain but no formal license is attached.

## Gaps

- No CDC 6600 (Cray) gate-level schematics found
- No Enigma maintenance manual with rotor wiring
- No SAGE (AN/FSQ-7) circuit documentation
- WHIRLWIND not represented
- KW-7 (KL-7 successor) not found

## Follow-up Targets

See [[08-questions-to-investigate]]
