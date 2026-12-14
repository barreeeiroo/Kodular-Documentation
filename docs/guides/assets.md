# Assets

Assets are the files that ship inside your app: images, sounds, fonts, and files such as `google-services.json` for Firebase. Components pick from this list in their Designer dropdowns.

## Open the Assets Manager

Click the image icon in the Designer toolbar row, next to the gear icon. Or press `Alt` + `A`.

![The Assets Manager, zoomed](../assets/images/guides/assets/assets-manager-dialog.png)

The Assets Manager. Upload with the button, or drag files onto the drop area.

## Upload a file

1. Click **Upload asset**, or drag files onto the "Or drag files here to upload" area.
2. Pick the file from your computer.
3. The file appears in the list on the left. Click it to preview it in the pane on the right. When nothing is selected the pane reads "Click on a file to preview".

Uploaded assets get baked into the app when you export it. A file you delete from Assets is no longer in the app.

## Manage files

* **Rename** changes the file name in the list. Rename before you reference the file in a component, so the name stays stable.
* **Download** saves a copy of the file to your computer.
* **Delete** removes the file from Assets and from the next build.

Common mistake: referencing a file in a component first, then uploading it later with a different name. The component still points at the old name and the build cannot find the file. Upload first, then pick the file in the Designer.

## Where assets show up

Once a file is in Assets, pick it in the Designer:

* The app **Icon** and **Splash Image** in Project settings.
* The **Background Image** property on a screen.
* Image, Sound, and other component file properties.

For Firebase, upload `google-services.json` into Assets. The build reads it from there. See the [Firebase migration guide](component-examples/firebase-database-migration.md) for the full setup.

## Size warnings

!!! tip
    Keep total asset size down. Creator warns you when your assets get large for your plan. Large images and sounds also make your exported app bigger. Resize images before you upload them when you can.

Example: a photo from a phone camera can be several megabytes at full size. The same photo resized to screen width is a fraction of that, loads faster in the app, and keeps the total under the warning. Resize first, upload second.
