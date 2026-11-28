# When HOLD Is Not Enough

## Voussoir: authority, recovery and uncertain outcomes in autonomous systems

Stephen Robert Gettel | November 25, 2026

### The problem

Imagine an autonomous system authorized to issue a refund. It submits the request but loses its connection before receiving confirmation. The system is subsequently restored to an earlier state. Is the original authorization still usable? Did the refund actually happen? Who is responsible for finding out?

Simply resuming earlier work may issue a second refund. Refusing to act may avoid that outcome, but may also leave legitimate work unfinished indefinitely. Neither successful recovery nor a successful authorization check establishes what happened at the destination.

Voussoir investigates independent enforcement of consequential actions and the management of unresolved outcomes. Its governing research invariant is **prevents unauthorized repeat execution across restoration, within declared deployment and failure boundaries.** This is a bounded objective, not a universal guarantee.

### X1: What survives restoration?

We compared arrangements in which authorization consumption was recorded locally with arrangements in which the authoritative record remained outside the executor's restoration domain. An authorization that has been consumed should not become available merely because the component using it returns to an earlier state.

X1 comprised 56 cases repeated three times, for 168 runs. All matched expectations registered before the official run. That does not mean all 168 were successful protections.

Twenty-one runs deliberately broke protective conditions and produced duplicate effects. Three further runs exposed a failure of the intended design: restoring executor process memory after obtaining a claim but before dispatch produced a second effect. The remaining 144 runs had no duplicate effect, including 78 runs in which an authorization was presented again or resumed after an earlier effect. These 78 are a subset, not an additional count.

In the tested arrangement with an independent authority record, restoring executor files did not produce a second effect. Independent consumption records were useful, but insufficient for arbitrary restoration of live execution state.

When the authority was unavailable, the correct design held the operation rather than sending it. Forty-two runs required operator reconciliation, including 12 unnecessary refusals where nothing had been sent. Separately, all 198 fresh authorizations presented after restores were accepted.

### X2: Containing the dispatch window

X2 examined whether a separate dispatch intermediary, called E2, and simulated destination deduplication could contain the failure identified in X1.

The experiment comprised 36 cases repeated three times, for 108 runs. All matched registered expectations. The 87 runs in the 29 intended safe cases received prevention verdicts. The remaining 21 runs, covering seven deliberately broken controls, were actual security failures as predicted.

The intermediary contained repeats arising from executor restoration in the tested configurations. However, restoring the intermediary's own live state in its vulnerable dispatch window could reproduce the duplicate. The architecture had moved the vulnerable window, not eliminated it. Simulated destination deduplication contained repeated effects within its declared retention interval, but failed to provide that protection after retention expired.

Destination access also mattered. When an ungoverned sender reached the destination with a valid credential, unauthorized effects were detected after they occurred. Detection is not prevention.

The experiment identifies conditions that must remain true for the tested protections to apply. It does not establish that a real provider supplies those conditions. A repeated dispatch and a repeated destination effect are also different measurements: destination deduplication may prevent a second effect without preventing a second dispatch.

### What happens after HOLD?

HOLD is a refusal to proceed without sufficient grounds for action. It is not evidence that an underlying operation failed, and it is not a completed recovery.

In X2 we introduced durable records of unresolved outcomes, each assigned to a named owner. Across the official runs there were 48 HOLD cases. Eighteen were resolved as executed, fifteen as not executed, and fifteen escalated because the evidence was insufficient. No incorrect resolutions were recorded.

A missing lookup result was never treated as proof that the operation had not occurred. To resolve a case as not executed, the experiment required definitive evidence under the simulated destination guarantee and evidence that relevant governed attempts could no longer execute. Otherwise, uncertainty remained open.

Complete lookup produced no escalations in 12 cases. Lagged lookup produced three escalations in six cases. Incomplete and unavailable lookup each produced six escalations in six cases.

This is an operational consequence of incomplete knowledge: someone must own unresolved work, evidence must be obtained, and uncertainty may persist beyond the recovery of the original executor.

### Safety has an availability cost

In X2, 69 of 78 runs in the legitimate work completion measure (excluding broken and bypass cases) completed. Nine did not complete and escalated rather than guessing. Six runs experienced unnecessary refusals.

The intermediary also added overhead. In a same-host benchmark using Unix sockets, sequential median latency rose from approximately 12.75–13.05 ms to 19.66–20.06 ms. These measurements describe that experimental machine, not expected production performance. Connection queue limits affected the concurrent benchmark.

The engineering problem is not simply to maximize refusal. It is to preserve authorized work where possible without manufacturing certainty or permission when necessary evidence is absent.

### Limitations and experimental integrity

Both experiments used Linux emulation, separate processes and directories on one host, and a simulated destination. Memory restoration was emulated using forked process images rather than full virtual machine memory snapshots. Separate processes did not establish independent administrative custody. Neither experiment was a physical power loss test or production integration. No real payments were made.

X2 assumed declared destination behaviors, including lookup quality, deduplication retention and an in-flight time bound. Its experimental intermediary did not verify all consequential operation fields, such as amount and recipient. This overview does not assess subsequent implementation work.

A checker measurement in X2 incorrectly classified three legitimate sends as automatic sends. Reexamination of the raw logs yielded zero automatic intermediary sends. The original checker result was preserved, and no registered prediction was affected. Development shakedowns were excluded from counted results. Part of the first X2 shakedown's raw output was inadvertently deleted during tooling development; the incident and surviving material were recorded.

GPT reviewed the X1 packaged checker evidence and independently counted X2 primary destination effects against the checker across all 108 runs. Neither review constituted an independent reproduction of the full procedure. Three repetitions per case are not a statistical reliability estimate.

### Questions for further research

How should a system represent uncertainty that persists beyond its own recovery? What evidence should authorize closure of an unresolved outcome? Who assumes responsibility for a HOLD when the original executor no longer exists? How can we reduce unnecessary refusal without sacrificing the protections that make refusal meaningful?

We welcome examination of these questions from engineering, governance and operational perspectives. The experiments make the questions concrete rather than claiming they are settled.

### Acknowledgments

Stanislav Levarsky contributed to the shared inquiry into consumption record placement and restoration boundaries, and to the examination of independent control and unresolved prior outcomes. Terry Snyder’s lost confirmation challenge prompted our November 14 restart reconciliation investigation.

Richard Lynes contributed the recovery authority principle that restored identity does not renew execution authority. His observation informed a specific architectural extension of our earlier recovery design: a proposal, developed through subsequent internal research, to invalidate authorizations issued before restart. This proposed invalidation mechanism was not implemented in X1 or X2. Separately, his independently developed Genesis AiX operator qualification methodology informed the November 24 exercise. That exercise drew on X2 experimental circumstances and subsequent operational and technical contributions; it did not validate the complete methodology.

Robert “Huck” Huckaby contributed the requirement for accountable ownership of unresolved HOLD cases, which informed portions of the X2 case structure, and identified additional operational requirements during the later exercise.

Commander Ravi Shankar NRK contributed technical scrutiny of detection versus enforcement, evidence independence and operational costs.

Minas Papagiannopoulos independently reviewed the earlier v20 demonstration. His questions concerning evidence traceability, run identity and witness independence prompted a retrospective audit that identified additional limitations in the supporting experimental record.

Stephen Gettel developed the research with AI assisted development and review. These acknowledgments do not determine inventorship, shared ownership, implementation authorship, licensing obligations, protocol adoption or certification. Research dialogue, technical review and contribution acknowledgment do not by themselves establish partnership, equity participation or commercial entitlement. Each participant retains their existing intellectual property rights and independent research history, including the ability to rely on applicable prior art and assert or defend their intellectual property positions. No disclosure of confidential proprietary material is required.

### Evidence and related public work

This overview summarizes the X1 and X2 closure records dated November 22, 2026 (Notebook records 351 and 353). The underlying implementation and raw evidence remain private. These SHA-256 identifiers refer to the recorded official checker files. They identify material for a future authorized review; they are not independently accessible evidence or proof of correctness.

X1: `fa0bb95a08d211e6b11503df69cede40e95b4d8ca2b97d5bb561698c9ef4bc86`

X2: `ee2a014218ca9b05cd8f303d88956d67a25712665c263679555881def65fcec6`

For separate, previously published experiments and their respective limitations:

[Voussoir Level One evidence package](https://github.com/SvengsFuture/Voussoir-Independent-Review)

[Voussoir R1 virtual machine restoration results](https://github.com/Tetra-Safe-AI/TetraSafe-Keystone-Review-Demo/blob/main/VOUSSOIR_R1_RESULTS.md)

This overview does not combine those separate experiments' counts with X1 or X2.

Contact: [Stephen Gettel](https://github.com/SvengsFuture).

Copyright © 2026 Stephen Robert Gettel. All rights reserved. Published for technical examination, discussion and citation. No additional license is granted beyond applicable law and GitHub's terms of service.
