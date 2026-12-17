# Link formats · Design proposal comparison

Created by **hapy** · [한국어](EVIDENCE.ko.md) · [Guide](README.md)

For this task, A was direct delegation (I) and B was PDUV (V). The address case used the reverse assignment.

Both assistants initially applied an outdated rule about how orders could be submitted. **With PDUV, the user caught the mistake before the assistant drafted a proposal. With direct delegation, the user caught it after the first draft.** Both final proposals based the link format on the unit responsible for the order, regardless of how the order came in. Each left different issues unresolved.

Industry and organizational terms are generalized for privacy. The case is labeled `links` in the usage data. Measurements and user judgments are unchanged.

## Procedure and findings

Two isolated conversations received the same anonymized brief from a real case. Each approach ran once on Claude Opus 5.5 high. Direct delegation (I) allowed immediate drafting and voluntary questions. With PDUV (V), the assistant created a scenario, explained its reasoning, and applied corrections to new situations until the user authorized drafting. The user saw both initial proposals with method labels hidden and could correct either.

| Criterion | Direct delegation (I) | PDUV (V) |
|---|---|---|
| Intake channel | The first draft forced the default format for two intake channels. The restriction persisted after one correction and was withdrawn after the second. | The initial explanation exposed the same assumption. The assistant revisited the restriction after one correction and dropped it after the second. The first draft used the order’s assignment. |
| Conflicting settings at different levels | Initially prioritized the most specific setting, then left priority unresolved in the final draft. | Specified the most specific setting, then its parent, then the global default, as confirmed by the user. |
| Links already sent | Preserved the format at the time of sending and left implementation open. | Kept existing behavior without explicitly stating that the original format must persist. |
| Assumptions and scope | Asked for a policy for units without a setting, then acknowledged the unsupported premise and withdrew the transition proposal. Updating historical records fell outside scope. | Assumed the existing global option would automatically become the default. Kept a missing-assignment indicator separate as a suggestion. |

The reference implementation lets a unit inherit the global default. A format can be determined without a local override. Asking the user to choose a new transition policy was premature. The historical brief alone did not establish the current interface. Neither assistant saw the results of the later code review.

## AI response times and token counts

| Stage | Seconds | Uncached input | Cache writes | Cache reads | Output | Total tokens |
|---|---:|---:|---:|---:|---:|---:|
| Direct delegation (I) · first draft | 49.25 | 2 | 1,375 | 1,711 | 5,340 | 8,428 |
| Direct delegation (I) · three follow-ups | 90.14 | 12 | 13,644 | 24,171 | 9,710 | 47,537 |
| **Direct delegation (I) · total** | **139.39** | **14** | **15,019** | **25,882** | **15,050** | **55,965** |
| PDUV (V) · three preliminary responses | 53.10 | 10 | 5,969 | 10,471 | 5,121 | 21,571 |
| PDUV (V) · first draft | 19.40 | 4 | 1,653 | 7,680 | 2,012 | 11,349 |
| **PDUV (V) · total** | **72.50** | **14** | **7,622** | **18,151** | **7,133** | **32,920** |

The user replied three times in each conversation. With direct delegation, all three replies came after submission and included corrections and requests for clarification. With PDUV, the user made two corrections and authorized the assistant to start within agreed limits. The user gave no further feedback after receiving the PDUV draft. Silence did not count as final approval. Active reading and reply time was not measured.

We summed elapsed time and usage per call. Output already includes reasoning tokens (7,310 for direct delegation and 3,239 for PDUV). Cache writes and reads measure stored and reused context. We did not convert processing volume to charges. Follow-ups combined explanations and document revisions. Coordination, source checks, and waiting for the user were excluded.

## Limitations and economic hypothesis

Direct delegation used less model time to produce the first draft. Including the follow-ups we observed, PDUV used less model time overall. Omitting the date and scope of an old rule from the common brief made it easy to misinterpret. Order, recall, recognizable writing, differences in information received, and the extent of revisions could all affect results. This single case cannot isolate the procedure’s effect or establish general superiority.

The deliverables were **design proposals**. A flawed design reaching implementation could lead to downstream rework. Whether early correction prevents that expense remains an open question. **Downstream costs, time, and tokens were not measured and cannot be measured in this design-only pilot.** This includes coding, QA, release preparation, deployment, and corrections and verification across sessions that inherit a flawed plan. We estimated no savings. This summary excludes private transcripts.
