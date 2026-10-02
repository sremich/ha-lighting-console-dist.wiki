# Release History

Full detail lives in each release's notes. This page is the short version.

Releases are published at
[ha-lighting-console-dist/releases](https://github.com/sremich/ha-lighting-console-dist/releases).

Every 0.x version is pre-1.0: it works, but the interface and the storage
format may still change between releases.

## 0.7.0 — 2026-10-02

**Control the console from Home Assistant services, and from a Stream Deck via Bitfocus Companion.**

Five new services: `lighting_console.go`, `back`, `goto`, `release` and `stop_effect`, for automations and for Bitfocus Companion's Home Assistant module. `goto` takes a cue id or label (for example "LX5", not case-sensitive); a label shared by two cues is refused rather than guessed. `release` is a blackout: it stops any effect, turns the whole rig off and puts the show back to the top. A new sensor, `sensor.lighting_console_cue`, reports the cue on stage, the next cue, the show and whether an effect is running. A ready-made Companion deck (GO, BACK, CURRENT, STOP FX, a RELEASE you hold for a second, and a STATUS key) is described on the [Stream Deck](Stream-Deck) page; it needs Companion, Home Assistant and a long-lived access token.

## 0.6.0 — 2026-09-21

**Delete an imported room's Hue-app scenes to free the bridge's scene headroom. Import no longer crashes on numbered and unnumbered scene names mixed together.**

In the Import dialog, a Hue room or zone that has already been imported now shows a second button, "Delete its N scenes from the bridge", behind a confirm that names the room and warns what will break. The import is the backup — its looks compile back to the bridge as the console's own scenes when the show is active, so nothing is lost. A room not yet imported shows no button and the command refuses. Before anything is deleted, the raw scene data is written to Home Assistant's storage file `config/.storage/lighting_console.deleted_scenes` (as {deleted_at, group {id, name}, scenes [raw…]}) for a human with a JSON viewer, never read or restored by the console. Only that room's scenes go, never the console's own `LC` scenes and never another room's. A bridge error midway stops and says how many were removed. Fixed: import crashed when a room held both numbered scene names ("1. Preset") and unnumbered ones ("Relax"); the sort now groups numbered names first, then alphabetically.

## 0.5.0 — 2026-09-21

**The cold-cache "Configuration error" is fixed. A sequence effect. Snapshot a show. A layout for tablets.**

After a cache clear, a new browser or a first visit, the card's JavaScript could arrive before Home Assistant's own core bundle, register its elements directly with the browser, and the scoped element registry Home Assistant installs a moment later could not see them — "Configuration error" until a reload. The card now waits for Home Assistant's root element before registering. New Sequence effect: your own steps in order, each with lights, one colour, hold, fade in and fade out; the previous step's lights go out when the next starts, unless the new step lights them too; one brightness for the whole effect; Loop on or off (off ends dark after the last step). Snapshot button beside New show copies the active show, cues and all, as an inactive show named with the date and time — press it before deleting anything, Delete has no undo. Rig tab has ↑ ↓ on each light to change rig order (chase order). On a touch screen GO, Back and Release are bigger and further apart, every control is fingertip-sized, cue labels never wrap; laptops keep the denser layout.

## 0.4.0 — 2026-09-20

**Look cues now fire as Hue bridge scenes, one recall request instead of ~10 single-light commands.**

GO now recalls a bridge scene with the cue's fade, so every Hue lamp moves at once. Identical looks share one scene, named `LC <show> <cue>` and visible in the Hue app. If the bridge has trouble, that cue falls back to the per-light path and still works. The bridge allows 200 scenes total, shared with any scenes made in the Hue app itself; if the limit is hit, looks that did not fit fall back to per-light while still working, and the card's status corner shows a warning instead of the scene count. This is the first release that writes anything to the bridge — only its own zone and scenes, nothing else. Effects still go per light until the streaming layer.

## 0.3.3 — 2026-09-20

**Hue rooms and zones are now skipped. Flash and strobe use one colour per light. Duplicate a cue.**

Hue rooms, zones and Home Assistant light groups no longer appear in the rig-building list, and a cue recorded with one skips it on GO — a group is a broadcast that repaints the stage in one colour. Flash and strobe now use every colour per light, cycling if fewer colours than lamps. Chase has a "Fade in" knob (0–10 s, default 0.1 s), so chases stepping faster than 200 ms fade in slightly slower unless the knob is turned down. Duplicate a cue in its editor — it copies straight after as "<name> copy". Per-show colour swatches: "★ save" in any colour editor keeps it as a swatch, and a swatch fills the last colour slot so building a list needs no re-picking.

## 0.3.2 — 2026-09-16

**No more restart needed on a first install. No more duplicate Lovelace resources.**

The boot after an update and the boot after a first install both had card-serving
windows in 0.3.1. Now the previous build is kept for one generation, and on a
first install the integration registers `/local` itself so the resource points at
it from the moment Home Assistant answers. Duplicates from earlier versions are
removed, and the list settles to exactly one entry.

## 0.3.1 — 2026-08-31

First release published to this distribution repository. No functional change
from 0.3.0; an editorial pass over source comments and documentation.

## 0.3.0 — 2026-08-31

**The card no longer shows "Configuration error" after a restart.**

The card is now also published into `config/www` and served from `/local`,
which Home Assistant registers very early in startup — so a dashboard opened
seconds after a restart finds it. The copy is named after its own contents, so
a browser holding an old build always fetches the new one, and stale copies are
pruned. If `config/www` cannot be written, the console falls back to serving
the card itself.

On a first install, one more restart is needed before `/local` is available;
the console detects this and asks for it with a notification, which clears
itself afterwards. See
**[Installation](Installation#why-the-second-restart-is-not-required)**.

## 0.2.0 — 2026-08-28

The console records and fires cues.

- **Shows** — one production, one cue list, created with a name and a button
- **Record a cue from the live rig**, capturing the whole rig including the
  members that are off
- **The cue list** — GO, Back, Goto, per-cue fades, reordering, inline
  renaming, insert-between, delete
- **Re-record**, replacing a cue's look while keeping its number, name, fade
  and notes
- **Effect cues** — chase, flash and strobe, with per-cue selection of which
  lights each effect drives
- **Import from the Hue bridge** — a Hue room or zone holding scenes becomes a
  show
- **Release**, stopping every effect and taking the rig to black
- **An "Effect performance" setting** — how many effect commands may be in
  flight at once, 1 to 5, default 2. See
  **[Troubleshooting](Troubleshooting#effects-are-sluggish-or-take-a-long-time-to-stop)**
- **Fixed: an effect could not be stopped.** Effect frames were sent without
  limit, so a long strobe could take far longer to stop than it took to run.
  Frames now go through a bounded queue, and stopping is bounded by a single
  round trip rather than by how long the effect ran.

## 0.1.0 — 2026-08-25

The installable shell: the integration loads, the card renders, and the release
pipeline works end to end.
