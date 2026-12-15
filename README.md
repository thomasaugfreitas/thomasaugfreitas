# Thomas Freitas

Working in QA Automation: I derive tests from business rules and risk (ISTQB CTFL techniques), automate them with Playwright and TypeScript, and keep them running in CI as a quality gate: a pull request only merges when the suite is green.

## Featured work

**[cortevia-e2e-playwright](https://github.com/thomasaugfreitas/cortevia-e2e-playwright)**: regression suite for a B2B subscription and booking SaaS for barbershops. [Latest test report](https://thomasaugfreitas.github.io/cortevia-e2e-playwright/)

- 27 Playwright tests: 16 UI (booking, billing, plan coverage, mobile touch flows) and 11 API (status codes, contracts, boundaries, negative cases)
- Page Object Model with custom fixtures; assertions stay in the specs
- 24 database-level data checks on in-memory SQLite, validated with mutation testing
- Resilience tests with fault injection: corrupted storage, slow network, full storage
- k6 load test as a CI gate (p95 and error-rate thresholds)
- GitHub Actions on every pull request plus a nightly run; protected `main`, flaky tests fail the run, HTML report published to GitHub Pages
- Two defects found by the suite (DEF-01, DEF-02), reported and fixed through pull requests

[**playwright-azure-pipelines-quality-gate**](https://github.com/thomasaugfreitas/playwright-azure-pipelines-quality-gate): Playwright as a required build validation on Azure Pipelines, with JUnit results in the Tests tab, the HTML report as an artifact and a red run diagnosed before the test was changed.

## Toolbox

| Area | Tools |
| --- | --- |
| Web E2E | Playwright (TypeScript), Page Object Model |
| API | Playwright API testing, Postman |
| Performance | k6, JMeter, Lighthouse |
| Mobile | Appium |
| Data | SQL, SQLite |
| CI/CD | GitHub Actions, Azure Pipelines (build validation on pull requests) |
| Test design | Equivalence partitioning, boundary values, decision tables, state transition |

## Contact

[LinkedIn](https://www.linkedin.com/in/thomas-freitas-21200234b)
