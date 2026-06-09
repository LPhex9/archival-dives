---
title: "Layer A — Observational Notes — WW2 German Cipher Machines"
date_created: 2026-04-14
phase: 4
layer: A
methodology: "Factual observations separated from interpretation per archival methodology"
---

# Layer A — Observational Notes

This file records factual content extracted from the sources — what each source actually contains and states, without interpretive overlay. See [[05-layer-b-interpretive]] for analysis and context.

---

## 1. The Enigma Machine — Technical Specifications

### From `german_cipher-nsa` (NSA brochure, 2014)

**Observation:** The NSA's official brochure covers the following German cipher machine types:
- **Enigma** — electromechanical rotor cipher machine
- **Lorenz SZ40/SZ42** — teleprinter cipher attachment (codenamed "Tunny" by British)
- **Siemens T52 Geheimschreiber** — teleprinter cipher machine (codenamed "Sturgeon" by British)

The brochure is compact (approximately 40 pages of OCR text) and written for a public audience while maintaining technical accuracy.

### From `hw-25-3` / `TuringMathTheoryEnigma` (Turing, 1940)

**Observation:** Turing's treatise describes:
- The mathematical structure of the Enigma machine as a series of permutations
- Each rotor implements a fixed permutation of the 26-letter alphabet
- The plugboard (Steckerbrett) provides an additional transposition layer
- The reflector (Umkehrwalze) ensures no letter encrypts to itself — a critical cryptographic weakness
- Turing describes the "theory of the Bombe" — the electromechanical device designed to find Enigma settings
- The document uses formal mathematical notation throughout, treating the machine as a composition of permutation groups
- The report is 156 pages and was written at Bletchley Park in late 1940

### From `crypto_math_enigma-nsa` (NSA, 2019)

**Observation:** The NSA's mathematical treatment states:
- The standard 3-rotor Enigma has a theoretical keyspace of approximately 158,962,555,217,826,360,000 (approximately 1.59 x 10^20) possible settings
- This keyspace derives from: 60 rotor orderings x 17,576 rotor positions x 150,738,274,937,250 plugboard settings
- The reflector property (no letter maps to itself) reduced the effective complexity
- The document provides worked mathematical examples of encryption/decryption cycles

### From `hutsixstorybreak00welc` (Welchman, 1982/1984)

**Observation:** Welchman describes:
- Hut Six at Bletchley Park handled Army and Air Force Enigma traffic
- Hut Eight (Turing's section) handled Naval Enigma
- Welchman himself developed the "diagonal board" improvement to the Bombe, which dramatically increased its efficiency
- The organizational structure: interception stations fed raw traffic to Bletchley Park, where it was sorted by network, then attacked
- Traffic analysis (identifying which Enigma network produced which intercepts) was as important as the cryptanalysis itself

---

## 2. Enigma Variants

### From multiple sources cross-referenced:

**Wehrmacht Enigma (3-rotor)**
- Standard military version used by Army and Luftwaffe
- 3 rotors selected from a set of 5 (later 8)
- Plugboard with typically 10 paired connections
- Reflector (UKW-B or UKW-C)

**Kriegsmarine Enigma M4 (4-rotor)**
- Introduced February 1, 1942 for U-boat communications
- 4th thin rotor (Beta or Gamma) added in front of a thin reflector
- This caused a 10-month blackout in Allied naval decryption ("the U-boat blackout")
- Source: `enigmabattleforc0000seba` states the 4-rotor introduction "nearly cost the Allies the Battle of the Atlantic"

**Abwehr Enigma**
- Used by German military intelligence (Abwehr)
- Did NOT use a plugboard
- Had 4 rotors but without the Steckerbrett
- Multiple turnover notches per rotor
- Source: `german_cipher-nsa` notes this as a distinct variant

**Commercial Enigma**
- Original Scherbius patent (1918)
- No plugboard
- Used commercially before military adoption
- Source: `70962EnigmaMachine2398` (film) notes Arthur Scherbius invented the machine and it was "originally designed for business"

---

## 3. Lorenz SZ40/SZ42 ("Tunny")

### From `colossussecretso0000unse` (Copeland, 2006) and `colossusbletchle0000gann` (Gannon, 2007)

**Observation:**
- The Lorenz SZ40/SZ42 was a teleprinter cipher attachment, not a standalone machine
- It attached to a standard Lorenz teleprinter and encrypted Baudot code (5-bit binary)
- It used 12 cipher wheels (not electromechanical rotors like Enigma) in three groups:
  - Chi wheels (5 wheels, one per bit)
  - Psi wheels (5 wheels, one per bit)
  - Motor wheels (2 wheels controlling Psi movement)
- Total pin positions across all 12 wheels: 501
- Used for strategic Army/OKW (high command) communications, not tactical
- Traffic was intercepted at Knockholt station in Kent
- British codenamed Lorenz traffic "Tunny" and the family of teleprinter ciphers "Fish"
- John Tiltman made the initial break in August 1941 using a 4,000-character depth (two messages enciphered with the same key)
- Bill Tutte reverse-engineered the machine's logical structure from cipher text alone — without ever seeing the physical machine
- Colossus (the world's first programmable electronic computer) was built specifically to attack Lorenz
- Colossus Mark I operational December 1943; Mark II operational June 1, 1944 (just before D-Day)
- 10 Colossus machines were operational by war's end
- Source `colossusbletchle0000gann` states Colossus had 1,500 thermionic valves (Mark I) and 2,400 (Mark II)

---

## 4. Siemens T52 Geheimschreiber ("Sturgeon")

### From `german_cipher-nsa` (NSA) and `colossussecretso0000unse` (Copeland)

**Observation:**
- The T52 was a complete teleprinter cipher machine (unlike Lorenz, which was an attachment)
- Manufactured by Siemens & Halske
- Multiple versions: T52a, T52b, T52c, T52d, T52e
- Also encrypted Baudot code using a system of cipher wheels
- Used primarily for communications between Germany and occupied territories (especially Scandinavia)
- British codenamed T52 traffic "Sturgeon"
- Less well-documented than Enigma or Lorenz in available archive.org sources
- The NSA brochure groups it with other "Fish" ciphers but notes it was a different design from Lorenz

---

## 5. Cryptanalytic Efforts

### Polish Contributions

**From `enigmahowgermanm0000koza` (Kozaczuk, 1984):**
- Marian Rejewski, Jerzy Rozycki, and Henryk Zygalski of the Polish Cipher Bureau (Biuro Szyfrow) broke commercial Enigma beginning in 1932
- Rejewski used mathematical group theory — the first application of pure mathematics to cryptanalysis
- Poland shared its Enigma intelligence with France and Britain at a meeting in the Pyry forest near Warsaw on July 25, 1939 — five weeks before the German invasion
- Poland gave the Allies replica Enigma machines and documentation on their methods
- The Polish "bomba" (cyclometer-based device) was the precursor to the British Bombe

### British Efforts at Bletchley Park

**From `hutsixstorybreak00welc` (Welchman) and `hw-25-3` (Turing):**
- Bletchley Park (BP) was organized into "Huts" by function
- Hut 6: Army/Air Force Enigma cryptanalysis
- Hut 8: Naval Enigma cryptanalysis (led by Turing)
- Hut 3: Translation and intelligence analysis of Army/Air decrypts
- Hut 4: Translation and intelligence analysis of Naval decrypts
- Hut 11: Bombe operations
- The Bombe was designed by Turing and improved by Welchman (diagonal board)
- First British Bombe ("Victory") operational March 14, 1940
- At peak, over 200 Bombes were operating in Britain
- "Cribs" (known or guessed plaintext) were essential to Bombe operation
- Weather reports, stereotyped military messages, and known transmission formats provided cribs
- Captured codebooks and key sheets (from U-boats, weather ships) provided "pinches" that gave direct access

### American Contributions

**From `secretinbuilding00debr` (DeBrosse & Burke, 2004) and `CMHPub70-43` (CMH, 1993):**
- The U.S. Navy built its own Bombes at the National Cash Register (NCR) facility in Dayton, Ohio (Building 26)
- Joseph Desch led the engineering effort
- The U.S. Navy Bombe was faster and more capable than the British version
- Over 120 U.S. Navy Bombes were built
- The U.S. Army's Signal Intelligence Service (SIS) at Arlington Hall focused primarily on Japanese codes (Purple, JN-25) but also contributed to European cipher work
- BRUSA Agreement (May 17, 1943) formalized British-American cryptographic cooperation
- Source `CMHPub70-43` documents the SIS organizational evolution from pre-war to full wartime operations

### ULTRA Intelligence Dissemination

**From `ULTRAAndTheArmyAirForces` (Powell/Putney, 1987) and `ULTRA-ItsOperationalUse` (Gribble, 1991):**
- ULTRA was the designation for intelligence derived from high-grade Enigma decrypts
- Special Liaison Units (SLUs) were responsible for delivering ULTRA to field commanders
- Justice Powell was an SLU officer attached to the Ninth Air Force
- Strict security protocols: ULTRA could not be acted upon unless the action could be attributed to another intelligence source
- ULTRA was most effective when combined with other intelligence sources (HUMINT, photoreconnaissance, POW interrogation)
- The wartime security was so effective that ULTRA remained secret until 1974 (F.W. Winterbotham's "The Ultra Secret")

---

## 6. Production Numbers and Surviving Machines

### From various sources:

**Enigma Production:**
- Approximately 40,000 Enigma machines were produced during WWII (figure cited in multiple secondary sources)
- Post-war, many were destroyed or sold to other countries by Allied intelligence (who knew they could break them)
- Surviving machines: several hundred are known to exist in museums and private collections worldwide

**Key Museum Locations (documented in sources):**
- National Cryptologic Museum, Fort Meade, Maryland (multiple variants)
- Bletchley Park Museum, Milton Keynes, UK
- Imperial War Museum, London
- Deutsches Museum, Munich
- National Museum of Computing, Bletchley Park (rebuilt Colossus and Bombe)
- Polish Army Museum, Warsaw
- National WWII Museum, New Orleans

**Colossus:**
- 10 machines built; all destroyed on Churchill's orders after the war (except 2 retained by GCHQ until 1960s, then also destroyed)
- A functional replica was completed at the National Museum of Computing in 2007

---

## 7. Key Dates Timeline

| Date | Event | Source(s) |
|------|-------|-----------|
| 1918 | Arthur Scherbius patents Enigma | `70962EnigmaMachine2398` |
| 1926 | German Navy adopts Enigma | Multiple |
| 1928 | German Army adopts Enigma | Multiple |
| 1932 | Marian Rejewski breaks commercial Enigma | `enigmahowgermanm0000koza` |
| 1938 | Germans add two additional rotors (5 total for selection) | `enigmabattleforc0000seba` |
| 1939-07-25 | Poland shares Enigma intelligence with France and Britain (Pyry conference) | `enigmahowgermanm0000koza` |
| 1939-09-04 | Bletchley Park begins operations | `hutsixstorybreak00welc` |
| 1940-03-14 | First British Bombe ("Victory") operational | `solving_enigma-nsa` |
| 1940 (late) | Turing writes his treatise on the Enigma | `hw-25-3` |
| 1941-05-09 | U-110 capture provides Enigma materials | `enigmabattleforc0000seba` |
| 1941-08 | John Tiltman breaks first Lorenz message | `colossussecretso0000unse` |
| 1942-01 | Bill Tutte deduces Lorenz machine structure | `colossussecretso0000unse` |
| 1942-02-01 | 4-rotor M4 Enigma introduced for U-boats | `enigmabattleforc0000seba` |
| 1942-02 to 1942-12 | "U-boat blackout" — Allies cannot read 4-rotor traffic | Multiple |
| 1943-05-17 | BRUSA Agreement on British-American SIGINT cooperation | `CMHPub70-43` |
| 1943-12 | Colossus Mark I operational | `colossussecretso0000unse` |
| 1944-06-01 | Colossus Mark II operational (before D-Day) | `colossussecretso0000unse` |
| 1945 | War ends; Churchill orders Colossus machines destroyed | `colossusbletchle0000gann` |
| 1974 | ULTRA secret first revealed publicly (Winterbotham) | `ULTRAAndTheArmyAirForces` |
| 1996 | NSA declassifies Turing's Enigma treatise | `hw-25-3` |

---

## 8. Technical Data Points (Direct from Sources)

### Enigma Keyspace

- 3-rotor with 5 available rotors: 60 rotor orderings
- 26^3 = 17,576 initial rotor positions
- Plugboard (10 pairs from 26): 150,738,274,937,250 combinations
- Total: ~1.59 x 10^20 possible settings
- Source: `crypto_math_enigma-nsa`

### Lorenz SZ42 Wheel Sizes

- Chi wheels: 41, 31, 29, 26, 23 pins
- Psi wheels: 43, 47, 51, 53, 59 pins
- Motor wheels: 37, 61 pins
- Total pins: 501
- Period before repetition: product of all coprime wheel sizes
- Source: `colossussecretso0000unse`

### Bombe Specifications

- British Bombe: 36 Enigma-equivalent circuits, weighed approximately 1 ton
- U.S. Navy Bombe: 16 four-rotor equivalents (64 rotors), faster processing
- Over 200 British Bombes; over 120 U.S. Navy Bombes built
- Source: `solving_enigma-nsa`, `secretinbuilding00debr`

### Colossus Specifications

- Mark I: 1,500 thermionic valves
- Mark II: 2,400 thermionic valves
- Could read 5,000 characters per second from paper tape
- Programmable via plug boards and switches (not stored-program)
- Source: `colossussecretso0000unse`, `colossusbletchle0000gann`
