# Writing good prompts for Kodular AI

AI builds what you describe. If your prompt omits the screen, the components, or the data source, it has to guess. These rules stop most bad results before they happen. Every example below can be copied into the panel as it stands.

!!! tip
    Before you send, read your prompt back. If a friend could not build it from your words alone, AI cannot either.

!!! info "The five things to name"
    1. **The screen.** "On Screen1", "on the Settings screen", "on the Details screen after the user taps an item".
    2. **The components.** Say Button, Label, Text Box, List View, or Card View, not "some controls" or "a nice UI".
    3. **Exact text and colours.** Write label text in quotes. Say "red button" or "white background, dark text" when colour matters.
    4. **What happens on tap or type.** "When the user taps Save, check that both boxes are not empty, then show a Notifier message saying Saved."
    5. **Where the data comes from.** "A list of product names fetched from this web API", "values stored in TinyDB", "the signed-in user's name from Firebase Authentication". AI cannot invent a backend you have not set up.

## Keep one request to one screen

In Edit Mode, ask for one screen at a time. Finish that screen, test it in the Companion, then move on. A request that spans three screens in Edit Mode tends to produce half-built screens and a confusing review card.

For work across several screens, use [Plan Mode](index.md#the-three-modes). It asks you questions first, then builds screen by screen after you approve the plan. If a prompt keeps needing "and then on the other screen...", it belongs in Plan Mode.

## Attach the exact component or block

Do not write "fix the button" when you have three buttons. Right-click the right component in the Designer, or the right block in the Blocks editor, and choose **Ask AI**, as described in [Getting started](getting-started.md#step-3-point-ai-at-one-exact-thing). The chip attaches that exact thing to your message.

Example. Your Save button does nothing when tapped, and Screen1 also has Cancel and Help buttons:

> This button does nothing when I tap it. Please check its Click event and tell me what is missing.

Sent with the Save button chip attached, AI knows which Click event to look at. Sent bare, it has to guess among three.

## Vague versus good

### Example 1: a button

Vague:

> Add a button that does something useful.

Why it fails: AI picks its own text, colour, and behaviour. You then spend extra prompts correcting guesses you never asked for.

Good:

> On Screen1, add a red Button with the text "Start quiz" below the title Label. When the user taps it, open the Quiz screen.

Result: one screen, one named component, exact text and colour, and a clear tap behaviour. AI has nothing to guess.

### Example 2: a list from the web

Vague:

> Show products on the home screen.

Why it fails: AI does not know which web API, which fields, or what a tap should do. It either asks questions or builds a static list you cannot use.

Good:

> On Screen1, fetch a list of product names from the Web API at https://example.com/api/products, and show each name in a List View. When the user taps an item, store the tapped name in TinyDB under the tag "selectedProduct".

Result: named screen, named components, a stated data source, and a stated tap behaviour with a storage target.

### Example 3: a form check

Vague:

> Make the login work properly.

Why it fails: "properly" means nothing concrete. AI may add checks you did not want, or miss the one check you cared about.

Good:

> On the Login screen, when the user taps the Log in Button, check that the email Text Box contains an "@" and the password Text Box is not empty. If either check fails, show a Notifier message saying "Please complete both fields". If both pass, open the Home screen.

Result: the exact button, exact conditions, exact message text, and the exact next screen. The Proposed Changes card is easy to review against this prompt.

### Example 4: a settings screen

Vague:

> Make a settings page.

Why it fails: no screen name, no components, no idea what Save should do. AI will invent settings you may not want and save them nowhere useful.

Good:

> On Screen1, build a settings form. At the top add a Label with the text "Settings". Below it add a Text Box for the user's name with placeholder text "Your name", a Text Box for email with placeholder text "Email address", and a Switch with text "Notifications". At the bottom add a green Button with the text "Save". When the user taps Save, store the name in TinyDB under the tag "userName", store the email under the tag "userEmail", and show a Notifier message saying "Settings saved". When Screen1 starts, load any stored name and email from TinyDB back into the boxes.

Result: every component, text, colour, tag, and start-up behaviour is pinned down. See [Build a screen with Kodular AI](build-a-screen.md) for this example worked end to end.

### Example 5: a bug report with no symptom

Vague:

> The app is broken. Fix it.

Why it fails: no screen, no symptom, no steps to reproduce. AI can only guess, and its first guess usually edits the wrong thing.

Good:

> On Screen1, the counter Label does not change when I tap the "Add one" Button. Steps: open the app, tap "Add one" once. Expected: the Label shows 1. Actual: it stays at 0. Please read the Button Click blocks, explain the cause, and only then propose a fix.

Result: a symptom, steps, an expected result, and an instruction to explain before editing. See [Fix a bug with the Companion](fix-a-bug.md) for the full debug flow.

## Steering while AI works

While a request runs, you do not have to wait for a bad result. Send a short correction message, for example:

> Stop, change the button text to "Save changes" instead.

Your message queues up and AI picks it up as it works. Keep steering messages short and concrete. One correction per message. A long steering message may be cut off, and a vague one ("make it better") gives AI nothing to steer by.

If the queued message no longer applies because AI already finished that part, remove it from the queue before it is picked up. Do not send a steering message and a corrected prompt at the same time. Pick one.

## What to check on the Proposed Changes card

Before you click **Apply** in Manual approve, scan the card for these four problems:

1. **Unexpected screen names.** The card touches a screen you did not mention. Reject it and resend with the screen named more plainly.
2. **Components you did not ask for.** A Map or a Firebase component appears out of nowhere. Reject it. AI added scope you did not request.
3. **Block preview mismatches.** Open **Show blocks** and compare. The preview should show your texts, your component names, and your tap logic. If the preview saves to a different tag or opens a different screen, reject it.
4. **Changed items on a new screen.** On an empty screen, the Changed group should be empty or trivial. A long Changed list means AI touched things you did not ask about.

If anything fails the check, reject the card and send a shorter, clearer prompt. Do not apply first and hope to fix it after.

## Review before you apply, iterate after

In Manual approve, open **Show blocks** on the Proposed Changes card before you click **Apply**. If the blocks do something you did not ask for, reject the card and send a shorter, clearer prompt.

Your first prompt rarely gets everything right. Reply in the same conversation with the correction: "The Save button text should be Save changes, not Save." Short corrections work because AI can see the earlier messages. Start a new conversation only when the topic changes.
