# Backups and Trash

Two different safety nets live in Creator. Screen backups keep copies of one screen while you work. Trash keeps deleted projects for a while after you delete them.

## Screen backups

Click **Manage Backups** in the Designer toolbar row, above the Viewer. You get a dialog for the current screen.

![Manage Backups dialog, zoomed](../assets/images/guides/backups-and-trash/manage-backups-dialog.png)

The Manage Backups dialog. A fresh screen has no restore points yet.

* Restore points are created automatically when the screen is saved.
* **Back up now** makes a restore point on demand. The button sits in the dialog footer.
* **Restore** puts a restore point back onto the current screen. The screen you are editing is replaced.
* **Restore to new screen** adds the restore point as a new screen and leaves the current screen untouched. Use this one to compare versions side by side.

!!! info
    How often automatic backups run and how long they are kept depends on your plan. The dialog states the line for your plan. On Max, automatic backups run every hour and are kept for 30 days.

### Take a backup before a risky change

1. Open **Manage Backups**.
2. Click **Back up now**.
3. Close the dialog and make your change, for example an AI edit that rewrites the screen blocks.

### Restore a screen after a bad change

1. Open **Manage Backups** on the damaged screen.
2. Find the restore point from before the change in the list.
3. Click **Restore** to replace the screen with that point, or **Restore to new screen** to keep both versions and compare.

Worked example: AI rewires a checkout screen and the total stops updating. You restore the point from before the edit instead of debugging the new blocks. If you are not sure which point is good, use **Restore to new screen** first, test the copy in the Companion, and delete the bad screen when the copy works.

## Project Trash

On the Projects screen, the **Trash** button sits next to **New Folder**.

![The Trash dialog, zoomed](../assets/images/guides/backups-and-trash/trash-dialog.png)

The Trash dialog. An empty trash reads "No projects in your trash."

Deleting a project card does not delete the project right away. It moves the project to Trash. Projects stay in Trash for 30 days. After that they are deleted for good.

### Move a project to Trash

1. On the Projects screen, find the project card.
2. Click the trash icon on the card.
3. The card leaves the list. The project is in Trash now, not deleted yet.

### Restore a project from Trash

1. Click **Trash** next to **New Folder**.
2. Find the project in the list.
3. Click **Restore**. The project goes back to the Projects screen with its screens and blocks intact.

### Delete a project forever

1. Open **Trash**.
2. Click **Delete forever** on the project.
3. There is no undo after this. The 30 day countdown only runs while the project sits in Trash. Once it is gone, it is gone.
