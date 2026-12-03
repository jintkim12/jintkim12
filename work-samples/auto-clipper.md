# Auto-Clipper | Checking a clip boundary

A proposed clip ran from **12.10 to 14.00 seconds**. On the timeline it looked like a complete phrase. The word that opened the phrase had started at 11.40, and the transcript assigned overlapping time to two words before it.

| Time | What the boundary test contains |
| --- | --- |
| 10.00–11.10 | First word in the overlap |
| 10.70–11.80 | Second word overlaps both neighbors |
| 11.40–12.50 | Third word crosses the proposed 12.10 start |
| 14.00 | End of the phrase |

Moving the cut to 11.40 would still split the second word. Following the overlaps back to the first word produced a proposed **9.88–14.12** clip, including the planner's padding. The previous sentence stayed out. The change triggered another scoring pass and a review flag, and the original transcript timestamps stayed intact.

This is one narrow check inside a video pipeline that transcribes, ranks candidates, reframes and exports clips. The twelve opening-boundary tests include overlapping words, touching intervals, source limits and maximum clip duration. The example uses handwritten timings. Judging the edit by ear still requires the source recording.
