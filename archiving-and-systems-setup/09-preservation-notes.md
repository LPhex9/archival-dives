---
title: "Preservation Notes — Archiving & Systems Setup"
date_created: 2026-04-30
topic: archiving and archival systems setup
status: complete
---

# Preservation Notes

Download commands, format recommendations, file integrity, estimated sizes, and rights notes for all 15 key sources.

---

## Internet Archive CLI Tool

Install the `ia` command-line tool before running commands below:

```bash
pip install internetarchive
ia configure   # enter your IA credentials
```

---

## Download Commands by Item

### 1. Managing Archives and Archival Institutions
```bash
# Restricted — borrow-only. No bulk download available.
# Access via: https://archive.org/details/managingarchives0000unse
# Requires IA account and 1-hour borrow
ia download managingarchives0000unse --glob="*.pdf"
```
**Rights:** Copyrighted — for personal research only. Do not redistribute.
**Estimated size:** ~15 MB PDF

---

### 2. Encyclopedia of Archival Science (Duranti, 2015)
```bash
# Freely downloadable
ia download encyclopedia-of-archival-science-rowman-littlefield-publishers-2015 --glob="*.pdf"
# For highest quality (JP2 images):
ia download encyclopedia-of-archival-science-rowman-littlefield-publishers-2015 --glob="*_jp2.zip"
```
**Rights:** Community upload — assess before redistribution. PDF is 7.8 MB.
**Estimated size:** PDF 7.8 MB; JP2 ZIP 417 MB
**Preservation format:** PDF (sufficient — born-digital quality)

---

### 3. The Web Archiving Life Cycle Model
```bash
# Freely downloadable
ia download WALCM --glob="*.pdf"
ia download WALCM --glob="*.epub"
```
**Rights:** Open access — no restrictions stated.
**Estimated size:** PDF 2.4 MB; EPUB 6.5 MB
**Preservation format:** PDF (original); EPUB for reading

---

### 4. Research in the Archival Multiverse
```bash
# Open access (OAPEN)
ia download oapen-20.500.12657-31429 --glob="*.pdf"
ia download oapen-20.500.12657-31429 --glob="*.epub"
```
**Rights:** Open Access (OAPEN) — freely redistributable.
**Estimated size:** ~5–10 MB
**Preservation format:** PDF or EPUB (born-digital)

---

### 5. Personal Archiving: Preserving Our Digital Heritage
```bash
ia download personal-archiving-preserving-our-digital-heritage --glob="*.pdf"
```
**Rights:** Unknown — community upload. For personal research only.
**Estimated size:** ~10–20 MB PDF
**Preservation format:** PDF

---

### 6. AV Archiving Essentials
```bash
# Freely downloadable, CC BY-SA 4.0
ia download av-archiving-essentials --glob="*.pdf"
```
**Rights:** **CC BY-SA 4.0** — free to use, adapt, and redistribute with attribution and same license.
**Estimated size:** 107.6 MB PDF (large — contains images)
**Preservation format:** PDF (original)
**Note:** This is the ONLY source in this set explicitly licensed for adaptation and redistribution.

---

### 7. A Modern Archives Reader
```bash
# Restricted — borrow-only
ia download modernarchivesre0000unse --glob="*.pdf"
```
**Rights:** Copyrighted — personal research only.
**Estimated size:** ~20 MB

---

### 8. Currents of Archival Thinking
```bash
# Restricted — borrow-only
ia download currentsofarchiv0000unse_d0m0 --glob="*.pdf"
ia download currentsofarchiv0000unse_d0m0 --glob="*.epub"
```
**Rights:** Copyrighted — personal research only.
**Estimated size:** ~15 MB

---

### 9. A Manual of Archival Techniques
```bash
# Open (americana collection)
ia download manualofarchival00unse_0 --glob="*.pdf"
ia download manualofarchival00unse_0 --glob="*_jp2.zip"
```
**Rights:** Likely public domain or open — americana collection.
**Estimated size:** ~10 MB PDF; ~80 MB JP2

---

### 10. Archival and Special Collections Facilities (SAA)
```bash
# Restricted — borrow-only
ia download archivalspecialc0000unse_d5p3 --glob="*.pdf"
```
**Rights:** SAA copyright — personal research only.
**Estimated size:** ~20 MB

---

### 11. Building a National Strategy for Digital Preservation (CLIR)
```bash
# US Government — open
ia download ERIC_ED471957 --glob="*.pdf"
```
**Rights:** US Government document — public domain.
**Estimated size:** ~2–5 MB

---

### 12. Preservation of Library & Archival Materials (NEDCC)
```bash
# Restricted — borrow-only
ia download preservationofli00ogde --glob="*.pdf"
```
**Rights:** NEDCC copyright — personal research only.
**Note:** Updated version freely available at nedcc.org/free-resources/preservation-leaflets — prefer that.
**Estimated size:** ~15 MB

---

### 13. Moving Theory Into Practice: Digital Imaging
```bash
# Restricted — borrow-only
ia download movingtheoryinto0000unse_q5h2 --glob="*.pdf"
```
**Rights:** Research Libraries Group copyright — personal research only.
**Estimated size:** ~20 MB

---

### 14. Framework for Exchange and Preservation of Electronic Records (NARA)
```bash
# US Government — open
ia download ERIC_ED353978 --glob="*.pdf"
```
**Rights:** US Government document — public domain.
**Estimated size:** ~2 MB

---

### 15. Archival Principles: Writings of Waldo Gifford Leland
```bash
# Open (americana, public domain)
ia download archivalprincipl00lela --glob="*.pdf"
ia download archivalprincipl00lela --glob="*_jp2.zip"
```
**Rights:** Public domain (pre-1928).
**Estimated size:** ~5 MB PDF

---

## Batch Download — All Freely Available Items

```bash
# Items with no access restrictions — safe to download in batch
ITEMS=(
  "encyclopedia-of-archival-science-rowman-littlefield-publishers-2015"
  "WALCM"
  "oapen-20.500.12657-31429"
  "personal-archiving-preserving-our-digital-heritage"
  "av-archiving-essentials"
  "manualofarchival00unse_0"
  "ERIC_ED471957"
  "ERIC_ED353978"
  "archivalprincipl00lela"
)

for ITEM in "${ITEMS[@]}"; do
  ia download "$ITEM" --glob="*.pdf" --destdir="./archival-texts/"
  echo "Downloaded: $ITEM"
done
```

---

## Recommended Preservation Formats (Master → Access)

| Content Type | Preservation Master | Access Copy |
|-------------|--------------------|-----------  |
| Raster images (photos, scans) | TIFF (uncompressed) | JPEG 85% quality |
| Color photographs | TIFF + ICC color profile | JPEG |
| Documents (text) | PDF/A (ISO 19005) | PDF |
| Video | Uncompressed MOV/AVI or ProRes | MP4 H.264 |
| Audio | WAV (BWF) or FLAC | MP3 320kbps |
| Web pages | WARC (ISO 28500) | HTML static mirror |
| 3D / CAD | Original native + OBJ/STL export | PDF 3D |
| Databases | SQL dump + CSV | CSV |
| Email | MBOX + PDF/A per message | MBOX |

**Hierarchy:** TIFF > PNG > JPEG for images. FLAC > WAV > MP3 for audio. Original PDF > derivative for documents.

---

## Estimated Total Download Size

| Category | Items | Approx. Size |
|----------|-------|-------------|
| PDFs only (all 15 items) | 15 | ~300 MB |
| PDFs + JP2 ZIPs (high-res) | 9 (open items) | ~2.5 GB |
| Full item archives (all files) | 9 (open items) | ~3–4 GB |

---

## Fixity / Integrity Notes

- Archive.org provides MD5 and SHA-1 checksums for all files in each item's `_files.xml`
- Retrieve checksums: `https://archive.org/download/<identifier>/<identifier>_files.xml`
- Example for WALCM: `https://archive.org/download/WALCM/WALCM_files.xml`
- After downloading, verify with:

```bash
# Linux/macOS
md5sum -c checksums.md5
sha1sum -c checksums.sha1

# Windows PowerShell
Get-FileHash .\filename.pdf -Algorithm MD5
Get-FileHash .\filename.pdf -Algorithm SHA1
```

---

## Rights Summary

| Item | Rights Status | Can Download | Can Redistribute |
|------|-------------|-------------|-----------------|
| Duranti Encyclopedia | Community (unclear) | Yes | Assess carefully |
| WALCM | Open | Yes | Yes |
| OAPEN Multiverse | Open Access | Yes | Yes |
| AV Archiving Essentials | **CC BY-SA 4.0** | **Yes** | **Yes (with attribution)** |
| Manual of Archival Techniques | Likely public domain | Yes | Likely yes |
| CLIR Digital Preservation | US Gov / Public Domain | Yes | Yes |
| NARA Electronic Records | US Gov / Public Domain | Yes | Yes |
| Waldo Leland | Public Domain | Yes | Yes |
| Bradsher (Managing Archives) | Copyrighted | Borrow only | No |
| Modern Archives Reader | Copyrighted | Borrow only | No |
| Currents of Archival Thinking | Copyrighted | Borrow only | No |
| SAA Facilities | SAA Copyright | Borrow only | No |
| NEDCC Preservation Manual | NEDCC Copyright | Borrow only | No |
| Kenney & Rieger | RLG Copyright | Borrow only | No |
| Personal Archiving (Hawkins) | Unknown | Open upload | Assess |

---

## Preferred Reading Order for Download

If downloading for sequential study, prioritize in this order:

```bash
# 1. Reference foundation (free, download first)
ia download encyclopedia-of-archival-science-rowman-littlefield-publishers-2015 --glob="*.pdf"

# 2. Practical web archiving guide (free)
ia download WALCM --glob="*.pdf"

# 3. Personal archiving guide (free)
ia download personal-archiving-preserving-our-digital-heritage --glob="*.pdf"

# 4. AV essentials (free, CC licensed)
ia download av-archiving-essentials --glob="*.pdf"

# 5. Policy framework (free, US Gov)
ia download ERIC_ED471957 --glob="*.pdf"

# 6. Historical foundations (free, public domain)
ia download archivalprincipl00lela --glob="*.pdf"
```
