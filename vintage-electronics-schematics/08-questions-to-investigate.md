---
title: "Open Questions & Follow-up Research Agenda"
date_created: 2026-05-05
topic: vintage-electronics-schematics
status: complete
---

# Open Questions & Follow-up Research Agenda

## High Priority — Likely Findable on Archive.org

1. **CDC 6600 logic/engineering drawings** — bitsavers_cdc has 581k downloads as a collection. Browse the sub-items specifically for "6600" and "schematic" or "logic diagram." Cray's machine deserves its own deep dive. The 1969 CDC 7600 and CDC STAR-100 may also have documentation.

2. **More Bell System Drawings** — the `bellsystem` collection is large and not fully searched. Specifically: No. 1 Crossbar switching schematics, 4ESS digital switch documentation (the first large-scale digital CO), and any T-carrier repeater/multiplexer circuit diagrams.

3. **WHIRLWIND (MIT Lincoln Lab, 1951)** — search `title:"Whirlwind" AND (title:"schematic" OR title:"maintenance")` on archive.org. Lincoln Lab was systematic about documentation. The Computer History Museum may have scanned some.

4. **IBM System/360 CE Logic Manuals** — the 360 is the machine that defined modern computing architecture. bitsavers_ibm likely has the Field Engineering Logic Manuals (FELMs) — large-format fold-out logic diagrams. Search `collection:bitsavers AND title:"360" AND title:"logic manual"`.

5. **PDP-11 Engineering Drawings** — the PDP-11 influenced UNIX, C, and every modern OS. bitsavers has PDP-11 documentation but not a complete engineering drawing set. The 11/70 and 11/45 are most interesting architecturally.

6. **AN/FPS-6 Height Finder Radar** — appeared in the DTIC search (AD0266133 — CW-396A radome effects study). The FPS-6 was the primary SAGE system height finder. Full maintenance manual likely exists in DTIC or bitsavers.

7. **Enigma documentation** — specifically the Luftwaffe Schlüsselanleitung (key-setting procedures) vs. a full maintenance manual with rotor wiring diagrams. The latter may be in GCHQ archives (partially released), German Bundesarchiv, or NSA FOIA.

## Medium Priority — May Require Non-Archive.org Sources

8. **SIGABA (ECM Mark II) internal schematics** — still classified. NSA FOIA is the only path. Worth filing a request if the crypto deep-dive continues — the 75-year rule means declassification requests for 1943 material are timely.

9. **KW-7 / KY-8 / KY-38 COMSEC equipment** — the follow-ons to KL-7. Some NSA documents mention these. Search DTIC and NSA reading room specifically.

10. **Bell Labs TRADIC computer** — the VCF East presentation (vcfe7_tradic) appeared in the search but is a talk, not documentation. TRADIC (1955) was the first fully transistorized airborne computer. Wright-Patterson AFB archives may have the original technical report.

11. **SAGE AN/FSQ-7 circuit documentation** — IBM built this machine. bitsavers_ibm likely has some CE documentation but the full circuit diagrams may still be restricted. DTIC search for "AN/FSQ-7" is the starting point.

## Lower Priority — Lateral / Related

12. **HP oscilloscope schematics (1960s–70s)** — Keysight/HP released service manuals for 400-series, 183-series scopes. bitsavers has some; the HP Memory Project at hpmemory.org has more. The 180A/183A schematics are particularly beautiful.

13. **Tektronix scope schematics** — bitsavers_tektronix4viceSchematicsFeb80 (Tek 4054) appeared. The Tek 465, 475, and 547 service manuals are legendary in the electronics community for their schematic quality and circuit explanation depth.

14. **Soviet cipher machines** — Fialka (M-125) documentation has partially surfaced in Polish and Czech archives. A dedicated search may turn up scanned documentation.

15. **Early microprocessor documentation** — Intel 8008, 8080 design documents; MOS 6502 design files (the 6502 design was reverse-engineered by Lathe Bigler — his docs may be on archive.org).

## Research Method Notes

- For bitsavers sub-collection browsing, the most efficient approach is browsing `bitsavers.org` directly (better organized than the IA interface) then pulling specific items from archive.org
- DTIC items require checking the "access level" field in metadata — some are public, some require CAC/FOUO
- For NSA FOIA: use the NSA FOIA Online system at https://foiarequest.nsa.gov — crypto machine docs from before 1975 have a reasonable declassification probability now
