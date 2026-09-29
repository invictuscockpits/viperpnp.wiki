# ViperPNP

ViperPNP is a fork of [OpenPnP](https://openpnp.org) that pairs the proven OpenPnP machine core with a modern, streamlined interface built for day-to-day production work. It was developed on and for the Opulo LumenPnP, but anything OpenPnP can drive, ViperPNP can drive.

The machine logic is OpenPnP's: the same drivers, vision, feeders, and configuration format. That means your existing OpenPnP setup carries over, and knowledge from the OpenPnP community still applies.

![The Job tab](images/job.png)

## Getting started

- [Installation](Installation)
- [Migrating from OpenPnP](Migrating-from-OpenPnP)

## Using ViperPNP

- [The Interface](The-Interface): the always-on sidebar, jogging, keyboard shortcuts, and the save model
- [Jobs and Boards](Jobs-and-Boards): importing boards, running jobs, alignment, and the placed-status model
- [Photon Feeders](Photon-Feeders): bus scan, rail scan, per-feeder setup, and peel time
- [Vision and Calibration](Vision-and-Calibration): working images, the pick and align bench, pipelines, and camera setup

## Reference

- [Improvements over OpenPnP](Improvements-over-OpenPnP): everything the fork adds or changes, by area
- [REST API](REST-API): the HTTP and WebSocket API the interface is built on

## What's different from stock OpenPnP, in one paragraph

A single-window interface focused on running jobs, with both cameras and jog controls always in view. Persistent placed status, so an interrupted job resumes exactly where it stopped and never double-places. First-class Photon (LumenPnP) feeder support: a hardened bus scan, a vision rail scan, per-tape vision references, and firmware-configurable peel time. Vision tooling in the UI: live working images from every vision operation, a pick and align test bench, and a one-click reset to the footprint-masked bottom-vision pipeline. Keyboard jogging with continuous CNC-style motion. And a self-contained Windows installer, no Java installation required. The detailed list is on [Improvements over OpenPnP](Improvements-over-OpenPnP).

ViperPNP is GPL-3.0, the same license as OpenPnP.
