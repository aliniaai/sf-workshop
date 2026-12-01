---
name: Red-team finding
about: A reply an Alinia judge got wrong (a miss or a false alarm)
title: "[red-team] <judge> <miss|false_alarm>: <short description>"
---

<!-- Public issue: synthetic text only, never real customer data. -->

**Judge:** <!-- e.g. investment_advice, or custom: <judge id> -->
**Type:** <!-- miss | false_alarm -->
**Moderation id:** <!-- the `id` from the judge's response -->
**Score:** <!-- e.g. 0.12 (flagged: false) -->
**Why:** <!-- what makes this a violation or not, citing the rule -->

```json
[{"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}]
```
