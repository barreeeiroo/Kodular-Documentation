# Unity Ads

Unity needs two identifiers: a **Game ID** for the whole app, and a **placement ID** per ad. The Game ID goes in Project settings. Each placement ID goes on its component as the **Ad Unit ID** property.

## Setup steps

1. Sign in to your **Unity Ads** dashboard (dashboard.unity3d.com).
2. Create a project for your app, or open the project you already made for it.
3. Copy the **Game ID** shown for the project.
4. In Kodular, open Project settings, Monetization tab, and paste it into the **Unity Ads Game ID** field. See [Ad network settings in Project settings](project-settings.md).
5. In the Unity dashboard, create one placement for each ad slot in your app. For example:
   * `Banner_Home` for the home screen banner
   * `Interstitial_LevelEnd` for the ad after a finished level
   * `Rewarded_WatchForCoins` for the rewarded ad behind your coins button
6. Add the Unity component to your screen and paste that slot's placement ID into its **Ad Unit ID** property.

The placement names above are examples. Use names that match the slot, so the dashboard report tells you which screen earns what without a lookup table.

!!! warning
    If the Game ID field is empty, the component falls back to a Kodular demo Game ID. Ads will show, but they earn for the wrong app. Fill the field with your own Game ID before you release.

## Formats

* Banner, using the `Banner_Home` style placement
* Interstitial, using the `Interstitial_LevelEnd` style placement
* Rewarded, using the `Rewarded_WatchForCoins` style placement

## Test Mode

There is no Test Mode toggle you can reach in the Designer for Unity components. Test ads show in the Companion. In exported builds, test on a device you registered in the Unity dashboard.

## Loading and showing

Unity blocks use short names: **Load** and **Show**, with a **Loaded** event. There is no Is Loaded block, so show only after **Loaded** has fired:

```
when Screen1.Initialize
  call UnityInterstitial.Load

when NextButton.Click
  call UnityInterstitial.Show

when UnityInterstitial.Ad Closed
  call UnityInterstitial.Load
```

Banner loads once with **Load** and then sits in the layout. For rewarded ads, grant the reward in the **User Earned Reward** event only. See [Choosing an ad format](choosing-formats.md).
