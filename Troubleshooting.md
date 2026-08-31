# Troubleshooting

## The card shows "Configuration error"

Almost always the startup race described in
**[Installation](Installation#why-the-second-restart)**.

- **Reload the page.** That fixes it immediately, every time.
- **On the Android companion app**, returning to the app is not a reload —
  force-quit it and reopen, or pull to refresh.
- **If it keeps coming back**, you have probably not done the second restart.
  Restart Home Assistant once and it should stop for good.

This was substantially fixed in **0.3.0**. On versions before that, the card had
only a few seconds after every restart in which it could fail to load, and there
was no way to close that window.

## The card says the versions do not match

The card renders its own version and the integration's in its status corner, and
turns it red when they disagree. It means an old copy of the card is still being
served — usually a browser cache, or a Lovelace resource left pointing at a
previous build.

Reload the page first. If it persists, check that you have exactly one
`lighting-console-card` resource under **Settings → Dashboards → Resources**,
and restart Home Assistant.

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
