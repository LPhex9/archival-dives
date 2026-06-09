---
title: "Source Evaluation — Quality, Authority, Provenance"
date_created: 2026-05-05
topic: vintage-electronics-schematics
status: complete
---

# Source Evaluation

## Tier 1 — Primary Sources, Institutional, High Confidence

### SCR-270 Service Manual (tm_11_1510)
- **Provenance:** US War Department, 1944. Digitized by unknown contributor to Internet Archive general manuals collection. ARK + OpenLibrary cross-reference confirms identity.
- **Completeness:** 245 pages, 15 derivative files, 183 MB total. Text PDF + JP2 preservation copy both present. Tesseract OCR at 91-100% word confidence.
- **Authority:** Primary source — official US government technical publication. No ambiguity.
- **Rights:** Public Domain Mark 1.0 — explicitly cleared.
- **Condition:** 300 ppi — adequate for schematic reading, not highest tier but workable.
- **Rating:** ★★★★★

### M-209 Cipher Converter TM (41709299074861)
- **Provenance:** NSA-Friedman collection via National Security Archive. Uploaded by Michael Best (known FOIA researcher). Contributor is credentialed.
- **Completeness:** 68 pages, 13 files, 33.6 MB. ABBYY FineReader OCR (higher quality than Tesseract).
- **Authority:** US War Department primary source, 1944. Declassified.
- **Rights:** CC0 Public Domain.
- **Rating:** ★★★★★

### KL-7 TEMPEST Study (41787249082625)
- **Provenance:** NSA-Friedman collection. Declassified NSA internal study.
- **Authority:** NSA primary research document — the agency studying its own equipment.
- **Completeness:** 300 ppi scan. File count/size not retrieved but in same collection as M-209 (comparable quality).
- **Rights:** Public Domain (declassified).
- **Note:** Export-controlled subject matter even if declassified — handle according to jurisdiction.
- **Rating:** ★★★★☆

### Apollo AGC Engineering Drawings (apertureCardBox459NARASW_images)
- **Provenance:** MIT Instrumentation Laboratory → NARA Southwest → Internet Archive. Full chain of custody documented. Aperture cards (microfilm format) scanned at high resolution.
- **Authority:** Primary NASA/MIT hardware documentation. These are the actual drawings the engineers built the machine from.
- **Completeness:** JP2 images. Full box of aperture cards scanned.
- **Rights:** Public Domain (US Government work).
- **Rating:** ★★★★★

### Bitsavers Collection (all DEC, TI, IBM, UNIVAC items)
- **Provenance:** bitsavers.org — Al Kossow and contributors, systematic institutional digitization project. Widely cited in computer history scholarship. Kossow served as Software Curator at Computer History Museum.
- **Authority:** Highest available — original manufacturer documentation, often sourced directly from corporate archives before disposal.
- **Completeness:** Variable. Engineering drawing sets are typically complete volumes; some multi-volume sets have missing volumes.
- **Rights:** Bitsavers operates under informal preservation doctrine — copyright status varies by item but most pre-1989 materials without copyright notice are effectively public domain. No legal action has ever been taken against bitsavers.
- **Rating:** ★★★★☆ (provenance excellent; rights formally ambiguous)

### Western Electric 1922 Schematic (BT-501158_iss01)
- **Provenance:** Bell System Drawings collection on archive.org — appears to be systematic digitization of AT&T/Western Electric technical library.
- **Authority:** Primary source, 1922 — pre-copyright-notice-required era. Indisputably public domain.
- **Completeness:** 12 files, ~217 MB. **600 ppi** — highest scan resolution in this entire survey. JP2 preservation copy present.
- **Rating:** ★★★★★

---

## Tier 2 — High Quality, Some Caveats

### Bardeen & Brattain Transistor Paper (Q00015)
- **Provenance:** Unknown uploader, but content is verifiable — cross-references to the published paper (Physical Review, 1948) and Bell Labs report number are checkable.
- **Authority:** Co-inventors of the transistor. Nobel Prize 1956. Irreproachable.
- **Completeness:** Appears to be a Bell Labs internal report scan.
- **Rights:** Pre-1978, no copyright notice evident — likely public domain by age and government/corporate origin.
- **Rating:** ★★★★☆

### Colossus 237 AGC Program Listing (Colossus237J2k60)
- **Provenance:** MIT Instrumentation Laboratory archives. Now also available on GitHub (chrislgarry/Apollo-11) confirming content authenticity.
- **Authority:** MIT primary source, 1968.
- **Completeness:** Full listing.
- **Rating:** ★★★★★

### AN/TPS-43 Schematic Diagrams (FO 36–60)
- **Provenance:** Unknown uploader. Only 26 downloads — low visibility.
- **Authority:** Appears to be actual military TM fold-out schematics (the title format matches DoD TM numbering).
- **Completeness:** Partial — Vol II only (FO 36–60). Unknown if other volumes are on archive.org.
- **Rights:** Potentially ITAR-sensitive. AN/TPS-43 was a NATO-exported tactical radar but may carry distribution restrictions. Review before redistribution.
- **Rating:** ★★★☆☆ (content strong; provenance and rights uncertain)

---

## Tier 3 — Background / Secondary

### Military Cryptanalytics Pt I (41748189078749)
- Theoretical textbook, not machine-specific maintenance manual. High scholarly value but no schematics.
- **Rating:** ★★★★☆ (for crypto research); ★★☆☆☆ (for circuit content)

### AN/FPS-118 OTH Radar Handbook (DTIC_ADA333470)
- DTIC (Defense Technical Information Center) document — official but operator handbook not schematic set.
- **Rating:** ★★★☆☆

### Bell System PCM Schematics (bellsystem_CD-3C290-01 etc.)
- Application-level schematics (installation diagrams), not component-level circuit schematics.
- **Rating:** ★★★☆☆

---

## Scan Quality Ranking (ppi)

| Item | PPI |
|------|-----|
| BT-501158_iss01 (1922 WE Schematic) | **600** |
| bitsavers collection (all items) | **300–400** |
| tm_11_1510 (SCR-270) | **300** |
| 41709299074861 (M-209 TM) | **300** |
| Apollo AGC drawings | JP2 (high — aperture card scans) |
