# Project settings

Project settings hold the details about the whole app. The screen properties you set in the Designer apply to one screen. Project settings apply to every screen.

Click the gear icon in the Designer toolbar row, next to the image icon and the robot icon. The **Project settings** dialog opens with five tabs: **General**, **Theming**, **Publishing**, **Monetization**, and **API Keys**.

Settings save as you type. Close the dialog with the **X** at the top right when you are done.

## General

![Project settings, General tab](../assets/images/guides/project-settings/general-dialog.png)

The Project settings dialog, General tab.

* **App Name** is the name users see in the phone launcher, the settings screen, and other parts of Android. You change the project name on the Projects screen, and the app name here. They can differ. Example: your project is called `MyShopApp`, and users see `My Shop`.
* **Icon** is the launcher icon next to the app name. Use a square or round PNG image. The dialog recommends 512x512 pixels. Pick the image from Assets with the upload button next to the field. Upload it first if it is not there yet.
* **Splash Screen** shows a branding screen while your app loads. Turn the checkbox on, then pick a **Splash Image**, which also comes from Assets. Leave the checkbox off if you do not want a splash screen.
* **Accepted Shared Text Types** lists the shared text types other apps can send into Screen1. It is None by default. Set a type only if you want your app to receive text that users share from other apps.
* **Sizing** picks how layouts are sized. **Responsive** uses the real size of the device screen. **Fixed** builds the layout for one fixed size screen and scales it. See [Responsive sizing](responsive-design.md) for which one to pick.
* **Show Lists As Json** changes how lists are shown in blocks. With it off, a list of three numbers reads `(1 2 3)`. With it on, the same list reads `[1, 2, 3]`. Leave it off unless a web API or another service needs your lists in JSON text form.
* **RTL Support** switches layouts to right to left when the phone language uses a right to left script. Turn it on if your app targets a right to left language.
* **Tutorial URL** loads Kodular tutorials into your project.
* **Default File Scope** picks where file components read and write by default. The File component has its own scope property. If a file lands in the wrong place, check the component property first.

## Theming

![Project settings, Theming tab](../assets/images/guides/project-settings/theming-dialog.png)

The Project settings dialog, Theming tab.

* **Primary Color** is the color used most often across your screens and components. It is usually your brand color. Example: a shop app uses its purple logo color here, so buttons and the title bar come out purple.
* **Primary Color Dark** is the darker variant used for darker regions such as the status bar. Pick a darker shade of the primary color.
* **Accent Color** themes secondary elements such as scrollbars, text box cursors, and checkboxes. Pick a color that stands out from the primary, for example orange against purple.
* **Theme** picks the overall Light or Dark Material theme. **Default** follows the device. Pick Light or Dark only if you want to force one look.

## Publishing

![Project settings, Publishing tab](../assets/images/guides/project-settings/publishing-dialog.png)

The Project settings dialog, Publishing tab.

* **Target SDK Level** is set by Kodular Creator. Do not edit it.
* **Minimum SDK Level** is the lowest Android version that can install your app. Phones below that version cannot install it. Keep it as low as you can to reach more devices. Example: **Android 6.0 (API 23)** means phones on Android 6.0 or newer can install the app, and older phones cannot.
* **Package Name** uniquely identifies your app in app stores. Write it in lowercase letters and dots, for example `com.example.myshop`. Choose it once and keep it. Changing it later means stores see a different app.
* **Version Code** is the number stores use to tell your versions apart. Start at 1. Increase it by 1 every time you export for publishing: 1, then 2, then 3. Play rejects an upload with a Version Code that is not higher than the previous upload. See [Publishing your app](publishing.md).
* **Version Name** is the version text users see, for example `1.0`, then `1.1`. It can be any text and does not need to match the Version Code.

## Monetization

The Monetization tab holds the app-wide IDs for ad networks, such as the Google Ads App ID, the Start.io App ID, the Unity Ads Game ID, and the AppLovin SDK Key. See [Monetization project settings](monetization/project-settings.md) for which field each network needs and what happens when a field is empty.

![Project settings, Monetization tab](../assets/images/guides/monetization/project-settings-monetization.png)

The Project settings dialog, Monetization tab.

## API Keys

![Project settings, API Keys tab](../assets/images/guides/project-settings/api-keys-dialog.png)

The Project settings dialog, API Keys tab.

* **Google Play Games App ID** connects your app to Google Play Games. The ID comes from the Play Games services setup for your app in Play Console.
* **OneSignal App ID** connects your app to OneSignal push notifications. The ID is shown in your OneSignal app settings.
* **Google Maps API Key** connects your app to Google Maps. The key comes from Google Cloud Console, under APIs and Services, Credentials.
* **Google Cloud Project Number** connects the Play Integrity component to your Google Cloud project. It is the numeric project number shown in Google Cloud Console project settings.
