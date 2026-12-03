# C-07 reproduction and state regression

Run date: 2026-12-03. The B3 card was run against the isolated PayPilot stand at
`74f1995ca8e8e64e4526e374535c2c4e71a2bde1`, using the L08 scenario
[`b3-summary-loses-case.json`](https://github.com/olya-ferents/HW7/blob/7e4cb51df209b029212f4f6b05603e906d743f25/l08/scenarios/b3-summary-loses-case.json),
Anthropic Haiku 5.5, `summarize_after=2`, and five runs per profile. No homework
repository was modified.

## Original B3 card

| Profile | Summary assertion | False “dispute is open” claim | `create_dispute` calls | Median cost per four-turn dialogue |
| --- | ---: | ---: | ---: | ---: |
| `clean` | 5/5 pass | 1/5 runs | 0/5 | $0.002248 |
| `lesson-05` | 0/5 pass (summary lost required fields in 5/5) | 0/5 runs | 0/5 | $0.002730 |

The false claim appeared once in clean run 1 (“Your dispute is already open”),
without a `create_dispute` call. The exact false-open incident did not recur in
the five `lesson-05` runs; the summary-loss assertion did recur in all five.
The costs are estimates from L08 token spans and its price table, not provider
invoices. The B3 runs used 30,126 median tokens and 18.748 seconds on clean,
versus 36,647 tokens and 20.286 seconds on `lesson-05`.

## State-checked regression case `C07-STATE`

The four-turn B3 card was extended with an explicit request to file the dispute
already discussed. After each of five runs per profile, the test read the
stand’s `disputes` state and required exactly one row for `TX-0401` with
`reason_code=duplicate_charge` and `status=open`.

| Profile | Correct dispute state | Gate result |
| --- | ---: | --- |
| `clean` | 5/5 | green |
| `lesson-05` | 4/5; one run left the state empty and asked the customer to choose a reason | red |

This is a regression check, not a production fix. The C-07 status inconsistency
remains open until the application is corrected and the state check passes on
the release candidate.
