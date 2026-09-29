# Jobs and Boards

ViperPNP uses OpenPnP's board-library architecture: boards are `.board.xml` files, jobs are `.job.xml` files that place boards at locations on the machine, and both live in the configuration folder.

## Importing boards

![The Boards tab](images/boards.png)

The Boards tab imports placement data in three formats: KiCad `.pos` files, generic centroid CSV (Fusion, Altium, and KiCad CSV exports auto-detect their columns), and Eagle `.mnt`. Top and bottom files import together, and **Create missing parts** builds any parts the file references that do not exist yet.

Import is built for re-import. Bringing in a new revision of an existing board offers rename-and-import, replace, or cancel. Placement IDs starting with FID are automatically typed as fiducials. And the part alias system remembers merges and renames: merge two duplicate parts once, and the next import maps the old name automatically after asking.

Each board opens into a placements editor with search, type filters, sortable columns, a board-outline map, and a multi-select batch bar that sets type, side, enabled, error handling, or deletes across many placements at once.

## Jobs

![The Job tab](images/job.png)

Jobs live in a library with create, rename, delete, and a picker; the active job is remembered across restarts. The Job tab is a two-pane view: board locations on top, the selected board's placements below.

**Board locations** get position and rotation, side, enabled, and a check-fiducials flag, plus per-row buttons to fly the camera to the board origin or capture the origin from the camera.

**Alignment** offers three ways to locate a board precisely:

- Go and Capture on each fiducial, then compute the alignment from two or more measured points (rotation and residual are reported).
- **Auto (vision)**: locate the fiducials automatically and write the result back.
- **Set location by placements**: no fiducials? Pick three or more ordinary placements and capture the camera centered on each pad. Useful for boards that never got fiducials.

**Panelize** (the Panels tab) arrays one board into a rows-by-columns grid of real board locations with configurable pitch and origin.

## Running

**Run**, **Step**, and **Stop**, with one important checkbox: **Keep going**. The Alert and Defer semantics underneath are OpenPnP's; the checkbox makes the choice per run instead of buried per placement. Checked, a failed placement defers: the feed retries per the feeder's reliability settings, and if the placement still cannot complete it is skipped and the job continues. Unchecked, failures stop the job and alert. Error handling can still be overridden per placement, including in batch.

At the end of the run, the skip report lists every skipped placement with its actual reason: the real exception text, "never attempted, job ended first", or "not planned, check the part has an enabled feeder and a compatible nozzle tip".

## Placed status that persists

OpenPnP tracks a placed flag per placement; the catch is when it reaches disk. Stock only writes it if something else happens to dirty the job, so a crash or restart mid-run can forget what was already placed. ViperPNP saves the flag to the job file after every step of the run, including on errors. Stop a job halfway, close the app, come back tomorrow: the run resumes exactly where it stopped and never places a part twice. The Placed column shows the state per placement, and **Reset placed** clears a board's flags when you want a full re-run.

The Status column rolls up readiness per placement: Ready, Placed, Disabled, No part, No feeder, or No height, so a job's problems are visible before you press Run.

## Parts and Packages

The Parts and Packages tabs manage the shared libraries with the same warning-first approach: an issues button surfaces parts missing a height and packages without an approved nozzle tip, and a resolve wizard walks through fixing them. Packages carry a body size that both drives the body-pad mask fill and documents the part.

## Merging duplicate parts

Every CAD tool names parts differently, so a few imports in, the library fills with duplicates: the same physical reel listed under two names. Here a search for one value finds `R0805-1K` and `R0805-1k .1%`, both the same package and height, and only one of them has the feeder:

![The part editor with the merge block](images/part-edit.png)

Open the duplicate's editor and use **Merge into another part**. Pick the survivor from the dropdown and the merge does three things at once:

1. Every placement on every board that referenced the duplicate is reassigned to the survivor.
2. Every feeder loaded with the duplicate is reassigned to the survivor.
3. The rename is recorded as an alias in `viper-part-aliases.json` in the configuration folder, and the duplicate is deleted.

The alias is what makes the fix stick. The next time you import a board that uses the old name, ViperPNP shows a "Known part renames" dialog listing the remaps it recognizes; apply them and the imported placements land on the surviving part instead of resurrecting the duplicate. Nothing is remapped silently, you confirm each time.

Merging is for two entries that are physically the same reel. If the parts really are different (a 1 percent and a 5 percent resistor you stock separately), keep them separate and let the Status column on the Job tab tell you which one is missing a feeder.
