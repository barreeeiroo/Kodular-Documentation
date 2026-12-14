# Importing extensions

Extensions add components that are not built into Kodular. You get an extension as a `.aix` file. This page covers importing one. To build your own, see [Create Extensions](extensions/create-extensions.md).

## Import an extension

1. Download the `.aix` file from whoever made the extension. Extension files are shared in the Kodular community and by the developers who build them.
2. Open your project in the Designer.
3. Open the **Extension** category at the bottom of the Palette.
4. Click **Import extension**.
5. Pick the `.aix` file from your computer and confirm.

The extension components appear in the Palette under their own group, named after the extension. From there they behave like built in components: drag them into the Viewer, set their Designer properties, and use their blocks in the Blocks editor.

```
Palette
  User Interface
  Layout
  ...
  Extension
    Import extension
    MyExtension          (appears after import)
      MyButton
      MyLabel
```

An extension belongs to the project you import it into. Import it again in each project that uses it. Exporting the project as `.aia` carries the extension with it when you share the project file.

## Common errors

* **The file picker finds nothing.** You selected the wrong file type. The picker wants a `.aix` file. A `.zip` or `.aia` file placed there is rejected. Download the extension file itself, not an archive of it.
* **The group is already in the Palette.** The extension is already imported in this project. You do not need to import it twice. If the component you want is missing, check the group name at the bottom of the Palette, or import the extension into the project you are actually editing.
