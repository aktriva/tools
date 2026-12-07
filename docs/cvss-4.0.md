[← Back to README](../README.md) · See also: [Disclaimer](../README.md#disclaimer)

## CVSS 4.0 Vulnerability Scoring

Live at <https://app.aktriva.com/cvss4/>.

Score medical device vulnerability findings with CVSS v4.0 base metrics and
build an exportable findings table. Two extra options help you bootstrap a
score when you don't have full v4.0 inputs: converting an existing CVSS 3.1
vector, or an AI‑assisted draft.

### Modes

**Direct Entry** — pick a value for each of the eleven base metrics directly,
per the [FIRST.org v4.0 specification](https://www.first.org/cvss/v4-0/). Live
preview of score and vector. Metrics — Exploitability: Attack Vector (AV),
Attack Complexity (AC), **Attack Requirements (AT)**, Privileges Required (PR),
User Interaction (UI). Vulnerable System Impact: VC, VI, VA. Subsequent System
Impact: SC, SI, SA.

**Guided Rubric** — a question‑by‑question wizard transcribed from FIRST.org's
[CVSS v4.0 User Guide](https://www.first.org/cvss/v4-0/cvss-v40-user-guide.pdf).
Each metric fills in automatically as its question resolves; the submit button
unlocks when all 11 are set. Progress bar: "*X* of 11 metrics answered". The
three **Subsequent System** impact metrics default to **None** — work through
their questions only if the vulnerability also affects systems beyond the
vulnerable component. Hover the "i" tooltips for extra guidance.

### Bootstrapping a v4.0 score (Guided Rubric only)

**Convert from a CVSS 3.1 vector** — paste a v3.1 vector into the *CVSS 3.1
Vector* field and click **Estimate CVSS 4.0**. No CVE required; the field
auto‑fills from an NVD lookup when one is available. There is no official
FIRST.org / NVD cross‑version conversion, so this fills in only what the metric
definitions make unambiguous and leaves the rest for the questions. The finding
is tagged **Estimated**. If the 3.1 Scope was *Changed*, the impact questions
are left unanswered (rather than defaulted) because the 3.1 vector can't say
which side was worse.

**Estimate via AI** — with a description entered (a CVE is not required), click
**Estimate via AI**. The request goes to an Anthropic model with structured
JSON output and, if a **Reference URL** is given, the model may fetch that one
page. It returns a value for each metric **or nothing** where the context
doesn't support a judgment (it won't guess), plus a rationale and optional
notes. The finding is tagged **AI‑Estimated**.

- Editing any metric afterward clears the Estimated / AI‑Estimated tag for that
  finding — you're overriding the seeded value.
- **AI output is a suggestion, not authoritative.** Review every metric before
  relying on it.
- The feature is rate‑limited: a short per‑session cooldown, plus per‑IP and
  global daily caps that reset at midnight. The reference‑URL fetch path is cut
  off before the metrics‑only path when the daily budget runs low.

### CVE lookup (NVD + KEV)

**Look up in NVD** prefills the description and, when NVD has published **CVSS
v4.0** metrics, the eleven dropdowns. NVD's v4.0 coverage is still limited:

- If NVD has only a **CVSS 3.1** score, Direct Entry offers a link to switch to
  Guided Rubric with the CVE carried over; the lookup re‑runs automatically and
  the 3.1 vector is filled so you can click **Estimate CVSS 4.0**.
- If NVD has no CVSS data at all, the description is still filled and you answer
  the questions manually.
- Shows a **CISA KEV** badge: listed (with date added), not listed, or hidden
  if the KEV check itself was unavailable (it never blocks the NVD lookup).

### Findings table & export

Columns: Vulnerability ID · CVE ID · Description · Vector (with an *Estimated*
or *AI‑Estimated* pill when applicable) · Score · Severity · Remove.

- **Clear All** empties the table.

**Export CSV** downloads `cvss4-findings-YYYY-MM-DD.csv` with all eleven metrics
as columns, the vector string, and an **Estimation Source** column (`No` /
`CVSS 3.1` / `AI`). Values that could be read as spreadsheet formulas are
escaped to defend against CSV injection.

### Scoring

- **Severity bands** (standard CVSS): `0.0` None · `< 4.0` Low · `< 7.0`
  Medium · `< 9.0` High · otherwise Critical. Base scores use the CVSS
  round‑up (nearest 0.1, rounding up).

### Privacy and network requests

- **No account, no database.** Nothing you enter is written to a server or
  shared with anyone. Findings are kept in the browser **session** only and
  are cleared when the session ends.
- **No background calls.** Nothing is sent anywhere on page load or in the
  background. There are three external calls, each triggered by an explicit
  action:
  - **NVD lookup** — sends the CVE ID to the
    [NVD REST API](https://services.nvd.nist.gov/) to pull a description and
    CVSS metrics, only when you click **Look up in NVD** (the automatic re‑run after following the
    "switch to Guided Rubric" link counts as the same action).
  - **CISA KEV check** — checks the CVE against a 12‑hour‑cached copy of
    CISA's Known Exploited Vulnerabilities catalog, as part of the same
    lookup. No lookup, no KEV check.
  - **AI estimate** (Guided Rubric only) — sends the description, CVE, vector
    and any reference URL you provide to Anthropic's API, only when you click
    **Estimate via AI**.
- **Light/dark theme.** The header toggle remembers your choice; with no
  choice saved the page follows your operating system setting.
- **Requirements.** A modern browser with JavaScript enabled.

### Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| "Could not reach NVD" / "NVD rate limit reached" | NVD's public API is rate‑limited and occasionally slow. Wait a moment and retry, or enter values manually. |
| KEV badge doesn't appear | The CISA feed couldn't be loaded and there's no cached copy yet. The badge is suppressed rather than showing a wrong "not listed". |
| "AI estimation is not configured" | The AI‑estimate feature isn't enabled on this deployment. |
| "You've reached today's AI estimation limit" / "at capacity for today" | A per‑IP or global daily cap was hit; it resets at midnight. Continue manually. |
| Findings disappeared | Expected — findings are stored in the browser session only. Export before closing. |
| Metrics from an NVD lookup look wrong for the device | NVD's score reflects a generic context. Adjust the metrics (or use Guided Rubric mode) for the device's actual use. |

### Attribution

- **CVSS** is owned by [FIRST.Org, Inc.](https://www.first.org/cvss/) The
  Guided Rubric questions are transcribed from FIRST.org's
  [CVSS v4.0 User Guide](https://www.first.org/cvss/v4-0/cvss-v40-user-guide.pdf).
