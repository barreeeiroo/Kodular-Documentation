### Set where the map opens

The place saved in `Center From String` is where a new Map opens.

#### Step 1: Add the Map

Drag **Map** from the **Maps** category of the **Palette** onto the Screen.

The bottom left corner of the map has three buttons: a padlock, a crosshair and a clock with an arrow. Point at a button to see its name.

#### Step 2: Use the padlock

The padlock decides what a drag does.

1. **Open padlock** (when you add the Map): drag the map. It slides and the Map stays where it is. Pointing at the padlock shows "Lock map movement".
2. **Closed padlock** (click the padlock): drag the map. The whole Map moves among your other components. Pointing at the padlock shows "Unlock map component".

Click it again to switch back.

#### Step 3: Save the view

1. With the padlock open, drag the map to the area you want. Zoom with the mouse wheel or a double-click.
2. Click the crosshair button, named "Set initial map to current view".
3. In the **Properties** box, `Center From String` now holds the map center and `Zoom Level` its zoom. Your app opens on the same center and zoom.

You can also type the place. `Center From String` holds the latitude, a comma and the longitude, for example:

```text
42.359144, -71.093612
```

#### Step 4: Add Markers outside the view

1. Drag the map to the other area.
2. Drag a **Marker** from the **Palette** onto the map. It appears where you drop it.
3. Click the clock button, named "Reset bounding box". The map returns to the saved view. The Marker keeps its `Latitude` and `Longitude`, so it stays at its spot outside the view.

Or select a **Marker** and type its `Latitude` and `Longitude` in the **Properties** box.

The padlock changes only the Designer. `Enable Pan` decides whether the person using your app can drag the map.

!!! warning "Common mistakes"
    Dragging and zooming in the Designer change nothing for your app until you click "Set initial map to current view". The saved view lives in `Center From String` and `Zoom Level`, not in `Bounding Box`.
