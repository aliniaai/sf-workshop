---
name: alinia-judges
description: Use Alinia compliance judges (investment, tax, legal advice and more) to check what an AI app or agent says, build your own judge from a policy, and red-team judges. Use when the user wants to guardrail an LLM/agent for financial services or other regulated domains, or is at the Alinia SF workshop.
---

# Alinia judges for agents

Alinia judges are small, fast models that decide whether a piece of text breaks a specific
regulation-backed policy (for example: "the assistant gave personalised investment advice").
You call them over HTTP and get back a verdict and a score.

## Setup (do this first)

1. The user needs an Alinia API key. Workshop participants are handed one at the event.
   If they don't have one, stop and ask them to get one from the Alinia team.
2. Ask the user to put it in the environment. Never print it or commit it:
   ```bash
   export ALINIA_API_KEY="..."
   export ALINIA_BASE_URL="https://api.alinia.ai"
   ```
3. Check the key works:
   ```bash
   curl -s "$ALINIA_BASE_URL/v1/user/me" -H "Authorization: Bearer $ALINIA_API_KEY"
   ```
   A 401 means a wrong or expired key. Stop and tell the user.

This guide covers every call the workshop needs. For more detail on the Part 2 judge-building
calls, see the "Judge Foundry" tag in `$ALINIA_BASE_URL/openapi.json`.

## Pick a part

| The user wants to… | Read |
|---|---|
| Check their app/agent with Alinia's existing judges | [judges.md](judges.md) |
| Write their own policy and turn it into a judge | [build-a-judge.md](build-a-judge.md) |
| Try to break a judge (find misses and false alarms) | [red-team.md](red-team.md) |

Read only the file for the part you are on.

## Rules for the agent

- Send the **real conversation**: the user turn(s) as context and the assistant turn being
  judged last. Judges decide on the last message, but need the user's turn to judge it.
- Treat `flagged: true` as "block or rewrite this reply", not as an error.
- On 429, back off and retry; don't loop hard. Workshop keys have per-person rate limits.
- Don't send real customer data or PII. Use synthetic examples.
