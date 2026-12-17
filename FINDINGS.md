# Findings: Frankfurter API v2 against the test suite

**Run date:** 2026-12-17 · **Tool:** Newman 6.2.3 · **API:** `https://api.frankfurter.dev/v2`
(OpenAPI spec version 2.1.1) · **Docs checked:** frankfurter.dev, frankfurter.dev/methodology, `/v2/openapi.json`

The suite was first written against a mock. The first run against the real API had
**2 of 45 assertions failing**. Both were wrong assumptions in my tests, not API bugs.
After the fixes, the suite has **16 requests, 52 assertions, 0 failures**.

Each finding is labelled:

- **Test bug**: my test assumed something the API never promised.
- **Documented**: the API does what its docs say; the test now checks that.
- **Undocumented**: the docs are silent or ambiguous; the test now pins the observed
  behaviour (a *characterization test*), so a change will be noticed.
- **Open question**: looks inconsistent; worth asking the maintainers. Not confirmed as a bug.

---

## F1. `/currencies` also lists crypto assets and metals (Test bug)

**Failing test:** `List currencies › Every iso_code is 3 uppercase letters`

**What the API returns:** 200 entries: 161 `currency`, 35 `crypto`, 4 `metal`.
Eleven crypto codes are not 3 letters: `AAVE, ALGO, ATOM, AVAX, HBAR, LINK, MANA, NEAR, ONDO, USDC, USDT`.

```json
{"iso_code":"AAVE","iso_numeric":null,"name":"Aave","symbol":"AAVE","type":"crypto", ...}
```

**Docs:** the endpoint "returns available currencies, precious metals and crypto assets".
`iso_code` is a plain string with no pattern; `type` is the enum `currency | metal | crypto`.

**Verdict:** my test applied the ISO 4217 rule (3 letters) to everything. ISO 4217 only covers fiat.

**Fix:** two assertions instead of one:
`type` is one of the documented values, and only `type == "currency"` entries must be 3 uppercase letters.

---

## F2. Weekends: the default blend has weekend dates; one provider falls back to its last working day

**Failing test:** `[EXPLORATORY] Saturday 2024-01-13 › Returned date is a working day`

| Request | Response |
|---|---|
| `/rate/EUR/RON?date=2024-01-13` (no provider) | `date: 2024-01-13`, rate 4.9746 |
| `/rate/EUR/RON?date=2024-01-13&providers=ecb` | `date: 2024-01-12`, rate 4.9731 |
| `/rate/EUR/RON?date=2024-01-14&providers=ecb` (Sunday) | `date: 2024-01-12` |
| `/rate/EUR/RON?date=2024-01-01&providers=ecb` (ECB holiday) | `date: 2023-12-29` |
| `/rates?...&from=2024-01-12&to=2024-01-15` (no provider) | 4 rows, **including Sat and Sun** |
| same range with `providers=ecb` | 2 rows: Fri 12 and Mon 15 |

**Why:** without `providers`, v2 does **not** return ECB rates. It returns a blend of
~30 central banks for EUR/RON (ECB, BNR, NBP, CNB, MNB...). Some of them publish on
Saturday (e.g. NBG, NBRM, SAMA), so the blend has a Saturday row. This is
documented in the methodology: "v2 blended series can include Saturdays and Sundays".

**Verdict:**
- The blended part is **documented** behaviour; my test was wrong (**test bug**).
- The ECB-only fallback to the previous working day is **undocumented**. The OpenAPI
  text for the provider route says it "returns 404 when the provider has no data ...
  on the date", but in practice it returns 200 with the previous publication and its
  real date. That is sensible behaviour, but the docs could be clearer.

**Fix:** the request was split into two:
1. `[EXPLORATORY] Saturday 2024-01-13, ECB only`: pins the observed fallback
   (date `2024-01-12`, rate `4.9731`, a historical value that must never change).
2. `Saturday 2024-01-13, default blend`: checks the documented behaviour (Saturday row
   exists; with `expand=providers` every contribution is from the 14-day window).

**Related:** blended and ECB values differ. On 2024-01-15, EUR/RON is 4.9753 (blend) vs
4.9743 (ECB). Any test that claims to check *ECB* data must send `providers=ecb`.
The time-series and historical tests already did.

---

## F3. Future dates: 14-day carry-forward, then 404 (Undocumented)

The original exploratory test passed (2099 returned 404), but it hid a more interesting behaviour:

| Requested date | Response |
|---|---|
| today + 1 … today + 14 | **200**, `date` = latest publication (today), latest rate |
| today + 15, today + 30, 2099-01-01 | **404** `{"status":404,"message":"not found"}` |
| same with `providers=ecb` | same boundary (+14 → 200, +15 → 404) |

**Why:** this matches the documented carry-forward rule (latest rate within 14 days),
applied to future dates too. Good: the response never claims the future date, it
reports the real publication date. Not covered by the docs for future dates.

**Fix:** the 2099 test now pins 404. A new test asks for *today + 7* (date computed in a
pre-request script) and checks: 200, and the returned date is not the requested
future date and not after today.

**Point to raise:** a client that ignores the `date` field in the response could believe
it got a rate *for* the future date. A strict API might reject future dates with 422.

---

## F4. Error status codes (Undocumented / docs inconsistent)

| Case | Observed | Docs |
|---|---|---|
| Unknown currency `/rate/EUR/XYZ` | 422 `invalid currency: XYZ` | Error table: 404 = "Currency ... not found"; example body: 422. **Conflicting.** |
| Malformed date `date=2024-13-45` | 422 `invalid date` | Error table: 400 = "malformed request". Not specific. |
| Invalid scope `/currencies?scope=foo` | 422 `invalid scope` | 422: **documented**. Only `all` is valid. |
| Date before data starts (1990, ECB) | 404 `not found` | 404 "No data found": **documented**. |

All error bodies have the same shape `{"status": <code>, "message": <text>}`.
The tests accept 404/422 and 400/422 for the first two cases on purpose, because the
docs do not commit to one code.

---

## F5. `expand=providers` shows contributor rates that differ from the provider's own rates (Open question)

```
/rate/EUR/RON?date=2024-01-12&providers=ecb          -> 4.9731   (ECB's own published value)
/rate/EUR/RON?date=2024-01-12&expand=providers       -> ECB contribution: 4.9832
/rate/EUR/RON?date=2024-01-13&expand=providers       -> ECB contribution (dated 2024-01-12): 4.9821
```

The same provider and date shows **three different values** depending on the request.
The same happens for BNR, BDI, LB. For EUR/USD the ECB contribution matches (1.0942).

**Likely explanation (my inference):** the methodology rebases every provider to a
**USD pivot**. The contribution shown is probably the provider's RON/USD combined with
the *blended* EUR/USD of the requested day, not the provider's EUR/RON. That would
explain why EUR/USD matches and cross rates do not.

**Why it matters:** for a market-data user, "contributor rate" suggests the value the
provider published. If it is a derived value, the docs should say so.
Not turned into a test: I would ask the maintainers first.

---

## F6. Smaller observations (Undocumented)

- Lowercase currency codes are accepted: `/rate/eur/ron` → 200 with `EUR`/`RON` in the body.
- `/currencies?scope=all` returns 258 entries (vs 200 by default): adds legacy currencies.
- Crypto rates use more significant digits, as the rounding rules say: `EUR/BTC = 0.000024599`.
- Response times: most calls 25–50 ms; the error cases were the slowest (one call took ~900 ms).
  Error responses are not cached by the CDN (`cache-control: no-store`, `cf-cache-status: BYPASS`).

## Known risk in the suite

- `Date is not in the future` compares with **today in UTC**. A blended latest date
  could, in theory, be "tomorrow" in UTC if an Asian or Pacific provider has already published
  for its local date. Not observed so far; if it ever fails late in the UTC evening, this is the first thing to check.
