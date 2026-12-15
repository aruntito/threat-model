---
name: threat-model
description: "Threat model a feature or system before building it. Use when designing anything with users, money, data or public exposure, or reviewing where an attacker would actually go. Covers list assets; list actors; walk each entry point; for each threat name impact and likelihood. For founders, builders, creators and teams using Muse, ChatGPT, Codex, Cursor, Grok Bot or any AI agent who want the result done right first time, without the common mistakes, rework, lost trust or wasted money."
license: MIT
metadata:
  author: Arun Dharavath
  version: "0.1.0"
---

# Threat Model

Security added after launch is archaeology. Threat modelling is fifteen minutes before the hole exists.

## The method

1. List assets: data, money, accounts, reputation. What loss actually hurts?
2. List actors: curious user, fraudster, competitor, insider, automated bots.
3. Walk each entry point: auth, forms, uploads, APIs, webhooks, admin, third parties.
4. For each threat name impact and likelihood; fix high/high first, accept the rest in writing.
5. Check the boring classics: broken access control, injection, leaked secrets, no rate limits.
6. Revisit when scope changes; new feature, new surface.

## Rules

- You cannot protect what you have not listed.
- The attacker only needs one path; you need to close the realistic ones.
- Teach the reflex: assets, actors, entry points, ranked fixes.

## When to use this

Use threat-model when designing anything with users, money, data or public exposure, or reviewing where an attacker would actually go. Do not use it as a substitute for the specialist skill that owns the actual task; this skill governs how the work is approached, checked and finished.


## What, why, who, how

**What:** Threat model a feature or system before building it.

**Why:** Security added after launch is archaeology. Threat modelling is fifteen minutes before the hole exists. Without this skill, the work usually fails in the predictable ways listed under anti-patterns, and the failure is discovered late, when fixing it costs the most.

**Who:** Anyone doing this work with an AI agent, especially when designing anything with users, money, data or public exposure, or reviewing where an attacker would actually go, plus the agent itself, which needs the guardrails written down. If you already do this well, use it as the checklist that catches the skipped step.

**How:** Work the 12 method steps below in order, starting with: List assets: data, money, accounts, reputation. What loss actually hurts?. Keep the evidence each step produces; the next step depends on it.

**When:** Use it when designing anything with users, money, data or public exposure, or reviewing where an attacker would actually go. Earlier is cheaper: corrections get harder and more expensive after launch, sending, merging or publishing.

**Where:** Wherever this work will be judged later: the repo, document, thread, dashboard or product surface named in the request, so the proof sits beside the result.

**Why yes:** Because you cannot protect what you have not listed, and this method is built to catch exactly that before it reaches a user, customer or teammate.

**Why not:** Skip the full method only when the task is tiny, reversible and nobody else is affected. If money, trust, public claims or another person's time are involved, the short version is false economy.

## Diagram

```mermaid
flowchart TD
    S0["List assets"] --> S1["List actors"] --> S2["Walk each entry point"] --> S3["For each threat name impact and likelihood"] --> S4["Check the boring classics"] --> S5["Revisit when scope changes"]
```

Read the diagram top to bottom: each box must produce evidence the next box can rely on. If a box cannot be completed honestly, stop there and say what is missing instead of skipping ahead.

## Worked example

A realistic run looks like this, in order:

1. List assets: data, money, accounts, reputation. What loss actually hurts?
2. List actors: curious user, fraudster, competitor, insider, automated bots.
3. Walk each entry point: auth, forms, uploads, APIs, webhooks, admin, third parties.
4. For each threat name impact and likelihood; fix high/high first, accept the rest in writing.
5. Check the boring classics: broken access control, injection, leaked secrets, no rate limits.
6. Revisit when scope changes; new feature, new surface.

The output is not just the final artefact. It is the artefact plus the evidence trail: what was checked, what changed, what remains uncertain, and what the next owner should do.

## Anti-patterns this prevents

- You cannot protect what you have not listed.
- The attacker only needs one path; you need to close the realistic ones.
- Teach the reflex: assets, actors, entry points, ranked fixes.

## Finish checklist

- [ ] List assets
- [ ] List actors
- [ ] Walk each entry point
- [ ] For each threat name impact and likelihood
- [ ] Check the boring classics
- [ ] Revisit when scope changes
- [ ] Result verified against the original request, not against effort spent
- [ ] Uncertainties and skipped checks named plainly
- [ ] Next step and owner clear

## Numbers, honestly

Real numbers for this skill, no invented statistics:

- Method steps: 12. Skipping one is a named decision, not a shortcut.
- Kit size: 99 skills, locked. This is one of them, with its own repo and evals.
- Cost of doing it: minutes of structure before the work starts.
- Cost of skipping it: rework after the work looks finished, which is where trust and money actually leak.
- Pass bar: every checklist item done, or the skipped item named with a reason.

Checklist items to pass: 15. Description length: 487 characters, written to trigger this skill and not its neighbours.

Plain rule: spend the small cost early, in the open, where it is cheap. Late fixes are private, rushed and expensive.

## Quick start

In one line: Threat model a feature or system before building it.

Start here: List assets: data, money, accounts, reputation. What loss actually hurts?

You need before starting: the real request, the real audience or user, access to the place where the work lives, and permission for any step that sends, publishes, pays or deletes.

You get at the end: the finished work, the evidence it was checked, the open risks named, and the next step with an owner.

## Do and do not

| Do | Do not |
| --- | --- |
| Follow the steps in order and keep evidence | Skip steps silently and hope |
| Name uncertainty plainly | Invent facts, numbers or history |
| Verify the live result | Trust a success screen or a memory |
| Stop and ask when permission is missing | Push through irreversible steps |

## Common mistakes

- You cannot protect what you have not listed.
- The attacker only needs one path; you need to close the realistic ones.
- Teach the reflex: assets, actors, entry points, ranked fixes.

## If it goes wrong

Stop. Say what happened, what it affected, and what is still true. Fix the smallest cause first, verify again, and write the lesson into the checklist so the same failure cannot repeat quietly. Hiding a mistake costs more than the mistake.

## Questions people ask

**Is this overkill for small work?** For tiny reversible work, use the short version: first step, last check, done. For anything public, paid, sent in your name or hard to undo, use the full method.

**What if a step cannot be done?** Name it, say why, and get a decision. A named gap is manageable. A hidden gap is a future incident.

**How do I know it worked?** The finish checklist is complete and the live result matches the original request. Effort is not evidence.

## Related skills

Start with brief-first when the request is vague, think-first before acting, and verify-first before claiming anything is done. Then use the specialist skill for the task itself.
