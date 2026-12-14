# Facebook (Meta)

Meta has no Project settings field. Each component takes its own **Placement ID**, set in the Designer properties on the component itself.

## Setup steps

1. Sign in to your **Meta Audience Network** monetization account.
2. Create an app for your Kodular project, using the same package name as your app. The package name lives in Project settings, Publishing tab. See [Project settings](../project-settings.md).
3. Create one placement for each ad slot in your app, in the format you need. Name placements after the slot, for example `home_banner`, `level_end_interstitial`, `watch_for_coins_rewarded`.
4. Copy each placement ID.
5. In Kodular, add the matching Meta component to your screen and paste the placement ID into its **Placement ID** property.

Keep the placement IDs in a note next to the screen each one belongs to. Meta placements are not interchangeable across formats or slots.

## Formats

* Banner
* Interstitial
* Rewarded Video
* Rewarded Interstitial
* Native
* Native Banner

NativeBanner renders itself at fixed heights of 50, 100 or 120. For the hand-built layout, use Native. See [Native ads](native-ads.md).

## Test Mode

Meta components have a Test Mode property in the Designer. It applies **process wide**: once any Meta component runs in test mode, Meta test placements stay in effect for the whole app process, and the setting stays on until the app restarts. Turning test mode off in the Designer does not undo a test placement already requested in the running app. Restart the app to clear it.

Turn Test Mode off before you release. A build released with Meta test mode still on serves test placements instead of real ads.

## Test only one device with AddTestDevice

**AddTestDevice** limits test placements to one device. The block takes the **hashed ID** of the test device, not a plain device name or serial number. Meta accepts the hashed form so the raw device identifier never leaves the phone.

Call it early, before the first Load Ad, for example in Screen1.Initialize:

```
when Screen1.Initialize
  call FacebookBanner1.AddTestDevice with "your-hashed-device-id"
  call FacebookBanner1.Load Ad
```

Only that one device gets test placements this way. Every other device gets real placements, so you can test on your own phone while the build is otherwise live. Get the hashed ID for your test phone from Meta's test tools, then paste that value into the block. Never paste a raw device identifier in its place.

## Loading and showing

Call **Load Ad**, wait for the **Ad Loaded** event, then show with **Show Ad**. There is no Is Loaded block, so show only after **Ad Loaded** has fired:

```
when Screen1.Initialize
  call MetaInterstitial.Load Ad

when NextButton.Click
  call MetaInterstitial.Show Ad

when MetaInterstitial.Ad Closed
  call MetaInterstitial.Load Ad
```

For rewarded video, grant the reward in the **Ad Video Completed** event only. Banner loads once with **Load Ad** and then sits in the layout.

If the Placement ID is empty or wrong, nothing fills and the loaded event never fires. Check the Placement ID property first when a Meta ad stays blank.
