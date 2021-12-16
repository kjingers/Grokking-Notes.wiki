# Merge Intervals
Given a list of intervals, merge intervals that overlap at all.

So, sort based on start. Then iterate intervals 1 thorough end. If interval overlaps with previous (`b.start <= a.end`), then adjust end to the later end. Else, add the previous interval to the output and start again with the current one.

```
from __future__ import print_function


class Interval:
  def __init__(self, start, end):
    self.start = start
    self.end = end

  def print_interval(self):
    print("[" + str(self.start) + ", " + str(self.end) + "]", end='')


def merge(intervals):

  if len(intervals) < 2:
    return intervals

  merged = []

  # Sort intervals based on start
  intervals.sort(key=lambda x: x.start)

  start = intervals[0].start
  end = intervals[0].end

  for i in range(len(intervals)):
    cur_interval = intervals[i]

    if cur_interval.start <= end:
      end = max(end, cur_interval.end)
    else:
      merged.append(Interval(start, end))
      start = cur_interval.start
      end = cur_interval.end
  
  merged.append(Interval(start, end))

  return merged
```