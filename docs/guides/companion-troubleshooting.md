# Companion troubleshooting

This page covers problems after you connect. For the first connection, see [Via WiFi](live-development/wifi.md) and [Via USB](live-development/usb.md).

The **Test** menu in the top bar holds the connection entries:

* **Connect to companion** pairs over WiFi.
* **Connect via USB** pairs over USB.
* **Reset connection** clears the current pairing.
* **Refresh Companion Screen** reloads the current screen on the phone.

## Symptoms and fixes

| Symptom | Fix |
|---|---|
| Pairing code is rejected | Click **Reset connection** in the Test menu, then pair again with **Connect to companion** or **Connect via USB** |
| The screen on the phone does not update | Click **Refresh Companion Screen** in the Test menu |
| Connected, but the phone shows a different project | Open the same project in Creator that you think you are editing, then refresh the Companion screen |
| USB connection is not detected | Try a different cable, enable USB debugging on the phone, then use **Connect via USB**. See [Via USB](live-development/usb.md) |

## The screen on the phone does not update

1. Click **Refresh Companion Screen** in the Test menu.
2. If the screen still does not change, make sure the project open in Creator is the same project you think you are editing. Changes only show for the open project.

## The pairing code is rejected

Click **Reset connection**, then pair again with **Connect to companion** or **Connect via USB**. A reset clears the old pairing on both sides, so the phone and Creator start clean.

## Changes do not show at all

1. Check that the Companion is connected. A disconnected phone keeps showing the last screen it loaded.
2. Reconnect from the Test menu.
3. Make a small change in the Designer and watch the phone. If nothing moves, reset the connection and pair again.
