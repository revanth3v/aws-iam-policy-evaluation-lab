# Test results

## Method

Each of the five actions was simulated under three configurations. The supplied screenshots show the observed result and result details. No actual S3 operations were executed as part of the documented lab.

| S3 action | Base policy | Base + explicit deny | Base + boundary |
|---|---|---|---|
| GetObject | Allowed | Allowed | Allowed |
| PutObject | Allowed | Explicit deny | Implicit deny |
| DeleteObject | Implicit deny | Implicit deny | Implicit deny |
| ListBucket | Allowed | Allowed | Implicit deny |
| DeleteBucket | Implicit deny | Implicit deny | Implicit deny |

## Validation summary

| Scenario | Passed | Total |
|---|---:|---:|
| Base identity policy | 5 | 5 |
| Base + explicit deny | 5 | 5 |
| Base + boundary | 5 | 5 |
| Total | 15 | 15 |

In scenario 3 the simulator reports implicit denial by a permissions boundary for all four denied actions. The base identity policy also lacks deletion permissions. The cropped evidence for scenarios 2 and 3 shows the result table but not the policy selection panel; the policy configurations are documented separately in the repository.

Original evidence files are listed in [the evidence manifest](../evidence/README.md).

## Limitations

No live authorization, cross-account access, resource-based policies or other guardrails were tested. The results are specific to the supplied configurations and resource ARNs.
