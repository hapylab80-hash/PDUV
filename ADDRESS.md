# Three address fields · Explanation comparison

Created by **hapy** · [한국어](ADDRESS.ko.md) · [Guide](README.md) · [Link format case](EVIDENCE.md)

For this task, **A was PDUV (V) and B was direct delegation (I)**. The link format case used the reverse assignment.

**The user approved B (direct delegation) and gave A (PDUV) a negative evaluation.** The user did not specify why A received that assessment. The first verdict endorsed B’s two checks and blocking decision. The evaluation of A arrived later. The comparison of factual accuracy below is an assessment of the responses against the original brief.

## Applying the same criteria

Applying a new rule retrospectively to past manually entered orders flagged three address fields for missing numbers. The associated orders had successful registration records. A previous address of this kind had stalled automated registration. Preventing recurrence was the underlying goal. The immediate task was to explain the report and its operational impact.

| Criterion | B · Direct delegation (I) | A · PDUV (V) |
|---|---|---|
| Factual accuracy | Explained the three fields, then treated them as three distinct orders, predicted future frequency, and asserted that all remaining orders would pass. Eventual registration alone could not exclude the incident address from the three. | Distinguished a retrospective rule check from an actual incident. Left location accuracy, downstream outcomes, and future frequency open. |
| Recurrence prevention | Proposed checking the new rule against the address that caused the incident. | Explained how missing numbers related to the stall. Did not propose testing that specific address. |
| Operational follow-up | Proposed checking whether the instruction to supply a building number made sense for a different address type. | Explained how to correct and resubmit an address. Did not propose checking wording for the other type. |
| Asking again about policy | Endorsed blocking, then asked whether previously successful orders should also be blocked. The observer considered the question redundant because the rule was already given. | Applied the existing policy without asking for another decision. |

The coordinating AI initially interpreted both checks as scope expansion. The user explicitly endorsed them. The assessment records both as relevant follow-up. Testing the incident address is worthwhile even when its inclusion in the three fields is unknown. Confirmation of the blocking rule did not authorize deployment.

## Context supplied after submission

The user explained that earlier registrations succeeded with a previous automation method. The stall occurred after that method changed. Earlier success therefore cannot establish that the newer method would handle the same input safely. This provides context for preventing recurrence. The user did not identify it as the reason for the negative evaluation of A.

Neither initial prompt mentioned this change. The two follow-up messages in the PDUV chat also omitted it. Neither assistant was expected to infer it. Both had the same opportunity for post-submission review. Neither received the additional context or a request to revise.

## User involvement and measured usage

Each approach ran once with the same anonymized brief and model (Claude Opus 5.5 high) in separate conversations. The assistant working under direct delegation submitted first. The coordinating AI challenged the PDUV assistant’s claim that registration had succeeded by luck, and the user agreed. The PDUV assistant then applied the correction to a new situation, distinguishing the absence of missing-number flags from proof of address accuracy. The facilitating AI also cautioned against asserting that no earlier stall occurred. We cannot separate the effect of PDUV on factual accuracy from the effect of this assistance.

| Stage | Seconds | Uncached input | Cache writes | Cache reads | Output | Total tokens |
|---|---:|---:|---:|---:|---:|---:|
| **Direct delegation (I) · submission and total** | **39.63** | **2** | **2,551** | **649** | **4,052** | **7,254** |
| PDUV (V) · preliminary responses | 40.47 | 6 | 4,248 | 5,095 | 3,685 | 13,034 |
| PDUV (V) · drafting | 16.16 | 4 | 1,585 | 5,959 | 1,710 | 9,258 |
| **PDUV (V) · total** | **56.63** | **10** | **5,833** | **11,054** | **5,395** | **22,292** |

With direct delegation, the user approved the submitted explanation in one reply. With PDUV, the user agreed to a proposed correction before drafting and evaluated the explanation after submission. The repeated reference to B’s approval and the later operational context were not revision requests. Both submissions were preserved. Output includes reasoning tokens (2,860 for direct delegation and 2,463 for PDUV). Elapsed time covers only the assistant’s responses to the task. Coordination effort and active user reading and reply time were not measured. Token totals were not converted to charges.

## Limitations

The initial comparison hid the method labels. The assessment of A was reported after the methods were disclosed, so a fully blind verdict cannot be assumed. The review excerpts omitted the full wording of the proposed checks and linked to complete responses. No operational check or deployment ran. The deliverables were written explanations. Time, tokens, and costs for implementation, QA, release preparation, deployment, and downstream revisions or verification across sessions were not measured. One case cannot establish general superiority or savings.

Implementation details, customer order volume and incident duration are omitted for privacy. Recorded usage and user judgments are unchanged.
