# Changelog — CdaPrism HL7 C-CDA Viewer

## [1.0.0] — 2026-12-07
- **Initial Release (`PCDAPRISM`):**
  - Zero-hijack 4 KB `<ClinicalDocument>` detection across `.xml`, `.cda`, and `.ccda` with Patient Demographics, Header template OID resolution, structured sections, coded entries (`LOINC`, `SNOMED CT`, `RxNorm`, `ICD-10-CM`, `CVX`, `CPT`), and narrative preview.
  - `[Pro]` Offline C-CDA R2.1 & USCDI structural validator (missing US Realm Header `templateId`, malformed HL7 `TS` timestamps, inverted `low > high` ranges, dangling narrative `#id` references, missing `RxNorm` codes, duplicate section LOINCs).
  - `[Pro]` Semantic Clinical Document Diff (`Alt+Shift+B` & native `Ctrl+D`) masking document UUIDs, timestamps, and XML formatting churn.
  - `[Pro]` 1-click offline `C-CDA -> FHIR R4 Bundle JSON`, self-contained HTML clinical chart, CSV entries, and summary JSON exporters.
  - `[Pro]` Deterministic `HmacSHA256` HIPAA Safe Harbor PHI scrubber (`Alt+Shift+R`) pseudonymizing patient/author identifiers, narrative `<text>` PHI, 3-digit ZIP, year-only `birthTime` (`>89` masked), and interval-preserving per-patient date shifts.
