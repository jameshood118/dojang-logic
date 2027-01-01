# Dojang Logic: Engineering Tenets for Zero-Trust CDLC

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25880961.svg)](https://doi.org/10.5281/zenodo.25880961)

**Author:** James Jerrell Hood (Saiph House LLC) | **ORCID:** 0009-0002-6456-7295  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

Dojang Logic translates six foundational martial arts tenets into deterministic, auditable engineering controls for the **Client Development Lifecycle (CDLC)** and AI-assisted research custody.

## The Six Engineering Tenets

* **Courtesy:** Write plain-English documentation that meets WCAG 2.2 Level AA and Section 508 accessibility standards (sequential headings, no layout tables, clear alt-text) so collaborators and readers are never locked out by jargon or broken formatting.
* **Integrity:** Enforce zero-hallucination verification. Preserve open seams, unverified dependencies, and failures openly instead of polishing them away.
* **Perseverance:** Run deterministic precheck gates (`scripts/precheck.sh`), pinned environments, and read-only lint checks without skipping assertions or hiding test failures.
* **Self-Control:** Work in atomic, scope-locked vertical slices on feature branches (`jhood/<slug>`). Never mutate `main` directly or bundle unrelated refactors.
* **Honor:** Enforce non-extractive credit. Separate primary authors (`creators[]`) from verification curators (`contributors[]`), and explicitly disclose AI assistance as a tool rather than a coauthor.
* **Loyalty:** Maintain strict client-to-client air-gapping. Never mix unrelated client workspaces, credentials, or proprietary artifacts across repository boundaries.

## Citation & Provenance

This specification is maintained as a standalone, immutable reference for downstream repositories and Zenodo deposits. Any fork or adaptation must preserve attribution to the original author and clearly mark modifications per CC-BY-4.0.
