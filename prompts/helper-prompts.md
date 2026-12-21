# Helper prompts

![Prompts for the person helping a relative or friend.](../assets/headers/prompts-helper-prompts.svg)

Checked December 2026.

For the trusted helper. Paste the [context pack](context-pack.md) first. Read the [safety rules](README.md#safety-rules-for-using-ai-with-this-topic), and check anything technical against official documentation before you change a setting on someone else's device.

## Build my protection matrix

```text
Help me build a personal protection matrix using the method in the context pack.
Interview me one question at a time about: the people I am protecting, each device and how old it is, what has already gone wrong, and what is already switched on.
Then produce a table with these columns: threat, applies (yes or no), weight (low, medium, high), score today (0 to 3), gap (yes or no), next control, pack or tier, cost per year, owner, target date, notes.
Use the 16 threats from the context pack. Drop any that do not apply and say why.
Score only what I tell you is switched on and working. If I am unsure, score it lower and add "verify" to the notes.
Finish with the three actions that close the most high-weight gaps for the least money.
```

Record the result in [templates/protection-matrix-worksheet.csv](../templates/protection-matrix-worksheet.csv). The method is explained in [the protection matrix](../docs/protection-matrix.md#build-your-own-matrix).

## Which tier, honestly?

```text
Based on the tiers in the context pack, help me decide whether to stay where I am or move up.
The situation: [who, what devices, what keeps happening, what is already in place, my budget and my time].
Argue both sides. Tell me what the next tier would actually fix, what it would cost in money and in my time each week, and what cheaper step I should try first.
If the honest answer is "stay put," say so.
```

## Plan the consent conversation

```text
I want to offer to manage my [relative]'s devices at Tier 2. They are an adult and it is their choice.
Help me plan a short, respectful conversation. Include:
- A plain explanation of what changes for them day to day.
- What I will be able to see and what I will not.
- That I could lock or erase the device, and when I would.
- That they can ask to stop at any time, and what stopping involves.
- Two or three questions to check they understand and agree.
Give me words I can actually say. Do not include pressure tactics.
```

See [what the helper can and cannot see](../docs/microsoft-tenant-example.md#what-the-helper-can-and-cannot-see).

## Translate the worked example to my platform

```text
This repository's worked example uses Microsoft Intune and Defender. I use [Google Workspace / Apple Business with (MDM name) / (other tool)].
Here is the playbook section I want to translate: [paste the section].
For each step, give me the equivalent feature and where to find it in my platform, or tell me plainly if there is no equivalent.
Mark any step where you are not certain, and give me the name of the official documentation page to check.
Do not invent menu paths.
```

Then verify each step in the vendor's documentation. Starting points are in [alternatives](../docs/alternatives.md).

## Review an app request

```text
My protected user has asked for this app: [app name and publisher, from the official store listing].
Help me decide whether to approve it. Walk me through what to check on the store listing: the publisher, how long it has existed, recent reviews, the permissions it asks for, whether it shows ads or sells subscriptions, and whether a better-known alternative does the same job.
You cannot see the store listing yourself unless you can browse, so ask me for what you need.
End with: approve, refuse, or approve an alternative, and one sentence I can say to the user.
```

See the [app allow-list playbook](../playbooks/app-allowlist.md).

## Pre-enrollment checklist

```text
I am about to enroll a [device type] into device management for a family member, which means a factory reset.
Turn the following playbook into a personal checklist with a "done" box for each step and a "how I will verify it" note.
Flag every step where data could be lost for good if I skip it.
Playbook: [paste the managed enrollment playbook, phases 4 and 5]
```

Source: [managed enrollment playbook](../playbooks/managed-enrollment.md).

## Explain a security alert

Remove device names, user names, and addresses first.

```text
I am a family IT helper, not a security analyst. I received this alert from [product]. Personal details are removed.
Explain in plain words what it means, how worried I should be on a scale of 1 to 5, what to check first, and when I should stop and get professional help.
If you need more detail to answer, tell me exactly which field to look at.

Alert: [paste the alert text]
```

## Write this month's training message

```text
Write a short, friendly text message I can send to my [relative] for this month's scam training.
Topic: [this month's topic from the curriculum].
Under 80 words, warm, no technical terms, no scare tactics. Include one question for them to answer back so we talk about it.
Then give me three follow-up points for a five-minute phone call.
```

Source: the [six-month curriculum](../training/curriculum.md).

## After a near miss

```text
My protected user nearly fell for a scam. Here is what happened, with personal details removed: [describe it].
Help me do a blame-free review:
1. Which row of the protection matrix does this belong to?
2. Which control worked, and which one should have caught it sooner?
3. What is the smallest change (a setting, a rule, or a reminder) that would stop it next time?
4. What should I say to them so they keep reporting things to me?
```

## Compare two tools

```text
I am choosing between [tool A] and [tool B] for [job, for example filtering DNS or remote help] for a non-technical family member.
Compare them on: devices supported, what happens when the service is down or a free limit is reached, whether the user can switch it off, what I as the helper can see, total cost per year, and how to stop using it.
Tell me which facts I should confirm on the vendors' own sites because they change often.
```

The comparison questions come from [alternatives](../docs/alternatives.md#how-to-compare-two-tools-for-the-same-job).

## Quarterly re-score

```text
Here is my protection matrix from three months ago, with personal details removed: [paste the table].
Ask me what changed for each row, one at a time. Update the scores, list the gaps that remain, and tell me the one control to add this quarter.
If a score went down, ask me why.
```

Back to the [prompts page](README.md).
