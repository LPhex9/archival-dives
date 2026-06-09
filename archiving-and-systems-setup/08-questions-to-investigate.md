---
title: "Open Questions & Research Agenda — Archiving & Systems Setup"
date_created: 2026-04-30
topic: archiving and archival systems setup
status: complete
---

# Open Questions & Research Agenda

Gaps identified during research, unanswered questions, and next investigation targets.

---

## Tier 1 — High Priority (Directly Relevant to Setting Up a System)

### Q1: What is the current best practice for social media archiving at personal/small-org scale?
- **Gap:** Every source is pre-dominant social media era or focused on institutional web archiving. No source addresses archiving TikTok, Instagram Reels, WhatsApp conversations, or Substack posts.
- **Why it matters:** For most people born after 1990, social media IS their personal archive.
- **Where to investigate:**
  - DocNow project (social media archiving collective): https://www.docnow.io
  - Twarc documentation for Twitter/X archiving
  - Webrecorder for Instagram/TikTok capture
  - Library of Congress Social Media Guidance: loc.gov/programs/web-archiving

### Q2: How do you archive cloud-native documents (Google Docs, Notion, Airtable)?
- **Gap:** No source addresses documents that have no meaningful offline format — they are relational, API-dependent, and rendered on-the-fly.
- **Why it matters:** An entire generation's work product lives in these formats.
- **Potential approaches to investigate:**
  - Google Takeout export formats and their limitations
  - Notion export to Markdown — fidelity assessment
  - API-based archiving vs. static snapshot
  - Format migration to PDF/A from DOCX/GSLIDES

### Q3: What is the current FADGI (Federal Agencies Digital Guidelines Initiative) standard for digitization?
- **Gap:** Kenney & Rieger (2000) was the last detailed digitization standard in this set. FADGI published tiered guidelines in 2016 and revised in 2023.
- **Where to investigate:** digitizationguidelines.gov — specifically the "Technical Guidelines for Digitizing Cultural Heritage Materials"

### Q4: How does the OAIS model (ISO 14721) get implemented in practice for a small organization?
- **Gap:** Duranti's encyclopedia describes OAIS conceptually. No source in this set shows how a small archive (one person, limited budget) actually implements SIP→AIP→DIP workflows.
- **Where to investigate:**
  - Archivematica documentation (open-source OAIS implementation)
  - DPC Handbook chapter on OAIS
  - Community case studies on archivematica.org

### Q5: What are the current recommended file format registries?
- **Gap:** Format recommendations in sources range from 1999 to 2024, with varying standards.
- **Where to investigate:**
  - PRONOM (UK National Archives format registry): nationalarchives.gov.uk/PRONOM
  - LoC Recommended Formats Statement (updated annually): loc.gov/preservation/resources/rfs
  - JHOVE (format validation tool): jhove.openpreservation.org

---

## Tier 2 — Medium Priority (Extend the Core Research)

### Q6: What does the German-language archival science tradition (Papritz, Enders) contribute that is absent in English sources?
- **Gap:** Pass 1 of the discovery search returned substantial German-language literature (Papritz's 4-volume *Archivwissenschaft*, Enders' *Archivverwaltungslehre*) that is largely untranslated. The German tradition has a distinct theoretical lineage.
- **Why it matters:** European archival practice (especially for government/state archives) follows different principles than North American practice.

### Q7: How has the "More Product, Less Process" (MPLP) approach changed description practice?
- **Gap:** Greene & Meissner (2005) is not in this set but is arguably the most influential archival processing paper of the last 30 years. It argues for reducing description granularity to process more backlogs.
- **Where to investigate:** *American Archivist* 68(2), Fall/Winter 2005 — available at JSTOR and some OA mirrors.

### Q8: What are the specific legal/rights frameworks for digital preservation copying?
- **Gap:** CLIR (2002) mentions legal deposit and copyright exemptions but does not detail the DMCA Section 108 exceptions that enable libraries and archives to make preservation copies.
- **Where to investigate:**
  - Section 108 Study Group report
  - Copyright and Cultural Institutions (Hirtle, Hudson, Kenyon) — free PDF available
  - CDL (Controlled Digital Lending) debate post-2020

### Q9: What are Indigenous data sovereignty protocols and how do they interact with archival practice?
- **Gap:** *Archival Multiverse* touches on postcolonial critique but does not detail CARE Principles (Collective Authority Responsibility Ethics) or OCAP (Ownership Control Access Possession) frameworks.
- **Where to investigate:**
  - Global Indigenous Data Alliance: gida-global.org
  - FNIGC (First Nations Information Governance Centre): fnigc.ca
  - Local Contexts project: localcontexts.org

### Q10: How do current archival management systems (ArchivesSpace, Archivematica, DSpace) compare for small organizations?
- **Gap:** No source in this set evaluates specific software. The tools landscape has consolidated around a few open-source platforms.
- **Where to investigate:**
  - archivesspace.org/community
  - Code4Lib journal for case studies
  - DLF (Digital Library Federation) reports

---

## Tier 3 — Background / Context

### Q11: What is the current state of email preservation?
- **Gap:** Hawkins (2013) mentions MBOX but email preservation has become dramatically more complex (OAuth, server-side storage, ephemeral messaging apps).
- **Where to investigate:** ePADD project (Stanford): epadd.stanford.edu

### Q12: How does records management differ from archival management?
- **Gap:** Several sources touch on this but the distinction between active records management (while records are in current use) and archival management (records of enduring value, no longer in current use) is not clearly mapped.
- **Where to investigate:** ARMA International (records management body): arma.org

### Q13: What preservation strategies exist for 3D objects, CAD files, and born-digital design?
- **Gap:** No source in this set addresses digital 3D formats (STL, OBJ, IFC, DWG). These are increasingly significant in engineering, heritage, and art archives.
- **Where to investigate:** CARARE project; digital heritage preservation research

### Q14: How are AI-generated records treated under current archival theory?
- **Gap:** Not addressed in any source. Generative AI raises fundamental questions about authorship, provenance, and authenticity.
- **Why it matters:** If an archivist cannot determine whether a document was written by a human or an AI, classical provenance and authenticity assessment breaks down.

---

## Priority Research Sequence (Recommended)

1. FADGI guidelines (digitizationguidelines.gov) — replaces Kenney & Rieger for current standards
2. LoC Recommended Formats Statement (loc.gov/preservation/resources/rfs) — current format guidance
3. DPC Handbook (dpconline.org/handbook) — free, comprehensive, updated
4. NEDCC Preservation Leaflets (nedcc.org) — free, updated physical preservation
5. Archivematica documentation — OAIS implementation in practice
6. Greene & Meissner MPLP paper (*American Archivist* 68:2) — description methodology
7. DocNow / Webrecorder documentation — social media and web archiving tools
