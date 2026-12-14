# Build a screen with Kodular AI

This worked example builds a settings screen in Edit Mode, reviews the changes, applies them, and tests the result in the Companion. You will see a vague first prompt go wrong, then the corrected prompt that works. The same steps work for a login screen: change the components and the tap behaviour in the prompt.

![](../../assets/images/guides/kodular-ai/panel-blocks.png)

The panel works the same in the Designer and in the Blocks editor.
{: .img-caption }

## Before you start

- You need a project open in the Designer. A new empty project is fine.
- Back up first. If this is your first Edit Mode use, read the **Enable Edit Mode?** dialog and take the backup it recommends. See [Getting started](getting-started.md).
- Stay in **Manual approve** for this example, so you can read the Proposed Changes card before anything lands in your project.

## Step 1: open Edit Mode

1. Click the robot button at the top right of the Designer.
2. Click the mode selector at the bottom of the panel and choose **Edit**.
3. If the **Enable Edit Mode?** dialog appears, confirm it.
4. Make sure **Manual approve** is selected.

## Step 2: try the vague prompt first

Send this and watch what comes back:

> Make a settings page where the user can save their details.

Read the Proposed Changes card against what you actually want. Typical problems:

- Components appear that you never asked for, or the ones you wanted are missing.
- The Save button has no stated behaviour, so AI guesses one, maybe saving to a tag you would not pick.
- Nothing loads saved values back on start, because you did not ask for it.
- Names and texts are AI's choices, not yours.

Click **Reject**. Nothing landed in your project. Now send the prompt that names everything.

## Step 3: send the specific prompt

Copy this prompt exactly. It names the screen, the components, the exact text, and the tap behaviour.

> On Screen1, build a settings form. At the top add a Label with the text "Settings". Below it add a Text Box for the user's name with placeholder text "Your name", a Text Box for email with placeholder text "Email address", and a Switch with text "Notifications". At the bottom add a green Button with the text "Save". When the user taps Save, store the name in TinyDB under the tag "userName", store the email under the tag "userEmail", and show a Notifier message saying "Settings saved". When Screen1 starts, load any stored name and email from TinyDB back into the boxes.

## Step 4: read the Proposed Changes card

AI replies with a Proposed Changes card. Work through it before you click anything:

1. Check the Added group. It should list the Label, two Text Boxes, the Switch, the green Button, the TinyDB component, and the Notifier. If a component you did not ask for appears, reject the card.
2. Click **Show blocks** to preview the blocks for the Save tap and for screen start. Confirm the save really writes both tags under "userName" and "userEmail", and the start logic really reads them back into the boxes.
3. Check the Changed group. On a new screen it should be empty or trivial. A long Changed list on an empty screen means AI touched things you did not ask about.

!!! warning
    Do not click **Apply** from the reply text alone. Open the block preview first. The preview is the only place you can see what the tap logic will actually do.

## Step 5: apply and iterate

1. Click **Apply**. The components appear in the Designer and the blocks appear in the Blocks editor.
2. Look at the screen in the Viewer. Check the order, the placeholder text, and the button colour.
3. If something is off, reply in the same conversation with a short correction, for example: "Move the Save button below the Switch" or "Make the title Label larger". AI shows a new Proposed Changes card for the fix. Send one correction at a time, then check the card again.

## Step 6: test in the Companion

1. Connect the Companion from the **Test** menu. See [Live Development](../live-development/index.md).
2. Type a name and an email, turn the Switch on, and tap **Save**. You should see the "Settings saved" message.
3. Close and reopen the screen. The name and email should still be in the boxes, because they were stored in TinyDB.
4. Clear a box, tap Save again, and check the screen still behaves the way the prompt described.

If step 3 comes back empty, reply to AI with that symptom. You can also ask it to check the live values. See [Fix a bug with the Companion](fix-a-bug.md).

## What good looks like after applying

Run through this checklist in the Viewer and on the device before you call the screen done:

- The screen has exactly the components you named: the "Settings" Label, the name Text Box, the email Text Box, the Notifications Switch, the green Save button, plus the TinyDB and Notifier components in the non-visible row.
- Placeholder texts read "Your name" and "Email address", not default text.
- The Save button is green and its text is "Save".
- Tapping Save shows the Notifier message "Settings saved".
- Reopening the screen restores the name and email from TinyDB.

## Undo a bad result

If the applied changes are wrong and a correction prompt does not fix them, restore the backup you took before Step 1 from **Manage Backups**. See [Backups and Trash](../backups-and-trash.md).

!!! tip ""
    Want the same screen but for login? Keep the steps. Change the title to "Log in", drop the Switch, store nothing yet, and make the button open your Home screen after a simple empty-field check. Write that behaviour in the prompt, word for word.
