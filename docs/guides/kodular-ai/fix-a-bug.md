# Fix a bug with the Companion

When the Companion is connected, Kodular AI can look at your running app. It can read live component values and variables, recent logs, and a capture of the app screen. That makes debugging faster than pasting screenshots and guesses into a chat.

![](../../assets/images/guides/kodular-ai/panel-blocks.png)

The panel works the same in the Designer and in the Blocks editor.
{: .img-caption }

## What AI can read from the Companion

When the Companion is connected, AI can read device data on its own while it works. As it reads, the panel shows activity labels such as **Read app logs**, **Read live app state**, and **Captured app screen**. These are readouts of what AI is doing, not buttons you press.

| Indicator in the panel | What AI reads | Bugs it helps with |
|---|---|---|
| **Read app logs** | Recent log output from the running app, including errors | Crashes, errors on open, anything that throws |
| **Read live app state** | Current component properties and variable values on the device | Wrong text, wrong count, a value that never changes |
| **Captured app screen** | A picture of what the app currently shows | Layout problems, overlapping components, invisible buttons |

You do not attach these. You describe the symptom and the steps, ask AI to read the live data, and watch the indicators appear as it pulls each piece in. A wrong label points at live state. A crash points at logs. A layout problem points at the screen capture, plus live state.

## Before you start

- Connect the Companion first, from the **Test** menu. See [Live Development](../live-development/index.md).
- Reproduce the bug once on the device, so the logs and live values show the failure state.
- Stay in **Manual approve** if you are in Edit Mode, so you can read the fix before it applies.

## Worked example: a counter that never changes

Your screen has a Label showing 0 and a Button with the text "Add one". Tapping the button should show 1, then 2, and so on. It stays at 0.

**1. Reproduce it.** Open the app in the Companion. Tap "Add one" three times. The Label still shows 0. Note the expected result (1, then 2, then 3) and the actual result (0).

**2. Attach the exact button.** In the Blocks editor, right-click the "Add one" Button block and choose **Ask AI**. The chip attaches that button to your message.

**3. Ask for the live state.** In your prompt, ask AI to read the live app state. It will then see the Label text and the variable value as they are on the device right now, not as the blocks say they should be. Watch for the **Read live app state** indicator in the reply while it reads.

**4. Send the symptom prompt, word for word:**

> On Screen1, the counter Label does not change when I tap the "Add one" Button. Steps: open the app, tap "Add one" once. Expected: the Label shows 1. Actual: it stays at 0. Please read the live state, explain the cause, and only then propose a fix.

**5. Read the diagnosis first.** AI should explain the likely cause before it edits anything. Common causes here: the Click event is empty, the variable is set but never read back into the Label, or the Label text is set from a different variable. Read the explanation against what you saw on the device. If it names a different button or a different screen than the one you attached, stop and correct it. Do not apply a fix for a bug you do not have.

**6. Review, apply, retest.**

1. If AI proposes changes, read the Proposed Changes card and open **Show blocks**. See [Getting started](getting-started.md#step-5-read-the-proposed-changes-card).
2. Click **Apply** only when the change matches the diagnosis you accepted.
3. Repeat your steps to reproduce on the Companion. Tap "Add one" three times. The Label should show 3.
4. If it still shows 0, reply in the same conversation with the new symptom. The logs and live values now show the post-fix state, which is often the clue for the second cause.

!!! warning
    AI is instructed to explain the cause before editing. If it jumps straight to an edit with no explanation, ask it to explain first and wait for the diagnosis before you apply anything.

## Second scenario: the app crashes on open

1. Reproduce the crash once, so the logs capture it.
2. In your prompt, ask AI to read the recent app logs. If the screen half-loads before dying, also ask for a capture of the app screen. Watch for the **Read app logs** and **Captured app screen** indicators in the reply as it reads.
3. Send:

> The app closes by itself as soon as Screen1 opens. It never reaches the main view. Please read the recent logs, explain what failed, and only then propose a fix.

4. Read the diagnosis, check the Proposed Changes card, apply, and reopen the app from the Companion. If it still closes, reply with "It still closes on open. Read the recent logs again." AI will read the fresh logs, which show the new failure state.

## Tips that save a round trip

- A bug that only happens after several taps is often a value problem, not a layout problem. Ask for the live state in that case, and say which value looks wrong to you.
- One bug per conversation. Fix the counter first, test it, then start a new conversation for the next bug.
- If the same symptom survives one fix, say so plainly: "Still shows 0 after your fix. Here is the live state again." That tells AI the first diagnosis was wrong, which is useful information, not a failure.
