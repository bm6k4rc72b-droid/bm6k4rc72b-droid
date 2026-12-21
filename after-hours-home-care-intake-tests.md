# After-hours home care intake: handoff acceptance tests

Illustrative workflow by Colin Cook, ColinBioTech Enterprises. Scope: non-medical intake administration only.

| Scenario | Expected outcome |
|---|---|
| New family calls after closing | One minimal callback note reaches the named intake coordinator. |
| Existing client calls | The agency’s approved on-call route is used; no sales task is created. |
| Caller intent is unclear | Route to the designated staff fallback, without guessing. |
| Delivery fails | Flag the failed delivery for the named backup. Do not claim the note arrived. |
| Caller asks the system to book care | No care or appointment is promised or booked. |

Use synthetic data first. Do not solicit medical details or put real names or phone numbers in test logs. Track first human follow-up, completed callbacks, and consultations booked.
