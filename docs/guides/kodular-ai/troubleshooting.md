# Kodular AI troubleshooting

Short answers for the common failures, ordered symptom, cause, fix. For how the panel and modes work, see [Getting started](getting-started.md).

## It says you are out of credits

**Symptom:** the panel refuses the request and points you at your balance.

**Cause:** your credit balance does not cover this request. A long, multi-screen job in Plan Mode uses far more than a one-line Advise question.

**Fix:**

1. Check the balance shown in the panel.
2. If you only need an explanation, switch to **Advise Mode** and ask a smaller question.
3. Split a big job into smaller requests, one screen at a time.
4. Otherwise wait for your allowance to refresh or top up. Your options depend on your plan. See the [pricing page](https://www.kodular.io/pricing).

If a request stops halfway because credits ran out, nothing half-applied sits in your project beyond what an Applied card already summarised. Check the Designer, then continue with a smaller request once you have balance again.

## It could not reach the AI service

**Symptom:** the request fails with a message that the service could not be reached.

**Cause:** the request never reached the service, or the reply did not come back. Nothing changed in the Designer.

**Fix:**

1. Check your connection, then click **Send** again, or resend the message.
2. If it fails twice in a row, start a new conversation and send a shorter prompt. Very long prompts are the first thing to simplify.
3. If it keeps failing on short prompts too, wait a few minutes and try again.

## A change came out wrong

**Symptom:** you applied a card, and the screen does not match your prompt.

**Cause:** almost always one of two things: the prompt left a detail open, or the block preview was not checked before **Apply**.

**Fix, in this order:**

1. **Correct it in chat.** Reply in the same conversation with the exact correction, for example: "The Save button text should be Save changes, not Save." AI shows a new Proposed Changes card. This works well for text, colours, order, and small logic mistakes.
2. **Undo it.** If the correction does not land, restore the screen backup you took before the change, from **Manage Backups** in the Designer toolbar:
   1. Open **Manage Backups** above the Viewer.
   2. Pick the restore point from before the bad change.
   3. Restore it in place, or restore it as a new screen if you want to compare side by side.
   See [Backups and Trash](../backups-and-trash.md) for how restore points work.
3. **Do not patch forward.** If a change broke several screens, restore the backup. Prompt-by-prompt patching on a broken multi-screen change takes longer than restoring and re-asking.

!!! tip
    The backup step is the whole safety net. Take it before your first Edit Mode change on any project you care about.

## The queue is full while AI is running

**Symptom:** AI is working, you sent corrections, and now the panel will not take another message right away.

**Cause:** messages sent while AI runs queue up behind the current job. The queue holds only so many messages.

**Fix:**

1. Wait for the current job to finish, then send your correction.
2. If a queued message no longer applies, remove it from the queue before it is picked up.
3. If you sent three corrections in a row, delete two of them. One clear correction beats three conflicting ones.

## Plan Mode says it needs Max

**Symptom:** you select Plan Mode and the panel refuses, saying Plan Mode requires Max.

**Cause:** Plan Mode is a Max plan feature.

**Fix:**

1. Switch to **Advise Mode** if you only need explanations, or **Edit Mode** if you already know what you want built. Both work on other plans.
2. If you want multi-screen planning with an approve step, see the [pricing page](https://www.kodular.io/pricing).

## It asks questions instead of building

**Symptom:** you asked for a screen, and AI replied with questions.

**Cause:** in Plan Mode this is normal. AI asks about data sources, screen names, and behaviour before it proposes a plan. It also happens in Advise Mode, where questions are the point.

**Fix:**

1. Answer the questions as concretely as you can. Short, specific answers produce a better plan.
2. If you already know exactly what you want, switch to Edit Mode and name the screen, the components, and the behaviour in one prompt. See [Writing good prompts](writing-prompts.md).

## It built the wrong component

**Symptom:** the Proposed Changes card adds a Vertical Arrangement where you wanted a Card View, or a Label where you wanted a Button.

**Cause:** your prompt described the look without naming the component type, so AI picked the nearest match.

**Fix:**

1. Reject the card. Nothing has landed yet.
2. Resend with the component named, for example: "On Screen1, add a Card View below the title, not a Vertical Arrangement."
3. If the wrong component is already in a later part of the screen, right-click that spot and use **Ask AI** so the chip attaches the exact component, then ask for the swap.

Open the **Show blocks** preview on the card before you Apply in all cases. It is the fastest way to spot a wrong component type before it lands.
