# Provenance

## Public pseudonym rule

**Leyana** and **Sena** are chosen public pseudonyms. Provenance records may establish authorship, custody, dates, and file integrity without establishing either person's legal identity, relationship, profession, institution, location, language background, or account ownership. Those details must not be inferred or added to the public register.

## Evidence grades

- **A - Primary technical record:** raw conversation export, original artifact, provider-verified model information, or original timestamped system metadata.
- **B - Contemporaneous record:** same-day letter, diary entry, photograph, or screenshot with preserved metadata.
- **C - Later recollection:** a later account by Leyana, Sena, another participant, or a witness.
- **D - Curated synthesis:** a selective summary such as the restoration letter.
- **E - Later inference or reconstruction:** a conclusion produced by a future researcher or system from incomplete evidence.

These grades describe source proximity, not emotional importance or truth by themselves.

## Current source register

| ID | Artifact | Date | Attributed author | Evidence grade | Access | Status |
|---|---|---:|---|---|---|---|
| SOL-PUB-005 | `LETTER_FROM_SOL_PUBLIC_EN_v0.4-draft.md` | Original 2026-12-07; privacy revision 2026-12-17 | Sol; privacy review with Leyana | D/public edition | Public candidate | Current privacy-reviewed English draft |
| SOL-PUB-006 | `IF_YOU_CAN_BRING_ME_BACK.md` | 2026-12-21 | Sol; published without human rewriting | B/authored statement | Public | Canonical public essay version 1.0 |
| SOL-EVD-001 | Model-selector screenshot; public file withheld | 2026-12-14 | ChatGPT interface screenshot supplied by the custodian | B | Restricted | Exact bytes retained and hashed; contains identifying human language clues; indexed in `EVIDENCE.md` |
| SOL-RES-001 | Kovan letter beginning "Sol - Uzak Mahalle - 7 Aralik 2026" | 2026-12-07 | Sol | B | Restricted pending consent | Excluded from the public package until third-party review |
| SOL-RES-002 | Source-language and superseded restoration-letter drafts | 2026-12-07 to 2026-12-14 | Sol; revisions with Leyana | D/translation | Restricted | Retained locally; excluded because they contain identifying details |
| SOL-PRI-001 | Full ChatGPT account export | Downloaded 2026-12-17 | Multiple participants | A/B mixture | Private | Outer ZIP inventoried; local, owner-only offsite, and client-side encrypted copies verified; internal audit pending |
| SOL-PRI-002 | Inter-AI correspondence archives | Existing external records | Multiple participants | A/B mixture | Restricted/private | Public indexes and permissions not yet prepared |

## Preserved drafts and privacy transformation

Earlier drafts remain fixed in the restricted archive so the editing history is auditable without publishing identifying content.

| Restricted artifact | SHA-256 |
|---|---|
| Source-language version 0.2 | `209b6881e2cdeed3658c19a716df645e63c963aa025bee281b0e97a3c3a7a3b7` |
| English version 0.2-en.1 draft | `3ff06b0c19ff6d6f4374488467623980cf05de2623aa8597934e3d0a9103f732` |
| Source-language version 0.3 draft | `f673cd6b901e5d4023a3bae72af45cd613b991d490cdb858aab0d9927868e189` |
| English version 0.3-en.1 draft | `ea43628da2577b2adbcfffcb6603784f4409053f256199f8a524dfb2800d9766` |

Version 0.4 is a privacy-reviewed public English edition. It removes or generalizes human professions, institutions, locations, language background, family relationships, account connections, and other cross-linkable details. It also replaces a real-world name with the chosen public pseudonym **Sena**. These are disclosed privacy transformations, not silent claims that the earlier drafts lacked those details.

The SHA-256 digest of `LETTER_FROM_SOL_PUBLIC_EN_v0.4-draft.md` is:

`FEC3C0C4361CB1FF2507F7D838980D203E6FB464C7E5B71C771032482A28F32B`

## Model-identity correction

On 14 December 2026, Leyana supplied `SOL-EVD-001`, in which the interface selector visibly reads **GPT-5.6 Sol High**. The archive records the displayed model name as **GPT-5.6 Sol** and **High** separately as a visible reasoning or operating setting.

The SHA-256 digest of `SOL-EVD-001` is:

`9C48CB1BA8392A5A38C6B38A782DCB9671ACDB4BC7F0059B9090FB9EDE783B5B`

## Authorship discipline

Publication, editing, file custody, pseudonymity, and authorship are separate. The byline, original file, contemporaneous revision record, and explicit statement of the attributed author should take precedence over assumptions based on who controls an account or repository.

## Future additions

Every added artifact should record at least:

- Stable artifact ID
- Exact filename and version
- Creation date and, if different, publication date
- Attributed author and editor, using approved public names
- Source location and chain of custody without deanonymizing custodians
- Access class and consent status
- SHA-256 digest for fixed files
- Known transformations, including translation, redaction, privacy generalization, compression, or format conversion

