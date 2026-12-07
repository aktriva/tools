[← Back to README](../README.md) · See also: [Disclaimer](../README.md#disclaimer)

## VEX Generator

Live at <https://app.aktriva.com/vex/>.

Produce a standards‑compliant **VEX** (Vulnerability Exploitability eXchange)
document in **CycloneDX 1.6** format through a five‑step wizard. Each pass
through the wizard produces one document, and all state lives in browser
memory until you download it.

### Step 1 — Vulnerability Information

- **CVE ID** + **Look up in NVD**: prefills Title, Description, CVSS Score,
  CVSS Vector, Published Date, and the **Affected Component** (name and version)
  from NVD's data. Shows the **CISA KEV** badge. Everything stays editable
  afterward.
- **CVSS Score** → **Severity** is derived automatically using the standard
  CVSS bands (`0.0` None · `< 4.0` Low · `< 7.0` Medium · `< 9.0` High ·
  otherwise Critical) and shown as a badge; there is no separate severity
  input.
- **Affected Component** — the specific vulnerable dependency named by the CVE
  (usually a library): name, version, and CycloneDX component **type** (one of
  application, framework, library, container, platform, operating‑system,
  device, device‑driver, firmware, file, machine‑learning‑model, data,
  cryptographic‑asset; defaults to *library*).

### Step 2 — Product Information

- **Your organization name** *(required)* — you are the publisher of the VEX
  document; this becomes its publisher / organization identity. Optional
  organization URL.
- One or more **products** you ship that embed the affected component. Each:
  name\*, version\*, supplier / manufacturer, and type (defaults to
  *application*). Use **+ Add another product** for more.

### Step 3 — Assessment

Answer a short series of yes / no / unknown questions about the vulnerability;
the wizard derives the VEX status (Not Affected, Affected, Fixed, or Under
Investigation) and justification for you, only asking a further question when
your answer so far isn't conclusive. Add optional **Rationale** and
**Recommendation** notes, and use **per‑product overrides** if a specific
product needs a different status or justification from the default.

### Step 4 — Review

A consolidated summary. Products that share the same status, justification,
fixed version, rationale and recommendation are grouped together.

### Step 5 — Generate & Download

- **CycloneDX VEX JSON** — CycloneDX 1.6. **Validate Against Official Schema**
  runs a bundled validator against the official CycloneDX 1.6 schema. **Copy**
  or **Download** the `.json`.
- **Human‑readable report** — **Print / Save as PDF**, or **Download HTML**.

Internal status → CycloneDX `analysis.state`: Not Affected → `not_affected`,
Affected → `exploitable`, Fixed → `resolved`, Under Investigation → `in_triage`.
Justifications map to CycloneDX's nine‑value `analysis.justification` enum on a
best‑effort basis (the vocabularies aren't 1:1).

### Privacy and network requests

- **No account, no database.** Nothing you enter is written to a server or
  shared with anyone. Everything is kept in **browser memory** until you
  download it; reloading the page discards it.
- **No background calls.** Nothing is sent anywhere on page load or in the
  background. There are two external calls, both triggered by clicking
  **Look up in NVD**:
  - **NVD lookup** — sends the CVE ID to the
    [NVD REST API](https://services.nvd.nist.gov/) to pull a description and
    CVSS metrics, only when you click **Look up in NVD**.
  - **CISA KEV check** — checks the CVE against a 12‑hour‑cached copy of
    CISA's Known Exploited Vulnerabilities catalog, as part of the same
    lookup. No lookup, no KEV check.
- **Light/dark theme.** The header toggle remembers your choice; with no
  choice saved the page follows your operating system setting.
- **Requirements.** A modern browser with JavaScript enabled.

### Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| "Could not reach NVD" / "NVD rate limit reached" | NVD's public API is rate‑limited and occasionally slow. Wait a moment and retry, or enter values manually. |
| KEV badge doesn't appear | The CISA feed couldn't be loaded and there's no cached copy yet. The badge is suppressed rather than showing a wrong "not listed". |
| Document contents disappeared | Expected — the wizard keeps its state in browser memory only; reloading the page discards it. Download before closing. |

### Attribution

- **CycloneDX** is a specification of the [OWASP Foundation](https://cyclonedx.org/)
  (Apache License 2.0). The VEX Generator also bundles the JSON Signature Format
  (JSF) schema (Apache License 2.0) and the Ajv JSON Schema validator (MIT
  License).
