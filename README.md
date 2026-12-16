# threat-model

Threat model a feature or system before building it. Use when designing anything with users, money, data or public exposure, or reviewing where an attacker would actually go. Covers list assets; list actors; walk each entry point; for each threat name impact and likelihood. For anyone doing threat model with an AI agent who wants it right first time.

Part of the 99-skill locked kit at [aruntito/skills](https://github.com/aruntito/skills). Works with Muse, ChatGPT, Codex, Cursor, Grok Bot and any AI agent.

## Install

```bash
npx skills add aruntito/threat-model
```

Full kit: `npx skills add aruntito/skills --all`. Each AI installs through its own route, see [PORTABILITY.md](PORTABILITY.md).

## The skill, explained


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

**How:** Work the 6 method steps below in order, starting with: List assets: data, money, accounts, reputation. What loss actually hurts?. Keep the evidence each step produces; the next step depends on it.

**When:** Use it when designing anything with users, money, data or public exposure, or reviewing where an attacker would actually go. Earlier is cheaper: corrections get harder and more expensive after launch, sending, merging or publishing.

**Where:** Wherever this work will be judged later: the repo, document, thread, dashboard or product surface named in the request, so the proof sits beside the result.

**Why yes:** Because you cannot protect what you have not listed, and this method is built to catch exactly that before it reaches a user, customer or teammate.

**Why not:** Skip the full method only when the task is tiny, reversible and nobody else is affected. If money, trust, public claims or another person's time are involved, the short version is false economy.

## Diagram

```mermaid
flowchart TD
    S0["List assets"] --> S1["List actors"] --> S2["Walk each entry point"] --> S3["For each threat name impact and likelihood"] --> S4["Check the boring classics"] --> S5["Revisit when scope changes"]
```

Read it top to bottom. Each box in threat model must leave evidence the next box can trust. Stuck on a box means stop and name the gap, not skip it.

## Worked example

Scenario: you are designing anything with users, money, data or public exposure, or reviewing where an attacker would actually go. A careful run:

1. List assets: data, money, accounts, reputation. What loss actually hurts?.
2. List actors: curious user, fraudster, competitor, insider, automated bots..
3. Walk each entry point: auth, forms, uploads, APIs, webhooks, admin, third parties..
4. For each threat name impact and likelihood; fix high/high first, accept the rest in writing..
5. Check the boring classics: broken access control, injection, leaked secrets, no rate limits..
6. Revisit when scope changes; new feature, new surface..

The output is the threat-model result plus its evidence trail: checked, changed, still uncertain, and what happens next.

## Anti-patterns this prevents

- Ignoring this rule: you cannot protect what you have not listed.
- Ignoring this rule: the attacker only needs one path; you need to close the realistic ones.
- Ignoring this rule: teach the reflex: assets, actors, entry points, ranked fixes.

## Finish checklist

- [ ] List assets: data, money, accounts, reputation. What loss actually hurts?
- [ ] List actors: curious user, fraudster, competitor, insider, automated bots
- [ ] Walk each entry point: auth, forms, uploads, APIs, webhooks, admin, third parties
- [ ] For each threat name impact and likelihood; fix high/high first, accept the rest in writing
- [ ] Check the boring classics: broken access control, injection, leaked secrets, no rate limits
- [ ] Revisit when scope changes; new feature, new surface
- [ ] Result verified against the original request, not against effort spent
- [ ] Uncertainties and skipped checks named plainly
- [ ] Next step and owner clear

## Numbers, honestly

Real numbers for this skill, no invented statistics:

- Method steps: 6. Skipping one is a named decision, not a shortcut.
- Kit size: 99 skills, locked. This is one of them, with its own repo and evals.
- Cost of doing it: minutes of structure before the work starts.
- Cost of skipping it: rework after the work looks finished, which is where trust and money actually leak.
- Pass bar: every checklist item done, or the skipped item named with a reason.

Checklist items to pass: 9. Description length: 352 characters, written to trigger this skill and not its neighbours.

Plain rule for threat model: pay the small cost early and in the open. Late fixes are rushed, private and expensive.

## Quick start

In one line: Threat model a feature or system before building it.

Start here: List assets: data, money, accounts, reputation. What loss actually hurts?

You need before starting: the actual threat model request in writing, who it affects, access to the system or document involved, and permission for anything that sends, publishes, pays or deletes.

You get at the end: the threat model work finished, proof it was checked live, open risks named in plain words, and one clear next step.

## Do and do not

| Do | Do not |
| --- | --- |
| Start with: List assets: data, money, accounts, reputation. What loss actually hurts? | Jump straight to the visible output |
| Name uncertainty plainly | Invent facts, numbers or history |
| Verify the live result | Trust a success screen or a memory |
| Finish with: Revisit when scope changes; new feature, new surface | Call it done on a success screen |

## Common mistakes

- Rushing past step 1 (list assets: data, money, accounts, reputation. What loss actually hurts?) because the output already looks finished.
- Rushing past step 2 (list actors: curious user, fraudster, competitor, insider, automated bots.) because the output already looks finished.
- Rushing past step 3 (walk each entry point: auth, forms, uploads, APIs, webhooks, admin, third parties.) because the output already looks finished.

## If it goes wrong

Stop before the damage spreads. For threat-model, first protect what cannot be recreated: data, money, trust, or the other person's time. Then state plainly what happened, fix the smallest cause, redo the failed step (list assets: data, money, accounts, reputation. What loss actually hurts?), and verify the live result again before saying it is fixed.

## Questions people ask

**Is this overkill for small work?** If the work touches threat model and anyone else sees the result, no. For a private draft nobody will act on, do step one (list assets: data, money, accounts, reputation. What loss actually hurts?) and the final check only.

**What if a step cannot be done?** Say which step, why, and what risk remains. For threat-model, the risky gap is usually: you cannot protect what you have not listed.

**How do I know it worked?** The last step is done and evidenced: revisit when scope changes; new feature, new surface. If you cannot point to that evidence, it is not done yet.

## Trigger phrases

Use threat-model when the request sounds like: "this work comes up", "help me with threat model", or any task where skipping list assets: data, money, accounts, reputation. What loss actually hurts? would cause rework. If none of those match, another skill probably owns it.

## Output format

Report in this order: what was done, evidence checked, what is still uncertain, next step and owner. For threat-model, the evidence must cover the final step: revisit when scope changes; new feature, new surface.

## Before and after

Before: list assets: data, money, accounts, reputation. What loss actually hurts? skipped, output looks finished, mistakes surface late.
After threat-model: revisit when scope changes; new feature, new surface is evidenced, uncertainty named early, anyone can check it in minutes.

## Related skills

Pair threat-model with brief-first when the request is vague, think-first before you act, and verify-first before you claim it is done.

## License

MIT. By Arun Dharavath, Founder and CEO of TITORA.
