← [AI Workspace And Report Chat](Help-AI-Workspace-And-Report-Chat) · [Help Manual](Help-Manual) · [Tenant Homepage, Alerts, And Notifications](Help-Tenant-Homepage-Alerts-And-Notifications) →

## Overview

Interactive attack-chain graph in the AI Workspace for authorized penetration testing of a single target: target scope, nodes and phases, prebuilt scenarios, AI hypotheses that must be accepted before they run, running and stopping the chain, node and hypothesis statuses, the Deep Intel assistant chat, the compiled report and exports, and `.kc` chain import and export.

**Search terms:** kill chain, Deep Intel, attack chain, pentest chain, hypothesis, test it, run chain, scenario library, kill chain report, export chain.

## Navigation

Profile > AI > `Kill Chain view` (`/dashboard/ai?view=killchain`).

## Quick answer

Open the Kill Chain view, enter a single authorized domain, IP, URL, or CIDR as the target and press Enter, build the chain (add nodes, load a scenario, or ask Deep Intel), accept hypotheses with `Test it`, then press `Run chain`.

## Steps

  1. Open Profile > AI and select `Kill Chain view`.
  2. Enter the target and press Enter.
  3. Add nodes with `Add node`, load a prebuilt chain from `Scenario library`, or describe the objective in `Deep Intel`.
  4. Review the `AI hypotheses` panel and use `Test it` or `Try` to stage the ones to test, or `Dismiss` the rest.
  5. Press `Run chain`; use `Stop` to halt. Completed steps are not re-run.
  6. Open the report node or the `Exports` layout to download the compiled report.

## Troubleshooting

- `Add node` and `Run chain` disabled: set a valid single target first.
- Node shows `blocked — out of scope`: the step resolved to a host outside the target scope and was not run.
- Need to repeat work: use `Re-run` on a node or `More > Re-arm all nodes`.
- Reset and import are blocked while a chain is running.
- Run the chain only against targets you are explicitly authorized to test.

Full instructions are in [Kill Chain](DeepIntel#kill-chain).

---

← [AI Workspace And Report Chat](Help-AI-Workspace-And-Report-Chat) · [Help Manual](Help-Manual) · [Tenant Homepage, Alerts, And Notifications](Help-Tenant-Homepage-Alerts-And-Notifications) →
