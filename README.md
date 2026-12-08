# CdaPrism HL7 C-CDA Viewer — Offline HL7 CDA R2 / C-CDA R2.1, USCDI & FHIR R4 Workbench for JetBrains IDEs

[![JetBrains Marketplace](https://img.shields.io/jetbrains/plugin/v/37167-cdaprism-hl7-c-cda-viewer?label=JetBrains_Marketplace_%2337167&color=0D9488)](https://plugins.jetbrains.com/plugin/37167-cdaprism-hl7-c-cda-viewer)
[![Portal](https://img.shields.io/badge/Docs_%26_Reference-ediprism.github.io%2Fcda%2F-0D9488)](https://ediprism.github.io/cda/)
[![Execution](https://img.shields.io/badge/Execution-100%25_Offline_%26_Air--Gapped-10B981)](https://ediprism.github.io/privacy.html)
[![Platform](https://img.shields.io/badge/JetBrains_IDEs-2025.1%2B_(IDEA_%2F_Rider_%2F_PyCharm_%2F_DataGrip)-087CFA)](https://plugins.jetbrains.com/plugin/37167-cdaprism-hl7-c-cda-viewer)

**Deterministic, 100% offline / air-gapped clinical document inspector for `HL7 CDA R2`, `C-CDA R2.1` (`CCD`, `Discharge Summary`, `Progress Note`, `Referral Note`), and `USCDI` XML files (`.xml`, `.cda`, `.ccda`) featuring zero-hijack `<ClinicalDocument>` detection, structured clinical section & coded entry exploration (`LOINC`, `SNOMED CT`, `RxNorm`, `ICD-10-CM`, `CVX`, `CPT`), offline C-CDA structural validation, semantic `Ctrl+D` clinical diff, 1-click offline `C-CDA -> FHIR R4 Bundle JSON` conversion, and deterministic `HmacSHA256` HIPAA Safe Harbor PHI scrubbing across all JetBrains IDEs.**

- **100% Local & Air-Gapped:** Zero backend servers, zero telemetry, zero cloud or LLM API calls, zero patient PHI egress.
- **Zero-Hijack `.xml` Detection:** Inspects only the first `4 KB` of `.xml` files for `<ClinicalDocument` + `urn:hl7-org:v3`, leaving `pom.xml`, Android manifests, and regular XML completely untouched.

![CdaPrism HL7 C-CDA Viewer Chart Summary, Coded Entries, C-CDA R2.1 Validator, Semantic Diff, FHIR R4 Bundle Export & HIPAA Safe Harbor Scrubber](./assets/cdaprism-showcase.gif)

---

## Free Tier vs. `[Pro]` Feature Matrix

| Capability | Free Tier | `[Pro]` Tier (14-Day Free Trial) |
| :--- | :---: | :---: |
| **Zero-Hijack `<ClinicalDocument>` Detection, Patient Demographics & Header/OID Summary** | Yes | Yes |
| **Structured Clinical Sections (`48765-2` Allergies, `10160-0` Meds, `11450-4` Problems, `30954-2` Labs, `8716-3` Vitals) & Coded Entries** | Yes | Yes |
| **Dedicated `.cda` / `.ccda` Syntax Highlighting, Narrative Preview & Click-to-Line Navigation** | Yes | Yes |
| **Zero Startup Nag Modals** | Yes | Yes |
| **Offline C-CDA R2.1 & USCDI Structural Validator (`US Realm templateId`, Dangling `#id` Narrative Links, HL7 `TS` Dates, `RxNorm`)** | — | **Yes** |
| **Semantic Clinical Document Diff (`Alt+Shift+B` & Native `Ctrl+D`) Masking Document UUIDs & Export Timestamps** | — | **Yes** |
| **1-Click Offline `C-CDA -> FHIR R4 Bundle JSON`, Self-Contained Clinical HTML, CSV & Summary JSON Export** | — | **Yes** |
| **Deterministic `HmacSHA256` HIPAA Safe Harbor PHI Scrubber (`Alt+Shift+R`) with Interval-Preserving Day Shifts & `>89` Age Masking** | — | **Yes** |

---

## Legal, Privacy & Support

- **Privacy & Air-Gapped Security Attestation:** [PRIVACY.md](./PRIVACY.md) • [ediprism.github.io/privacy.html](https://ediprism.github.io/privacy.html)
- **End-User License Agreement (EULA):** [EULA.md](./EULA.md) • [ediprism.github.io/eula.html](https://ediprism.github.io/eula.html)
- **Release Notes:** [CHANGELOG.md](./CHANGELOG.md)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/EdiPrism/cdaprism/issues)

*HL7, CDA, C-CDA, and FHIR are registered trademarks of Health Level Seven International. LOINC is a registered trademark of Regenstrief Institute, Inc. SNOMED CT is a registered trademark of SNOMED International. CdaPrism is an independent clean-room developer tool by EdiPrism and is not affiliated with, endorsed by, or sponsored by HL7 International, ONC, HHS, or JetBrains s.r.o.*
