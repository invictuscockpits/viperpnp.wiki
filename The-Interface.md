# The Interface

ViperPNP is one window. The left sidebar stays visible everywhere, and the main area switches between tabs: **Job, Panels, Boards, Feeders, Parts, Packages, Vision, Machine, Log**.

![The Machine tab with the sidebar](images/machine.png)

## The sidebar

**Cameras.** Top and bottom live views are always on. A crosshair reticle is drawn over each view and rotates with the selected tool, with the north arm in a contrasting color so orientation reads at a glance. Click a pane to enlarge it in a lightbox. Each camera has an LED button for its light, and whenever a vision operation runs, its processed working image (masks and detections included) flashes over the pane for about a second and a half.

The views are polled single frames rather than an MJPEG stream. That is deliberate: infinite multipart streams eventually bloat and freeze embedded webviews, and polling is self-healing by construction. If a frame fails, the pane retries on its own.

**Connect, Home, and tool selection.** Connect opens the serial port once (ViperPNP never auto-connects in a retry loop, because repeated connect attempts reset some controllers over and over). The tool selector switches between the camera and each nozzle; jog and the DRO follow it.

**Jogging.** A D-pad jogs X and Y with a Park button in the center (safe Z first, then X and Y). A separate Z column has its own Park that raises every nozzle to Safe Z, and it works even before homing. Step sizes are 0.01, 0.1, 1, 10, and 100 mm, with a vertical speed slider from 5 to 100 percent. Rotation gets its own pair of buttons plus a park-to-zero.

**Step and Continuous.** In Step mode each press moves one increment. In Continuous mode, holding a direction streams smooth motion until you let go, like a CNC pendant. Segment length and pacing are tunable for slower controllers.

**I/O.** Vac 1, Vac 2, Top light, and Bottom light toggles, each showing its live state.

**DRO.** X, Y, Z, and C for the selected tool.

## Keyboard shortcuts

Shortcuts use physical key positions, so they work regardless of NumLock, and they are ignored while you are typing in a field.

| Key | Action |
|---|---|
| Arrow keys | Jog X and Y |
| PageUp / PageDown | Jog Z |
| Numpad 5 | Cycle the step size |
| Numpad 8 | Toggle Step / Continuous |
| Numpad 9 | Cycle the tool: camera, then each nozzle |

In Continuous mode, holding an arrow key streams motion and releasing it stops. Losing window focus stops any held motion.

## The save model

Nothing is written to disk behind your back. Edits mark the configuration dirty, the header button changes from **Saved** to **Save**, and clicking it persists everything: machine settings, parts, packages, changed boards, and changed jobs. Every save also takes an automatic backup snapshot of `machine.xml` (the newest 40 are kept), and the General card can snapshot and restore backups on demand. The desktop app also saves the configuration automatically when you close it.

Two exceptions exist because losing them would hurt: job progress is saved after every placement during a run, and nozzle-tip calibration takes its own `pre-nozzle-cal` backup before it starts.

## Status and errors

The header shows Enabled, Homed, and Busy badges plus an Online indicator for the backend connection. Errors that stock OpenPnP would show in a dialog appear as a dismissible banner and stay until you dismiss them. When the machine is connected but not homed, a banner says exactly which controls are gated and offers **Home now**; jog and Z-park still work.

## The Log tab

The same log the desktop OpenPnP shows, in the app: level filter from Trace to Error, pause and resume, search, and a download button for bug reports.
