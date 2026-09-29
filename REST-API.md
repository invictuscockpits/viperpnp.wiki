# REST API

Everything the ViperPNP interface does goes through an HTTP and WebSocket API served by the backend on `http://localhost:8077`. That makes the machine scriptable with nothing but curl: the UI has no private channel.

## Running the backend

The desktop app manages its own backend. To run one standalone:

```
java -cp <classpath> org.openpnp.viper.ViperServer <config directory>
```

Useful system properties:

| Property | Effect |
|---|---|
| `-Dviper.port=8077` | HTTP and WebSocket port |
| `-Dviper.autoconnect=true` | Enable the machine 1.5 s after startup (never homes) |
| `-Dviper.web=<dir>` | Serve a built UI from this directory (how the packaged app works) |

The configuration directory argument defaults to `~/.openpnp2`.

## Endpoint groups

A quick map, not an exhaustive reference. All bodies are JSON.

**Machine and motion**: `GET /api/health`, `GET /api/machine`, `GET /api/machine/status`, `GET /api/ports`, `POST /api/machine/connect|disconnect|home|park`, `POST /api/machine/camera-to-nozzle|nozzle-to-camera`, `POST /api/jog`, `POST /api/jog/stream/start|stop`, `POST /api/io`.

**Setup**: `GET/POST` pairs for drivers (`/api/drivers/detail`, `/api/driver`), axes, actuators, general settings, nozzles and tips (including vacuum reads, runout calibration, and the tool changer), and the head calibration fiducials.

**Cameras**: `/api/cameras/detail`, `/api/cameras/devices`, `/api/camera/bind`, `/api/cameras/swap`, `/api/cameras/reconnect`, `/api/devices/reenumerate`, single frames at `GET /api/camera/frame?id=...&w=...`, driver properties at `/api/camera/props` and `/api/camera/property`, and bottom-camera position teaching under `/api/camera/bottom/*`.

**Vision**: `GET /api/vision/image?camera=...` for the last working image, `GET /api/vision/settings`, `POST /api/vision/test/fiducial`, `POST /api/vision/bottom/reset-pipeline`, `POST /api/bottomvision`, and the pick and align bench under `POST /api/test/pick|align|hold|place|discard`.

**Feeders**: `GET /api/feeders`, `GET /api/feeder/{id}`, edits via `POST /api/feeder` and type-specific `POST /api/feeder/photon|strip|tray|rotatedtray`, teach moves via `/api/feeder/move` and `/api/feeder/capture`, Photon operations under `/api/feeder/photon/find|feed`, `POST /api/feeders/scan` (bus scan), and `POST /api/feeders/railscan`.

**Parts, packages, boards**: `/api/parts`, `/api/part`, `/api/parts/merge`, `/api/packages`, `/api/package`, `/api/packages/bodypads`, `/api/boards`, `/api/import` (KiCad, CSV, Eagle), and placement editing under `/api/job/placement*`.

**Jobs**: the library under `/api/jobs*` and `/api/job/select`, board locations and alignment under `/api/job/board*`, and runs via `POST /api/job/run`, `/api/job/step`, `/api/job/abort`, with state at `GET /api/job/state`.

**Configuration**: `GET /api/config/state` (dirty flag), `POST /api/config/save`, backups under `/api/config/backups|backup|restore`, and the log tail at `GET /api/log?lines=...&level=...`.

## WebSocket events

Connect to `ws://localhost:8077/ws/events`. On connect you get a status snapshot, and from then on:

- **Status frames** (any message with a boolean `enabled` field): `enabled`, `homed`, `busy`, `position` (per-tool), and `io` states, streamed continuously.
- **Named events** (`{"event": ...}`): `error`, `config` (dirty state), `feeders` (list changed), `jobStarted`, `jobStatus`, `jobComplete` (with the skip report), `visionImage` (a new working image is available), `visionTest`, `alignDone`, `calibrateDone`, `busScanDone`, `railScan` progress, `testPick` and friends from the bench, and more.

A 30 second heartbeat keeps the connection warm.

## Example

Feed one part from a feeder and read the machine position:

```bash
curl -X POST http://localhost:8077/api/feeder/photon/feed -H "Content-Type: application/json" -d "{\"id\":\"FDR...\"}"
```

```bash
curl http://localhost:8077/api/machine/status
```
