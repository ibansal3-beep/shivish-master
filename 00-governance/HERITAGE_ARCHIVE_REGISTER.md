# SHIVISH — Heritage archive register

Migration date: 27 December 2026. Working migration record; not a new approval.
All volumes are dated 19 December 2026. The original source-file contents are preserved unchanged.

| Record | Repository location | Files | Original manifest entries checked | Standing / limitation |
|---|---|---:|---:|---|
| FND-ARCH-001 | [01-brand/foundations/FND-ARCH-001-v1.0](../01-brand/foundations/FND-ARCH-001-v1.0/) | 4 | Not supplied | Foundation narrative; F1–F6 original signed records absent. |
| VIS-ARCH-001 | [02-design/visual-identity/VIS-ARCH-001-v1.0](../02-design/visual-identity/VIS-ARCH-001-v1.0/) | 28 | 25 | Approved visual direction; PNG monogram master; SVGs uncertified; Step 4.6 on hold. |
| PAT-ARCH-001 | [02-design/patterns/PAT-ARCH-001-v1.0](../02-design/patterns/PAT-ARCH-001-v1.0/) | 10 | 9 | Selected lattice concept; provisional vectors; no production authorization. |
| Volume 04 | [04-product-development/product-universe/volume-04-v1.0](../04-product-development/product-universe/volume-04-v1.0/) | 6 | 5 | 40 exploratory families; 10 departments; 663 historical entries; 6 service pillars; raw list absent. |
| CAT-ARCH-001 | [04-product-development/catalogue-consolidation/CAT-ARCH-001-v1.0](../04-product-development/catalogue-consolidation/CAT-ARCH-001-v1.0/) | 8 | 7 | P1.3 method established; full row audit and final canonical approval pending. |
| ECON-ARCH-001 | [03-business-research/BA1/ECON-ARCH-001-v1.0](../03-business-research/BA1/ECON-ARCH-001-v1.0/) | 6 | 5 | Administratively concluded with technical and governance verification outstanding. |
| ORG-ARCH-001 | [00-governance/organizational-planning/ORG-ARCH-001-v1.0](../00-governance/organizational-planning/ORG-ARCH-001-v1.0/) | 10 | 9 | Historical organizational strategy; C1–C10 planned, not proof of operating functions. |

Total: 72 extracted files; 60 original manifest checks passed. Foundation archive has no original checksum manifest; the migration manifest supplies new custody hashes. The foundation and visual identity packages omit the PDFs described in their README files. The Volume 04 package has no compiled legacy PDF; a dated evidence PDF remains included. No PDFs or source data were reconstructed to fill those gaps.

## Custody

- [File-level SHA-256 manifest](HERITAGE_FILE_MANIFEST.csv) records original archive member paths and their destination paths.
- Keep relative assets alongside their respective LaTeX source; repeated evidence is intentionally retained to make the individual archives self-contained.
- Original internal README.txt and manifests have not been modified.
- The sources can be compiled with XeLaTeX and listed fonts/packages, but no compilation or live Git history verification was performed in this migration.
- This is based on the supplied 17 December repository ZIP, not the live remote. Review any newer repository changes before integration. No GitHub push has been performed.

## Input ZIP SHA-256 fingerprints

- `SHIVISH_Permanent_Brand_Foundations_LaTeX_Source(1).zip`: `be31da9c52a8df81ba4c3afcf33a31b18297350e9ba202bd99afa5bf7a6f77e1`
- `SHIVISH_Visual_Identity_LaTeX_Archive(1).zip`: `d0eb4fc6eed8438826ee7bdd222f5cf264919a7c24fab05bdc7e9030b49a654c`
- `SHIVISH_Pattern_Concepts_LaTeX_Archive(1).zip`: `98b35b2bd7344837e04d75cb382d323144829f951edfeb3bfd05999e5055e383`
- `SHIVISH_Product_Family_Inventory_LaTeX_Archive(1).zip`: `6f14fcb78bbc49a4c7b88f2ce5bbd3f1fcdb242449a30b03e35576fcdddd7522`
- `SHIVISH_Product_Catalogue_Consolidation_LaTeX_Archive(1).zip`: `07687d5cbfe04c86d436a7d977b19bd311ac81c94d625f7f2b0bf4d314188f0e`
- `SHIVISH_Global_Economic_Research_LaTeX_Archive(1).zip`: `a4fc5e9ba1df5fc398e8a427a3633121e408f8e1ed5fcf5e26f491463fe1da27`
- `SHIVISH_Business_Organizational_Planning_LaTeX_Archive(1).zip`: `e4c0a979928febb14645e9ee0bb137c0ee055561c2b2e4975f34a0a23981050a`
