# Contested Liberalisms in Mexico
## Popular Liberalism, the Fourth Transformation, and the Struggle over Constitutional Identity

[![Journal DOI](https://img.shields.io/badge/Published-10.18543%2Finguruak.306-274060.svg)](https://doi.org/10.18543/inguruak.306)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/Manuscript-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
[![Data: CC0](https://img.shields.io/badge/Data-CC0%201.0-brightgreen.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21388175.svg)](https://doi.org/10.5281/zenodo.21388175)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--4673--4486-a6ce39.svg)](https://orcid.org/0000-0002-4673-4486)
[![Explorer](https://img.shields.io/badge/▶_Interactive-Explorer-274060.svg)](https://luisbourguet.github.io/contested-liberalisms-mexico/explorer.html)

> ### 🔎 Interactive explorer
> **[Open the explorer →](https://luisbourguet.github.io/contested-liberalisms-mexico/explorer.html)** — bilingual (EN / ES), reads the data tables live from this repository.
> Explore the Constitutional Legitimacy Vector, the decoupling diagnosis, and the reform chronology interactively. Also available as the file [`explorer.html`](explorer.html) — one self-contained page that works offline.

**Author:** Luis Bourguet — [luisbour@ucm.es](mailto:luisbour@ucm.es)
**Affiliations:** Universidad Complutense de Madrid (UCM) · Università di Torino, LabOnt — Center for Ontology · Hiroshima University, Laboratory of Complex Systems
**Published:** *Inguruak. Revista Vasca de Sociología y Ciencia Política*, 79 (2026): 147–173 · 26 December 2026 · DOI [10.18543/inguruak.306](https://doi.org/10.18543/inguruak.306) · open access · version of record licensed CC BY-NC-ND 4.0 (© UPV/EHU Press) · <https://inguruak.eus/index.php/inguruak/article/view/306>

---

## What this repository is

This is an **open-science deposit** for the article above. It goes beyond depositing the PDF: it provides a **FAIR data companion** so the article's instruments and findings can be reused, re-applied to other cases, and checked against future events.

| | Findable | Accessible | Interoperable | Reusable |
|---|:---:|:---:|:---:|:---:|
| **How** | DOI + ORCID + Zenodo/OpenAIRE | Open, no paywall | CSV + JSON + BibTeX, explicit schema | CC0 data + explicit coding rules |

## Abstract

Mexico's *Cuarta Transformación* (4T) is usually read as one instance of a global illiberal turn. This article argues instead that the Mexican constitutional conflict is **internal to the liberal-republican tradition**: rival projects each claim the mantle of liberalism to define who counts as 'the people'. The 4T advances by appropriating a popular, Juarista liberalism against a proprietary one it codes as *neoporfirista*. Four frameworks — comparative law (Glenn), legitimation theory (Pegoraro & Rinella), alterity (Todorov) and imagined communities (Anderson) — are synthesised through a **Constitutional Legitimacy Vector (CLV)**, producing a structural decoupling resistant to procedural resolution. The case refines the theory of illiberalism: Latin American populism can operate through **appropriation of the liberal lineage**, not its negation.

## Repository contents

```
├── README.md                     ← this file
├── explorer.html                 ← interactive bilingual explorer (live-updating)
├── CITATION.cff                  ← how to cite
├── .zenodo.json                  ← Zenodo deposit metadata
├── LICENSE                       ← CC BY-NC 4.0 (accepted author manuscript)
├── LICENSE-data                  ← CC0 1.0 (data + protocol)
│
├── manuscript/
│   ├── Bourguet_2026_Contested_Liberalisms_Mexico_Inguruak_79.pdf  ← Version of Record, as published (Inguruak 79: 147–173), CC BY-NC-ND 4.0
│   ├── LICENSE-VoR.txt                                             ← licence notice for the published PDF
│   └── Bourguet_2026_Contested_Liberalisms_Mexico_AAM.pdf          ← Accepted Author Manuscript (v1.0.1, ISSN corrected)
│
├── data/                         ← CC0 · structured, machine-readable
│   ├── README.md
│   ├── table1a_clv_general_instrument.csv    ← reusable blank CLV instrument
│   ├── table1b_clv_applied.csv               ← CLV applied to the two liberalisms
│   ├── table2_alterity_todorov.csv           ← three planes of alterity
│   ├── table3_community_layers_coupling.csv  ← the decoupling diagnosis (key finding)
│   ├── table4_reform_chronology.csv          ← the four Plan-C reforms, DOF-dated
│   ├── tables_all.json                       ← all tables + schema, one file
│   └── bibliography.bib
│
├── protocol/                     ← CC0
│   └── premises_and_hypotheses.md            ← premises, hypotheses, coding rules, forecasts
│
└── figures/
    └── figure3_analytical_architecture.png
```

## Three licenses, on purpose

- **Version of Record** (`/manuscript/…_Inguruak_79.pdf`) → **CC BY-NC-ND 4.0**, © UPV/EHU Press — the journal's licence (`manuscript/LICENSE-VoR.txt`)
- **Accepted Author Manuscript** (`/manuscript/…_AAM.pdf`) → **CC BY-NC 4.0** (`LICENSE`)
- **Data and protocol** (`/data/`, `/protocol/`) → **CC0 1.0** (`LICENSE-data`)

The permissive CC0 on the data layer is deliberate: it lets other researchers reapply the Constitutional Legitimacy Vector to new constitutional conflicts, and integrate the reform chronology into comparative datasets, without licensing friction — the standard FAIR recommendation for structured research data.

## How to reuse the instrument

The Constitutional Legitimacy Vector is designed to travel. To apply it to another country:
1. Start from `data/table1a_clv_general_instrument.csv` (the blank instrument).
2. Replace the CPEUM article anchors with the target constitution's articles.
3. Build a `1b`-style application table using the coding rules in `protocol/premises_and_hypotheses.md` § 4.

## Citation

**Article (version of record):**
> Bourguet, Luis (2026). «Contested Liberalisms in Mexico: Popular Liberalism, the Fourth Transformation, and the Struggle over Constitutional Identity», *Inguruak. Revista Vasca de Sociología y Ciencia Política*, 79, 147-173. https://doi.org/10.18543/inguruak.306

**Data companion and archived manuscript (this repository / Zenodo):**
> Bourguet, Luis (2026). *Contested Liberalisms in Mexico: Popular Liberalism, the Fourth Transformation, and the Struggle over Constitutional Identity* [Version of record, accepted author manuscript and FAIR data companion]. Zenodo. https://doi.org/10.5281/zenodo.21388175

## Notes and provenance

- **v2.0.0 (30 December 2026):** adds the published version (Inguruak 79, 147–173, DOI 10.18543/inguruak.306, 26 December 2026) under the journal's CC BY-NC-ND 4.0 licence; the accepted author manuscript and the data companion are unchanged. The published version is also deposited as version 2.0 of the Zenodo record (v2.0-VoR: 10.5281/zenodo.25823319; concept DOI 10.5281/zenodo.21388175); the earlier Zenodo versions (v1.0.0 = 10.5281/zenodo.21388176, cited in the MSCA-PF 2026 proposal; v1.0.1 = 10.5281/zenodo.23055826) remain available.
- **v1.0.1 (30 September 2026):** corrects the ISSN shown in the AAM cover note and in this repository's metadata — the earlier value 0214-791X is invalid; the correct identifiers are e-ISSN 2444-1317 (print ISSN 0214-7912). The earlier README and citation files also pointed to a neighbouring deposit's DOI; the canonical concept DOI for this work is 10.5281/zenodo.21388175.
- Previously circulated as a working paper titled **"Contested Sovereignty"** at *Emergent Sovereignties* — the Fifth International Conference on Nationalism (<https://emergentsovereignties.net/en/abstract/>).
- Primary legal sources (CPEUM, DOF decrees) are **linked, not mirrored**, so they always resolve to the canonical, current version.
- Figures 1–2 (Alarcón political cartoons) are **not** included here: they require reproduction permission and are omitted from the open deposit.

---

*Repository maintained by the author. Data and protocol dedicated to the public domain (CC0 1.0); accepted author manuscript under CC BY-NC 4.0; version of record under the journal's CC BY-NC-ND 4.0.*
