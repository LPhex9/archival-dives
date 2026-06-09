---
title: "Questions to Investigate — WW2 German Cipher Machines"
date_created: 2026-04-14
phase: 6
status: open
---

# Open Questions & Follow-Up Research Agenda

## Priority 1 — High-Impact Gaps in Current Collection

### Q1: Where are the dedicated T52 Geheimschreiber sources?

**Gap:** The Siemens T52 ("Sturgeon") is the least documented of the three major German cipher machine families in this collection. The NSA brochure (`german_cipher-nsa`) mentions it briefly. Copeland's Colossus book (`colossussecretso0000unse`) references it in the context of the broader "Fish" cipher family. But no dedicated source was found on archive.org.

**Follow-up actions:**
- Search archive.org for `q=title:(geheimschreiber+OR+"T52"+OR+sturgeon)+AND+(cipher+OR+cryptography)`
- Check the Crypto Museum (cryptomuseum.com) for technical documentation
- Investigate Swedish FRA (Forsvarets Radioanstalt) archives — Sweden intercepted and broke T52 traffic
- Check UK National Archives HW 40 series for declassified Sturgeon files

### Q2: What are the exact Enigma production numbers?

**Gap:** The figure "approximately 40,000" is widely cited in secondary sources but no primary production record from Heimsoeth & Rinke (the manufacturer) or German military procurement records was found in this collection.

**Follow-up actions:**
- Search for German industrial production records on archive.org
- Check the Bundesarchiv-Militararchiv (Freiburg) finding aids
- Search for post-war Allied intelligence assessments of German cipher machine production (TICOM reports)

### Q3: Where are the TICOM reports?

**Gap:** The Target Intelligence Committee (TICOM) reports were Allied post-war assessments of German cryptographic capabilities. These are primary sources of enormous value. None were found in the current archive.org searches.

**Follow-up actions:**
- Search archive.org: `q=TICOM+OR+"Target+Intelligence+Committee"`
- Check NSA declassified document repositories
- The TICOM reports have been partially released by NSA and GCHQ — some may be on archive.org under different metadata

### Q4: What happened to Enigma machines after the war?

**Gap:** The post-war sale of captured Enigma machines to other countries by Allied intelligence is a major story (connected to the Crypto AG affair). This is barely mentioned in the current collection.

**Follow-up actions:**
- Search for Boris Hagelin, Crypto AG, and Operation Rubicon/Thesaurus documents
- Check for CIA historical review documents on archive.org
- The Washington Post / ZDF "Minerva" investigation (2020) may have generated new archival deposits

---

## Priority 2 — Verification Needs

### Q5: Was the first British Bombe operational on March 14, 1940?

**Context:** `solving_enigma-nsa` gives this specific date. Welchman's memoir gives "spring 1940" without a precise date. Standard references (Hinsley) give March 1940.

**Follow-up:** Check Jack Copeland's "Turing: Pioneer of the Information Age" and the Bletchley Park archives for the exact commissioning date.

### Q6: How complete was the "U-boat blackout" of 1942?

**Context:** Sources agree the 4-rotor M4 caused a period when Allies could not systematically read U-boat traffic. But `enigmabattleforc0000seba` implies a near-total blackout while other accounts suggest intermittent partial breaks.

**Follow-up:** Check Ralph Erskine's publications in Cryptologia journal for detailed timeline of Naval Enigma breaks during 1942.

### Q7: Is Colossus correctly described as "the first programmable electronic computer"?

**Context:** `colossussecretso0000unse` makes this claim. Computer historians contest it depending on definitions of "programmable," "electronic," and "computer." ENIAC, Manchester Baby, Zuse Z3, and Atanasoff-Berry all have competing claims.

**Follow-up:** This is a definitional debate best addressed through computer history literature (e.g., Martin Campbell-Kelly, "Computer: A History of the Information Machine").

---

## Priority 3 — Expansion Opportunities

### Q8: What German cryptanalytic successes are documented?

**Gap:** The collection is overwhelmingly focused on Allied code-breaking of German ciphers. The German B-Dienst (naval intelligence) broke the Allied Naval Cipher No. 3 in 1941-1943, which contributed to U-boat successes. This side of the cryptographic war is absent from the current collection.

**Follow-up actions:**
- Search archive.org for B-Dienst, German cryptanalysis, and xB-Dienst
- Check for Jak P. Mallmann Showell's "German Naval Code Breakers" or similar
- TICOM reports (see Q3) also cover German cryptanalytic capabilities

### Q9: What was the impact of Enigma intelligence on specific battles?

**Gap:** Sources make general claims about ULTRA's war impact but precise operational case studies are limited.

**Follow-up actions:**
- Search for battle-specific ULTRA intelligence studies (e.g., El Alamein, Battle of Midway, Normandy)
- The F.H. Hinsley multi-volume official history is the standard reference but was not found on archive.org
- Check for SRH (Special Research History) series from NSA

### Q10: What are the surviving Enigma machine serial numbers and locations?

**Gap:** No systematic inventory of surviving machines was found.

**Follow-up actions:**
- The Enigma Museum (enigmamuseum.com) maintains a registry
- Tom Perera's "The Story of the ENIGMA" website has tracked serial numbers
- IEEE Milestones program has documented some surviving machines

### Q11: What is in the full Friedman collection beyond the items cataloged here?

**Gap:** The `nsa-friedman` collection on archive.org contains thousands of items. Only 8-10 cipher-machine-related items were captured in our searches.

**Follow-up actions:**
- Systematic crawl of the `nsa-friedman` collection with broader search terms
- Cross-reference Friedman collection finding aid at the George C. Marshall Library
- Particular interest: Friedman's correspondence with British cryptanalysts, his analysis of Japanese cipher machines (Purple), and his historical lectures on cipher machine development

### Q12: Are there oral history recordings from Bletchley Park veterans?

**Gap:** Audio/podcast sources in the collection (`groks554`, `Enigma_Machine`) are secondary. No primary oral history recordings from BP veterans were found.

**Follow-up actions:**
- Search archive.org for Bletchley Park oral history projects
- Check the Imperial War Museum sound archive
- The Bletchley Park Trust has conducted oral history projects — some may be digitized

---

## Priority 4 — Methodological Questions

### Q13: How reliable are download counts as a measure of source significance?

**Reflection:** Archive.org download counts were used as an initial sorting criterion. The most-downloaded item (`cryptographers-way-bradford-hardie`, 8,131) is an unpublished memoir — its high download count may reflect viral internet interest rather than scholarly importance. Conversely, the NSA brochures (529, 754, 508 downloads) are arguably the most authoritative sources but have lower visibility.

### Q14: What is the OCR quality across these scans?

**Reflection:** OCR quality varies significantly. Items scanned by Internet Archive's professional operations (Cebu, San Francisco) with ABBYY FineReader tend to be higher quality than community uploads with Tesseract. The Turing treatise (`hw-25-3`) contains mathematical notation that may not OCR well. The Friedman papers are often single-page photographs that challenge OCR.

### Q15: Are there items hidden behind access restrictions?

**Reflection:** Many books in the `internetarchivebooks` collection are listed as "access-restricted" (lending library model). These are available for 1-hour or 14-day loans but not for bulk download. This affects preservation strategy — see [[09-preservation-notes]].

---

## Research Roadmap

| Phase | Action | Estimated Effort |
|-------|--------|-----------------|
| Next | Deep-dive into `nsa-friedman` collection | 2-3 hours |
| Next | Search for TICOM reports on archive.org | 1 hour |
| Soon | Cross-reference with UK National Archives HW catalogue | 2 hours |
| Soon | T52 Geheimschreiber dedicated search (Crypto Museum + archive.org) | 2 hours |
| Later | Enigma production records (Bundesarchiv) | External archive trip |
| Later | B-Dienst / German cryptanalysis sources | 3-4 hours |
| Later | Surviving machine inventory compilation | Ongoing |
