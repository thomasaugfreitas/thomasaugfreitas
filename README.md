# Thomas Freitas · QA Automation Engineer

I build automated tests for web applications, APIs and data pipelines. I start with business risks, then decide which checks belong in the browser, at the API layer or in the database.

## [Cortevia · Booking and subscription testing](https://github.com/thomasaugfreitas/cortevia-e2e-playwright)

What happens if a customer pays for a plan but still can't book an appointment? In this public demo, I test how payment status, plan rules and appointment availability interact.

[View the Playwright report](https://thomasaugfreitas.github.io/cortevia-e2e-playwright/) · [See CI runs](https://github.com/thomasaugfreitas/cortevia-e2e-playwright/actions/workflows/playwright.yml)

| Coverage | What I test |
| --- | --- |
| **27 Playwright tests** | 13 browser scenarios covering billing, bookings and mobile touch interactions, 11 API tests and 3 resilience tests for slow networks, corrupted data and full storage |
| **24 SQLite checks** | Subscription eligibility, billing dates and isolation between shops. I used mutation testing to verify that the checks catch changes to the SQL filters. |
| **k6 load test** | Plan lookup and booking creation with up to 10 virtual users. The build fails if error rate, response time or correctness thresholds are breached. |

I use TypeScript, Page Objects and Playwright fixtures to share setup and browser actions. GitHub Actions runs the suite on pull requests and publishes the HTML report from the main branch.

### Two defects the tests caught

- [Subscription coverage](https://github.com/thomasaugfreitas/cortevia-e2e-playwright/blob/main/docs/defects/DEF-01.md) — A sandbox order could hide a valid production payment and prevent a paying customer from booking. [See the regression test and fix](https://github.com/thomasaugfreitas/cortevia-e2e-playwright/pull/2).
- [Booking confirmation](https://github.com/thomasaugfreitas/cortevia-e2e-playwright/blob/main/docs/defects/DEF-02.md) — A booking could fail silently when the browser ran out of storage.

## Tools and methods

| Area | Tools and techniques |
| --- | --- |
| Web and API automation | Playwright, TypeScript, Page Object Model, fixtures, Postman |
| Mobile | Appium |
| Data and performance | SQL, SQLite, k6 |
| CI/CD | GitHub Actions, Azure Pipelines, pull request build validation |
| Test design | Equivalence partitioning, boundary value analysis, decision tables, state transitions (ISTQB CTFL techniques) |

[Connect with me on LinkedIn](https://www.linkedin.com/in/thomas-freitas-21200234b)
