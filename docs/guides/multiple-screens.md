# Working with multiple screens

Most apps need more than one screen. The Designer toolbar row above the Viewer holds the screen buttons.

![Designer toolbar row with the screen buttons, zoomed](../assets/images/guides/designer/designer-toolbar-crop.png)

**Add Screen**, **Copy Screen**, and **Manage Backups** sit next to the screen switcher. **Remove Screen** is at the right end of the same row.

* The screen switcher next to the project name shows the screen you are editing. Click it to switch screens.
* **Add Screen** creates a new blank screen.
* **Copy Screen** duplicates the current screen, components and blocks included. Use it when two screens share a layout, for example a product list and a favourites list, instead of rebuilding the second one.
* **Remove Screen** deletes the current screen. Screen1 itself cannot be removed.

## The blocks you need

In the Blocks editor, the **Control** category holds the screen blocks:

* **open another screen** opens a screen by name.
* **open another screen with start value** opens a screen and passes one value to it.
* **get start value** returns the value the current screen was opened with.
* **close screen** closes the current screen.
* **close screen with value** closes the current screen and returns one value to the screen that opened it.
* **close application** closes the whole app.

See the [Control blocks](../blocks/control.md) reference for each block.

## Worked example: a product detail screen

Screen1 shows a list of products. Screen2 shows one product and a quantity picker. The user picks a quantity on Screen2 and comes back to Screen1.

1. In the Designer, click **Add Screen**. Rename the new screen `Detail`. Add a Label and a Button to it.
2. Rename the Label on Detail to `ProductLabel`. Set its Text to nothing for now, the blocks fill it.
3. Go to Screen1. Add a Button for each product, or one button for a tapped list item. In that button's Click handler, use **open another screen with start value**. Set the screen name socket to `Detail` and the start value socket to the product name text, for example the tapped row text.
4. Switch to Detail. In the Screen **Initialize** event, set **ProductLabel.Text** to **get start value**.
5. On Detail, add a quantity Label and plus and minus buttons if you want a picker. Keep a variable, for example `Quantity`, starting at 1.
6. When the user taps the Done button on Detail, run **close screen with value** with `Quantity` in the value socket.
7. Back on Screen1, the **Other Screen Closed** event runs. Its parameters are `other Screen Name` and `result`. If `other Screen Name` is `Detail`, set a label on Screen1 to `result` to show the quantity the user picked.

Block flow:

```
Screen1 button Click
  open another screen with start value
    screen: Detail
    start value: "Red shoes"

Detail Initialize
  set ProductLabel.Text to (get start value)

Detail Done button Click
  close screen with value (Quantity)      example: 3

Screen1 Other Screen Closed
  if other Screen Name = Detail
  set label Text to result                shows: 3
```

## Passing data rules

1. On the first screen, use **open another screen with start value**. Put the value you want to pass in the block socket. The value can be text, a number, a list, or a dictionary.
2. On the second screen, use **get start value** where you need that value. Read it in the Screen **Initialize** event if you need it right away, or store it in a variable.

A screen can only receive one start value and return one result value. If you need to pass several pieces of data, pack them into one list or one dictionary before you open the next screen. Example: a list with the product name and the price goes across as one start value, and the opened screen reads item 1 and item 2 out of it.

Common mistake: opening Screen2 with **open another screen** and then wondering why **get start value** is empty. The plain block passes nothing. Use the with start value block whenever the second screen needs data.
