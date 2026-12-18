### Format dialog text with HTML

Some Notifier dialogs read a few HTML tags in their `message` text and show styled text instead of the tags.

#### Step 1: Use a block that reads HTML

1. Drag **Notifier** from the **User Interface** category of the **Palette** onto the Screen.
2. In the Blocks editor, use one of these blocks. Their `message` text reads HTML: `Show Message Dialog`, `Show Choose Dialog`, `Show Text Dialog`, `Show Password Dialog`, `Custom Message Dialog`, `Custom Choose Dialog` and `Show Linear Progress`.

The `notice` text of `Show Alert` reads HTML in the same way.

Two blocks differ:

- `Show Spinning Progress` removes the tags but applies no styling.
- `Show Progress Dialog` shows the tags as you typed them.

#### Step 2: Write the message

In its `message` text (the `notice` text for `Show Alert`), put your text between the tags.

Copy this example:

```text
<b>Order shipped</b><br>It arrives <font color="green">tomorrow</font>.
```

The dialog shows the first two words in bold, starts "It arrives" on a new line and shows "tomorrow" in green.

These tags work: `<b>`, `<big>`, `<blockquote>`, `<br>`, `<cite>`, `<dfn>`, `<div>`, `<em>`, `<small>`, `<strong>`, `<sub>`, `<sup>`, `<tt>` and `<u>`.

#### Step 3: Change the color

Wrap text in a font tag with a color name, for example `<font color="blue">text</font>`. These color names work: aqua, black, blue, fuchsia, green, grey, lime, maroon, navy, olive, purple, red, silver, teal, white and yellow.

#### Linkify

`Linkify` is a property of the Notifier. When it is on, the message is plain text and web links and phone numbers in it become clickable. HTML is then not applied. This holds for `Show Message Dialog`, `Show Choose Dialog`, `Show Text Dialog`, `Show Password Dialog`, `Custom Message Dialog` and `Custom Choose Dialog`. `Linkify` does nothing in `Show Alert` and in the three progress blocks.

!!! warning "Common mistakes"
    Put the tags in the `message` text. The title stays plain in `Show Message Dialog`, `Show Choose Dialog`, `Custom Message Dialog` and `Custom Choose Dialog`, so tags there are shown as written. In `Show Text Dialog`, `Show Password Dialog`, `Show Linear Progress` and `Show Spinning Progress` the title reads HTML as well. With `Linkify` on, the six blocks named above show the tags in the message as written.
