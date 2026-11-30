# Playwright interview tests

AI-assisted debugging exercise for a **Senior QC Automation Analyst**.

## Your task

This suite contains **eight tests across seven files**, targeting public information
on [Douglass Hanly Moir Pathology](https://www.dhm.com.au/).
It deliberately includes automation defects of different difficulties. Some tests
fail consistently; others may pass while still being unreliable or asserting the
wrong thing. A green run alone is not the goal.

Use an **AI assistant** such as Copilot, ChatGPT, or another tool to help
investigate and fix the tests. Explain your observations, provide useful evidence
to the assistant, and verify or correct its suggestions.

Suggested timebox: **90 minutes**. Prioritise and explain unfinished work rather
than hiding it.

## Install

Prerequisites: Node.js 22 or newer, npm, and internet access.

```shell
npm ci
npx playwright install
npm run typecheck
```

On Linux, use `npx playwright install --with-deps` to install system libraries too.
There is no application server to start and no secrets to configure.

If browser installation reports a certificate-trust error on a managed network,
use your organisation's approved CA configuration (for example
`NODE_EXTRA_CA_CERTS` pointing to an approved PEM file). Do not disable certificate
verification. This environment problem is not an intentional exercise defect.

## Run and investigate

```shell
npm run test:chromium
npm test
npm run test:headed
npm run test:ui
npm run report
npx playwright test 03-faq.spec.ts --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
npx playwright test --project=chromium --repeat-each=3
```

`npm test` runs the eight logical tests in Chromium, Firefox, and WebKit:
**24 test executions**. HTML and JUnit reports are generated; failed tests retain
screenshots and traces. Use the HTML report to open a failure trace. Reports can
contain public website content, so follow your organisation's rules when sharing
them with an AI service. Do not share credentials, private data, or sensitive code.

## Intended coverage

| Test file | User outcome |
| --- | --- |
| [01-home.spec.ts](tests/01-home.spec.ts) | Recognise DHM branding and return home through the logo. |
| [02-patients.spec.ts](tests/02-patients.spec.ts) | Navigate to patient preparation information and FAQs. |
| [03-faq.spec.ts](tests/03-faq.spec.ts) | Jump to results guidance from the FAQ index. |
| [04-contact.spec.ts](tests/04-contact.spec.ts) | Find patient support, email options, and FAQ guidance. |
| [05-mobile-locations.spec.ts](tests/05-mobile-locations.spec.ts) | Reach the collection-centre search on a narrow viewport. |
| [06-carousel.spec.ts](tests/06-carousel.spec.ts) | Select and open a named homepage promotion. |
| [07-patient-journey.spec.ts](tests/07-patient-journey.spec.ts) | Independently reach feedback and collection instructions from FAQs. |

Preserve these user outcomes while improving the implementation. Investigate test
isolation, assertion quality, synchronisation, locator resilience, responsiveness,
and cross-browser behaviour. Reasonable refactoring is welcome; avoid rebuilding
the whole framework.

## Live-site safety and limitations

- This is a third-party production site, not an interview sandbox.
- **Do not submit forms, make bookings or payments, upload files, or request results.**
  Reading public pages and opening links is sufficient.
- Keep the existing low concurrency. Avoid aggressive loops and load tests.
- Do not bypass anti-bot controls or turn off TLS validation.
- If you encounter a challenge page, blocked request, unavailable dependency, or
  changed website content, record the URL and evidence and distinguish that
  external condition from an automation bug.
- Prefer meaningful conditions over longer sleeps or timeouts. Do not mask failures
  with skips, unconditional retries, weakened assertions, or force clicks.

## CI

[GitHub Actions](.github/workflows/tests.yml) installs dependencies, type-checks, and
runs each browser on Ubuntu. Reports are uploaded even when a test fails.
**The initial CI run is expected to be red.** No deployment or secrets are needed.
Only push or manually run the workflow when a live-site run is appropriate.

## What to hand back

1. Your updated tests and any directly necessary configuration changes.
2. A brief explanation of root causes, fixes, and remaining risks.
3. Selected AI prompts and how you verified or corrected the suggestions.
4. The commands you ran, outcomes, and evidence of isolation, repeated-run
   reliability, mobile behaviour, and cross-browser coverage.

Evaluation focuses on diagnosis, risk-based prioritisation, responsible AI use,
communication, and meaningful verification, not just the number of green tests.
