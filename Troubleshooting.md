# Troubleshooting

## I installed it and nothing appeared on my dashboard

That is expected. Adding the integration does not add the card — Home
Assistant never edits your dashboards for you. Add it yourself, once:
**[Adding the card](Adding-the-Card)**.

## "Lighting Console" is not in the Add card list

The integration has not been added yet, or has not finished starting.

1. Check **Settings → Devices & services** for a **Lighting Console** entry.
   If there is none, **Add integration → Lighting Console**.
2. In the picker, make sure you are on the **By card** tab. The console is not
   an entity card, so it never appears under **By entity**.
3. If it is still missing after a restart, see the two sections below — the
   card bundle is not being served.

## The card says "Custom element doesn't exist: lighting-console-card"

This should not happen on a new install as of 0.3.2. If it does, reload the
page. If reloading fixes it but it comes back, report it with the Home
Assistant version and roughly how long after a restart the page was opened —
it is a bug.

## The card shows "Configuration error"

This should not happen on install, update or restart as of 0.3.2, with one
exception: updating from 0.2.0 or earlier still has the window on that single
upgrade boot, because the saved resource is still pointing at the old late
route. Reload once and it is gone for good.

A second cause existed up to 0.4.0 — a cold browser cache (first visit, new browser, cache cleared) could show "Configuration error" until a reload, because the card registered before Home Assistant's element registry was ready. Fixed in 0.5.0; if you see it on a first visit, update.

- **Reload the page.** That clears it immediately.
- **On the Android companion app**, returning to the app is not a reload —
  force-quit it and reopen, or pull to refresh.

If reloading fixes it but it keeps happening outside that one upgrade boot,
report it with the Home Assistant version and roughly how long after a
restart the page was opened — it is a bug.

## The card says the versions do not match

The card renders its own version and the integration's in its status corner, and
turns it red when they disagree. It means an old copy of the card is still being
served — usually a browser cache, or a Lovelace resource left pointing at a
previous build.

Reload the page first. If it persists, check that you have exactly one
`lighting-console-card` resource under **Settings → Dashboards → Resources**,
and restart Home Assistant.

## Recording from the rig makes every light the same colour

A Hue room, zone or Home Assistant light group was in the rig when the cue was
recorded. A group is a broadcast command that lands after every lamp's own
command, so it repaints the whole stage with one averaged colour and overwrites
the look you recorded. From 0.3.3 onwards, rooms, zones and groups cannot be
added to the rig and are skipped if a cue holds one from an earlier version, but
a cue recorded with one must be re-recorded to fix it.

## Effects are sluggish, or take a long time to stop

There is a setting for this: **Settings → Devices & services → Lighting
Console → Configure → Effect performance**. It controls how many effect
commands the console may have in flight to the bridge at once, from 1 to 5,
default 2.

The trade is real and measured:

- **Lower (1)** — the fastest possible stop, but gives up the request
  pipelining that keeps a bridge busy, so effects can look thin on a large rig.
- **Higher (5)** — smoother effects, but every extra frame in flight is extra
  delay before the rig goes still when you press Release or GO.

Before 0.2.0 the console sent effect frames without limit, and a long strobe
could take far longer to stop than it took to run — pressing Release again did
nothing, because that request queued behind the backlog. If you are on an
earlier version, update.

## An effect will not stop at all

Press **Release**. It ends any stream and returns every light to normal Home
Assistant control, and it is designed to work even when everything else is
broken. If Release does not work, restarting Home Assistant always ends the
stream.

## Effects do not run, and the card says it fell back to REST

The Entertainment stream could not be established. The show continues over the
normal REST API — effects will look more staggered, because REST updates lights
one after another rather than in a single frame.

Common causes: the lights are not in a Hue **entertainment area**; another
application is already streaming to that bridge (only one at a time is
possible); or the bulbs are not colour-capable. Hue white bulbs, third-party
Zigbee bulbs, switches and plugs can never be in an entertainment area — they
are still full members of every cue, just driven a different way.

## Flash or strobe ignores the colours I set

Fixed in 0.3.3. Each light now takes its own colour — give a flash or strobe
one colour per lamp and it uses them, cycling if there are fewer colours than
lamps. Previously both effects sent only the first colour to every light, so
entering different colours looked as though they were ignored.

## The status corner says the bridge could not take the scenes

The Hue bridge allows 200 scenes in total, and that limit is shared with any
scenes made in the Hue app itself. When the console runs out of space, it falls
back to the per-light path — that cue still works, but without the speed of a
bridge scene. Free up space by deleting unused scenes in the Hue app, or let
the console tidy its own by switching to a different show (it only keeps scenes
for the active show). If you imported your looks into a show, you can use the
**Delete its N scenes from the bridge** button in the Import dialog to delete
an old imported room's Hue-app scenes and reclaim the space.

## There is a zone called Lighting Console and lots of LC scenes in my Hue app

That is the console's own zone and scenes. Leave them alone, or delete them if
you prefer — the console recreates what it needs the next time you record or
switch show. For a full reset, send the WebSocket command
`lighting_console/bridge/scenes/purge` — it is not a service, so Developer
Tools → Actions cannot send it. Use the browser's developer console with
`document.querySelector("home-assistant").hass.callWS({type: "lighting_console/bridge/scenes/purge"})`,
or any WebSocket client.

## There are scene entities called lighting_console_lc_… in Home Assistant

Those are the console's bridge scenes. Home Assistant's own Hue integration
exposes every scene on the bridge as a `scene.*` entity, the console's
included, so automations and dashboards can see them. Activating one from
Home Assistant recalls that cue's look, but it does not move the console's
playhead or affect the next GO button — the playhead stays where it is. Do
not build automations on them; they are created and deleted as the show is
edited.

## HACS cannot find a version to install

Make sure you added the repository with category **Integration**, and that you
are installing from
`https://github.com/sremich/ha-lighting-console-dist` — releases are published
there, not on the development repository.

## Getting help

Open an issue at
[ha-lighting-console-dist/issues](https://github.com/sremich/ha-lighting-console-dist/issues).
Please say which version of Lighting Console and Home Assistant you are on —
the card shows the first in its status corner.
