---
title: "A timing sheet for short GIF loops"
---

[Game Night Field Notes](./)　/　03

# Find the extra pause in a looping clip

A spinner moves at a steady speed until the clip starts over. It waits for a fraction of a second at the top, every time. A common cause is keeping the same pose twice, once as the last frame and again as the first.

## Choose a repeatable marker

Record a spinner you made or use a clip you have permission to share. Find two moments when its leading edge crosses twelve o’clock in the **same direction**. For a bouncing object, matching the position alone would allow one upward and one downward pass.

Suppose the first crossing is at 1.2 seconds and the next is at 4.2. The length to export is 4.2 − 1.2 = **3.0 seconds**.

## Build a timing sheet

For an evenly sampled loop, include the first crossing and stop just before the second. Each row below describes the same three seconds.

| Frames per second | Time per frame | Frames in one lap | Last sampled time |
| --- | --- | --- | --- |
| 5 | 200 ms | 15 | 4.00 s |
| 10 | 100 ms | 30 | 4.10 s |
| 20 | 50 ms | 60 | 4.15 s |

At 10 frames per second, keeping the 4.2-second frame as well yields 31 frames. If the exporter holds each frame for 100 milliseconds, the repeated pose lasts about 200 milliseconds across the seam.

## Run a controlled comparison

Use your editor or the video converter in [Free GIF Tools](https://aigif.pro/). Make two exports with the same dimensions, frame rate and start time. Change only the duration.

- **A** runs for 3.0 seconds. Watch the marker for three complete laps.
- **B** runs for 3.1 seconds. Watch for a hold or a tiny step backwards at the join.

Frame selection and timing can vary between encoders. Inspect the actual last and first frames before deciding which clip to keep. If both versions pause, check for a long delay stored on a single frame or a pause in the original recording.

## Share the result

~~~text
Source start and next matching pose
Export duration, width and frame rate
Observed frame count and longest frame delay
What happens at the join
One-sentence text description of the clip
~~~

If the loop explains how to claim something in a game, put the steps in text alongside it. A reader with animation disabled should still be able to follow the instructions.

[Back to all three notes](./)
