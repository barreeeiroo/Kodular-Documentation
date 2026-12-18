### Start another app with the Activity Starter

#### What each property holds

| Property | What it holds |
|:--|:--|
| `Action` | What to do, as a name Android knows, for example `android.intent.action.VIEW`. |
| `Data Uri` | What the action works on, for example a web address. |
| `Data Type` | The kind of data the other app expects. Leave it empty unless the request needs it. |
| `Activity Package`, `Activity Class` | One exact app and one of its screens. |
| `Extras` | Key and value pairs for the other app, as two-item lists. |
| `Extra Key`, `Extra Value` | The older single pair. Use `Extras` instead. |
| `Result Name` | The key the other app returns text under. Empty if you expect none. |
| `Result`, `Result Type`, `Result URI` | What came back: text, kind of data and address. `Result` is cleared at each `Start Activity`. |

#### Four requests to copy

Set these properties, leave the rest empty and call [`Start Activity`](#start-activity) from a Button's `Click` event.

1. **Open a web page.** `Action` is `android.intent.action.VIEW` and `Data Uri` is `https://www.kodular.io`. The browser opens the page, or Android asks which app to use.
2. **Show a place in a map app.** `Action` is `android.intent.action.VIEW` and `Data Uri` is `geo:0,0?q=1600+Amphitheatre+Parkway%2C+CA` (spaces as `+`, commas as `%2C`). A map app opens at that address.
3. **Open the dialer.** `Action` is `android.intent.action.DIAL` and `Data Uri` is `tel:2125551212`. The dialer opens with the number filled in; the user taps Call.
4. **Open another Kodular app.** `Action` is `android.intent.action.MAIN`, `Activity Package` is the app's package name (shown on the My Projects page) and `Activity Class` is that name plus `.Screen1`. The app opens on its first screen. This works when the other app kept the package name Kodular gave it. With a different package name typed in Project settings, `Activity Class` starts with the package the app was made with, which the My Projects page does not show.

Android lists more actions on its [Common intents](https://developer.android.com/guide/components/intents-common) page.

#### What comes back

* [`After Activity`](#after-activity) runs when the other app finishes normally. [`Activity Canceled`](#activity-canceled) runs when the other app closes without returning text, for example when the user backs out of it.
* For text back, set `Result Name` to the key the other app returns text under. `result` in `After Activity` and the `Result` property then hold it. A Kodular app uses `APP_INVENTOR_RESULT` when it calls [`close screen with plain text`](../../blocks/control.md#closescreenwithplaintext).
* [`Resolve Activity`](#resolve-activity) returns the class name Android picks for this request, or empty text when it finds none or cannot see the app. Empty text is not proof that nothing will open.
* `ActivityError` never runs. If no app can handle the request, the error goes to the `Error Occurred` event of the screen the Activity Starter is on. Without blocks there, the app shows `Error 601: No corresponding activity was found.` and keeps running.

!!! warning "Common mistakes"
    * `Action` is empty, or is `android.intent.action.MAIN` with no `Activity Package` and `Activity Class`. Nothing starts and you get error 602.
    * `Data Type` is still filled from an earlier request. Empty it, or no app matches.
