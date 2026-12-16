# Getting started with Kodular AI

This page walks you through the panel step by step: open it, pick a mode, point it at one exact component or block, send a message, and review the result before it touches your project.

## Step 1: open the panel

1. In the Designer, click the robot button at the top right of the toolbar, next to the gear icon. It is labelled **Ask AI**.
2. The panel opens over your project. You stay on the same screen you were editing.
3. The message box is at the bottom of the panel. Type there, then press Enter or click **Send**.

![](../../assets/images/guides/kodular-ai/panel-composer-crop.png)

The message box, the mode selector, and Send, at the bottom of the panel.
{: .img-caption }

You can keep the panel open while you work in the Designer.

### Move, resize, or minimize the panel

- **Move it:** drag the header, the row with the conversation title. The panel slides left or right along the bottom of the window. It cannot move up or down.
- **Resize it:** drag the top edge to make it taller or shorter. Drag the left or right edge to make it wider or narrower. The edges have no visible handle, but the mouse pointer changes shape when you reach one. There are no corner handles, and the panel stops at a minimum size.
- **Minimize it:** click **Minimize** in the header. The panel shrinks to a bar at the bottom of the window that shows the conversation title. AI keeps working while it is minimized, so a reply that is already on its way keeps arriving. Click the bar, or its **Maximize** button, to open the panel again at its previous size. The **X** on the bar closes the panel completely.
- **Close it:** click **Close** in the header when you are done.

The panel remembers where you left it and how big you made it, so it opens the same way next time. The **Ask AI** button in the toolbar also closes the panel when it is open, even as a bar. Click it again to reopen it at full size.

## Step 2: pick a mode

1. Click the mode selector at the bottom of the panel. It shows the current mode, for example **Advise Mode**.
2. A small menu opens with **Advise**, **Edit**, and **Plan**.
3. Click the mode you want.

![](../../assets/images/guides/kodular-ai/modes-menu-crop.png)

The mode menu: Advise, Edit, and Plan.
{: .img-caption }

- **Advise**: questions and explanations only. Nothing in your project changes.
- **Edit**: it can add and change components and blocks. Step 5 covers how you approve those changes.
- **Plan**: it asks questions, proposes a plan, then builds step by step after you approve. Plan Mode needs the Max plan.

Start in Advise when you are unsure what a component or block does. Switch to Edit when you know what you want built.

## Step 3: point AI at one exact thing

Do this whenever your message is about a specific component or block, so AI does not have to guess which one you mean.

1. Right-click a component in the Designer, or a block in the Blocks editor.
2. Choose **Ask AI** from the menu.
3. A small chip for that component or block appears in the message area.
4. Write your message and send it. The chip travels with the message, which goes out with an `(about ...)` suffix naming the thing you picked.

This is far better than writing "fix the button" when your screen has three buttons. AI receives the exact button you right-clicked.

!!! tip
    You can stage a context chip before you open the panel. It waits, then attaches when you send your first message.

## Step 4: send the message

1. Type your request in the message box. Name the screen, the components, and the behaviour you want. See [Writing good prompts](writing-prompts.md).
2. Press Enter or click **Send**.
3. While AI works, the send button becomes a stop control. To look away and come back, click **Minimize**. Your conversation stays open behind it.

If you spot a mistake while it runs, you can send a short correction message. It queues and AI picks it up. Keep corrections short and concrete, for example: "Stop, change the button text to Save changes instead".

## Step 5: read the Proposed Changes card

In Edit Mode with **Manual approve** on, AI does not touch your project right away. It shows a **Proposed Changes** card first.

1. Read each item on the card. If something names a screen or component you did not ask for, reject the card instead of applying it.
2. Open the block preview with **Show blocks** to see the blocks it will add. You can also choose **Show formatted YAIL** or **Show raw YAIL** if you want the underlying form, and **Download blocks as PNG** to save a picture of them.
3. Compare the preview against your prompt. The tap behaviour, the texts, and the colours should match what you asked for.
4. Click **Apply** only when the list matches your request. Click **Reject** when it does not, then send a clearer prompt.

After you apply, an **Applied** card summarises what changed, grouped as Added, Changed, Removed, and Navigation. You can undo a bad result from **Manage Backups**. See [Backups and Trash](../backups-and-trash.md).

### Manual approve versus Allow all edits

Two concrete cases:

- **Manual approve, you asked to add a Save button.** AI shows the card, you open **Show blocks**, and you see the blocks save to the wrong TinyDB tag ("name" instead of "userName"). You reject the card, resend the prompt with the right tag, and nothing wrong ever lands in your project.
- **Allow all edits, same request.** The blocks apply as AI writes them. The mistake lands in your project, and you now fix it with a follow-up message or by restoring a backup.

Start with Manual approve. Switch to **Allow all edits** only when you are comfortable undoing changes with backups. In Plan Mode, the equivalent check is the plan card: **Approve**, **Edit and Approve**, **Reject**, or **Save** the plan before anything is built.

## Step 6: the first Edit Mode dialog

The first time you use Edit Mode, a dialog titled **Enable Edit Mode?** asks you to confirm. It recommends taking a backup of your project first.

1. Open **Manage Backups** in the Designer toolbar row, above the Viewer.
2. Take a backup of the current screen before you continue.
3. Go back to the panel and confirm the dialog.

[Backups and Trash](../backups-and-trash.md) explains how restore points work, including restoring in place or as a new screen.

## Step 7: keep conversations tidy

Click the back arrow at the top of the panel to see your conversation list, grouped by TODAY and YESTERDAY.

- **New conversation** starts a clean chat. Use a new conversation when you move to a different screen or a different job, so old context does not leak into the new task.
- **Rename** a conversation so you can find it later. Renaming costs nothing. Doing that now saves you scrolling later.
- **Delete** a conversation you no longer need.

## Your first 60 seconds

Try this exact flow in a throwaway project:

1. Open the panel and stay in **Advise Mode**.
2. Send: "Add a Label that says Welcome to my app at the top of Screen1. Where would it go, and what would I need to tap to see it?"
3. Read the answer. Advise describes the Label and the block, but changes nothing. Confirm that nothing changed in the Designer.
4. Switch to **Edit Mode** with **Manual approve** on, and confirm the **Enable Edit Mode?** dialog if it appears.
5. Send the simpler version: "Add a Label that says Welcome to my app at the top of Screen1."
6. A Proposed Changes card appears. Open **Show blocks** and check that the preview shows a Label with that exact text.
7. Click **Apply**. The Applied card groups the change under Added. The Label now sits at the top of Screen1 in the Viewer.

You have now seen both halves of Edit Mode: the review card before, and the Applied summary after.

!!! warning
    Allow all edits applies changes right away. If you are not sure what AI will do, stay in Manual approve and read the card first.
