# Start.io

Start.io needs one identifier per app and nothing per component. Put your Start.io App ID into Project settings, Monetization tab. See [Ad network settings in Project settings](project-settings.md).

Start.io components have no per-component ad unit IDs. The App ID is the whole setup.

## Setup steps

1. Sign in to your **Start.io** account.
2. Create an app for your Kodular project. Give it the same name as your app so you can tell your projects apart in the dashboard later.
3. Copy the **App ID** the dashboard shows for that app.
4. In Kodular, open Project settings, Monetization tab, and paste it into the **Start.io App ID** field.
5. Add the Start.io component you need to your screen. There is no Ad Unit ID to paste on Start.io components.

!!! warning
    If the Start.io App ID field is empty, ads fall back to a Kodular demo App ID. Ads will show while testing, but they earn for the wrong app. Always fill the field before you release.

## Formats and best use

| Format | Best use |
|---|---|
| Banner | Sits in your layout and earns while the user reads. |
| Interstitial | Full screen ad between actions, for example after a completed level. |
| Rewarded | The user watches on purpose in exchange for a reward. Grant the reward only after the ad finishes. |
| MREC | A larger banner for roomier layouts, for example at the top of a list screen. |
| Cover Ad | A Start.io full screen format that presents on its own terms. Read the Start.io Cover Ad component page before wiring it. |
| Native Ad Layout | You design the layout yourself. See [Native ads](native-ads.md). |
| Offerwall | Sends the user out of the app to complete third party offers. See [Offerwalls](offerwalls.md). |

## Test Mode

Each Start.io component has a Test Mode property in the Designer. Test Mode is **app wide** for Start.io: turning it on for one component turns test traffic on for every Start.io component in the app.

Concrete example: you switch Test Mode on for your Banner while you check the layout. Your Interstitial and Rewarded components are now serving test ads too, even though their own Test Mode boxes are off. That is expected. Turn Test Mode off again before you release, on every Start.io component you turned it on for.

!!! tip
    While debugging a layout, turn Test Mode on for one Start.io component and test the whole app. You only need to flip one switch.

## Loading and showing

Start.io block names differ per format. Banner loads with **Load Ad** and reports **On Receive Ad** when filled. Interstitial shows with **Show Interstitial Ad**, reports **On Receive Ad** when ready and **Ad Hidden** when it closes. There is no Is Loaded block, so show only after **On Receive Ad** has fired:

```
when Screen1.Initialize
  call StartBanner.Load Ad
  call StartInterstitial.Load Ad

when NextButton.Click
  call StartInterstitial.Show Interstitial Ad

when StartInterstitial.Ad Hidden
  call StartInterstitial.Load Ad
```

Rewarded uses **Load Ad** and **Show Rewarded Ad**, and reports **On Video Completed** when the user finished watching. Grant the reward there, not on show or close. Cover Ad presents on its own terms. Read the Start.io Cover Ad component page for its exact events before wiring it up.
