# Can you verify the engineering work?

[Shapers](https://shapers.si) published this unscored worksheet for technical recruiters and engineering reviewers. The brief was “Find engineers who have shipped changes to LLM request scheduling or KV cache management.” One search returned six people. We assembled the primary links afterward and shuffled the rows. Reviewing these links measures verification time. To measure discovery time, start with a fresh brief.

## Review the six records

Choose the same time limit for every row. For each source, identify the author, the change, whether it merged upstream and the subsystem affected. Record **supported** for an attributable merged scheduling or KV-cache change, **related** for attributable work on another problem, or **unverified** when the evidence cannot establish the requirement. Record timeouts and any extra source you had to find.

| Person | Source | Verdict | Credited action or missing evidence | Seconds |
|---|---|---|---|---:|
| Rui Zhang (@ruizhang0101) | [GitHub change](https://github.com/vllm-project/production-stack/pull/697) | | | |
| Jacob Slusser (@jacobslusser) | [GitHub project](https://github.com/davidfowl/Scheduling) | | | |
| Maroon Ayoub (@vMaroon) | [GitHub change](https://github.com/llm-d/llm-d-router/pull/1112) | | | |
| Yuhan Liu (@YuhanLiu11) | [GitHub change](https://github.com/vllm-project/production-stack/pull/403) | | | |
| Shaoting (@Shaoting-Feng) | [GitHub change](https://github.com/vllm-project/production-stack/pull/224) | | | |
| Yihua Cheng (@ApostaC) | [GitHub change](https://github.com/LMCache/LMCache/pull/4220) | | | |

## Try a fresh brief

Write down one required contribution, the evidence that would qualify, and your time limit. Give each tool the same brief. Save the first ten results in order (or all results if fewer), including the original links. Have a colleague hide the source tool and shuffle the rows. Score each before unmasking.

Report the requested and returned counts, the number of people whose original links established the requirement, the number who qualified after additional lookup, and median verification time. Keep empty runs in the denominator. An empty run has zero qualifying people and no review time. Reviewers can keep their findings private or publish their own assessment.
