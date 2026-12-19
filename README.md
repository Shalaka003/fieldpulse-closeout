# Closeout recovery · FieldPulse

**Finish the job once, even offline.** A technician returning to coverage can match their saved checklist to the office copy before a second completion goes through.

[Open the interactive concept](https://shalaka003.github.io/fieldpulse-closeout/) · [One-page proposal](brief.pdf) · [Product reference](https://help.fieldpulse.com/jobs/workflows/clearpath/overview)

![Interactive preview of Closeout recovery](preview.png)

## Try both paths

Start in **Job 4821 · Maple Street**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Match receipt | The office copy now shows the original completion time. The signature stays attached. |
| Compare versions | New scope includes a filter change. Keep the signed copy and ask dispatch to reconcile. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

ClearPath already guides technicians through status actions. I’d shadow five crews and compare device logs with office records to separate unclear instructions from missing confirmation. If guidance is the issue, change the action label first.

## Pilot and rollback

**Primary measure** · Repeat completions per reconnected job

Pilot with two crews for 14 days after proving receipt lookup and duplicate protection. Compare repeat contacts within 24 hours per interrupted closeout against similar crews by connectivity. Watch unresolved jobs at shift end. Stop on one duplicate downstream action and revert to dispatcher reconciliation.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with FieldPulse. No production connections, transactions or live writes.
