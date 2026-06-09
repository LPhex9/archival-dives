---
title: "Discovery Ledger"
date_created: 2026-05-05
topic: vintage-electronics-schematics
status: complete
---

# Discovery Ledger

Searches conducted via `archive.org/advancedsearch.php` Lucene API. Six query variations run across four subject domains.

## Query Log

| # | Query | Domain | Rows |
|---|-------|--------|------|
| Q1 | `subject:"cryptography" AND (title:"technical manual" OR title:"KL-7" OR title:"SIGABA")` | Crypto | 20 |
| Q2 | `(title:"radar" OR subject:"radar") AND (title:"technical manual" OR title:"SCR-270")` | Radar | 20 |
| Q3 | `(title:"IBM 7090" OR title:"UNIVAC" OR title:"CDC" OR subject:"mainframe") AND (title:"schematic" OR title:"maintenance")` | Mainframes | 20 |
| Q4 | `collection:bitsavers AND (title:"engineering drawings" OR title:"schematics" OR title:"logic diagrams")` | Bitsavers | 20 |
| Q5 | `(title:"Bell Labs" OR creator:"Bell Telephone" OR creator:"Western Electric") AND (title:"schematic" OR title:"engineering")` | Bell Labs | 15 |
| Q6 | `(title:"Apollo" OR title:"AGC" OR title:"guidance computer") AND (title:"schematic" OR title:"program listing" OR creator:"MIT")` | AGC/NASA | 15 |
| Q7 | `(title:"M-209" OR title:"cipher" OR title:"Hagelin" OR subject:"cipher machines")` | Cipher machines | 15 |
| Q8 | `collection:bitsavers AND (title:"IBM 7090" OR title:"IBM 7094" OR title:"IBM 704" OR title:"CDC 6600")` | Bitsavers IBM/CDC | 20 |

---

## Full Candidate Table

| # | Identifier | Title | Creator | Date | Mediatype | Downloads | Domain |
|---|-----------|-------|---------|------|-----------|-----------|--------|
| 1 | tm_11_1510 | TM 11-1510: Service Manual For Radio Sets SCR-270 -B, -C, -D, -E, -BA, -CA, SCR-271 | US War Department | 1944-08-25 | texts | 201 | Radar |
| 2 | 41709299074861 | War Department TM: Converter M-209, M-209-A, M-209-B (CIPHER), 17 March 1944 | William F. Friedman | 1944-03-17 | texts | 280 | Crypto |
| 3 | 41787249082625 | Plain Text Radiation Study Of Tsec/Kl-7 (AFSAM 7); S-60,081 | William F. Friedman | — | texts | 174 | Crypto |
| 4 | 41748889078809 | Basic Cryptography; Dept Of Army Technical Manual TM32-220 | William F. Friedman | — | texts | 1,999 | Crypto |
| 5 | 41772809081189 | Policy On Sigaba/Ecm | William F. Friedman | — | texts | 169 | Crypto |
| 6 | 41785509082462 | W.F. Friedman Letter re: Cryptographic Security Of Codatype Cypher Machine | William F. Friedman | — | texts | 1,563 | Crypto |
| 7 | 41748189078749 | Military Cryptanalytics, Part I, Monoalphabetic Substitution Systems | William F. Friedman | — | texts | 6,128 | Crypto |
| 8 | bitsavers_decpdp10KLeeringDrawingsMar84_80623610 | DEC PDP-10 KL10 MP01712 DN20F Engineering Drawings | DEC | 1984-03-01 | texts | 8,465 | Mainframe |
| 9 | bitsavers_ti990schemschV3Jun80_40996023 | TI 990 Schematics Vol 3 | TI | 1980-06-01 | texts | 8,058 | Mainframe |
| 10 | bitsavers_ti990schemschV4Jun80_31828512 | TI 990 Schematics Vol 4 | TI | 1980-06-01 | texts | 7,574 | Mainframe |
| 11 | bitsavers_decvax730MingDrawingsApr82_37149197 | DEC VAX 730 MP01270 11730 Engineering Drawings | DEC | 1982-04-01 | texts | 6,936 | Mainframe |
| 12 | bitsavers_ti990schem0schVol280_37265058 | TI 990 Schematics Vol 2 | TI | — | texts | 6,775 | Mainframe |
| 13 | bitsavers_decgraphiclEngineeringDrawingsFeb73_31304262 | DEC GT40 Graphic Terminal Engineering Drawings | DEC | 1973-02-01 | texts | 6,368 | Mainframe |
| 14 | bitsavers_ti990schem0schVol180_19015095 | TI 990 Schematics Vol 1 | TI | — | texts | 4,707 | Mainframe |
| 15 | bitsavers_decpdp8pdpMaintenanceManualFeb66 | PDP-8 Maintenance Manual Feb66 | DEC | 1966-02-01 | texts | 3,945 | Mainframe |
| 16 | bitsavers_decpdp12maPDP12MaintenanceManualVolumeIIISystemDra_33689173 | PDP-12 Maintenance Manual Volume III System Drawings Jun72 | DEC | 1972-06-01 | texts | 1,939 | Mainframe |
| 17 | bitsavers_decpdp8pdprawingsDec72_18660632 | PDP-8E Engineering Drawings Dec72 | DEC | 1972-12-01 | texts | 893 | Mainframe |
| 18 | bitsavers_ibm7090226_48129665 | IBM 7090 Manual (22-6528-4) | IBM | — | texts | 3,071 | Mainframe |
| 19 | bitsavers_ibm7094ce2ructionMaintenanceVol1_7962179 | IBM 7094 II CE Instruction Maintenance Vol1 | IBM | — | texts | 795 | Mainframe |
| 20 | bitsavers_ibm7042236UCEJun58_5725249 | IBM 704 CPU CE Manual Jun58 | IBM | 1958-06-01 | texts | 614 | Mainframe |
| 21 | bitsavers_univacunivceManualJan58_20360914 | UNIVAC 1 Maintenance Manual Jan58 | UNIVAC | 1958-01-01 | texts | 665 | Mainframe |
| 22 | bitsavers_cdc | Bitsavers CDC Collection (Control Data Corporation) | Various | — | collection | 581,034 | Mainframe |
| 23 | Colossus237J2k60 | COLOSSUS 237 AGC Program Listing | MIT Instrumentation Lab | 1968-08-24 | texts | 12,638 | AGC |
| 24 | luminary11600nasa | LUMINARY 116 AGC Program Listing | MIT Instrumentation Lab | 1969-08-11 | texts | 12,517 | AGC |
| 25 | apertureCardBox459NARASW_images | Apollo Guidance & Navigation Engineering Drawings (Box 459) | MIT Instrumentation Lab | 1969-01-01 | images | 4,333 | AGC |
| 26 | agc_handbook_jp2 | AGC Handbook | MIT Instrumentation Lab | 1966-12-01 | texts | 4,985 | AGC |
| 27 | BT-501158_iss01 | Schematic for Automatic Routine Test of Final Selectors — ART Frame | Western Electric Co. | 1922 | texts | 228 | Bell Labs |
| 28 | bellsystem_HistoryOfEngineeringAndScienceVol1 | History of Engineering and Science in the Bell System Vol I | M.D. Fagen / Bell Labs | 1975 | texts | 4,042 | Bell Labs |
| 29 | Q00015 | The Transistor and Related Experiments | Bardeen & Brattain / Bell Labs | 1948 | texts | 1,431 | Bell Labs |
| 30 | bellsystem_CD-3C290-01 | Common Systems, 48-Ch PCM Bank Type D4, Application Schematic | Bell Telephone Labs | — | texts | 278 | Bell Labs |
| 31 | 31-p-3-2-tps-43-53-2-vol-ii-schematic-diagrams-fo-36-fo-60-4 | TPS-43/53 Vol II Schematic Diagrams FO 36–FO 60 | Unknown | — | texts | 26 | Radar |
| 32 | DTIC_ADA333470 | AN/FPS-118 OTH Radar: Chapter 5, OTH Handbook | DTIC | 1996 | texts | 138 | Radar |
