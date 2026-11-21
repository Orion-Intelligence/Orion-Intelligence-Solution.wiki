← [Social Monitoring and Browser Sessions](Help-Social-Monitoring-and-Browser-Sessions) · [Help Manual](Help-Manual) · [AI Workspace And Report Chat](Help-AI-Workspace-And-Report-Chat) →

## Overview

Compares a reference (authentic) profile with a candidate (suspected) profile, on the same or a different platform, and reports an impersonation-risk score, a same-person likelihood score, both profiles side by side, and the evidence behind the scores.

**Search terms:** identity resolution, impersonation, fake account, copycat profile, compare profiles, same person, impersonation risk.

## Navigation

Social Intelligence > Identity Resolution (`/dashboard/identity-resolution`).

## Steps

1. Enter the reference profile URL and the candidate profile URL. Each field confirms the detected platform and handle.
2. Use the swap control if the two were entered the wrong way round.
3. Select **Compare Profiles**.
4. Read the **Verdict**: each score is `Low` below 40, `Moderate` from 40, and `High` from 70.
5. Compare the accounts in **Side-by-side Profiles** and review each signal in the **Structured Evidence Matrix**.

## Troubleshooting

- Compare button disabled: both URLs must be profile links on supported platforms, and they must be two different accounts.
- Link rejected: use the profile URL, not a post, video, pin, subreddit, or search link.
- Fewer signals than expected: profile pictures or fields that cannot be collected are skipped.
- Scores are indicators from public metadata, not legal identity verification. Full instructions are in [Identity Resolution](Graph-Investigation-Modules#identity-resolution).

---

← [Social Monitoring and Browser Sessions](Help-Social-Monitoring-and-Browser-Sessions) · [Help Manual](Help-Manual) · [AI Workspace And Report Chat](Help-AI-Workspace-And-Report-Chat) →
