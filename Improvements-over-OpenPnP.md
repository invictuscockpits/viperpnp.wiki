# Improvements over OpenPnP

Everything ViperPNP adds or changes relative to stock OpenPnP, grouped by area. The machine core itself (drivers, motion planning, the vision engine, the configuration format) is OpenPnP's, kept intact.

## Architecture

- The Swing GUI is replaced by a headless backend (`ViperServer`, an embedded Javalin HTTP and WebSocket server on port 8077) plus a React desktop app in a Tauri shell. Everything the app does goes through a [documented REST API](REST-API), so the machine is scriptable for free.
- Errors that core code would show in a Swing dialog are routed to the UI as dismissible banners, so headless operation never hangs on an invisible dialog.
- Explicit save with dirty tracking, automatic timestamped configuration backups on every save (newest 40 kept), and snapshot and restore from the UI.
- The packaged app is fully self-contained: bundled trimmed Java runtime, backend, and UI in one Windows installer. See [Installation](Installation).

## Interface

Covered in detail in [The Interface](The-Interface):

- Single window, with both cameras, jog, I/O toggles, and a DRO always visible.
- Tool-tracking reticle over the camera views; every vision operation's working image flashes into the panes.
- Keyboard jogging with a continuous hold-to-move mode, physical-key bindings that ignore NumLock, and a speed slider.
- Self-healing polled camera views instead of MJPEG streams that eventually freeze embedded webviews.

## Jobs

Covered in detail in [Jobs and Boards](Jobs-and-Boards):

- Persistent placed status, saved after every placement, so interrupted jobs resume exactly and never double-place. Stock OpenPnP only persisted the flag if something else happened to dirty the job.
- Defer-and-continue error handling with per-placement overrides, and an end-of-job skip report with the real reason per placement.
- Board alignment from fiducials, from vision automatically, or from three or more ordinary placements when a board has no fiducials.
- Multi-format import (KiCad, centroid CSV with column auto-detection, Eagle .mnt) built for re-import: rename or replace, remembered part aliases, FID auto-typing, create-missing-parts.
- Batch placement editing, a resolve-issues wizard for parts and packages, and grid panelization.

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

- Every vision operation publishes its processed working image into the UI, failures included.
- One-click reset of bottom vision to the footprint-masked pipeline, and body-pad mask fill for pad-less packages.
- A dedicated bottom-camera exposure used only during nozzle runout calibration, including mid-job recalibration.
- Homing never blocks on calibration: recalibration triggers run after the home and downgrade failures to warnings.
- Optional report-only fiducial drift check after homing.
- Nozzle head offsets captured by fiducial touch-off, vacuum thresholds calibrated from live sensor reads, and a guided tool-changer setup wizard.

## Cameras

- Ordered auto-binding (role name first, then saved ID, then USB port path) with no wrong-guess fallback, plus one-click swap and in-process USB re-enumeration.
- Live driver property sliders (exposure, brightness, gain, and whatever the driver exposes) with auto toggles.
- Bottom camera position taught roughly by camera or precisely by nozzle touch-off on the optical axis.

## Core fixes carried in the fork

- Soft-limit errors name the head-mountable that was actually moving (for example "moving N2"), instead of leaving you to guess which nozzle tripped the limit.
- The job processor exposes per-placement results, which is what makes the honest skip report possible.
- Jog and park never silently substitute a different nozzle, which matters on seesaw-Z heads where the wrong nozzle down means a crash.

## Scope and honesty

ViperPNP is developed on the Opulo LumenPnP, and some features assume it: camera auto-binding filters for the LumenPnP camera hardware, and the rail scan assumes the Opulo feeder nose-board fiducial layout. The core drives anything OpenPnP drives, but other machines get less of the convenience layer.

Photon, tray, rotated tray, and strip feeders can be added from the UI; other OpenPnP feeder types still work if they are in your configuration, but their editors are not built yet. Vision pipeline editing is still done in stock OpenPnP against the shared configuration. Panelization is a plain grid so far; shared panel-fiducial alignment is planned.
