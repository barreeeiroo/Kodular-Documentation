### Share text between your app and the web page

The **Web Viewer** and its page share one text, the [`Web View String`](#web-view-string). Blocks read and write it as a property. The page reads it with `window.Kodular.getWebViewString()` and writes it with `window.Kodular.setWebViewString(text)`.

#### Step 1: Make the page

Save this page as `chat.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
</head>
<body>
  <p id="fromApp"></p>
  <button onclick="readAgain()">Read again</button>
  <button onclick="sendToApp()">Send to app</button>
  <script>
    function readAgain() {
      document.getElementById("fromApp").textContent = window.Kodular.getWebViewString();
    }
    function sendToApp() {
      window.Kodular.setWebViewString("hello from the web page");
    }
    readAgain();
  </script>
</body>
</html>
```

The page shows the string when it loads and each time you tap **Read again**. **Send to app** writes a new string.

1. In the Designer, click **Upload file** in the **Media** panel and upload `chat.html`. The file appears in the list.
2. Drag in a **Label** for the text the page sends, then a **Web Viewer** under it. Set the Label's `Text` to empty. The Web Viewer fills the rest of the phone preview.
3. Set the Web Viewer's `Home Url` to `file:///android_asset/chat.html`. An uploaded file has this address, with its name at the end.
4. Leave `Enable JavaScript` on, as it is by default. Without it the page's script cannot run, so it cannot read or write the string.

#### Step 2: Add the blocks

1. In the `Initialize` event of `Screen1`, set the Web Viewer's `Web View String` to `hello`.
2. In the Web Viewer's [`Web View String Change`](#web-view-string-change) event, set the Label's `Text` to `value`. The event runs only when the page's script calls `setWebViewString`, not when blocks set the property.

#### Step 3: Try it

1. Start the app. The page opens inside the Web Viewer.
2. Tap **Read again**. The first line of the page shows `hello`.
3. Tap **Send to app**. The Label above the page shows `hello from the web page`.

#### Good to know

* `window.AppInventor` and `window.Makeroid` are older names of the same object. Pages that use them keep working.
* `Home Url` also takes a web address. [`Load HTML`](#load-html) takes the HTML text itself instead of a file.
* [`Evaluate JS`](#evaluate-js) runs a script written in your blocks inside the page. [`After JS Evaluated`](#after-js-evaluated) then runs with the result. Text results come wrapped in quotation marks; a script with no result gives the text `null`.

!!! warning "Common mistakes"
    * The page read the string before your blocks set it, so its first line is empty. Tap **Read again** after setting the string.
    * `Enable JavaScript` is off. The page's script never runs, so nothing happens.
    * You wait for `Web View String Change` after setting the string from blocks. It only runs when the page writes the string.
