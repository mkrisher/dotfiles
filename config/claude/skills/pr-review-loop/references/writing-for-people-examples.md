# Writing for people: examples

Findings and what happened to them, from one real run. They show the
"Writing for people" rules in `SKILL.md`. The layout here is only for
showing them; use the format the template or message calls for.

## Before and after

Before: the reader must know what R1-1's "guard" was and why it was
reverted.

| ID | Finding | What happened |
|---|---|---|
| R2-2 | Setting name duplicated | Moot: the duplicate was in R1-1's reverted guard |

After:

| ID | Finding | What happened |
|---|---|---|
| R2-2 | A fix for R1-1, which kept the policy from overwriting an existing diagnostic setting, repeated the setting name in two places in the policy. | No longer applies. That fix was undone, so the name appears once. |

Before: the reader must guess which setting, what is lost, and what
"merges" means here.

| ID | Finding | What happened |
|---|---|---|
| R1-1 | Remediation can overwrite an existing setting with the same name | Declined: only possible if someone adds categories or destinations to Acme's setting; needs an action that merges, not replaces |

After:

| ID | Finding | What happened |
|---|---|---|
| R1-1 | If the tenant already has a diagnostic setting named `acme-entraid-graph-activity-logs` without Graph activity logs, remediation replaces the whole setting and loses anything else it exported. | Not changed. This only happens if someone has edited Acme's own setting. A proper fix needs the C7n action to update the existing setting instead of replacing it. |

## Other outcomes

| ID | Finding | What happened |
|---|---|---|
| R1-3 | The offline tests read the expected log category from the policy itself, so a typo in the policy would go unnoticed. They also reimplemented C7n's filter instead of running it. | Fixed. The tests run C7n's real filter and expect the category named in the CIS benchmark. |
| R1-5 | The command the test's docstring says to run before recording had spaces inside its URL, so pasting it would fail. | Fixed. |
| R1-7 | The recording contains the dev tenant's business phone number and postal address. | Moved to #3527. The fix belongs in the shared Azure recorder, not this PR. |
| R1-8 | The test proves the diagnostic setting is configured, not that logs reach the workspace. | Not changed. CIS 7.1.1.8 requires the setting, which the test proves. |

R1-5's "Fixed." is enough because the finding already says what was wrong.
