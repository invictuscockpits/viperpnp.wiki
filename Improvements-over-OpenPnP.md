# Improvements over OpenPnP

What ViperPNP adds or changes relative to stock OpenPnP, grouped by area. The machine core itself (drivers, motion planning, the vision engine, the configuration format) is OpenPnP's, kept intact, and plenty of what you see in the UI is an OpenPnP feature given a new front end. Where a capability already existed in OpenPnP, this page says what was improved rather than claiming it as new.

## Architecture

- The Swing GUI is replaced by a headless backend (`ViperServer`, an embedded Javalin HTTP and WebSocket server on port 8077) plus a React desktop app in a Tauri shell. Everything the app does goes through a [documented REST API](REST-API), so the machine is scriptable for free.
- Errors that core code would show in a Swing dialog are routed to the UI as dismissible banners, so headless operation never hangs on an invisible dialog.
- OpenPnP saves the configuration on exit; ViperPNP adds a visible dirty indicator with one-click save, automatic timestamped backups of `machine.xml` on every save (newest 40 kept), and snapshot and restore from the UI.
- The packaged app is fully self-contained: bundled trimmed Java runtime, backend, and UI in one Windows installer. See [Installation](Installation).

## Interface

Covered in detail in [The Interface](The-Interface):

- Single window, with both cameras, jog, I/O toggles, and a DRO always visible. OpenPnP has camera reticles too; the difference is that both camera views and their reticles stay on screen no matter what you are doing, and the reticle follows the selected tool.
- Keyboard jogging exists in OpenPnP as discrete steps; ViperPNP adds a continuous hold-to-move mode, makes the bindings work from any tab with physical-key codes that ignore NumLock, and adds the speed slider.
- Self-healing polled camera views instead of MJPEG streams that eventually freeze embedded webviews.

## Jobs

Covered in detail in [Jobs and Boards](Jobs-and-Boards):

- Placed status is an OpenPnP feature; ViperPNP makes it durable. Stock OpenPnP only wrote the flag to disk if something else happened to dirty the job, so a crash or restart could forget what was placed. ViperPNP saves it after every placement, so interrupted jobs resume exactly and never double-place.
- Alert and Defer error handling are OpenPnP's model; ViperPNP makes them usable at scale with a run-level default (the Keep going checkbox), batch editing across many placements at once, and an end-of-job skip report with the real reason per placement instead of a dig through the log.
- Fiducial-based board location, including automatic vision location, is OpenPnP functionality streamlined into Go and Capture flows; the addition is locating a board from three or more ordinary placements when it has no fiducials.
- The importers (KiCad, centroid CSV, Eagle .mnt) are OpenPnP's; ViperPNP wraps them in a flow built for re-import: rename or replace an existing board, remembered part aliases, FID auto-typing, and centroid CSV column auto-detection.
- Panelization existed in OpenPnP's GUI; ViperPNP re-implements grid arrays in the new UI (shared panel-fiducial alignment is not there yet).
- New: the resolve-issues wizard for parts and packages, and part merge with remembered aliases.

## Photon feeders

Covered in detail in [Photon Feeders](Photon-Feeders):

- Hardened bus scan: retries, evidence-based unmapping instead of clearing a feeder on one missed reply, by-UUID recovery of moved feeders, and a contact-pin diagnosis for the all-slots-dead case.
- Vision rail scan that refines every slot location from the feeder nose-board fiducials, which stock OpenPnP never reads.
- Per-tape vision references keyed to the feeder's hardware ID, and one-click re-lock of the pocket position after a feeder swap.
- Uniform pick depth: teach feeders in X and Y only, Z derives from one machine-wide setting.
- Firmware-configurable film peel time per feeder (requires ViperPNP's feeder firmware; stock firmware ignores it).
- Feed retries that re-locate and re-initialize the feeder before giving up, per-feeder feed modes for testing, and a pick and align test bench.

## Vision and calibration

Covered in detail in [Vision and Calibration](Vision-and-Calibration):

- OpenPnP flashes each vision result in its camera view for about a second; ViperPNP keeps every working image (failures included), captions it with the part and measured offsets, shows it on the Vision tab as well as flashing the panes, and does all of it headless.
- One-click reset of bottom vision to OpenPnP's own footprint-masked pipeline for configurations stuck on the older rectangle-mask default, and body-pad mask fill for pad-less packages.
- New: a dedicated bottom-camera exposure used only during nozzle runout calibration, including mid-job recalibration. The calibration itself (triggers, circle divisions, allowed misdetects) is OpenPnP's, surfaced on the Nozzles and Tips card.
- Homing never blocks on calibration: recalibration triggers run after the home and downgrade failures to warnings.
- Optional report-only fiducial drift check after homing.
- Part-on and part-off vacuum checks are OpenPnP's; ViperPNP streamlines calibrating them into read-bare, read-with-part, and read-after-place buttons that write the measured window to the loaded tip. Head offsets by fiducial touch-off follow OpenPnP's Vision Solutions approach in a guided flow, and the tool changer gets a step-by-step setup wizard.
- New: the pick and align test bench for tuning a part's pipeline with the real part held over the camera.

## Cameras

- OpenPnP binds a camera by its saved device ID, which goes stale when USB ports shuffle; ViperPNP binds in ordered passes (role name first, then saved ID, then USB port path) with no wrong-guess fallback, plus one-click swap and in-process USB re-enumeration.
- Driver properties (exposure, brightness, gain, and whatever the driver exposes) are in OpenPnP's camera wizard; ViperPNP surfaces them as live sliders with auto toggles next to the preview.
- Bottom camera position taught roughly by camera or precisely by nozzle touch-off on the optical axis.

## Core fixes carried in the fork

- Soft-limit errors name the head-mountable that was actually moving (for example "moving N2"), instead of leaving you to guess which nozzle tripped the limit.
- The job processor exposes per-placement results, which is what makes the honest skip report possible.
- Jog and park never silently substitute a different nozzle, which matters on seesaw-Z heads where the wrong nozzle down means a crash.

## Scope and honesty

ViperPNP is developed on the Opulo LumenPnP, and some features assume it: camera auto-binding filters for the LumenPnP camera hardware, and the rail scan assumes the Opulo feeder nose-board fiducial layout. The core drives anything OpenPnP drives, but other machines get less of the convenience layer.

Photon, tray, rotated tray, and strip feeders can be added from the UI; other OpenPnP feeder types still work if they are in your configuration, but their editors are not built yet. Vision pipeline editing is still done in stock OpenPnP against the shared configuration. Panelization is a plain grid so far; shared panel-fiducial alignment is planned.
