## Description:

ai-slop-check is an offline AI-writing detector for Chinese content. It scans text for tell-tale AI patterns (em-dash overuse, fake-precision numbers, buzzwords, empty lyricism, preset negation, high-frequency transition words, chat residue, Markdown paste leftovers, fence-sitting formulas, verb-object triple parallelism, front-loaded modifiers, zero direct quotes, punctuation monotony, etc.) and flags suspicious spots for human review. Rules live in a YAML file rather than code, so the detector self-improves as new AI patterns are discovered. It references humanizer (Wikipedia "Signs of AI writing") but adds Chinese-internet-specific patterns the English word list cannot cover.

This skill is ready for commercial/non-commercial use.

## Publisher:

[bonniegeng-max](https://clawhub.ai/user/bonniegeng-max)

### License/Terms of Use:

MIT

## Use Case:

Creators and agent users run this skill before publishing Chinese content (Xiaohongshu notes, WeChat articles, Douyin copy) to catch AI-flavored phrasing that readers instantly recognize as machine-written. It is graded P0/P1/P2 and only flags, never rewrites — the author decides what to change.

### Deployment Geography for Use:

China (Xiaohongshu / WeChat Official Account / Douyin platforms)

## Known Risks and Mitigations:

Risk: Over-flagging legitimate human writing (human authors also use em-dashes and "not X but Y").

Mitigation: P1-level patterns carry thresholds (e.g. buzzwords ×2, preset negation ×3, companion-style short phrases ×2) so a single occurrence does not trigger; P2 items are advisory only. The em-dash rule was downgraded to P2 with a ×3 threshold in v1.2.0 because newer models already use fewer em dashes than humans (per Wikipedia "Signs of AI writing" reclassification and Artificial Analysis / Graphite measurements), and the signal now misfires on humans.

Risk: The rule list is never complete, and AI patterns evolve over time.

Mitigation: Rules live in references/rules.yaml and are maintained weekly via polling; new patterns are appended without touching code.

## Reference(s):

- [Rules](references/rules.yaml)
- [ClawHub skill page](https://clawhub.ai/bonniegeng-max/skills/ai-slop-check)

## Skill Output:

**Output Type(s):** [Guidance, Markdown, Text, Shell commands]

**Output Format:** [Markdown/text guidance plus a scan report from the local script]

**Output Parameters:** [1D]

**Other Properties Related to Output:** [Requires python3 only; the scanner uses the standard library with zero third-party dependencies.]

## Skill Version(s):

1.3.0

## Ethical Considerations:

Users should evaluate whether this skill is appropriate for their environment, review any generated or modified files before relying on them, and apply their organization's safety, security, and compliance requirements before deployment.
