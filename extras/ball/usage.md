### Make a Ball move on its own

#### Step 1: Add a Canvas and a Ball

1. In the Designer, drag a **Canvas** from the **Drawing and Animation** palette onto the screen.
2. Drag a **Ball** onto the Canvas. It fits nowhere else. A small black circle appears where you drop it, with `X` and `Y` set to that place.

#### Step 2: Set the movement

1. Select the **Ball**. In the **Properties** box, set `Speed` to `4`: the pixels it moves each time.
2. Set `Interval` to `500`: the milliseconds between moves.
3. Set `Heading` to `90`: the direction in degrees.
4. Leave `Enabled` on. It is on by default and lets the Ball move.

#### When the app runs

The Ball climbs 4 pixels every 500 milliseconds (half a second). At the top edge it stops, and the `Edge Reached` event runs. It runs again on every move while the Ball stays there.

`Heading` sets the direction: `0` is right, `90` up, `180` left, `270` down.

#### Change direction or place

* Set `Heading` to a new number.
* `Point In Direction`: aim at a point (x and y).
* `Point Towards`: aim at another sprite.
* `Bounce`: put it in the `Edge Reached` event with the `edge` value, so the Ball turns away from that edge.
* `Move To`: jump to x and y. The heading stays the same.

!!! warning "Common mistakes"
    Nothing moves in the Designer. The Ball moves only in the running app, and only when `Speed` is not `0`: a new Ball has `Speed` `0`. `Heading` `90` points up, not right.
