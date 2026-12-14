# Google AdMob and Ad Manager

Google AdMob and Google Ad Manager share one field: the Google Ads App ID in Project settings, Monetization tab. See [Ad network settings in Project settings](project-settings.md). Everything here applies to both networks unless a line says otherwise.

## Setup in the console

Do this once per ad unit. You need one ad unit per placement in your app, so a banner slot and an interstitial slot get two different IDs.

1. Sign in to your **AdMob** account (admob.google.com), or to **Google Ad Manager** (admanager.google.com) if you use Ad Manager.
2. Open **Apps** and select your app. If the app is not there yet, add it first and link it to your store listing.
3. Open **Ad units** for that app.
4. Click **New ad unit**.
5. Pick the format you need: Banner, Interstitial, Rewarded, Rewarded Interstitial, App Open, or Native.
6. Give the unit a clear name, for example `home_banner` or `level_end_interstitial`. The name only shows in the console, but clear names save you later when you compare earnings.
7. Create the unit and copy its **ad unit ID**.
8. Repeat for each placement. Keep the IDs in a note next to each screen they belong to, for example `home_banner`, `level_end_interstitial`, `watch_for_coins_rewarded`.

## Setup in Kodular

1. Open Project settings, Monetization tab, and paste your **Google Ads App ID** into the Google Ads App ID field. This one field serves both AdMob and Ad Manager components.
2. Add the ad component to your screen.
3. Select the component and paste its ad unit ID into the **Ad Unit ID** property in the Designer properties panel on the right.

!!! warning
    If the Google Ads App ID field is empty, the Google ads SDK cannot start in exported builds. In the Companion a demo App ID is used, so the app can look fine in testing and still fail to fill after release. Fill the field before you publish.

## Formats and best use

| Format | Best use |
|---|---|
| Banner | Sits in your layout and earns while the user reads. Put it where it does not cover the content the user came for. |
| Interstitial | Full screen ad between actions. Show it after a completed action, for example when a level ends. |
| Rewarded | The user watches on purpose in exchange for a reward. Grant the reward only after the ad finishes. |
| Rewarded Interstitial | Like Rewarded, but shown at natural breaks instead of from a button the user tapped for it. Grant rewards the same careful way. |
| App Open | Shows when the app opens or comes back to the foreground. Keep one App Open component per app. |
| Native Ad Layout | You design the layout yourself and wire your own Labels, Button and Image. See [Native ads](native-ads.md). |

## Loading and showing

Block names differ per format on Google components. Use the exact names below, taken from each component page.

1. Call **Load Ad** when your screen shows.
2. When the **Ad Loaded** event fires, the ad is ready. Only App Open has a readiness check (**Is Ad Available**). The other formats have none, so gate your show on the **Ad Loaded** event instead.
3. Call the format's show block from that point on. Do not show on a fixed timer. If no fill came back, showing does nothing and the user sees nothing happen.

The block pattern per format:

**Banner** loads once and then sits in the layout:

```
when Screen1.Initialize
  call Banner1.Load Ad

when Banner1.Ad Loaded
  (nothing needed: the banner already sits in your layout)
```

**Interstitial** loads early, shows after an action, and reloads when dismissed. The show block is **Show Interstitial Ad**, and the close event is **Ad Dismissed Full Screen Content**. There is no Is Loaded block, so show from your action handler only after **Ad Loaded** has fired at least once:

```
when Screen1.Initialize
  call Interstitial.Load Ad

when NextButton.Click
  call Interstitial.Show Interstitial Ad

when Interstitial.Ad Dismissed Full Screen Content
  call Interstitial.Load Ad
```

**Rewarded** shows only from a button tap. Load it on initialize, show with **Show Ad** when the user taps, and grant the reward in the **User Earned Reward** event only:

```
when Screen1.Initialize
  call Rewarded.Load Ad

when WatchButton.Click
  call Rewarded.Show Ad

when Rewarded.User Earned Reward
  set global coins to global coins + 10

when Rewarded.Ad Dismissed Full Screen Content
  call Rewarded.Load Ad
```

Do not grant the reward in a show or dismiss event. A user who closes early would get paid for an ad they did not finish. Rewarded Interstitial uses the same blocks: **Load Ad**, **Show Ad**, **User Earned Reward**, **Ad Dismissed Full Screen Content**.

**App Open** loads on initialize and shows as soon as it is ready. Show with **Show App Open Ad**, and test **Is Ad Available** first if you show from somewhere other than the loaded event:

```
when Screen1.Initialize
  call AppOpen.Load Ad

when AppOpen.Ad Loaded
  call AppOpen.Show App Open Ad

when AppOpen.Ad Dismissed Full Screen Content
  (nothing needed: the next app open loads a fresh ad on the next Initialize)
```

**Native** fills your wired pieces by itself when it loads:

```
when Screen1.Initialize
  call NativeLayout1.Load Ad
```

See [Native ads](native-ads.md) for the full wiring walkthrough.

!!! note
    There is no Test Mode toggle for AdMob or Ad Manager components in the Designer. In the Companion, test ads are served for you automatically, and demo ad unit IDs are substituted.

!!! warning
    Demo ad unit IDs belong in the Companion only. If a demo ID ends up in a release build, the ad earns nothing and serving fake impressions risks your ad account.
