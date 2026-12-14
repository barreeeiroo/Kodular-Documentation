# Test Mode and troubleshooting

In the Companion, test ads are served for most networks no matter what your settings say. Three exceptions: Tapjoy stays blocked in the Companion, Pangle cannot read your Project settings App ID there so test it in a built app, and Torox has no demo credentials at all. Test Mode only matters in exported builds.

## Test Mode per network

| Network | Test Mode |
|---|---|
| Google AdMob | Hidden. No Designer toggle. Test ads in the Companion only. |
| Google Ad Manager | Hidden. No Designer toggle. Test ads in the Companion only. |
| AppLovin MAX | Hidden. No Designer toggle. Register a test device in the dashboard instead. |
| Start.io | Designer toggle. One component on turns test traffic on for the whole app. |
| Unity Ads | Hidden. No Designer toggle. Test ads in the Companion only. |
| Facebook (Meta) | Designer toggle. Process wide until the app restarts. AddTestDevice also exists. |
| Yandex | Designer toggle. Substitutes demo blocks. |
| Pangle | Designer toggle. Only works with the Pangle test App ID `8025677` in Project settings. |
| Torox | Designer toggle. No demo credentials exist. |
| Tapjoy | Blocks the offerwall on purpose. Register a test device instead. |
| Pollfish | Designer toggle, **default on**. Turn it off before you release. |

!!! warning
    Demo ad unit IDs left in a release build earn nothing. Clicking your own live ads generates invalid traffic and risks your ad account. Test in the Companion, or with Test Mode on, then release clean.

For In App Billing, the Test Mode property swaps any product ID for Google's test product `android.test.purchased`, so the full purchase flow works in testing.

## Symptom to cause

| Symptom | Likely cause | Fix |
|---|---|---|
| No fill at all, in a built APK | The App ID field for that network is empty in Project settings, or the Ad Unit ID on the component is empty | Fill the App ID field for the network, then paste the ad unit ID on the component. See [Ad network settings in Project settings](project-settings.md). |
| Runtime error right after Load Ad on a native layout | A required picker is still on None, so the ad has an asset with no wired view | Wire every required picker for that network. See [Native ads](native-ads.md). |
| Ads show, but earnings stay at zero after release | Demo ad unit IDs in a release build, or a fallback demo App ID earning for the wrong app (empty Start.io App ID or empty Unity Game ID) | Replace demo IDs with your real ad unit IDs, and fill the Start.io App ID or Unity Game ID field with your own value before release. |
| Tapjoy offerwall is blank in the Companion | Expected. Tapjoy has no test ads, and Test Mode blocks the offerwall on purpose. The Companion blocks it too | Leave Test Mode off, register your test phone in the Tapjoy dashboard, and test in a built APK. See [Offerwalls](offerwalls.md). |
| Pangle fails with SDK error 40060 | The Pangle App ID in Project settings is not a registered App ID, or Test Mode is on with a real App ID in the field | For testing, put the test App ID `8025677` in the field with Test Mode on. For release, put your real registered App ID in the field with Test Mode off. See [Offerwalls](offerwalls.md). |

## No ads showing

Work through this list in order:

1. **Plan and Monetize status.** Ad components require the Max plan. Build dialogs about the Max plan, identity verification, or an overdue invoice stop the build. See [Kodular Monetize](../monetization.md).
2. **Project settings App ID.** The field for your network is filled. Each empty field fails differently; the table in [Ad network settings in Project settings](project-settings.md) says how.
3. **Ad Unit ID on the component.** Filled, and it belongs to the right network and the right ad type. For AppLovin Native it must be a Manual unit.
4. **Native layout wired.** Every required label, button and image is assigned. See [Native ads](native-ads.md).
5. **Fill has not arrived yet.** New ad units take time before they start filling. No fill also means the loaded event never fires, so check your blocks against the load pattern in [Choosing an ad format](choosing-formats.md).
6. **You are being filtered as invalid traffic.** Clicking your own live ads, or testing with live IDs, gets your traffic filtered. Switch to test ads and test again.
