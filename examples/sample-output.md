# PrivilegeDiff — sample output

> **This is an illustrative worked example, not a real customer result.** Role names and figures are fictional.

## Least-privilege analysis

- **Cloud:** AWS account `123456789012` (fictional)
- **Roles reviewed:** 12
- **Usage window:** 90 days
- **Analysis date:** 2026-11-20

## Granted vs. used

| Role | Granted | Used (90 days) | Unused | Risk |
|---|---|---|---|---|
| `etl-runner` | 48 actions | 11 | 37 | 🔴 High — includes `s3:*` and `iam:PassRole` |
| `api-service` | 22 actions | 19 | 3 | 🟢 Low |
| `migration-temp` | 64 actions | 0 | 64 | 🔴 High — unused for 180 days |
| `reporting-reader` | 9 actions | 9 | 0 | 🟢 Low |

## Drift report

| Role | Change detected | Source |
|---|---|---|
| `etl-runner` | `s3:*` added, not in approved baseline | Console edit, 2026-10-02 |
| `api-service` | No drift | — |

## Recommendations

1. **`etl-runner`:** remove 37 unused actions, including `s3:*`; scope `iam:PassRole` to the single ETL role ARN.
2. **`migration-temp`:** delete the role — unused for 180 days and holds 64 actions.
3. **`api-service`:** remove the 3 unused actions; no urgency.

## Summary

12 roles reviewed, 101 granted actions unused in this excerpt, 2 high-risk roles. Apply recommendations in a staging account first and re-run the analysis after the changes.
