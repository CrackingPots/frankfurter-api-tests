# Frankfurter API – Exchange Rate Tests

[![API tests](https://github.com/CrackingPots/frankfurter-api-tests/actions/workflows/api-tests.yml/badge.svg)](https://github.com/CrackingPots/frankfurter-api-tests/actions/workflows/api-tests.yml)

API test suite for the public [Frankfurter](https://frankfurter.dev) exchange-rate API (v2).

By default, Frankfurter v2 serves a **blend** of reference rates from ~30 central banks,
not pure ECB data. Requests that need ECB values send `providers=ecb` explicitly
(see [FINDINGS.md](FINDINGS.md), F2).

The goal is to test financial market data the way a data platform would:
not only "does the endpoint answer", but "is the data correct, consistent and complete".

## What is tested

| Area | Examples |
|---|---|
| **Smoke & contract** | Status, response time, JSON schema, sane value ranges, no future dates, currency list by type (fiat / metal / crypto) |
| **Data consistency** | EUR→USD × USD→EUR ≈ 1, identity rate = 1, same value from two different endpoints |
| **Historical data** | Exact date returned, value immutable on repeated calls, weekend behaviour (ECB vs blend), complete time series with no gaps or spikes |
| **Negative cases** | Unknown currency, malformed date, near and far future dates, invalid parameter |

16 requests, 52 assertions, all passing against the real API (last checked 2026-12-17).

## Findings

The suite was first written against a mock. The first run against the real API had
2 failures out of 45 assertions, and both were wrong assumptions in the tests, not API bugs.
[FINDINGS.md](FINDINGS.md) documents each one, and what the API actually does in
cases its docs do not cover:

- `/currencies` also lists crypto and metals, so not every code is 3 letters (F1)
- the default blend has weekend dates; a single provider falls back to its last working day (F2)
- future dates are answered for 14 days (carry-forward), then 404 (F3)
- error status codes vs. the docs (F4)
- an open question about contributor rates in `expand=providers` (F5)

Requests marked **[EXPLORATORY]** cover behaviour the documentation does not specify.
After exploring, they were turned into *characterization tests*: they pin the observed
behaviour, so any change in the API is noticed.

## Techniques used

- Schema validation (JSON Schema)
- Request chaining with collection variables (values saved by one request, checked by another)
- Pre-request scripts for dynamic test data (a date 7 days ahead)
- Boundary and negative testing
- Tolerance-based comparison for floating-point financial values
- Golden values for immutable historical data
- Exploratory testing turned into characterization tests

## Run it

**Postman:** Import → select `frankfurter-api-tests.postman_collection.json` →
right-click the collection → *Run collection*. Run the whole collection in order:
later requests use values saved by earlier ones.

**Command line** (Node.js 18 or later):

```bash
npm install -g newman
newman run frankfurter-api-tests.postman_collection.json
```

**CI:** `.github/workflows/api-tests.yml` runs the suite with Newman on every push,
on pull requests and every working day, and saves an HTML and JUnit report as a build artifact.
The daily run catches changes in the live data or API behaviour even when the tests do not change.
