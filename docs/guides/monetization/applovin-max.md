# AppLovin MAX

AppLovin MAX (often written AppLovin Max) needs a shared SDK key plus one ad unit ID per component. The SDK key goes in Project settings. Each ad unit ID goes on its component.

## Setup steps

1. Sign in to your **AppLovin** account and open the MAX dashboard.
2. Open **Account, Keys** and copy your **SDK key**.
3. In Kodular, open Project settings, Monetization tab, and paste the SDK key into the **AppLovin SDK Key** field. See [Ad network settings in Project settings](project-settings.md).
4. In the MAX dashboard, create one ad unit for each ad slot in your app. Pick the same format as the Kodular component you will use it with.
5. Copy each ad unit ID into the matching component's **Ad Unit ID** property in the Designer.

Name your MAX ad units after the slot, for example `home_banner`, `level_end_interstitial`, `watch_for_coins_rewarded`, `app_open_warm`. Clear names make the dashboard report readable without a separate lookup list.

If the SDK Key field is empty, ads never load.

## Formats

* Banner
* Interstitial
* Rewarded
* App Open
* MREC
* Native (see [Native ads](native-ads.md))

For Native ads the ad unit must be a **Manual** type unit in the MAX dashboard. Automatic units will not fill a native layout, and no block setting fixes that. Create the unit as Manual before you wire the component.

## Placements: a worked example

Placements name the spot in your app where an ad was requested and shown. Set them so earnings reports line up with screens.

* **ShowPlacement** (all AppLovin MAX ad components): names the placement shown with the ad. Set it when you show the ad, for example `level_end` when the interstitial follows a finished level.
* **Placement** (Banner and MREC components only): names the placement that requested the ad when it loaded, for example `home_banner` on Screen1.

Worked example: on Screen1, the Banner component has Placement set to `home_banner` in the Designer. When the user finishes a level and you show the interstitial, your blocks set ShowPlacement to `level_end` before calling Show. Later, the MAX report separates home banner earnings from level end interstitial earnings by those names.

## Mediation debugger

Use the debugger when a real build will not fill and you need to see why.

1. Build an APK with VerboseLogging on (see Extras below) and install it on your device.
2. In blocks, call **Show Mediation Debugger** on the interstitial component, for example from a Button1.Click event behind a debug button.
3. Open the app, tap the debug button, and read the network list the debugger shows. A network with no fill, a missing ad unit, or a wrong placement shows up there by name. The method block is named **Show Mediation Debugger** and lives on the interstitial component.

Remove the debug button, or keep it out of the release flow, before you publish. A mediation debugger button in a release build does nothing for users.

## Extras on the components

* **Muted**: start video ads muted.
* **VerboseLogging**: extra log output while you debug a fill problem. Leave it off in release builds.
* **Show Mediation Debugger**: a method on the interstitial component that opens AppLovin's mediation debugger on the device. Use it when ads will not fill in a real build.

## Test Mode

There is no Test Mode toggle for AppLovin MAX components. Test Mode is process wide: it must be requested before the first ad loads, so set your test device up before you run a real build.

Register a test device like this:

1. In the MAX dashboard, open the settings for your app and find the test device section.
2. Add your test phone using the device identifier the dashboard asks for.
3. Build and install a fresh APK on that phone. Test Mode is set process wide by the SDK, so a device added after the app has already loaded ads needs a fresh app start before test ads apply.

Done this way, your own testing never generates billable impressions.

## Loading and showing

AppLovin MAX blocks use short names: **Load** and **Show**, with a **Loaded** event and an **Ad Closed** event. There is no Is Loaded block, so show only after **Loaded** has fired:

```
when Screen1.Initialize
  call MaxInterstitial.Load

when NextButton.Click
  set MaxInterstitial.ShowPlacement to "level_end"
  call MaxInterstitial.Show

when MaxInterstitial.Ad Closed
  call MaxInterstitial.Load
```

For rewarded ads, grant the reward in the **Rewarded** event only. Banner and MREC load once with **Load** and then sit in the layout.
