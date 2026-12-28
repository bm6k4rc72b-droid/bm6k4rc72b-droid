# Local AI search visibility audit: a repeatable buyer-question test

**Colin Cook | ColinBioTech Enterprises | December 28, 2026**

This proposed protocol is not a client case study, ranking guarantee, or harvested search dataset. Its purpose is to separate discovery, source evidence, and real business outcomes.

## 1. Fix the scope before measuring

Pick one actual business, its verified domain, one service area and five non-branded buyer questions. Record the surface, date/time and time zone, language, location setting, and whether the session is signed in. Use consistent, permitted interface settings and record product changes before comparing runs.

Example prompts for a fictional HVAC company:

| ID | Buyer question | Intent |
|---|---|---|
| Q01 | Who repairs heat pumps in Santa Maria? | Discovery |
| Q02 | Which Santa Maria HVAC companies offer after-hours callbacks? | Urgency |
| Q03 | What should I ask before getting a heat pump repair estimate? | Evaluation |
| Q04 | Is there a local HVAC technician who can explain diagnostics before a visit? | Trust |
| Q05 | How can I request a repair appointment in Santa Maria? | Action |

Use three independent runs per question and surface as an initial smoke test, not a representative sample. Record omissions as well as successes. Do not rerun until the result looks favorable.

## 2. Keep the output auditable

One row per attempted run. Save response evidence in an authorized private audit folder where permitted. Record a non-sensitive reference; don't collect personal data or automate against platform restrictions.

```csv
run_id,utc_time,surface,language,location,prompt_id,status,brand_named,owned_domain_linked,cited_claim_supported,evidence_ref
EX01,2026-12-28T20:00:00Z,example_surface,en-US,Santa Maria,Q01,valid,1,1,1,synthetic-01
EX02,2026-12-28T20:01:00Z,example_surface,en-US,Santa Maria,Q01,valid,1,0,unknown,synthetic-02
EX03,2026-12-28T20:02:00Z,example_surface,en-US,Santa Maria,Q01,valid,0,0,not_applicable,synthetic-03
EX04,2026-12-28T20:03:00Z,example_surface,en-US,Santa Maria,Q02,no_ai_answer,,,,synthetic-04
EX05,2026-12-28T20:04:00Z,example_surface,en-US,Santa Maria,Q02,valid,0,0,not_applicable,synthetic-05
```

All five rows are fictional. Empty fields indicate unavailable evidence, not negative observations. Record errors/timeouts separately. Resolve ambiguous names against the known domain and location before counting a match.

## 3. Calculate separate measurements

For the synthetic example:

- Valid AI responses: 4/5 attempts (80%).
- Brand mentions: 2/4 valid responses (50%).
- Owned-domain links: 1/4 valid responses (25%).
- Supported cited claims: 1/1 evaluated owned-domain citation (100%; one observation, not a reliable estimate).

A valid answer without the business is an omission; a missing AI answer is not. A name mention is not a link, impression, click or qualified lead. Break down results by prompt, surface and location.

Google's December Search Console updates provide performance reporting for generative AI features where available. Keep property-level observations separate from this manual sample; do not invent query-specific rankings or attribute conversions to a screenshot.

## 4. Diagnose one gap at a time

| Observation | Next test |
|---|---|
| Named without an official-domain link | Inspect the actual sources and check whether your owned service pages contain crawlable supporting evidence. |
| Linked but wrong service description | Compare the claim with its source. Fix genuine ambiguity; report misattribution through the product's feedback when appropriate. |
| General question names the business; urgent question does not | Verify the urgent service is genuinely offered and hours/callback policies are accurate and clear. |
| No AI response | Record conditions and availability. Do not infer a ranking penalty. |

Repeat the identical prompt set after a documented change. Track actual consented qualified inquiries and completed jobs separately; connect them to a source only when reliable attribution exists.

## Primary sources

- [Google Search Central: generative AI performance and property groups, Dec 1, 2026](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)
- [Google Search Central: Search Console API generative AI reporting, Dec 9, 2026](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms)
- [Google Search Central: attribution and factuality in Search generative AI](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality)

**ColinBioTech Enterprises | Data. Intelligence. Life.**
