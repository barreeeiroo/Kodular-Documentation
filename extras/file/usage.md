### Where files are saved and how to name them

The **File** component works inside one folder, the scope. `Save File`, `Append To File`, `Read From` and `Delete` use it.

#### Pick the scope

1. In the Designer, drag a **File** from the **Storage** palette onto the screen.
2. Select the **File** component and set `Default Scope`, a list of six choices. Leave it at `App`, the default.
3. Leave the `Scope` block alone unless the app must switch folders while it runs.

`Default Scope` is the folder the component starts with. `Scope` is the same setting as a block, and the last one you set wins. The `Default File Scope` setting under Project settings does not affect the **File** component.

| Scope | Where its files live |
|:--|:--|
| `App` | The app's own folder on the device storage: `Android/data/`, then the app's package name, then `/files` |
| `Asset` | Inside the app package, at `file:///android_asset/`. Read only |
| `Cache` | The app's cache folder, for temporary files |
| `Legacy` | Old rules: a name starting with `/` comes from the root of the device storage, any other name from `Private`. The root paths fail on Android 11 or later |
| `Private` | The app's private folder. Other apps, such as file managers, cannot see it |
| `Shared` | A shared folder on the device storage. Type the folder first, as in `Pictures/photo.png` |

#### Type a file name

With the scope `App`, type only the name: `notes.txt` lands in that folder.

* A name can include folders: `Save File` with `notes/todo.txt` creates `notes` and the file in it.
* To read a file packed inside the app (an asset), start the name with two slashes: `//names.txt`. The text arrives in the `Got Text` event. Assets are read only: `Save File`, `Append To File` and `Delete` refuse such a name.
* Only the `Legacy` scope reads a starting `/` as the root of the device storage. Elsewhere the `/` is dropped, so `/notes.txt` is `notes.txt`.

#### Make Full Path

`Make Full Path` turns a scope and a name into one text: the file's full address, starting with `file:///`. Give it to other components that need a file. It does not create the file.

#### Testing with the Companion

While you test with the Companion, assets come from a folder named `assets` inside the Companion's own folder (`Kodular/assets` on Android 9 and older).

!!! warning "Common mistakes"
    In the `App` scope, a full path such as `/storage/emulated/0/Download/a.txt` is not read from that place: the first `/` is dropped and the app looks inside its own folder. In the `Shared` scope, always type the folder before the file name.
