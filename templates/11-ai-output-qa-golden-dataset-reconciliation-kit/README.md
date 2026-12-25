# Independent AI Output QA and Golden-Dataset Reconciliation Kit

A ledger export can balance even when a debit and a credit have traded places. Check the signed amount on each entry against the original ledger. Asking the worker to run its own totals again can miss the same mistake twice.

Founders, RevOps teams and AI builders can use this kit to test AI output accuracy and verify subagent work before accepting it. The worker that produced the output must never be its only judge.

1. Download the [interactive scorecard](reconciliation.html) and open it in a browser. Choose **Clear Examples**, then **Add Check** for each acceptance criterion. Export before closing or refreshing. Edits stay in the open tab.
2. Print the [two-page A4 worksheet](ai-output-qa-reconciliation-kit.pdf) for a team review. Use another copy of page 2 for each additional group of six checks.
3. Start a script or spreadsheet with the [JSON rubric, rules and examples](qa-reconciliation-kit.json). All **Example Data** rows are synthetic and represent no real bills, accounts, or client outcomes.

## Step 1 | Define a pass before the worker starts

Name the task, input version, intended recipient and required output. Write a pass condition for each check in Notes. Give each criterion a positive whole number of points. Review higher weights first. Weights never change a verdict or a count. Mark **Human gate** Yes wherever someone must approve the handoff.

For a brief with many valid answers, spell out what must survive a rewrite. Can the reader tell who should act and what to do next? Can a reviewer trace every promise to a source? Treat a missing action and a different choice of words separately.

## Step 2 | Choose an independent check

- **Golden dataset.** Save the inputs and known correct answers together. Have someone verify them against the original source, freeze the version and keep the answer key out of the worker's run. Match records by ID. Check missing and duplicate IDs before comparing values.
- **Second-model review.** For work without a single correct answer, pick a different model that did not draft the output. Give it the source material, rubric and finished artifact. Withhold the worker's status and reasoning until the reviewer has recorded its own findings.

### Our real stack architecture

| Layer | Work we route here | Evidence to keep |
| --- | --- | --- |
| Codex | Independent cross-model audits, acceptance checks, code and diff review | The changed line, failed check and expected behavior |
| Hermes | Specialist role boundaries and handoffs | Which specialist produced the artifact and who received it |
| GrokBot | Delegated multi-step and scheduled ops | The scheduled run and the file at its destination |
| Local scripts | Python assertions, Playwright browser verification, Scrapling public text extraction | The failing record, final browser state or cited public passage |

## Step 3 | Record both assessments

Run the worker. Save its output unchanged and enter its self-reported status for each criterion. Run the independent check on that same version. Record the second status separately. Use **Pass** when the evidence meets the requirement, **Fail** when it misses and **Untested** when evidence is missing.

For a subagent brief, give the reviewer this instruction.

> For each criterion, point to the relevant sentence in the draft and the source passage that supports it. Identify anything missing or out of scope. Return a status and the smallest correction needed. If you cannot inspect the source, mark the check Untested.

## Step 4 | Classify the difference

Open the notes icon. Choose **Missing item**, **Wrong value**, **Unsupported claim**, **Format or schema mismatch** or **Scope drift**. Use **None** if you found no difference. Record expected and observed values, the source location and the owner. If several issues affect a check, record all of them and select the type with the highest severity.

- **None** means no observed difference. An unfinished check still needs an Untested status.
- **Minor** means a local correction preserves meaning and downstream use.
- **Major** changes meaning, omits a required result or breaks the handoff.
- **Critical** could expose private data or trigger an irreversible error. Stop use immediately, even if a check is still open.

## Step 5 | Apply the ordered verdict rules

Use the first matching rule. A signed decision belongs in Notes so the original verdict stays visible.

| Verdict | Condition | Next action |
| --- | --- | --- |
| Untested: Pilot | Either status is Untested. | Name an owner and finish the check. |
| Fail: Discrepancy | Severity is Major or Critical, or the statuses disagree. | Trace the difference to the source. |
| Fail: Rework | Both statuses are Fail. | Fix the output and rerun both checks. |
| Hold: Human Gate | Human gate is Yes or severity is Minor. | Get a human decision before release. |
| Pass | Both statuses are Pass, severity is None and human gate is No. | Log the evidence and accept this check. |

**Example Data.** The worker passed the ledger export on the total. The independent check found equal and opposite entries with reversed signs. The Major error takes precedence over the human gate, so the verdict is **Fail: Discrepancy**. In the copy brief, both checks passed. The editor still has to sign off, so the verdict is **Hold: Human Gate**.

## Step 6 | Sign off and keep the failed case

- [ ] Assign every Pilot to an owner with a review date. Keep failed outputs out of the handoff. Correct them and record a fresh run against the same reference.
- [ ] Route each Hold to a human reviewer with the artifact and evidence. Log the reviewer, date, decision and reason. If the reviewer requests changes, rerun both checks on the revision.
- [ ] Release only when each check has passed or a human has explicitly approved its Hold. Export CSV or JSON with the run ID and evidence locations in Notes.
- [ ] Add each failed input and its independently verified correct answer to the next version of the golden dataset. For open-ended work, save the missed requirement and an acceptable response. Replay the case on the next run.

By ClawRevOps AI. The [MIT License](../../LICENSE) link resolves from the template folder in the target repository.
