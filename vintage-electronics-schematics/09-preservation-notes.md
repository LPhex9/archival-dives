---
title: "Preservation Notes — Download Commands & Format Recommendations"
date_created: 2026-05-05
topic: vintage-electronics-schematics
status: complete
---

# Preservation Notes

## Format Priority (highest fidelity first)

1. **JP2 ZIP** — lossless JPEG 2000, archive.org's preservation master format. Always prefer over PDF derivatives.
2. **Original PDF** — if JP2 not available, the original uploaded PDF (not the derived "text PDF")
3. **DjVu** — compact, lossless for scanned documents; good for long-term storage
4. **Text PDF** — OCR layer + low-res images; access format only, not preservation

For images specifically: `JP2 > PNG > JPEG`
For audio (not applicable here): `FLAC > MP3`

---

## Download Commands (ia CLI)

Install: `pip install internetarchive`

### SCR-270 Service Manual (Pearl Harbor radar)
```bash
ia download tm_11_1510 --glob="*.jp2.zip" --destdir="./scr270-radar"
# Fallback if JP2 unavailable:
ia download tm_11_1510 --glob="*.pdf" --destdir="./scr270-radar"
```
Estimated size: ~100 MB (JP2 ZIP)
Rights: Public Domain ✓ — free to download, share, print

### M-209 Cipher Converter TM (1944)
```bash
ia download 41709299074861 --glob="*.jp2.zip" --destdir="./m209-cipher"
```
Estimated size: ~35 MB
Rights: CC0 Public Domain ✓

### KL-7 TEMPEST Study
```bash
ia download 41787249082625 --glob="*.pdf" --destdir="./kl7-tempest"
```
Rights: Public Domain (declassified) ✓
Note: TEMPEST subject matter — not export-controlled for personal archival use

### DEC PDP-10 KL10 Engineering Drawings
```bash
ia download bitsavers_decpdp10KLeeringDrawingsMar84_80623610 --glob="*.pdf" --destdir="./pdp10-drawings"
```
Estimated size: ~997 MB total
Rights: Bitsavers — archival use; formal copyright status ambiguous for DEC/Compaq/HP-era docs

### TI 990 Schematics (all 4 volumes)
```bash
ia download bitsavers_ti990schem0schVol180_19015095 --glob="*.pdf" --destdir="./ti990-schematics"
ia download bitsavers_ti990schem0schVol280_37265058 --glob="*.pdf" --destdir="./ti990-schematics"
ia download bitsavers_ti990schemschV3Jun80_40996023 --glob="*.pdf" --destdir="./ti990-schematics"
ia download bitsavers_ti990schemschV4Jun80_31828512 --glob="*.pdf" --destdir="./ti990-schematics"
```
Estimated size: ~400 MB combined
Rights: Bitsavers archival use

### Apollo AGC Engineering Drawings (Box 459)
```bash
ia download apertureCardBox459NARASW_images --glob="*.jp2" --destdir="./agc-drawings"
```
Estimated size: Large (aperture card image set — likely 2–5 GB)
Rights: Public Domain (US Government) ✓

### Colossus 237 AGC Program Listing
```bash
ia download Colossus237J2k60 --glob="*.pdf" --destdir="./agc-colossus"
```
Estimated size: ~50–100 MB
Rights: Public Domain (US Government / MIT) ✓

### Western Electric 1922 Schematic (BT-501158)
```bash
ia download BT-501158_iss01 --glob="*.jp2.zip" --destdir="./western-electric-1922"
```
Estimated size: ~217 MB (600 ppi — high res)
Rights: Public Domain (pre-1928) ✓

### Bardeen & Brattain Transistor Paper (1948)
```bash
ia download Q00015 --glob="*.pdf" --destdir="./transistor-paper-1948"
```
Rights: Public Domain ✓

### UNIVAC 1 Maintenance Manual (1958)
```bash
ia download bitsavers_univacunivceManualJan58_20360914 --glob="*.pdf" --destdir="./univac1-maintenance"
```
Rights: Bitsavers archival use

### IBM 7094 CE Instruction Maintenance Vol. 1
```bash
ia download bitsavers_ibm7094ce2ructionMaintenanceVol1_7962179 --glob="*.pdf" --destdir="./ibm7094-ce"
```
Rights: Bitsavers archival use

### AN/TPS-43 Radar Schematics Vol II
```bash
ia download 31-p-3-2-tps-43-53-2-vol-ii-schematic-diagrams-fo-36-fo-60-4 --glob="*.pdf" --destdir="./tps43-schematics"
```
Rights: Review before redistribution — military radar TM, possibly ITAR-adjacent

---

## Checksums

Checksums (MD5/SHA1) are available for all archive.org items via their `_files.xml` manifest:
```
https://archive.org/download/<identifier>/<identifier>_files.xml
```
Example:
```bash
curl "https://archive.org/download/tm_11_1510/tm_11_1510_files.xml" | grep -E "md5|sha1"
```
The `ia` CLI verifies checksums automatically during download when using `--checksum` flag:
```bash
ia download tm_11_1510 --glob="*.jp2.zip" --checksum
```

---

## Estimated Total Download Size

| Item | Est. Size |
|------|-----------|
| SCR-270 (JP2) | ~100 MB |
| M-209 TM | ~35 MB |
| KL-7 TEMPEST | ~20 MB |
| PDP-10 Engineering Drawings | ~997 MB |
| TI 990 Schematics x4 | ~400 MB |
| AGC Box 459 drawings | ~3,000 MB |
| Colossus 237 listing | ~80 MB |
| WE 1922 Schematic | ~217 MB |
| Transistor paper | ~10 MB |
| UNIVAC 1 manual | ~150 MB |
| IBM 7094 CE manual | ~200 MB |
| AN/TPS-43 schematics | ~50 MB |
| **TOTAL** | **~5.3 GB** |

---

## Rights Summary

| Item | Status | Safe to Download | Safe to Redistribute |
|------|--------|-----------------|---------------------|
| SCR-270 TM | Public Domain Mark 1.0 | ✓ | ✓ |
| M-209 TM | CC0 Public Domain | ✓ | ✓ |
| KL-7 TEMPEST | Declassified PD | ✓ | ✓ (personal/research) |
| AGC Drawings (Box 459) | US Gov PD | ✓ | ✓ |
| Colossus 237 | US Gov / MIT PD | ✓ | ✓ |
| WE 1922 Schematic | Pre-1928 PD | ✓ | ✓ |
| Bardeen/Brattain 1948 | PD (age/corporate) | ✓ | ✓ |
| bitsavers items (DEC, TI, IBM, UNIVAC) | Ambiguous — archival | ✓ | Use with caution |
| AN/TPS-43 Schematics | Unknown — military TM | ✓ personal | Review before sharing |
