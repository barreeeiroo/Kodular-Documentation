# Offerwalls: Tapjoy, Torox, Yandex and Pangle

An offerwall shows the user a list of third party offers. Tapping an offer sends the user out of your app, and completing an offer earns you a reward. Four networks here offer one, and they each store their keys in a different place. Follow the section for your network, because the setup fields are not interchangeable.

## Tapjoy Offerwall

Tapjoy has no Project settings field. Its **SdkKey** and **PlacementName** properties live on the Tapjoy Offerwall component itself. Both properties are hidden in the Designer properties list, so set them from blocks if the Designer does not show them. Read the Tapjoy Offerwall component page for the exact property blocks.

Setup steps:

1. Sign in to your **Tapjoy** account and open your app settings.
2. Copy the **SDK key** for the app. This belongs in the component's SdkKey property.
3. Create a placement for your offerwall and copy its name. This belongs in the component's PlacementName property.
4. In Kodular, add the Tapjoy Offerwall component to your screen.
5. Set SdkKey to the SDK key and PlacementName to the placement name, in the Designer if shown, otherwise with property blocks in Screen1.Initialize.
6. Never use Test Mode for testing Tapjoy. With Test Mode on, the offerwall blocks on purpose, because Tapjoy has no test ads. Leave Test Mode off.
7. Register your test phone as a test device in the Tapjoy dashboard. Test on that phone in a built APK. The Tapjoy offerwall stays blocked in the Companion, so a blank Companion screen is expected and does not mean the setup failed.

## Torox Offerwall

Torox stores both identifiers in Project settings, Monetization tab: the **Torox App ID** and the **Torox Secret Key**. See [Ad network settings in Project settings](project-settings.md). There is no per-component key to paste.

Setup steps:

1. Sign in to your **Torox** account and open your app.
2. Copy the **App ID** and the **Secret Key** shown for the app. Keep the secret key private. It goes in Project settings, not in a public place.
3. In Kodular, open Project settings, Monetization tab.
4. Paste the App ID into the **Torox App ID** field and the secret into the **Torox Secret Key** field.
5. Add the Torox Offerwall component to your screen. No other ID is needed on the component.

Torox has no demo credentials and no fallback. If either field is empty, the offerwall cannot start. Torox also stays unavailable in the Companion, so test it in a built APK on a real device.

## Yandex

Yandex has no Project settings field either. Each component takes a **Block ID**, in the format `R-M-XXXXXX-Y`, copied from your Yandex advertising account. Yandex formats are Banner, Interstitial, Rewarded and Native Ad Layout. See [Native ads](native-ads.md) for the native wiring.

Setup steps:

1. Sign in to your **Yandex Advertising** account (Yandex RTB).
2. Open **Sites** and add your app, using the same package name as your Kodular app.
3. Create one block per ad slot, in the format you need. Name blocks after the slot, for example `home_banner` and `level_end_interstitial`.
4. Copy each block ID. A real ID looks like `R-M-1234567-1`, where the middle number is your site or block number and the last part is the block variant.
5. In Kodular, add the Yandex component to your screen and paste the block ID into its **Block ID** property.

While you build the layout, the Yandex Test Mode property in the Designer substitutes demo blocks, so you can test sizing and placement without a real Block ID. Turn Test Mode off before release, and paste the real block ID in its place.

## Pangle

Pangle App ID goes into Project settings, Monetization tab, and each component takes its own Ad Unit ID (the placement or code ID). See [Ad network settings in Project settings](project-settings.md).

Pangle formats: Banner, Interstitial, Rewarded, App Open and Native. See [Native ads](native-ads.md) for the native wiring. Pangle has no offerwall component in Kodular. It is on this page because its test setup is easy to get wrong.

Setup steps:

1. Sign in to your **Pangle** account and create your app.
2. Copy the **App ID** for the app.
3. Create one placement per ad slot, in the format you need, and copy each placement ID.
4. In Kodular, paste the App ID into the **Pangle App ID** field in Project settings, Monetization tab.
5. Add the Pangle component to your screen and paste its placement ID into its **Ad Unit ID** property.

For testing, there are two different values for the App ID field, and mixing them up breaks the test:

* While you test, put the Pangle **test App ID `8025677`** in the Pangle App ID field, and turn Test Mode on for the component. Test placements resolve only under this test App ID.
* Before release, put your **real App ID** back in the field and turn Test Mode off.

!!! note
    Pangle Test Mode only works when the App ID in Project settings is the Pangle test App ID `8025677`. With a real App ID, test placements do not resolve. An unregistered App ID fails with SDK error **40060**. If you see 40060, the App ID in Project settings is not a registered Pangle App ID for this app. Check the field value before you touch any blocks.

Pangle cannot read your Project settings App ID inside the Companion. Test Pangle in a built APK on a real device, not in the Companion.
