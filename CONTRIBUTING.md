# Contributing to SHIVISH

**Scope:** Private internal repository. This working procedure does not supersede SHIVISH governance.

## Safe workflow
1. Check the relevant department README, `SOURCE-INDEX.md`, and `DECISIONS.md`.
2. Open a GitHub Issue with reference ID, scope, source evidence, acceptance criteria and owner.
3. For significant changes, create a short-lived branch (e.g. `docs/roadmap-update`).
4. Preserve historical originals; place corrections in a new revision or clearly marked erratum.
5. Submit a pull request describing changes, verification, risks and impacted decisions.
6. Obtain the required review/approval before merging; protect `main` as the team grows.

## Commit conventions
Use concise descriptive messages, for example:
- `docs: add master control registers`
- `research: index BA1 source version`
- `products: record P1.3 source recovery gap`
- `fix: correct archive path reference`

## Document-control minimum
Every controlled record should identify title, stable ID, version, status, date, responsible party, source references and supersession where applicable. Distinguish:
- Exploratory vs approved
- Concept-approved vs production-certified
- Administratively concluded vs technically verified
- Product family vs candidate entry vs unique product/SKU

## Security and IP
- Never commit passwords, tokens, private keys, bank records, personal records or confidential supplier contracts.
- `.gitignore` is **not** a security boundary: check staged files and Git history.
- Do not commit proprietary font files unless license rights explicitly allow it.
- Treat third-party PDFs, photos and research sources according to applicable rights.
- Keep this repository private; verify collaborators' access periodically.
- Never assume “private” means data is safe to share with every collaborator.

## Quality checklist
- [ ] Correct department and path
- [ ] No overwrite of an approved or historical original
- [ ] Source and provenance supplied
- [ ] No unsupported approval/completeness claims
- [ ] Relevant links and filenames checked
- [ ] No secrets or personal data
- [ ] Reviewed by authorized owner

## Release boundary
Repository merges do not themselves authorize manufacturing, product safety certification, market entry, new brand names, or public release.
