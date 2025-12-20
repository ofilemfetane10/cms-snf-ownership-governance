# Ownership and Control in U.S. Skilled Nursing Facilities

This repository examines how ownership and control are structured within Medicare-enrolled Skilled Nursing Facilities (SNFs) in the United States using public data from the Centers for Medicare & Medicaid Services (CMS).

Rather than analyzing facilities as isolated entities, this project focuses on **governance structure, role accumulation, and legal organization** to understand how control is exercised and obscured in long-term care.

---

## Research Focus

Public discussions of SNF ownership often rely on surface-level categories such as *for-profit*, *nonprofit*, *chain*, or *private equity*. These labels rarely capture how decision-making authority is actually organized.

This analysis addresses three core questions:

- How often is control concentrated through **multiple formal roles held by the same individual or entity**?
- To what extent do **repeat owners** appear across multiple SNFs?
- What **legal structures** dominate ownership disclosures, and what do they imply for transparency and accountability?

The goal is to reveal structural patterns in ownership and governance, not to evaluate clinical outcomes or financial performance.

---

## Data Source

The analysis uses the **CMS Skilled Nursing Facility All Owners** dataset, accessed via the CMS Open Data API.

Each record represents a declared ownership or control relationship between a skilled nursing facility and an associated individual or organization. Multiple records per facility are expected and reflect layered governance structures.

Key attributes include:
- Ownership and control roles (e.g. owner, corporate officer, director)
- Percentage ownership indicators
- Legal and organizational classifications (LLC, holding company, chain home office)
- Cross-facility associations

---

## Methodology

The dataset is treated as an **ownership network**, not a facility-level table.

The analysis focuses on:
- **Role stacking**: counting distinct roles held by the same owner within a single facility
- **Cross-facility influence**: identifying owners associated with multiple SNFs
- **Legal structure analysis**: evaluating the prevalence of LLCs, holding companies, and related entities as ownership vehicles

All analysis was conducted in Python using Pandas, emphasizing aggregation and relational inference rather than predictive modeling.

---

## Key Findings

- Many SNFs exhibit **role stacking**, where the same individual holds multiple formal governance roles within a single facility.
- A subset of owners appears repeatedly across **multiple facilities**, indicating networked control beyond the facility level.
- Ownership is overwhelmingly structured through **LLCs and holding companies**, while explicit declarations of private equity or investment firms are rare.
- Legal ownership disclosure exists, but **ownership transparency is limited by design**.

These patterns suggest that governance and control in long-term care are more centralized and opaque than facility-level classifications imply.

---

## Limitations & Scope

This analysis is based on structured extracts retrieved via the CMS Open Data API.  
While not intended as a complete census of all underlying records at every point in time, the dataset captures the entities and relationships most relevant for identifying **structural governance patterns, concentration, and control dynamics**.

The analysis is descriptive and system-level in nature, and does not attempt to infer intent, causality, or regulatory compliance.

---

## Related Work

This repository is part of a broader series examining structural concentration in skilled nursing facilities.

A companion analysis focusing on **facility-level concentration using enrolment data** is available here:  
🔗 https://github.com/ofilemfetane10/cms-snf-enrolments-concentration

---

## Code and Reproducibility

The primary analysis is contained in a single Jupyter notebook and can be reproduced using standard Python data science libraries.

---

## Author

**Ofile Seneo Mfetane**  
Business Intelligence & Data Analytics
