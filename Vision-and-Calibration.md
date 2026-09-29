# Vision and Calibration

OpenPnP already flashes each vision result in its camera view for about a second. ViperPNP builds that into a rule: every vision operation shows you what it saw and keeps it around. Bottom-vision alignment, the fiducial locator (including failed detections), calibration diagnostics, and nozzle-tip calibration all publish their processed working images, masks and detections included. The images flash over the sidebar camera panes as they happen, and stay on the Vision tab with captions carrying the part and the measured offsets, so you can study a detection after the fact instead of catching it live.

![The Vision tab](images/vision.png)

## The pick and align test bench

Dialing in a part used to mean running a job and hoping. The bench on the Vision tab runs one part at a time through the exact job sequence:

1. **Pick**: a job-identical feed with the part-off check, the pick, and the part-on check.
2. **Hold over camera**: parks the part above the bottom camera with no retreat to Safe Z, so you can tune the part's pipeline with the real part in view.
3. **Align**: runs bottom vision and reports the measured offsets. With "keep over camera" checked, the part stays put so you can adjust and re-run Align.
4. **Place @ camera**: places the part at the top-camera crosshair at your chosen Z, applying the alignment correction exactly as a job would. Or **Discard** drops it.

Step through parts with the arrows and repeat.

## Pipelines

The Vision tab lists every vision pipeline with its type and stage count. Editing pipelines is still done in stock OpenPnP for now (the configuration is shared, so edits carry over), but the two most common fixes are one click here:

- **Reset bottom vision to footprint-masked** points the default bottom-vision settings at OpenPnP's footprint-masked pipeline. The old default used a fixed rectangle mask and grabbed stray bright blobs (foam, tape edges) instead of the part. The footprint mask sizes itself per part automatically.
- **Fill empty masks** (Packages tab) gives every pad-less package with a real body size a body-sized pad, so alignment has something to lock onto instead of the holder around it.

**Test fiducial pipeline on current view** runs the fiducial pipeline on whatever the top camera sees right now, without moving, and reports what it found.

## Nozzle and tip calibration

![The Nozzles and Tips card](images/machine-nozzles.png)

The Nozzles and Tips card holds the machine-side calibration workflow:

- **Vacuum calibration from live reads.** OpenPnP's part-on and part-off checks (absolute and difference methods, per-tip thresholds, checked after pick, at align, before place, and after place) are all here; what ViperPNP adds is the calibration flow: read the sensor bare, read it with a part on, read it with the part off, and apply the measured window to the loaded tip in one click.
- **Head offsets by touch-off.** Capture nozzle-to-camera offsets by touching each nozzle off on the calibration fiducials, with a guided order that also sets the reference Z and the 3D units-per-pixel.
- **Runout calibration**, OpenPnP's own, with its trigger, circle divisions, and allowed-misdetects settings surfaced on the card.
- **Calibration never blocks homing.** Recalibrate-on-home triggers are suspended during the home itself and run afterwards. If calibration fails, you get a warning, not a machine that refuses to home.
- An optional **fiducial drift check after homing** re-locates the primary fiducial and reports drift and estimated plate rotation, tolerance 0.1 mm, report-only.

## Automatic exposure switching

Runout calibration and part alignment want opposite camera settings. Calibration needs the nozzle tip itself brightly lit so the circle detector can measure it; part alignment wants a dark field where only the part's leads reflect, so the detector locks onto the part instead of the nozzle and holder behind it. One shared exposure setting means one of the two is always compromised, and the usual symptom is a red rectangle that grabs the nozzle or the foam instead of the part.

ViperPNP keeps two settings and switches between them automatically. Part vision owns the bottom camera's normal exposure, tuned on the Cameras card. When runout calibration starts, the camera switches to the dedicated **Runout cal exposure** (a checkbox and value on the Nozzles and Tips card), and the part-vision exposure is restored the moment calibration ends. This covers every calibration path, including automatic recalibration triggered mid-job by a nozzle-tip change.

What each one sees:

**Runout calibration, at its own bright exposure.** The tip is fully lit and the detector's circle sits on it:

![Runout calibration working image at the calibration exposure](images/runout-cal-exposure.jpg)

**Part alignment, at the normal part-vision exposure.** The field goes dark and only the part reads:

![Part alignment working image at the part-vision exposure](images/part-vision-exposure.jpg)

If your alignment rectangles land on the foam or the nozzle instead of the part, this is the first thing to check: set the part-vision exposure low enough that the background disappears, and give calibration its own brighter value instead of splitting the difference.

## Cameras

![The Cameras card](images/machine-cameras.png)

- **Binding that survives USB roulette.** At startup and on Rebind, cameras bind in ordered passes: a distinct device name matching the camera role wins first (so a top camera that moved ports still binds as top), then the exact saved device ID, then the USB port path, then an unambiguous name match. There is deliberately no guess-anything fallback: a camera that cannot be resolved shows as unbound instead of silently binding wrong.
- **Swap top/bottom** fixes a crossed pair in one click, and **Re-enumerate USB** does an in-process rescan of cameras plus a reconnect of the machine serial, the in-app equivalent of restarting the backend after an unplug or replug.
- **Driver image controls** (exposure, brightness, gain, and whatever else the camera driver exposes) as live sliders with auto toggles and reset, per camera.
- **Bottom camera position teaching** two ways: rough with the top camera, or precise by touching a nozzle onto the bottom camera's optical axis.
