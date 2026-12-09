# Security Policy

We take the security of the Aktriva website and tools seriously, and we
welcome reports from researchers and users who find a vulnerability in them.

## Scope

This policy covers:

- The Aktriva website, <https://aktriva.com>, including the newsletter
  sign-up and the contact page
- The tools listed in the [README](README.md), hosted at
  <https://app.aktriva.com/cvss/>, <https://app.aktriva.com/cvss4/>,
  <https://aktriva.com/tools/cvss4>, <https://app.aktriva.com/vex/>,
  <https://aktriva.com/tools/vex>,
  <https://aktriva.com/tools/sbom-vulnerability-assessment> and
  <https://aktriva.com/tools/cra-applicability-assessment>

Examples of issues we want to hear about on the website:

- Cross-site scripting or open redirects
- A way to subscribe someone else to the newsletter, or to read or change
  subscriber data
- Exposed files, configuration or credentials

And in the tools:

- Cross-site scripting, HTML or script injection, including through uploaded
  files such as SBOMs
- CSV or spreadsheet formula injection in exported files
- Data entered into a tool being sent anywhere other than the destinations
  each tool's guide documents
- Server-side flaws in the hosted tools, such as request forgery through the
  NVD lookup or reference-URL features, or a way around the AI-estimate
  rate limits
- Exported documents (VEX, annotated SBOM, reports) that are malformed in a
  way that could mislead or harm someone who relies on them

### Out of scope

- Third-party services the website and tools use, such as NVD, OSV.dev, the
  CISA KEV catalog, Anthropic's API, Calendly, Google Analytics, Resend and
  Cloudflare. Report problems with those to their operators. A flaw in how
  we have configured or integrated one of them is in scope.
- Incorrect scores, CVE matches or assessment results that are not caused by
  a security flaw. Report these as a normal
  [issue](https://github.com/aktriva/tools/issues).
- Denial-of-service or load testing, automated scanning that generates heavy
  traffic, social engineering, and physical attacks
- Missing security headers or other best-practice findings with no
  demonstrated impact
- Content or marketing pages with no security impact, such as typos or broken
  links. Use the [contact page](https://aktriva.com/contact/) for those.

## Supported versions

The website and tools are hosted services, and only the currently deployed
version is supported. Fixes are deployed to the live site; there are no
versions for you to upgrade.

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues,
discussions or pull requests.**

Email **info@aktriva.com** with "Security" in the subject line. Please include:

- The page URL, and the tool if one is affected
- A description of the issue and its impact
- Steps to reproduce, or a proof of concept
- The browser and operating system you used, if relevant
- Whether, and how, you would like to be credited

Use a minimal, non-sensitive example. Do not include real vulnerability
details about a medical device, proprietary information or protected health
information (PHI) in your report.

## What to expect

- We will acknowledge your report within **3 business days**.
- We will give you an initial assessment within **10 business days**.
- We will keep you informed while we work on a fix, and tell you when it is
  deployed.
- With your permission, we will credit you in the release notes for the fix.

We ask that you give us a reasonable time to fix the issue before you
disclose it publicly. We aim to fix confirmed issues within 90 days, and we
will agree a disclosure date with you.

## Safe harbor

We will not take legal action against you, or ask anyone else to, for
security research carried out in good faith under this policy. That means
you:

- Test only against your own data, and do not access, change or delete data
  belonging to anyone else
- Stop and tell us as soon as you find a vulnerability, without using it
  further than needed to show it exists
- Do not degrade the service for other users
- Keep the details confidential until the issue is fixed or we agree a
  disclosure date

We do not run a paid bug bounty program.
