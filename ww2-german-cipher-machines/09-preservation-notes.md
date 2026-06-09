---
title: "Preservation Notes — WW2 German Cipher Machines"
date_created: 2026-04-14
phase: 6
---

# Preservation Notes

## Download Commands

Use the `ia` command-line tool (Internet Archive's official CLI) to download items. Install via `pip install internetarchive`.

### Tier 1 — Public Domain / Freely Downloadable (Priority: Immediate)

These items are in the public domain and can be freely downloaded and archived:

```bash
# Turing's Treatise on the Enigma (Public Domain, CC)
ia download hw-25-3 --format="Text PDF" --format="EPUB" --format="DjVuTXT"

# Mathematical Theory of ENIGMA Machine (Open Government Licence)
ia download TuringMathTheoryEnigma --format="Text PDF" --format="EPUB"

# NSA: German Cipher Machines of WWII (Public Domain)
ia download german_cipher-nsa --format="Text PDF"

# NSA: Cryptological Mathematics of Enigma (Public Domain)
ia download crypto_math_enigma-nsa --format="Text PDF" --format="EPUB"

# NSA: Solving the Enigma — History of the Cryptanalytic Bombe (Public Domain)
ia download solving_enigma-nsa --format="Text PDF" --format="EPUB"

# Friedman Papers — Enigma Key List (CC0)
ia download 41784329082337 --format="Text PDF"

# Friedman Papers — Enigma R-27 Photograph (CC0)
ia download 41784479082353 --format="Image Container PDF"

# U.S. Army Signals Intelligence in WWII (Public Domain)
ia download CMHPub70-43 --format="Text PDF" --format="DjVu"

# ULTRA and the Army Air Forces (Public Domain)
ia download ULTRAAndTheArmyAirForces --format="Text PDF" --format="DjVu" --format="EPUB"

# ULTRA: Its Operational Use (Public Domain)
ia download ULTRA-ItsOperationalUse --format="Text PDF" --format="DjVu" --format="EPUB"

# Cryptographer's Way — Bradford Hardie (marked copyrighted but freely accessible)
ia download cryptographers-way-bradford-hardie --format="Text PDF" --format="EPUB"

# Ultra Goes to War — Ronald Lewin (access status unclear)
ia download ultra-goes-to-war-the-first-acccount-of-world-war-iis-great-secret --format="Text PDF" --format="EPUB"
```

### Tier 1B — Public Domain Audiovisual

```bash
# BBC Secret War Documentary (7 episodes)
ia download the-secret-war-documentary --format="MPEG4"

# Enigma Machine Demonstration Film
ia download 70962EnigmaMachine2398 --format="MPEG4"

# Time Life Enigma Documentary (Public Domain Mark)
ia download secrets-of-ww-2-cracking-the-enigma-code-full-1998-vhs-tape-documentary --format="MPEG4"
```

### Tier 2 — Access-Restricted (Lending Library)

These items are available for borrowing but not unrestricted download. They require an archive.org account and use the controlled digital lending system:

```bash
# These commands will only work with authentication and active loan:
# ia download hutsixstorybreak00welc --format="Text PDF"
# ia download enigmahowgermanm0000koza --format="Text PDF"
# ia download colossussecretso0000unse --format="Text PDF"
# ia download colossusbletchle0000gann --format="Text PDF"
# ia download enigmabattleforc0000seba --format="Text PDF"
# ia download delusionsofintel0000ratc --format="Text PDF"
# ia download secretinbuilding00debr --format="Text PDF"
# ia download secretdayscodebr0000brig --format="Text PDF"
# ia download germanenigmaciph0000unse --format="Text PDF"
# ia download codebook00simo --format="Text PDF"
```

**Note:** Access-restricted items use ACS (Adobe Content Server) or LCP (Libby Content Protection) encryption. The DjVuTXT and OCR Search Text files are typically NOT restricted and can provide the full text content.

```bash
# Download unrestricted OCR text from lending library items:
ia download hutsixstorybreak00welc --format="DjVuTXT"
ia download enigmahowgermanm0000koza --format="DjVuTXT"
ia download colossussecretso0000unse --format="DjVuTXT"
ia download colossusbletchle0000gann --format="DjVuTXT"
ia download enigmabattleforc0000seba --format="DjVuTXT"
ia download delusionsofintel0000ratc --format="DjVuTXT"
ia download secretinbuilding00debr --format="DjVuTXT"
ia download germanenigmaciph0000unse --format="DjVuTXT"
ia download codebook00simo --format="DjVuTXT"
```

### Bulk Download — All Metadata

```bash
# Download all metadata files for every item in this research
for id in hw-25-3 TuringMathTheoryEnigma german_cipher-nsa crypto_math_enigma-nsa \
  solving_enigma-nsa 41784329082337 41784479082353 CMHPub70-43 ULTRAAndTheArmyAirForces \
  ULTRA-ItsOperationalUse cryptographers-way-bradford-hardie hutsixstorybreak00welc \
  enigmahowgermanm0000koza colossussecretso0000unse colossusbletchle0000gann \
  enigmabattleforc0000seba delusionsofintel0000ratc secretinbuilding00debr \
  secretdayscodebr0000brig germanenigmaciph0000unse codebook00simo \
  ultra-goes-to-war-the-first-acccount-of-world-war-iis-great-secret; do
  ia download "$id" --format="Metadata" --format="Dublin Core" --format="MARC" --format="MARC XML"
done
```

---

## Format Recommendations

### For Long-Term Preservation

| Format | Recommendation | Notes |
|--------|---------------|-------|
| **PDF** | Primary preservation format | Widely supported; includes OCR text layers |
| **JP2 (JPEG 2000)** | Archival image format | Lossless compression; best for page images |
| **DjVu** | Alternative document format | Smaller than PDF; good for scanned documents |
| **EPUB** | Reflowable text | Good for reading; not ideal for preserving page layout |
| **DjVuTXT** | Plain text extraction | Essential for full-text search; always download |
| **MARC/Dublin Core** | Metadata standards | Ensure catalog records are preserved |

### Recommended Download Priority

1. **Text PDF** — Always download this first (readable, searchable, preserves layout)
2. **DjVuTXT** — Plain text for search indexing and computational analysis
3. **JP2 ZIP** — If long-term preservation of original page images is needed (WARNING: these are very large, 100-750 MB per item)
4. **Metadata files** — MARC, Dublin Core, scandata XML
5. **EPUB** — If reflowable reading is desired

---

## Rights Summary

| Identifier | Rights Status | License | Can Freely Download? |
|-----------|--------------|---------|---------------------|
| `hw-25-3` | Public Domain | CC Public Domain Mark 1.0 | Yes |
| `TuringMathTheoryEnigma` | Government Open License | Open Government Licence v3.0 | Yes |
| `german_cipher-nsa` | US Government Work | CC Public Domain Mark 1.0 | Yes |
| `crypto_math_enigma-nsa` | US Government Work | CC Public Domain Mark 1.0 | Yes |
| `solving_enigma-nsa` | US Government Work | CC Public Domain Mark 1.0 | Yes |
| `41784329082337` | Public Domain | CC0 1.0 | Yes |
| `41784479082353` | Public Domain | CC0 1.0 | Yes |
| `CMHPub70-43` | US Government Work | CC Public Domain Mark 1.0 | Yes |
| `ULTRAAndTheArmyAirForces` | US Government Work | CC Public Domain Mark 1.0 | Yes |
| `ULTRA-ItsOperationalUse` | US Government Work | CC Public Domain Mark 1.0 | Yes |
| `cryptographers-way-bradford-hardie` | Copyrighted | None stated | Freely accessible (orphan?) |
| `ultra-goes-to-war...` | Unclear | None stated | Freely accessible |
| `hutsixstorybreak00welc` | In Copyright | Access-restricted | Lending only |
| `enigmahowgermanm0000koza` | In Copyright | Access-restricted | Lending only |
| `colossussecretso0000unse` | In Copyright | Access-restricted | Lending only |
| `colossusbletchle0000gann` | In Copyright | Access-restricted | Lending only |
| `enigmabattleforc0000seba` | In Copyright | Access-restricted | Lending only |
| `delusionsofintel0000ratc` | In Copyright | Access-restricted | Lending only |
| `secretinbuilding00debr` | In Copyright | Access-restricted | Lending only |
| `secretdayscodebr0000brig` | In Copyright | Access-restricted | Lending only |
| `germanenigmaciph0000unse` | In Copyright | Access-restricted | Lending only |
| `codebook00simo` | In Copyright | Access-restricted | Lending only |
| `the-secret-war-documentary` | Unclear | None stated | Freely accessible |
| `70962EnigmaMachine2398` | Stock footage | None stated | Freely accessible |
| `secrets-of-ww-2...` | Unclear | CC Public Domain Mark 1.0 | Yes |

---

## File Size Estimates for Full Collection Download

| Category | Estimated Size |
|----------|---------------|
| All public-domain PDFs (Tier 1 text) | ~80 MB |
| All public-domain audiovisual (Tier 1B) | ~5 GB |
| All DjVuTXT files (all items) | ~12 MB |
| All metadata files (all items) | ~2 MB |
| JP2 ZIP archives (all items, if desired) | ~3.5 GB |
| **Total minimal preservation set (PDFs + text + metadata)** | **~95 MB** |
| **Total comprehensive set (including AV and JP2)** | **~8.5 GB** |

---

## Checksums

Selected MD5 checksums from archive.org metadata (verified from source):

| File | MD5 |
|------|-----|
| `colossussecretso0000unse.pdf` | 13117da71a4f2467ac1cde971ffaf170 |
| `colossussecretso0000unse.epub` | e5c7c9ed4a33ab8c8c4d38b5024c4df7 |
| `colossussecretso0000unse_djvu.txt` | 175aaf5ec0ed3a64014db7f053b9dd0e |
| `codebook00simo.pdf` | 0bcbcaa106cc4b4eb0cd46bfa13d1368 |
| `codebook00simo.epub` | f2bebcd76c210408c68932f16bf6c5b2 |
| `codebook00simo_djvu.txt` | 93d3df21ac5e62ca99d9e7d3ef138047 |

**Note:** Full MD5 checksums for all files are available in each item's `_files.xml` metadata file. Download these as part of the metadata preservation set.

---

## Wayback Machine Snapshots

For items with external references, check Wayback Machine availability:

```bash
# Check if key reference URLs have been archived
curl -s "https://archive.org/wayback/available?url=www.thememoryhole2.org/blog/turing"
curl -s "https://archive.org/wayback/available?url=www.cryptomuseum.com/crypto/enigma"
curl -s "https://archive.org/wayback/available?url=www.bletchleypark.org.uk"
```
