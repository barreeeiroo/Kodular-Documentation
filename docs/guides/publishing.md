# Publishing your app

You build your app from the **Export** menu in the top bar.

![The Export menu, zoomed](../assets/images/guides/publishing/export-menu-crop.png)

The Export menu. Pick Android App (.apk) or Android App Bundle (.aab).

* **Android App (.apk)** installs on a phone. Use it to test on your own device or to send the app file to someone else.
* **Android App Bundle (.aab)** is the file Google Play accepts for publishing. Use it for the store.

## Before you export for Play

Work through this list every time you publish an update:

1. Open Project settings, Publishing tab. Set the **Package Name** if this is the first build. Leave it unchanged on later builds.
2. Increase **Version Code** by 1. Play rejects any upload that is not higher than the previous upload.
3. Make sure your keystore is imported. See [Your keystore](keystore.md). The app is signed with that keystore.
4. Turn **Test Mode** off on the Pollfish component. Pollfish test surveys are on by default.
5. Replace any demo or test ad unit IDs on your ad components with your own IDs.

![Project settings, Publishing tab, zoomed](../assets/images/guides/project-settings/publishing-dialog.png)

The Publishing tab. Version Code and Package Name live here.

## Export an APK to test

1. Click **Export**, then **Android App (.apk)**.
2. Wait for the build to finish.
3. Download the file and copy it to the phone you want to test on, or install it directly if you downloaded on that phone.
4. Open the file on the phone. Android asks once if installing from this source is allowed. Allow it, then tap **Install**.

If the phone blocks the install, open the phone settings for browser or file installs and allow installs from that source. Then open the APK file again.

## Upload an AAB to Google Play

You need a paid Google Play Console developer account first. Then:

1. Click **Export**, then **Android App Bundle (.aab)**.
2. Wait for the build to finish and download the .aab file.
3. In Play Console, choose **Create app**. Enter the app name. Use the same **Package Name** you set in Project settings.
4. Open the new app and go to **Release**, then **Production**.
5. Create a release and upload the .aab file you downloaded.
6. Fill in the store listing: short and full descriptions, app icon, and at least two phone screenshots.
7. Complete the content rating questionnaire and the target audience section.
8. Set pricing to **Free** if your app is free.
9. Roll the release out. Google Play reviews the app before it goes live. The first review can take a few days.

!!! warning
    Two things lock you in once an app is on Play. You cannot change the **Package Name**. You cannot change the signing keystore. Publishing as a new app is the only way around either one, and users of the old listing do not move over automatically.

## Common failures

* **Play says the Version Code is too low.** The uploaded build has the same or a lower Version Code than the version already on Play. Raise it by 1 in Project settings, Publishing tab, export again, and upload the new file.
* **Play says the package name does not match.** The uploaded file uses a different Package Name than the app you created in Play Console. Set the Package Name in Project settings to the one the listing uses, export again, and upload again.
* **Play says the signing key does not match.** The build was signed with a different keystore than the one already on Play. Import the original keystore in Preferences, export again, and upload again. See [Your keystore](keystore.md).
