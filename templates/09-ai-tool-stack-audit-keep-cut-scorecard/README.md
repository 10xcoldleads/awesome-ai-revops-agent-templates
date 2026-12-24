# 7-Day AI Tool Stack Audit (Keep / Downgrade / Cut Scorecard)

Start with the last AI subscription you renewed. Which recurring task would fail if you lost the paid seat tomorrow? Run that task on the free tier or in a tool you already pay for. Time it until someone can use the result.

Founders, RevOps teams and AI builders can use this pack to decide which seats to renew, move or cancel before the next invoice.

1. Download the [interactive scorecard](scorecard.html) and open it in a browser. Choose **Clear Examples**, then **Add Tool** for each seat. Export before closing or refreshing. Edits stay in the open tab.
2. Use the [two-page A4 worksheet](ai-tool-stack-audit.pdf) for a team review. Print another copy of page 2 for each additional group of six seats.
3. For a script or spreadsheet, start with the [JSON fields, rules and examples](stack-audit-scorecard.json). All **Example Data** is synthetic. It represents no actual bills or client results.

## Day 0 | Inventory every seat

Reconcile invoices with the card statement, app admin pages and individual expense reports. Enter the original monthly USD cost per seat. Divide an annual charge by 12. Enter a shared flat fee once. Record owner, next renewal, cancellation deadline and the recurring task in Notes.

Write down what a passing result looks like before you time it. For a pipeline export, check that every expected deal ID appears once, stage names match the source and the amounts reconcile. Save a paid run and its time for comparison.

## Days 1 to 5 | Run the same work twice

Pause non-core subscriptions or switch them to free after checking export and access rights. If a change would interrupt production, use a separate free account with test inputs. Keep the paid path available for rollback.

1. Run the same input through the fallback and the paid tool. Use the same acceptance checks. Time the fallback through acceptance, including manual steps. If it stalls, log the exact limit and try a manual route.
2. Record the paid first-pass time separately. Keep timing all verification, retries, fixes and final review until the output passes. Include time spent by other reviewers. Mark the dependency **Untested** if a comparison is incomplete.
3. Sum the week's matched runs. **Weekly hours saved** equals (fallback minutes through acceptance minus paid first-pass minutes) / 60. Enter a negative value if the first pass alone took longer. **Weekly rework minutes** includes all paid review and repair time. Count each minute once.
4. **Net weekly hours** equals weekly hours saved minus weekly rework minutes / 60. **Cost per net hour** equals monthly cost × 12 / (net weekly hours × 52). A zero or negative net has no cost per saved hour.

### Our real stack architecture

Check these four layers before renewing a separate wrapper. Mark overlap only after the replacement passes the same checks at the required volume and deadline.

| Layer | Work we route here | What to test |
| --- | --- | --- |
| GrokBot | Delegated browser work, signed-in web workflows and scheduled operations | Can a scheduled export reach the right folder before the handoff? |
| Hermes | Local hub and runtime for specialist agents | Can the hub route a file to the right specialist and return a checked result? |
| Codex | Terminal code changes, deep analysis, audits and independent quality checks | Can a separate review catch a broken field mapping before release? |
| Local scripts | Python for formatting and checks, Playwright for browser steps and Scrapling for extraction | Can the script flag missing fields, reject duplicate rows and produce the required file? |

For a standalone scraper, have GrokBot schedule the run, use Playwright or Scrapling to collect the permitted fields and validate the file in Python. Compare the file with the source. Check who will fix a broken selector before moving the schedule.

## Day 6 | Score every tool

Use four inputs. Calculate net weekly hours, then mark the free-tier blocker, core overlap and workflow dependency. **None** means free passes as is. **Minor Tab-Switch** means an extra step still meets the deadline. **Hard Stop** means the free tier cannot deliver the required result. Mark a task **Required** if dropping it breaks a commitment, **Optional** if it can stop, or **Untested** if evidence is missing.

Apply the first matching rule in order.

| Verdict | Condition | Next action |
| --- | --- | --- |
| Pilot | Dependency is Untested | Name an owner, a pass check and a review date. Hold new spend. |
| Merge | A core layer passed the replacement test | Move the schedule and permissions. Verify the next run before canceling. |
| Cut | Optional task with zero or negative net hours | Save needed files and stop the paid seat. |
| Keep | Free hits a Hard Stop after the checks above | Record the blocked step. If net hours are poor, test another route before renewal. |
| Downgrade | All remaining seats | Switch to free and verify the next handoff. |

**Example Data.** The synthetic meeting writer saves 0.5 hours on first drafts but takes 45 minutes to check. Its net is negative 0.25 hours. The task is optional and has no verified overlap, so the verdict is Cut. A required task with the same timing and a free tier that passes would go to Downgrade.

## Day 7 | Execute and reconcile

- [ ] Confirm each change with its owner. Export needed data and move scheduled jobs before removing access.
- [ ] Cancel Cut and verified Merge seats. Move Downgrade seats to free. Save the confirmation, effective date and next bill in Notes.
- [ ] Enter any extra monthly replacement cost under the row's notes icon. Projected keep spend includes Keep and Pilot at current cost plus replacement costs for the other rows. Free or existing capacity defaults to zero added cost.
- [ ] Subtract projected spend from original spend for net monthly savings. Multiply by 12 for the annualized estimate. Record actual savings separately using the new invoices. A prepaid seat may stay on the bill until renewal.
- [ ] Export CSV or JSON and set a 30-day reminder. Check invoices, missed handoffs and new review time. Reopen any decision whose replacement failed.

By ClawRevOps AI

Released under the [MIT License](../../LICENSE).
