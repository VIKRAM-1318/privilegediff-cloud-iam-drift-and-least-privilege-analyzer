# PrivilegeDiff — Cloud IAM Drift and Least-Privilege Analyzer

> **One-line description:** Compare what your cloud IAM roles are allowed to do with what they actually use, and find the drift and over-privileged roles to tighten.

## The problem

IAM roles accumulate permissions over time. A role created for a one-off migration keeps `*` permissions for years. A policy is edited in the console and never recorded. Nobody notices — until a leaked credential turns a read-only service account into a full-access one.

Least privilege is easy to say and hard to maintain without a regular diff between *granted* permissions and *actually used* permissions. PrivilegeDiff produces that diff, so the cleanup list is concrete: which roles, which permissions, and how much can be safely removed.

## Who it is for

- **Cloud and platform engineers** responsible for AWS / GCP / Azure IAM hygiene.
- **Security teams** doing periodic access reviews or preparing for an audit.
- **Small teams without a dedicated IAM tool** who want a free, repeatable least-privilege check.

## What you get

Using the PrivilegeDiff skill on Agensi, you get a least-privilege analysis for your cloud IAM:

| Deliverable | Format |
|---|---|
| Granted vs. used permissions diff, per role | Markdown table |
| Over-privileged roles ranked by excess permissions | Markdown table |
| Drift report — policies changed outside the approved baseline | Markdown |
| Recommended least-privilege policy per role (permissions to remove) | Markdown |
| Summary: roles reviewed, permissions removable, highest-risk roles | Markdown summary |

The skill works from the IAM policies and usage data you supply. It does not change your IAM policies or access your cloud account directly — it produces the analysis from the inputs your agent gathers. Review every recommendation before applying it.

## Worked example

> **Example only** — the output below is an illustrative worked example, not a real customer result.

An analysis of 12 roles in one AWS account:

| Role | Granted | Used (90 days) | Unused | Risk |
|---|---|---|---|---|
| `etl-runner` | 48 actions | 11 | 37 | 🔴 High — includes `s3:*` and `iam:PassRole` |
| `api-service` | 22 actions | 19 | 3 | 🟢 Low |
| `migration-temp` | 64 actions | 0 | 64 | 🔴 High — unused for 180 days |
| `reporting-reader` | 9 actions | 9 | 0 | 🟢 Low |

**Summary:** 4 roles reviewed in this excerpt; 101 granted actions unused across them. Top recommendation: remove `s3:*` from `etl-runner` and delete the unused `migration-temp` role. The full worked example is in [`examples/sample-output.md`](examples/sample-output.md).

## How to use it

Get the skill on Agensi — **Free**:

👉 **https://agensi.io/skills/privilegediff-cloud-iam-drift-and-least-privilege-analyzer**

1. Open the skill link above and add it to your Agensi agent.
2. Give the agent the IAM policies (or an export) and the usage history for the roles you want reviewed.
3. The agent returns the diff — granted vs. used, drift, and a least-privilege recommendation per role.

## Project structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── SKILL.md
├── CHANGELOG.md
└── examples/
    └── sample-output.md   # Worked example analysis (illustrative only)
```

## Links

- GitHub: https://github.com/VIKRAM-1318
- LinkedIn: https://www.linkedin.com/in/vikram1318
- Agensi creator page: https://www.agensi.io/creators/agensi-io-creators-vikram-r
- Agensi skill: https://agensi.io/skills/privilegediff-cloud-iam-drift-and-least-privilege-analyzer

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Vikram R.
