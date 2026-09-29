# ViperPNP

ViperPNP is a fork of [OpenPnP](https://openpnp.org) that pairs the proven OpenPnP machine core with a modern, streamlined interface built for day-to-day production work. It was developed on and for the Opulo LumenPnP, but anything OpenPnP can drive, ViperPNP can drive.

The machine logic is OpenPnP's: the same drivers, vision, feeders, and configuration format. That means your existing OpenPnP setup carries over, and knowledge from the OpenPnP community still applies.

## Getting started

- [Installation](Installation)
- [Migrating from OpenPnP](Migrating-from-OpenPnP)

## What's different from stock OpenPnP

- A single-window interface focused on running jobs: jog, feeders, parts, vision, and job control without hunting through nested tabs
- First-class Photon (LumenPnP) feeder support: bus scan, per-feeder settings, and a pick-and-align test bench
- Vision tooling in the UI: bottom-vision pipeline reset, live working images, nozzle runout calibration with a dedicated calibration exposure
- Placed-status that persists per part, so an interrupted job resumes exactly where it stopped and never double-places
- Keyboard jogging with continuous CNC-style motion

ViperPNP is GPL-3.0, the same license as OpenPnP.
