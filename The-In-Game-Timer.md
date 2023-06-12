# The In-Game Timer

In EDGE, there are only 22 possible values for milliseconds:

```python
.00, .04, .09, .13, .18, .22, .27, .31, .36, .40, .45, 
.50, .54, .59, .63, .68, .72, .77, .81, .86, .90, .95
```

These correspond to n/22 for every n from 0 to 21 rounded down to 2 decimals, and are called **ticks.**

In memory, the `timer` variable keeps track of the number of ticks since the level started. Timing starts after the loading screen fades and ends before the results screen appears. Pausing the game or minimizing the window stops the timer. Dying or selecting “last checkpoint” does not reset the timer to when the checkpoint was first reached.

Strangely, the timer increments every 1/30 of a second even though one in-game second is only 22 ticks long which leads to the in-game timer running about 36% faster than real time.

# EDGE Time

When you start to gain EDGE time, the `edging` variable is set from 0 to 1. The `current_edge_time` variable is set to 0 and is incremented every tick. This is the time that gets displayed next to the cube.

When you stop gaining EDGE time, the `edging` variable is set to 0. `current_edge_time` stops increasing and its value is added to the `total_edge_time` variable.

After finishing a level, `timer` is displayed as “level time”, `total_edge_time` is displayed as “edge time”, and `timer - total_edge_time` is stored in `final_edge_time` and displayed underneath. This is the time used for determining your rank.

# Memory Pointers and Offsets

| Variable | Type | Pointer and Offsets |
| --- | --- | --- |
| `timer` | 4 Bytes | `edge.exe+1F9064, 10C` |
| `edging` | Byte | `edge.exe+1F9064, 6C` |
| `current_edge_time` | 4 Bytes | `edge.exe+1F9064, 78` |
| `total_edge_time` | 4 Bytes | `edge.exe+1F9064, 108` |
| `final_edge_time` | 4 Bytes | `edge.exe+1F9064, 110` |