# Native ads

A native ad does not come with its own layout. You build the ad's look yourself out of ordinary Labels, a Button and an Image, put them inside a native ad layout component, and tell the component which of your pieces carries the headline, the body text, the icon and the call to action. At runtime the network fills your pieces with the advertiser's text and image.

That wiring is the whole job. Get it wrong and the ad either refuses to load or throws a runtime error. This page walks through one full setup with Google AdMob. The other networks wire up the same way, with the differences listed near the end.

## Before you start

1. Make sure your account has the **Max plan**. Ad components require it. See [Kodular Monetize](../monetization.md).
2. Create a **native ad unit** in your AdMob account. Native is its own ad unit type in AdMob, separate from banner and interstitial units. Copy the ad unit ID.
3. Put your **Google Ads App ID** into Project settings, Monetization tab. AdMob and Ad Manager share that one field. See [Ad network settings in Project settings](project-settings.md).

## Step 1: Add the native ad component

1. Open the **Palette** on the left side of the Designer.
2. Use the search box at the top of the palette and type `Google AdMob Native Ad Layout`.
3. Drag the component onto the Viewer, onto Screen1.

Searching is faster than hunting through the categories. The component lives under **Monetization**, then **Advertising**.

![](../../assets/images/guides/monetization/native-palette-search.png)

Palette search with the native layout ready to drag.

## Step 2: Look at the empty layout

A new native layout starts as an empty dashed box at the top of the screen in the Viewer. In the Designer that box is just a placeholder for where the ad will sit. At runtime the component starts hidden and only becomes visible after an ad loads into it. Nothing is in it yet, and it has no size of its own until you give it one.

![](../../assets/images/guides/monetization/native-added.png)

A fresh native layout. The dashed box is where the ad will sit.

## Step 3: Add your pieces

Drag your own components just below the layout, then move them inside it:

1. Drag in a **Label** for the headline.
2. Drag in a second **Label** for the body text.
3. Drag in an **Image** for the advertiser icon.
4. Drag in a **Button** for the call to action.

Look at the component tree on the right. When a component sits inside the layout, it appears nested under the native layout there. That nesting is what makes the pieces part of the ad.

Now style the placeholders. Set the headline Label text to `Headline text goes here`, the body Label text to a short sentence, and the button text to `Install now`. Use the properties panel on the right while each piece is selected. The placeholder text matters because it shows you the sizes and colours while you design. The advertiser's real text replaces it at runtime, so do not spend time writing clever copy here.

Set sizes while you are here:

* Native layout: **Width** to **Fill Parent**, so the ad spans the screen. Leave **Height** on Automatic.
* Icon Image: fixed pixels, for example **60 by 60**, so icons do not stretch.
* Headline and body Labels: leave **Width** on Automatic. The text wraps on its own.

![](../../assets/images/guides/monetization/native-phone-crop.png)

The layout box at the top with the four pieces just below it. The box is still empty here: the pieces join the ad when you wire them in Step 4, and their text still shows the defaults. Style the placeholders now, as Step 3 says, so you can judge sizes while you design. The filled ad text will replace yours at runtime.

!!! warning
    If the layout Width stays on Automatic, the box can collapse to a small square. The ad then has almost no room to render in. Fill Parent on Width avoids that.

## Step 4: Wire your pieces to the properties

Select the native layout component in the tree on the right. Its properties panel shows **Ad Enabled**, the **Ad Unit ID** field, and four picker dropdowns: **Body Label**, **Call To Action Button**, **Headline Label** and **Icon Image**. All four start on **None**.

![](../../assets/images/guides/monetization/native-properties-empty.png)

The wiring properties, all still set to None.

Pick your components from the dropdowns:

* **Headline Label** → your headline Label
* **Body Label** → your body Label
* **Call To Action Button** → your Button
* **Icon Image** → your Image

![](../../assets/images/guides/monetization/native-properties-wired.png)

Two pickers set in this shot (Headline Label and Icon Image). Set all four the same way: each dropdown ends up showing the component you picked for that slot.

```
AdMobNativeAdLayout (the ad component)
  Headline Label        -> AdsHeadline      (your Label)
  Body Label            -> AdsBody          (your Label)
  Call To Action Button -> AdsButton        (your Button)
  Icon Image            -> AdsIcon          (your Image)
```

If the ad carries an asset whose view you did not wire, a runtime error is raised when that ad loads. Wiring every picker you rely on avoids that.

## Step 5: Paste the ad unit ID

Paste your native ad unit ID from AdMob into the **Ad Unit ID** property. Leave **Ad Enabled** on. Leave **Test Mode** off in the Designer. The Companion serves test ads for AdMob automatically, so the checkbox is not needed for testing, and leaving it off keeps your build behaviour honest.

## Step 6: Load the ad from blocks

1. Open the **Blocks** tab at the top right.
2. Open the native layout category on the left, named after your component, for example `Google_AdMob_Native_Ad_Layout1`.
3. Drag **Load Ad** onto the workspace and snap it inside **Screen1.Initialize**.

![](../../assets/images/guides/monetization/native-blocks-workspace.png)

The Blocks editor with the native layout category in the left list. Open that category and its blocks appear, including Load Ad. The flyout is closed in this shot.

The block flow is small:

```
when Screen1.Initialize
  call Google_AdMob_Native_Ad_Layout1.Load Ad

when Google_AdMob_Native_Ad_Layout1.Ad Loaded
  (nothing needed: the Labels, Button and Image fill themselves)

when Google_AdMob_Native_Ad_Layout1.Ad Failed To Load (errorCode, errorMessage)
  call Notifier1.ShowAlert with errorMessage
```

Two things to know about those events:

* **Ad Loaded** fires when the ad is filled. You normally do nothing in it. Your wired pieces already hold the advertiser's headline, body, icon and button text.
* **Ad Failed To Load** carries an `errorCode` and an `errorMessage`. A missing Ad Unit ID fires it with error code **-1**. Show the message with a Notifier while you test, so a missing ID is easy to spot.

Call **Load Ad** only will not work if a load is already running, if **Ad Enabled** is off, or if the required Ad Unit ID is missing. Load Ad does nothing in those cases instead of failing loudly, which is why the failed event matters.

## Step 7: Test it

1. Connect the Companion. See [Live Development](../live-development/wifi.md).
2. Open your screen in the Companion and watch the test ad fill your layout. The headline, body, icon and button text are the test ad's, sitting in your styling.
3. Build an APK and test on a real device before you release. See [Publishing your app](../publishing.md). The Companion always shows test ads, so a Companion pass does not prove your real ad unit fills.

If nothing fills in the Companion, the usual causes are an unwired required picker or a Load Ad block that never runs. Check both before you change anything else.

## What each network requires

The wiring idea is the same everywhere. What differs is which pickers are required and which extra settings exist.

| Network | Required wiring | Optional |
|---|---|---|
| Google AdMob | Headline Label, Call To Action Button, Icon Image | Body Label, Star Rating Label, Price Label, Store Label, Advertiser Label. Show Media Content (default off) builds a media view inside the component at load time. |
| Google Ad Manager | Headline Label, Call To Action Button, Icon Image | Same optional labels as AdMob. |
| Start.io | Headline Label, Body Label, Call To Action Button, Icon Image | Rating Label, Category Label, plus the Primary Image Size setting (default 150 by 150). Getter blocks (Rating, Installs, Category, Package Name, CallToAction) expose the loaded ad without wiring. |
| AppLovin MAX | Headline Label | Body Label, Call To Action Button, Icon Image, Advertiser Label, Star Rating Label. Optional Media Container and Options Container (Vertical Arrangements placed inside the component): if you set them, the media view and AdChoices view go there and must stay visible, network policy requires it; if you leave them unset, the SDK adds its own views. The ad unit must be type Manual in the MAX dashboard. |
| Pangle | Title Label, Description Label, Call To Action Button, Icon Image | Demo slot in Test Mode (see [Offerwalls](offerwalls.md)). |
| Yandex | Title, Body, Call to action and Icon labels | Domain label, sponsored "Ad" marker, warning and feedback icon, price, age, review count labels. |
| Facebook (Meta) Native | Headline, Body, Call to action and Icon | AdChoices position. NativeBanner renders itself at fixed heights (50, 100 or 120) and needs far less wiring. |

## Two traps

* **Start.io** fires an **Ad Not Displayed** event when the layout is not visible on screen. A native layout hidden behind another arrangement will never display.
* The **NativeAdAssetKey** helper dictionary lookup currently returns nothing for every key. Do not build your layout around reading assets out of that dictionary. Wire the Labels, Button and Image instead. Where getter blocks exist (Start.io Rating, Installs and friends), use those.

## Common mistakes

* **A required picker left on None.** The ad loads, hits an asset with no wired view, and raises a runtime error. Wire every required picker from the table above.
* **Layout Width left on Automatic.** The box collapses and the ad has no room. Set Width to Fill Parent.
* **Load Ad called with no Ad Unit ID.** Nothing loads, and on AdMob you get Ad Failed To Load with error code -1. Paste the ID in Step 5 first.
* **Testing only in the Companion.** The Companion serves test ads. Build an APK and confirm your real unit fills before release.
