[← Back to README](../README.md) · See also: [Disclaimer](../README.md#disclaimer)

## CVSS 4.0 Vulnerability Scoring

Live at <https://aktriva.com/tools/cvss4>. It replaces the earlier version at
`app.aktriva.com/cvss4/`.

Score medical device vulnerability findings with CVSS v4.0 base metrics and
build a findings table you can export. Everything runs in your browser.

The AI-assisted estimate from the earlier version is not available on the new
page yet.

### Modes

**Direct Entry** — pick a value for each of the eleven base metrics, per the
[FIRST.org v4.0 specification](https://www.first.org/cvss/v4-0/). The score,
severity and vector update as you go. Hover over or tab to the "i" next to a
metric for its definition and what each value means.

**Guided Rubric** — answer yes/no questions from FIRST.org's
[CVSS v4.0 User Guide](https://www.first.org/cvss/v4-0/cvss-v40-user-guide.pdf),
and each metric fills in as its questions are answered. **Add to Table**
unlocks when all 11 are set. The three **Subsequent System** metrics default to
**None**; answer their questions only if the vulnerability also affects systems
beyond the vulnerable component. The "i" next to a question explains what a Yes
or No means, with examples.

### Estimating from a CVSS 3.1 vector (Guided Rubric)

Paste a CVSS 3.1 vector and click **Estimate CVSS 4.0**. No CVE is needed, and
the field fills in from an NVD lookup when NVD has a 3.1 score. There is no
official conversion between the versions, so this answers only what the 3.1
vector makes unambiguous and leaves the rest for you. If the 3.1 Scope was
*Changed*, the impact questions are left for you to answer.

The finding is marked **Estimated**. Changing any answer yourself removes the
mark.

### CVE lookup (NVD and CISA KEV)

**Look up in NVD** fills in the description and, when NVD has a CVSS v4.0
score, all eleven metrics. Many CVEs don't have a v4.0 score in NVD yet:

- If NVD has only a CVSS 3.1 score, Direct Entry offers a link to switch to
  Guided Rubric, which repeats the lookup and fills in the 3.1 vector for
  **Estimate CVSS 4.0**.
- If NVD has no CVSS score, the description is still filled in.

A badge shows whether the CVE is in CISA's **Known Exploited Vulnerabilities**
catalog, with the date it was added. If the catalog can't be loaded, no badge is
shown rather than a wrong "not listed".

### Findings table

Each finding shows its Vulnerability ID, CVE ID, description, vector, CISA KEV
status, score and severity.

- **Vulnerability ID** is filled in with the next number in your own pattern
  (e.g. `ABC-07` → `ABC-08`), or type your own.
- **Generate VEX** opens the [VEX Generator](vex-generator.md) with the CVE,
  description, score and vector filled in. Its NVD lookup then adds the title,
  CWE and affected component and keeps your score.
- **Export CSV** and **Export Excel** download
  `cvss4-findings-YYYY-MM-DD` with all eleven metrics, the vector, the CISA KEV
  status and whether the score was estimated from CVSS 3.1.
- **Remove** deletes one finding; **Clear All** empties the table.

### Scoring

Scores match FIRST's official CVSS v4.0 calculator. Severity: `0.0` None ·
`0.1–3.9` Low · `4.0–6.9` Medium · `7.0–8.9` High · `9.0–10.0` Critical.

### Saving your work

- By default, findings are kept only while the page is open. The page asks
  before you leave with findings that aren't saved.
- Tick **Save my progress in this browser** to keep them on this device after a
  reload. Untick it to delete the saved copy.

### Privacy and network requests

- **No account.** Nothing you enter is sent to Aktriva or stored on a server.
  Saving, if you turn it on, stays in your browser.
- **Look up in NVD** sends only the CVE ID to [NVD](https://nvd.nist.gov). The
  CISA KEV check runs in your browser and sends nothing.
- **Generate VEX** passes the finding to the VEX Generator inside your browser;
  it is not sent to a server.
- **Requirements.** A modern browser with JavaScript enabled.

### Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| "Could not reach NVD" / "NVD rate limit reached" | NVD's public API is rate‑limited and occasionally slow. Wait a moment and retry, or enter values manually. |
| "No description or CVSS v4.0 data found for this CVE" | NVD has neither for this CVE yet. Enter the details yourself. |
| KEV badge doesn't appear | The KEV catalog couldn't be loaded. Try the lookup again later. |
| KEV shows "Unknown" in the table | The catalog wasn't loaded when the finding was added. It fills in once the catalog loads. |
| Findings disappeared after reloading | Saving is off by default. Tick **Save my progress in this browser**, or export first. |
| Metrics from an NVD lookup look wrong for the device | NVD's score reflects a generic context. Adjust the metrics, or use Guided Rubric, for the device's actual use. |

### Attribution

- **CVSS** is owned by [FIRST.Org, Inc.](https://www.first.org/cvss/) The
  Guided Rubric questions are transcribed from FIRST.org's
  [CVSS v4.0 User Guide](https://www.first.org/cvss/v4-0/cvss-v40-user-guide.pdf),
  and the metric definitions are summarized from the
  [CVSS v4.0 Specification](https://www.first.org/cvss/v4-0/specification-document).
- This product uses the NVD API but is not endorsed or certified by the NVD.
