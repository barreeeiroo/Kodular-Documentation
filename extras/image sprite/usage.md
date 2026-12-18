### Make an Image Sprite move on its own

#### Step 1: Add a Canvas and an Image Sprite

1. In the Designer, drag a **Canvas** from the **Drawing and Animation** palette onto the screen.
2. Drag an **Image Sprite** onto the Canvas. It fits nowhere else.
3. Select the **Image Sprite**. Click `Picture`, then pick an image or upload one. It appears there.

#### Step 2: Set the movement

1. In the **Properties** box, set `Speed` to `10`: the pixels it moves each time.
2. Set `Interval` to `1000`: the milliseconds between moves.
3. Set `Heading` to `180`: the direction in degrees.
4. Leave `Enabled` on. It is on by default and lets the sprite move.

#### When the app runs

The picture moves 10 pixels to the left every 1000 milliseconds (one second). At the left edge it stops, and the `Edge Reached` event runs. It runs again on every move while the sprite stays there.

`Heading` sets the direction: `0` is right, `90` up, `180` left, `270` down.

#### Change direction or place

* Set `Heading` to a new number.
* `Point In Direction`: aim at a point (x and y).
* `Point Towards`: aim at another sprite.
* `Bounce`: put it in the `Edge Reached` event with the `edge` value, so the sprite turns away from that edge.
* `Move To`: jump to x and y. The heading stays the same.

#### Rotates

`Rotates` is on by default: the picture turns with `Heading`. A picture that faces right faces the way it moves. Turn `Rotates` off to keep it the same way up.

!!! warning "Common mistakes"
    Without a `Picture` the running app draws nothing. The sprite moves only in the running app, never in the Designer, and a new one has `Speed` `0`.
