# PCB Log Viewer

A viewer for CSV logs from the Sigma Tek 1U643 Breakout Box and Data Logger.

We found one of these boxes in storage at work. The software that runs it is from 1999, 16-bit, and was written for Windows 3.1. I got it going on a 32-bit Windows 10 VM with NTVDM turned on, and it records and exports to CSV just fine. The problem is looking at the data afterward. Opening a 45,000-row CSV in Excel and trying to graph 39 pins isn't fun, so I made this.

It's one HTML file. Double-click it, drag a CSV onto the window, done. Nothing to install, no internet needed, and the data never leaves your PC.

## Using it

1. Download `PCB Log Viewer.html`
2. Open it in Chrome or Edge
3. Drag a logger CSV onto the window (or click Choose CSV)

Pins that actually change during the log (more than 2 V of swing) get checked automatically, so you're not staring at a bunch of flat lines from unused pins.

There's a sample log in the `Sample` folder if you want to try it before you have your own. `DOOR.CSV` is what you open in the viewer. `DOOR.DAT` is the original recording it was exported from.

## Controls

| Action | What it does |
|---|---|
| Scroll wheel | Zoom in/out where the mouse is |
| Click and drag | Pan through time |
| Shift + drag | Box zoom on a spike |
| Double-click | Back to the whole log |
| Click / right-click | Drop marker A / marker B |
| `[` and `]` | Jump to the previous/next time a checked pin switches |
| Esc | Clear markers |
| `?` | Help |

The strip along the bottom always shows the whole recording. Click or drag on it to move around.

With both markers down you get a table with min, max, average voltage and edge count for each pin between them. Save PNG grabs the current view (with the legend and that table) for write-ups.

Overlay puts everything on one voltage axis. Stacked gives each pin its own lane like a logic analyzer. There's a light mode too.

## CSV format

What the logger's File > Export puts out:

```
12:57:08,28.2,27.9,0.1,...
```

Time, then Pin 1 through Pin 37, then A1 and A2. The logger only stamps whole seconds, so the viewer spaces the samples out evenly inside each second. Sub-second timing is close but not exact.

## Things to know

- **Don't open the CSV in Excel and save over it.** Excel can change the time format or drop the seconds completely. Viewing is fine. Better yet, keep the original `.dat` recordings. You can always export a new CSV from those. Use File > Save As in the logger software, because anything left in `temp.dat` gets overwritten the next time you record.
- **A1 and A2:** Not documented anywhere I've found. In the `.dat` they're stored the same way as Pins 1-37 and convert to volts the same way, so they look like two more DC channels. They were idle in the one log I have so far.
- **AC readings:** The `.dat` has 8 more values per sample that the CSV export leaves out. They sit right around mid-scale on the A/D, which is what an idle AC input would look like, and the old software has an AC window with 8 readouts. My guess is that's what they are, but I haven't confirmed it.
- The box's A/D is 10-bit with ±(1% + 3 digits) accuracy, so a few tenths of a volt of jitter on a line is normal.
- If the logger gets paused and restarted in the same file, the gap shows as a break in the trace instead of a straight line across it.

## About

Made by Spencer Moore. If something doesn't load right or you've got a log that breaks it, open an issue or email me at spencer@64bit.io. If you know what A1 and A2 actually are, I'd like to hear that too.
