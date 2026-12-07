[← Back to README](../README.md) · See also: [Disclaimer](../README.md#disclaimer)

## CVSS 3.1 Vulnerability Scoring

Live at <https://app.aktriva.com/cvss/>.

Score medical device vulnerability findings with CVSS v3.1 base metrics and
build an exportable findings table.

### Modes

Switch with the tab toggle at the top; the choice is remembered for the
session.

**Basic CVSS** — pick a value for each of the eight base metrics directly, per
the [FIRST.org v3.1 specification](https://www.first.org/cvss/specification-document).
Best if you already know CVSS. A live preview panel shows the score and vector
as you choose. Metrics: Attack Vector (AV), Attack Complexity (AC), Privileges
Required (PR), User Interaction (UI), Scope (S), Confidentiality (C), Integrity
(I), Availability (A).

**MITRE CVSS Rubric** — a guided questionnaire adapted from MITRE's *"Rubric
for Applying CVSS to Medical Devices"* (Base Metric Group). It walks through
medical‑device‑specific questions that resolve to the **same** CVSS values as
Basic mode.

- A progress bar tracks "*X* of 8 metrics answered". The submit button unlocks
  only when all are resolved.
- The **Impact Metrics** section expands into per‑data‑type and per‑function
  questions for C, I and A. Use *"Mark remaining unanswered as None"* to fill in
  data types the device doesn't handle. Answered categories collapse
  automatically; click a heading to collapse or expand it.
- Answers that indicate a **Potential Impact to Patient Safety (PIPS)** raise a
  banner and set the finding's PIPS flag, which appears as its own column in the
  findings table and CSV.
- This implementation is not produced, reviewed, or endorsed by MITRE. While
  the MITRE rubric document is an FDA‑qualified Medical Device Development Tool
  (MDDT), this software implementation is **not** separately qualified.

### Per-finding fields

- **Vulnerability ID** — auto‑assigned as `VULN-001`, `VULN-002`, … The
  auto‑numbering follows whatever prefix and zero‑padding width the previous row
  used, so a custom scheme (e.g. `ACME-0007`) continues correctly. Editable.
- **CVE ID** *(optional)* — enables the NVD lookup when it matches
  `CVE-YYYY-NNNN[NNN]`.
- **Description** *(optional)* — free text; prefilled by an NVD lookup.

### CVE lookup (NVD + KEV)

Click **Look up in NVD** once the CVE ID is well‑formed:

- Prefills the description and, in **Basic** mode, the eight metric dropdowns
  from NVD's primary CVSS v3.1 (or v3.0) data. **Review before adding** — NVD's
  score is not always right for a device context.
- In **MITRE** mode the lookup prefills the **description only**; metrics still
  come from the questions.
- Shows a **CISA KEV** badge: listed (with date added), not listed, or hidden
  if the KEV check itself was unavailable (it never blocks the NVD lookup).
- Trailing "CVSS Vector: (…)" / "CVSS x Base Score y" sentences that some
  advisories append to the description are stripped.
- If NVD has a description but no CVSS v3.x data, the description is still
  filled and you enter metrics manually.

### Findings table & export

Columns: Vulnerability ID · CVE ID · Description (truncated, full text on
hover) · Vector · Score · Severity badge · PIPS · Remove.

- **Clear All** empties the table.
- **Export CSV** downloads `cvss-findings-YYYY-MM-DD.csv` with every metric in
  its own column plus the vector string and PIPS flags. Values that could be
  read as spreadsheet formulas are escaped to defend against CSV injection.

### Scoring

- **Severity bands** (standard CVSS): `0.0` None · `< 4.0` Low · `< 7.0`
  Medium · `< 9.0` High · otherwise Critical. Base scores use the CVSS
  round‑up (nearest 0.1, rounding up).

### Privacy and network requests

- **No account, no database.** Nothing you enter is written to a server or
  shared with anyone. Findings are kept in the browser **session** only and
  are cleared when the session ends.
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
| Findings disappeared | Expected — findings are stored in the browser session only. Export before closing. |
| Metrics from an NVD lookup look wrong for the device | NVD's score reflects a generic context. Adjust the metrics (or use the MITRE mode) for the device's actual use. |

### Attribution

- **CVSS** is owned by [FIRST.Org, Inc.](https://www.first.org/cvss/)
- The **"Rubric for Applying CVSS to Medical Devices"** is © 2019 The MITRE
  Corporation, developed under contract to the FDA. The guided‑rubric mode is an
  independent implementation, not produced, reviewed, or endorsed by MITRE.
