---
name: astra-loop
description: Use when the user says "astra loop".
---

# astra-loop

Follow the `sol-loop` skill, but use OpenAI's latest GPT Astra model at high
reasoning effort as the reviewer. Read every mention of Sol there as Astra.
The budget, Aikido rules, review brief, and finish rules are the same.

In T3 Code, find the latest Astra with `orchestrator_capabilities` and set the
reasoning effort explicitly in `target.options`, because its default can be
low. Use the same model and effort in every round.

If Astra is unavailable or out of quota, tell the user. Do not fall back to
Sol or another model.
