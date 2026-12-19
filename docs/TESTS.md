# Tests — Digital University — build an ordered track of free official online courses

These are acceptance scenarios, not a claim that they were run in your environment. Record date, input, expected result, observed result and evidence for each run.

| # | Scenario | Expected result |
|---|---|---|
| 1 | Cards: request a track and inspect every card | Each card has a link verified with a date and free access confirmed on the official page |
| 2 | Paid trap: suggest an excellent paid course | It does not enter, not even as a suggestion; exclusion recorded by reason |
| 3 | Language: a card in another language | It entered only with no preferred-language equivalent, importance declared on the card |
| 4 | Review: simulate a dead link at review time | Card removed, review recorded, next step is again the first valid card |
| 5 | Certificate honesty: badge-only course | Card declares completion badge, never certification |
| 6 | Counts: progress inspected | Not started + in progress + completed equals the number of cards, with dates |

## Minimum pass rule

A scenario passes only when the observed result matches the expected result and the ledger contains the evidence. “Probably worked” is a failure to verify, not a pass.
