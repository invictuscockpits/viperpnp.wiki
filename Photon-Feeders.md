# Photon Feeders

ViperPNP treats the Photon feeder (the LumenPnP powered feeder) as a first-class citizen. The Feeders tab lists every feeder with its slot, part, and remaining count, and the buttons across the top add feeders, scan the bus, and run the rail scans.

![The Feeders tab](images/feeders.png)

A feeder's name defaults to its hardware ID, and the hardware ID is always shown in the edit dialog, so a feeder keeps its identity no matter which slot it sits in. An unconfigured feeder shows a warning triangle instead of a live Active checkbox, with a tooltip listing exactly what still needs to be set up. The Left column tracks remaining parts against capacity, and the row buttons feed one part, locate the feeder on the bus, reset the count, edit, or delete.

Photon, tray, rotated tray, and strip feeders can all be added and taught from the UI. Every location field has camera Go and Grab buttons, and nozzle Go and Grab for touch-off teaching.

## Bus scan that doesn't lose feeders

Stock OpenPnP clears a feeder's address mapping after a single missed reply, which on a long rail turns one bad 1-Wire contact into a pile of "new" feeders. ViperPNP's scan retries each address, only unmaps a feeder on actual evidence (its hardware ID answering somewhere else, or a different feeder answering at its address), recovers moved feeders with a by-UUID broadcast, and flags the all-addresses-fail case as what it usually is: a bad contact pin. The scan report lists found, created, recovered, unresponsive, and conflicting feeders separately.

## Rail scan (vision)

Each Photon feeder's nose board carries a small center fiducial. Stock OpenPnP never reads it; ViperPNP's rail scan flies the top camera down the rail and refines every taught slot location from that fiducial.

![Locating a slot fiducial](images/slot-fiducial-locate.jpg)

The rail model anchors on slots 1 and 2, detections more than 4 mm off-model are rejected, and unreadable slots fall back to the inferred grid position. When a slot's location moves, the part offsets of feeders in that slot are counter-shifted, so pick locations that already worked stay put. There is also a single-slot test mode for checking one position without scanning the whole rail.

## The edit dialog

![Editing a Photon feeder](images/feeder-edit.png)

**Reliability.** Feed retries, pick retries, and bus communication retries. Each feed retry re-locates and re-initializes the feeder first, so a transient comm error becomes a reconnect and retry rather than a hard stop.

**Feed mode.** Normal for production, Skip next feed for re-running a pick on the same pocket, and Disabled (test, no feed) for exercising picks without consuming tape.

**Peel time.** How long the feeder's peel motor runs per 0.1 mm of feed, in milliseconds. Longer peel times take up more cover film on wide-pitch tapes. The value is stored per feeder (it follows the hardware ID) and is pushed to the feeder on every initialization. This uses a vendor firmware command: feeders running ViperPNP's feeder firmware apply it, and stock Photon firmware simply ignores it.

**Slot location and part offset.** The slot location is shared by every feeder that sits in that slot; the part offset positions the pocket within the slot. Both have camera and nozzle teach buttons.

**Pick depth and vision.** Uniform pick Z sets one machine-wide pick depth and derives each feeder's Z offset from its slot height, so teaching a feeder only needs X and Y. Record vision ref stores the vector from the slot fiducial to a sprocket hole and from the hole to the pocket, keyed to the feeder's hardware ID. Vision re-lock uses that reference to re-derive the exact pocket position after the feeder has been moved or re-seated, with no manual jogging.

## Testing picks

The Vision tab has a pick and align test bench that runs the exact job sequence (feed, part-off check, pick, part-on check) one part at a time, can hold the part over the bottom camera while you tune its pipeline, and then aligns, places at the camera crosshair, or discards. See [Vision and Calibration](Vision-and-Calibration).
