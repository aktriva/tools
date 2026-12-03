[← Back to README](../README.md)

## Common behavior

Things that are true of the three CVSS/VEX tools (they share a UI and are
hosted together at `app.aktriva.com`). The CRA Applicability Assessment tool
works differently and is covered in [its own doc](cra-applicability-assessment.md).

- **No account, no database.** Nothing you enter is written to a server or
  shared with anyone.
  - The CVSS tools keep your findings in the browser **session** only; they are
    cleared when the session ends.
  - The VEX Generator keeps everything in **browser memory** until you download
    it — reloading the page discards it.
- **Outbound requests.** The tools run in your browser and make **no network
  calls on their own** — nothing is sent anywhere on page load or in the
  background. There are three external calls, each triggered by an explicit
  action:
  - **NVD lookup** — sends the CVE ID to the
    [NVD REST API](https://services.nvd.nist.gov/) to pull a description and
    CVSS metrics, only when you click **Look up in NVD** (a couple of
    convenience re-runs after that — e.g. following the CVSS 4.0 "switch to
    Guided Rubric" link — count as the same action).
  - **CISA KEV check** — checks the CVE against a 12‑hour‑cached copy of CISA's
    Known Exploited Vulnerabilities catalog to show the "Listed in CISA KEV
    Catalog" badge, as part of the same request — only when you click **Look up
    in NVD**. No lookup, no KEV check.
  - **AI estimate** (CVSS 4.0, Guided Rubric only) — sends the description, CVE,
    vector and any reference URL you provide to Anthropic's API, only when you
    click **Estimate via AI**.
- **Severity bands** (standard CVSS): `0.0` None · `< 4.0` Low · `< 7.0` Medium
  · `< 9.0` High · otherwise Critical. Base scores use the CVSS round‑up
  (nearest 0.1, rounding up).
- **Light/dark theme.** The header toggle remembers your choice; with no choice
  saved the page follows your operating system setting.
- **Requirements.** A modern browser with JavaScript enabled.
- **Not regulatory advice.** The output is a decision‑support aid only and does
  not by itself satisfy FDA premarket, EU MDR, postmarket, or quality‑system
  requirements. Review all output before relying on it.
