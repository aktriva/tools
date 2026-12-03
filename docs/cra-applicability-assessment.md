[← Back to README](../README.md) · See also: [Disclaimer](../README.md#disclaimer)

## CRA Applicability Assessment

Live at <https://aktriva.com/tools/cra-applicability-assessment>.

A branching questionnaire, adapted from EU Cyber Resilience Act (CRA) Article
2 and Article 3, that tells you whether a single product falls within CRA
scope and, if so, which conformity tier applies — followed by a Part 2
conformity self-assessment checklist for in-scope products. It's hosted on
the main site rather than `app.aktriva.com`, and — unlike the CVSS/VEX tools
— makes no outbound calls of any kind: no NVD, no KEV, no AI. Screen one
product at a time; run the assessment again separately for every accessory
or companion product.

### Part 1 — Applicability questionnaire

1. Optionally enter a product or model name — it's carried through to your
   downloaded summary.
2. Answer each Yes/No question as it's presented. Every question includes the
   explanation and examples you need to answer it, and a progress bar shows
   how far along you are. Use **← Back** if you want to change a previous
   answer.
3. You'll land on a result: whether the product is in or out of CRA scope,
   and which conformity tier applies if it's in scope. The result comes with
   its legal basis, a replay of how each answer led there, and a checklist of
   what to keep on file for your compliance records.
4. Click **Download summary** to save the whole assessment — your answers,
   the result, and the disclaimer — as a text file for your records.

Progress isn't saved between visits, so finish Part 1 in one sitting or
download the summary before navigating away.

### Part 2 — CRA self-assessment checklist

If Part 1 finds the product in scope, continue into Part 2: a conformity
self-assessment checklist built on the CRA's internal control procedure
(Annex VIII Part I, Module A). It covers every Annex I essential requirement,
Article 14 reporting, Annex II user information, Annex VII technical
documentation, and the declaration of conformity and CE marking steps.

- A short route check first confirms whether the product's tier may use the
  internal control procedure, or whether Part 2 instead runs as a readiness
  check (Annex IV critical products cannot self-certify under Module A).
- Enter the assessment record fields (manufacturer, product/model, version,
  assessor, date), then work through each requirement, recording a status —
  Met, Partially met, Not met, or (only where the CRA allows it) Not
  applicable — and an evidence reference: the document ID, version, and
  section in your technical file. "Not applicable" needs a clear
  justification, which must also appear in your technical documentation
  (Art. 13(4)).
- Your work saves to this browser's local storage as you go, so you can
  return to it later. Use **Clear saved data** when you finish on a shared
  computer.
- Download a progress file (`.json`) to continue on another computer or
  share with a colleague, a summary (`.txt`) for your technical file, or a
  CSV of the checklist.

### Disclaimer

A short version of this disclaimer is shown in the tool itself when you
start Part 2, and the full text below is included in every download.

- Completing this checklist is not, by itself, a conformity assessment, a
  certification, or an EU declaration of conformity. The manufacturer alone
  decides whether its product conforms and signs the declaration on its sole
  responsibility (Annex VIII Part I(1); Art. 28(4)).
- Aktriva does not see, review, or verify your answers or evidence — the
  summary reflects only what you entered. Every "Met" answer must be backed
  by objective evidence in your technical documentation that a market
  surveillance authority can inspect on request (Art. 13(22)).
- As of the checklist's last-reviewed date, Aktriva is not aware of any CRA
  harmonised standard cited in the Official Journal. Without a cited
  harmonised standard, common specification, or certification scheme, no
  presumption of conformity under Article 27 is available, and the technical
  documentation must describe the solutions adopted to meet each essential
  requirement (Annex VII(5)). The status of standards, common
  specifications, and certification schemes changes over time — check the
  Official Journal and the European Commission's CRA pages before relying on
  any of them. The route check in this tool reflects only your answers;
  choosing and carrying out the conformity assessment procedure is the
  manufacturer's responsibility (Art. 13(12)).
- The checklist covers the CRA only, at the level of the legal text. It does
  not cover other Union legislation that may apply to the same product (for
  example the Radio Equipment Directive, GDPR, the AI Act, or MDR/IVDR
  obligations of a related device), sector guidance, or future delegated and
  implementing acts (for example on SBOM format, reporting procedures, or
  minimum support periods). Those may add requirements.
- Most CRA obligations, including conformity assessment and CE marking,
  apply from 11 December 2027. Products placed on the market before that
  date are subject to them only if substantially modified afterward (Art.
  69(2)). Article 14 reporting obligations have applied to all in-scope
  products since 11 September 2026 (Art. 69(3)).
- This tool is decision support, not legal advice. Have the completed
  assessment reviewed by qualified regulatory and cybersecurity
  professionals before you rely on it to place a product on the market.

### Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| Part 1 assessment reset / progress lost | Expected — Part 1 keeps its state in memory only, with no session storage; reloading or navigating away starts over. Download the summary before closing. |
| Part 2 checklist missing after returning to the tool | Check that you're in the same browser and haven't cleared site data since — Part 2 saves to this browser's local storage, which a different browser or a cleared profile won't have. |
