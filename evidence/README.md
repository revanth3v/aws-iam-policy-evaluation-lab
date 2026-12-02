# Evidence manifest

The original screenshots were captured during the AWS IAM Policy Simulator lab and reviewed against the expected outcomes. Binary PNG uploads are pending.

| Filename | Observations |
|---|---|
| 01-implicit-deny-validation.png | GetObject, PutObject and ListBucket allowed; DeleteObject and DeleteBucket implicitly denied. |
| 02-explicit-deny-validation.png | PutObject explicitly denied; GetObject and ListBucket allowed; deletion actions implicitly denied. |
| 03-permissions-boundary-validation.png | GetObject allowed; all four other actions implicitly denied by a permissions boundary. |

These are simulation results, not evidence of live S3 access.
