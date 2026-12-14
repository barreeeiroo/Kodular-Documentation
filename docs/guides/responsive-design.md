# Responsive sizing

An app that looks right in the Designer can still look wrong on a real phone. Sizing is the usual cause.

## Project Sizing

Open Project settings, General tab, and find **Sizing**:

* **Responsive** builds layouts at the real resolution of the device. This is the setting you want for almost every app.
* **Fixed** builds the layout for one fixed size screen and scales it to fit. Pick this only if you are building for one known device size.

![Project settings, General tab, zoomed](../assets/images/guides/project-settings/general-dialog.png)

The General tab. The Sizing field sits below Splash Image.

## Width and Height in the Designer

Every visible component and arrangement has Width and Height properties. They take three kinds of values:

* **Fill Parent** takes all the space the parent gives it. Use this for the root arrangement on a screen.
* **Percentages** take a share of the parent. Use these for children that should grow and shrink with the screen.
* **Pixels** are a fixed size. Use pixels only for things that must stay one size, such as icons.

If you want percentages by default, turn on **Use percentage values by default** in Preferences. Click the account icon at the top right, click **Preferences**, General tab, Editor section.

## Worked example: a card that fits any phone

1. Set Project **Sizing** to **Responsive**.
2. Add a Vertical Arrangement as the root of the screen. Set its Width and Height to **Fill Parent**.
3. Inside it, add a Horizontal Arrangement for the card row. Set its Width to 80 percent and its Height to **Automatic**. Center it horizontally with the parent alignment.
4. Put an Image in the row with a fixed pixel Width and Height, for example a square icon size. The icon stays the same size on every phone.
5. Put a Label next to the image. Set its Width to **Fill Parent** so it takes the rest of the row, and its Height to **Automatic** so long text can wrap onto more lines.

The card takes 80 percent of the screen on a small phone and on a large phone. The icon does not change size. The label text wraps instead of running off the edge.

## Symptoms and fixes

| What you see | Likely cause | Fix |
|---|---|---|
| Layout too big or too small on the device, fine in the Designer | Project Sizing is Fixed | Switch Sizing to Responsive in Project settings, General tab |
| One element cut off on a small phone | Pixel Width on the root or on a wide child | Use Fill Parent on the root and percentages on wide children |
| Gap beside a stretched element | Pixel Height on content that wraps to more lines | Use Automatic Height so the element can grow |

Text can still wrap differently than in the Designer, because the Viewer device is a guess. Test on a real phone with the Companion before you publish.

Percentages and Fill Parent adapt. Pixels do not. That is the whole rule.
