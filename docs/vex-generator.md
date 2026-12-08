[← Back to README](../README.md) · See also: [Disclaimer](../README.md#disclaimer)

## VEX Generator

Live at <https://aktriva.com/tools/vex>. It replaces the earlier version at
`app.aktriva.com/vex/`.

Produce a standards‑compliant **VEX** (Vulnerability Exploitability eXchange)
document in **CycloneDX 1.6** format through a five‑step wizard. Each pass
through the wizard produces one document. Everything runs in your browser.

### Step 1 — Vulnerability Information

- **CVE ID** + **Look up in NVD**: prefills Title, Description, CVSS Score,
  CVSS Vector, Published Date, CWE and the **Affected Component** (name and
  version) from NVD's data, and shows the **CISA KEV** badge. Everything
  stays editable afterward.
- **Affected component from CVE.org.** NVD adds product (CPE) data during its
  analysis, often weeks after a CVE is published. When NVD has none yet, the
  tool reads the affected products from the CVE record at CVE.org, as
  published by the CNA (the organization that assigned the CVE). If the record
  lists one product, it fills the component in. If it lists several, it shows
  them as choices: pick the one your product uses. CVE.org's CWE is used too
  when NVD has none.
- **CVSS Score** → **Severity** is derived automatically using the standard
  CVSS bands (`0.0` None · `< 4.0` Low · `< 7.0` Medium · `< 9.0` High ·
  otherwise Critical) and shown as a badge; there is no separate severity
  input. The score must be between 0 and 10.
- **CVSS Vector.** CVSS 4.0 vectors from NVD often list every optional metric
  as `X` (Not Defined). The tool drops those, since they don't change the
  score, so the vector stays readable in the report. For example, a vector
  ending in `/SC:N/SI:N/SA:N/E:X/CR:X/…` keeps only up to `/SA:N`.
- **CWE** *(optional)* — the weakness type behind the vulnerability, such as
  `CWE-79`. Separate several with commas. Each must look like `CWE-` followed
  by a number.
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
  name\*, version\*, supplier / manufacturer, and type: Device (the default),
  Application, Firmware, or Operating System. Use **+ Add another product**
  for more.

### Step 3 — Assessment

Answer a short series of yes / no / unknown questions about the vulnerability;
the wizard derives the VEX status (Not Affected, Affected, Fixed, or Under
Investigation) and justification for you, only asking a further question when
your answer so far isn't conclusive. Add optional **Rationale** and
**Recommendation** notes (Recommendation is not available when the status is
Not Affected), and use **per‑product overrides** if a specific product needs a
different status or justification from the default.

### Step 4 — Review

A consolidated summary, including each CWE with its name. Products that share
the same status, justification, fixed version, rationale and recommendation
are grouped together.

### Step 5 — Generate & Download

- **CycloneDX VEX JSON** — CycloneDX 1.6. CWEs go in the vulnerability's
  `cwes` field. **Validate against official schema** runs a bundled validator
  against the official CycloneDX 1.6 schema. **Copy** or **Download** the
  `.json`.
- **Report** — **Print / save as PDF**, or **Download HTML**. Each CWE appears
  as a numbered footnote with its name from MITRE's CWE List (for example
  "CWE-1392: Use of Default Credentials"), so the main text stays short. CWE
  names ship with the tool, so the report never looks them up online.

Internal status → CycloneDX `analysis.state`: Not Affected → `not_affected`,
Affected → `exploitable`, Fixed → `resolved`, Under Investigation → `in_triage`.
Justifications map to CycloneDX's nine‑value `analysis.justification` enum on a
best‑effort basis (the vocabularies aren't 1:1).

### Saving your work and starting over

- By default your work is kept only while the page is open. If you try to
  leave the page with work in progress, the browser asks you to confirm.
- Tick **Save my progress in this browser** to keep your work on this device,
  so it is still there after you reload or come back later. Untick it, or
  click **Start over**, to delete the saved copy.
- **Start over** clears the form and returns to Step 1.

### Privacy and network requests

- **No account, no database.** Nothing you enter is sent to Aktriva or stored
  on a server. Saving, if you turn it on, stays in your own browser.
- **No background calls.** Nothing is sent anywhere on page load. When you
  click **Look up in NVD**:
  - **NVD** — the CVE ID goes to the [NVD API](https://services.nvd.nist.gov/)
    to get the description, CVSS metrics, CWE and affected products.
  - **CVE.org** — only if NVD has no affected‑product data, the CVE ID also
    goes to the [CVE Program](https://www.cve.org)'s API to read the CVE record.
  - **CISA KEV** — the tool downloads the whole Known Exploited
    Vulnerabilities catalog (from aktriva.com, or CISA's GitHub mirror if that
    copy is out of date) and checks it in your browser, so this check sends
    nothing about your CVE.
- **Requirements.** A modern browser with JavaScript enabled.

### Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| "NVD could not be reached or is rate-limiting requests" / "NVD rate limit reached" | NVD's public API is rate‑limited and occasionally slow. Wait a moment and retry, or enter values manually. |
| "CVE not found in NVD" | Check the CVE ID. Very new CVEs can take a short while to appear in NVD. |
| Affected component is empty after a lookup | Neither NVD nor the CVE record at CVE.org lists the affected product. The status message says which. Enter the component yourself. |
| Several products shown under the component | The CVE record lists more than one affected product. Pick the one your product uses. |
| KEV badge doesn't appear | The KEV catalog couldn't be loaded. The badge is hidden rather than showing a wrong "not listed". |
| Work disappeared after reloading | Saving is off by default. Tick **Save my progress in this browser** before you reload or close the page, or download your documents first. |

### Attribution

- **CycloneDX** is a specification of the [OWASP Foundation](https://cyclonedx.org/)
  (Apache License 2.0). The VEX Generator also bundles the JSON Signature Format
  (JSF) schema (Apache License 2.0) and the Ajv JSON Schema validator (MIT
  License).
- **CWE** names are © The MITRE Corporation, used under the
  [CWE Terms of Use](https://cwe.mitre.org/about/termsofuse.html). CWE is a
  trademark of The MITRE Corporation.
- This product uses the NVD API but is not endorsed or certified by the NVD.
