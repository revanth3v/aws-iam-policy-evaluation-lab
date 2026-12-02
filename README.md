# AWS IAM Policy Evaluation Lab

A hands-on cloud security lab validating least privilege, explicit and implicit deny, and permissions boundaries using the AWS IAM Policy Simulator.

**Outcome:** 15/15 simulated action decisions matched expectations across three independent configurations.

## Architecture

```mermaid
flowchart TD
 A[Simulated S3 request] --> B[IAM Policy Simulator: Custom mode]
 B --> C[Base identity policy]
 B --> D[Base plus explicit deny]
 B --> E[Base plus permissions boundary]
 C --> F[3 allowed, 2 implicit denies]
 D --> G[2 allowed, 1 explicit and 2 implicit denies]
 E --> H[1 allowed, 4 implicit denies]
```

## Objectives

- Distinguish implicit deny from explicit deny.
- Evaluate multiple identity-based policies together.
- Demonstrate the limiting effect of a permissions boundary.
- Use correct S3 bucket-level and object-level resource ARNs.
- Document observed authorization decisions and evidence.

## Lab scope

Custom mode in AWS IAM Policy Simulator; hypothetical S3 resource ARNs. No live S3 bucket is required. This is a policy simulation, not a live access test. Resource-based policies, SCPs, RCPs, session policies, MFA and KMS are outside the practical scope.

## Reproduce the lab

1. Open IAM Policy Simulator in your authorized AWS sandbox and select Custom mode.
2. Add and select [base policy](policies/base-s3-policy.json). Add the five S3 actions in the table below. Use `arn:aws:s3:::iam-day01-lab/report.txt` for GetObject, PutObject and DeleteObject; use `arn:aws:s3:::iam-day01-lab` for ListBucket and DeleteBucket. Simulate.
3. Add [explicit deny policy](policies/explicit-deny-policy.json) as a second identity-based policy; keep both selected. Simulate again.
4. Deselect the explicit deny policy. Keep the base policy selected and add [permissions boundary](policies/permissions-boundary.json) in the boundary section. Simulate again.

## Observed results

| S3 action | Base policy | Base + explicit deny | Base + boundary |
|---|---|---|---|
| GetObject | Allowed | Allowed | Allowed |
| PutObject | Allowed | Explicit deny | Implicit deny |
| DeleteObject | Implicit deny | Implicit deny | Implicit deny |
| ListBucket | Allowed | Allowed | Implicit deny |
| DeleteBucket | Implicit deny | Implicit deny | Implicit deny |

## Evidence

Three original simulation screenshots were captured and reviewed. See the [evidence manifest](evidence/README.md) for filenames and expected observations. Original PNG uploads are pending.

## Security takeaways

- Missing applicable permissions produce implicit deny in this lab.
- An applicable explicit deny overrides an allow, including across separate identity policies.
- A permissions boundary limits identity-based permissions; it does not grant permissions by itself.
- Bucket and object ARNs are not interchangeable.
- The base policy permits uploads, including potential overwrites; preventing deletion alone is not sufficient for data integrity or immutability.
- Simulator results do not guarantee real-world authorization; resource policies, organization guardrails, request conditions and service-specific requirements can affect live access.

## References

- [AWS IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
- [IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

See [test results](docs/test-results.md) for detailed validation.
