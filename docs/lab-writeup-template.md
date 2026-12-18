# Lab write-up template

Use these sections to expand an activity's README after working through the lab. Replace the prompts with observations from your actual work. Keep unperformed checks explicitly marked as pending.

## Goal and requirements

Describe the problem, the activity source, and the required behavior. Explain any changes you made to the provided scenario.

## Environment and topology

Record the Packet Tracer version and device models used. Add a topology screenshot in an `images/` subfolder beside the activity, then link it from the lab README.

| Device | Interface | Address / prefix | VLAN / role |
| --- | --- | --- | --- |
| To record | To record | To record | To record |

## Configuration and decisions

Explain the key configuration choices and why they meet the requirements. Include relevant command excerpts and link to the complete device exports.

To capture those exports:

1. Open each configured router or switch CLI in Packet Tracer.
2. Display its running configuration and copy the complete output, including all paginated sections.
3. Save one plain-text file per device in a `configs/` subfolder, using names such as `r1-running-config.txt` and `s1-running-config.txt`.
4. Remove passwords, secrets, and other sensitive values from the exported copy before sharing it. Clearly mark any redactions.
5. Link each export from the lab README. Record host addressing separately when relevant.

## Verification

Include both successful traffic and traffic that should be blocked when the lab requires filtering. For redundancy labs, record behavior during a failure as well as normal operation.

| Check | Expected result | Observed result | Evidence |
| --- | --- | --- | --- |
| To record | To record | Pending | To attach |

Attach command output or screenshots that support each result. Record actual outcomes, including failures.

## Troubleshooting

For each issue, describe the symptom, the checks you performed, the cause, the fix, and the result of the retest. If no issue occurred, say so.

## Lessons learned

Explain what you learned, any remaining limitations, and what you would change in another attempt.

[Back to the lab index](../labs/README.md)
