# Aktriva Medical Device Security Tools

Free, browser-based tools for medical device security teams. No account, and
everything runs in your browser — nothing you enter is transmitted to Aktriva
or stored anywhere.

| Tool | Live at | What it does |
|------|---------|--------------|
| **[CVSS 3.1 Vulnerability Scoring](docs/cvss-3.1.md)** | <https://app.aktriva.com/cvss/> | Score vulnerabilities with CVSS v3.1 base metrics, or a guided questionnaire adapted from MITRE's *"Rubric for Applying CVSS to Medical Devices."* Build a findings table and export it to CSV. |
| **[CVSS 4.0 Vulnerability Scoring](docs/cvss-4.0.md)** | <https://aktriva.com/tools/cvss4> | Score vulnerabilities with CVSS v4.0: direct base metrics, a guided v4.0 rubric and a v3.1‑to‑v4.0 estimate, with NVD and CISA KEV lookup. Build a findings table, export it to CSV or Excel, and turn a finding into a VEX document. |
| **[VEX Generator](docs/vex-generator.md)** | <https://aktriva.com/tools/vex> | Produce standards‑compliant VEX (Vulnerability Exploitability eXchange) documents in CycloneDX 1.6 format through a guided five‑step wizard, with schema validation and an HTML / PDF report. |
| **[SBOM Vulnerability Assessment](docs/sbom-vulnerability-assessment.md)** | <https://aktriva.com/tools/sbom-vulnerability-assessment> | Upload a CycloneDX or SPDX SBOM, check it against OSV.dev, NVD, and the CISA KEV catalog, and document applicability for each finding. Export to Excel, CSV, or an annotated SBOM. |
| **[CRA Applicability Assessment](docs/cra-applicability-assessment.md)** | <https://aktriva.com/tools/cra-applicability-assessment> | A branching questionnaire, adapted from EU Cyber Resilience Act Article 2 and Article 3, that determines whether a product falls within CRA scope and which conformity tier applies, followed by a Part 2 conformity self-assessment checklist. |

This repository hosts the documentation and the public issue tracker for
these tools. Each tool has its own guide linked above, and each release is listed under
[Releases](https://github.com/aktriva/tools/releases). The tools themselves
are developed and hosted by [Aktriva](https://aktriva.com).

---

## Reporting bugs & feedback

**Use this repository's [Issues](https://github.com/aktriva/tools/issues) to
report a problem or request a change for any of these tools.**

When filing an issue, please include:

- **Which tool** and the page URL (e.g. `https://aktriva.com/tools/vex`)
- **What you did** — the steps to reproduce
- **What you expected** vs. **what actually happened**
- **Browser and operating system** (e.g. Firefox 128 on Windows 11)
- Screenshots if the problem is visual

Please do **not** paste confidential vulnerability details, proprietary device
information, or PHI into a public issue. Everything you enter into the tools
stays in your browser, so the maintainers never see it — a GitHub issue is
public. Use a minimal, non‑sensitive example instead.

To report a security vulnerability in the tools themselves, follow the
[security policy](SECURITY.md) rather than opening a public issue.

---

## Disclaimer

These tools are decision‑support aids only. Their output does not constitute
regulatory, legal, clinical, or compliance advice and does not by itself
satisfy FDA premarket cybersecurity requirements, postmarket surveillance
obligations, EU MDR, or any other regulatory or quality‑system requirement.
Scores and documents are generated from the information you provide and are not
independently verified. Aktriva LLC makes no warranty as to their accuracy,
completeness, or fitness for any purpose and disclaims liability for decisions
made in reliance on their output. Your organization remains solely responsible
for its risk‑assessment methodology and regulatory compliance.

Each tool's own guide carries any disclaimer specific to that tool.

---

© Aktriva LLC. Built from our medical device cybersecurity consulting work —
see <https://aktriva.com>.
