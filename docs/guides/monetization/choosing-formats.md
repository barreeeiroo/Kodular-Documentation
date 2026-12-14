# Choosing an ad format

Pick the format by when the user should see it, not by which pays most. A format that interrupts at the wrong moment costs you users.

| Format | When it shows | User expectation | Earn pattern |
|---|---|---|---|
| Banner | Sits in your layout the whole time the screen is open | Low. It stays in place and takes no action to remove | Earns while the user reads or works |
| MREC | Same as Banner, only taller | Low, but it takes more screen space | Earns while the user reads or works |
| Interstitial | Full screen, between actions | Medium. The user expects a break between tasks, not during one | Earns once per completed action, for example a finished level |
| Rewarded | Full screen, only after the user taps to watch | High in a good way. The user chose this ad for a reward | Earns per completed watch |
| Rewarded Interstitial | Full screen at a natural break | Medium. Like Interstitial, but the user earned something from it | Earns per completed watch at a break |
| App Open | When the app opens or returns to the foreground | Medium. The user expects the app content next | Earns once per app open or return |
| Native | Inside your own layout, in a list or card | Low if it blends in. It looks like part of your content | Earns while the user scrolls past it |
| Offerwall | Full screen list, only after the user taps to open it | High. The user leaves the app to complete offers | Earns per completed third party offer |

* **Banner** sits in your layout and earns while the user reads. Place it where it does not cover content the user came for.
* **Interstitial** is a full screen ad between actions. Show it after a completed action, for example when a level ends or a download finishes. Never on screen open.
* **Rewarded** trades a reward for watching. Grant the reward only after the ad actually finished, in the reward event for your network (AdMob calls it **User Earned Reward**, AppLovin MAX calls it **Rewarded**, Unity calls it **User Earned Reward**, Start.io calls it **On Video Completed**). Granting it on show, or on close, pays people who skipped.
* **App Open** shows when the app opens or comes back to the foreground. Keep one App Open component per app.
* **Native** blends into your lists if you design it to. It takes the most setup. See [Native ads](native-ads.md).

MREC is a larger banner. Cover Ad is a Start.io full screen format shown on its own terms. Offerwalls send the user out of the app to complete third party offers.

## Worked examples

One pattern per format, using Google AdMob block names. Other networks use their own names for the same steps. Check your component page for the exact blocks, then copy the shape.

**Banner.** Load once when the screen opens. The banner then sits in the layout and earns on its own. No show block is needed.

```
when Screen1.Initialize
  call Banner.Load Ad
```

**Interstitial.** Load at screen start, show only after a completed action, and reload when dismissed so the next break is ready. Google AdMob shows with **Show Interstitial Ad** and reports **Ad Dismissed Full Screen Content** on close. There is no Is Loaded block, so show only after **Ad Loaded** has fired:

```
when Screen1.Initialize
  call Interstitial.Load Ad

when NextButton.Click
  call Interstitial.Show Interstitial Ad

when Interstitial.Ad Dismissed Full Screen Content
  call Interstitial.Load Ad
```

Show it after the action completes, for example when a level ends. Never show it on screen open. The user just arrived and has done nothing worth interrupting.

**Rewarded.** Show only from a button tap, when the user wants the reward. Grant the reward in the Rewarded event only.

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

Granting the reward on show, or on close, pays people who skipped the ad. The Rewarded event is the proof the user finished watching.

**App Open.** Load on initialize and show as soon as the loaded event fires. Keep one App Open component per app, so the app does not try to show two opens back to back.

```
when Screen1.Initialize
  call AppOpen.Load Ad

when AppOpen.Ad Loaded
  call AppOpen.Show App Open Ad
```

**Native.** Load once. Your wired Labels, Button and Image fill themselves. See the full walkthrough in [Native ads](native-ads.md).

```
when Screen1.Initialize
  call NativeLayout.Load Ad
```

## The load pattern

Every network follows the same rhythm, with its own block names:

1. Call the load block (**Load Ad** on Google, Start.io and Meta components, **Load** on AppLovin MAX and Unity) when the screen shows or soon after.
2. Wait for the loaded event (**Ad Loaded**, or **Loaded**, or for Start.io **On Receive Ad**).
3. Show with the format's show block (**Show Interstitial Ad**, **Show App Open Ad**, **Show**, and plain **Show Ad** on rewarded and Meta). Only a few components offer a readiness check, such as App Open **Is Ad Available**. Where there is none, gate the show on the loaded event instead.
4. Reload after the ad closes or is dismissed, where the format can show again.

Never show on a fixed timer. If no fill came back, the timer fires into nothing and the user sees a dead tap.
