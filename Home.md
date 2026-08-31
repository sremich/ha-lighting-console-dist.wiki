# Lighting Console

A theatre lighting console that lives inside Home Assistant. Record a cue,
edit it, drop an effect into it, press **GO**.

It is built for small productions where the rig is Philips Hue bulbs, a few
practicals on smart plugs, and whatever else is to hand — and where the whole
thing has to be programmable by someone who is not a Home Assistant expert.

> **Status: pre-1.0, under active development.** It works and it is in use,
> but the interface and the storage format may still change between releases.

## Start here

- **[Installation](Installation)** — HACS, and the one restart that catches
  people out
- **[Adding the card](Adding-the-Card)** — putting the console on a dashboard.
  Installing the integration does not do this for you
- **[Using the console](Using-the-Console)** — the rig, shows, recording cues,
  running the show, effect cues. Start here if you have it installed and are
  wondering what to press
- **[Troubleshooting](Troubleshooting)** — including the "Configuration error"
  message
- **[Release History](Release-History)** — what changed, and when

![The console mid-show, LX1 on stage and LX2 loaded into GO](images/cue-live.png)

## What it does

Home Assistant can already turn lights on. What it cannot do is run a show:
there is no cue list, no GO button, no crossfade between looks, and no way to
jump to a cue mid-rehearsal.

- **A rig** — a configurable set of Home Assistant entities the console treats
  as "the lights", including non-Hue bulbs, switches, dimmers and plugs.
- **Cues that capture everything.** Set the room by hand, press Record, and the
  cue restores exactly that state — including the members that are *off*,
  because a look that only recorded the lit fixtures would let the previous cue
  bleed through it.
- **A cue list** with GO, Back and Goto, per-cue fade times, drag or arrow
  reordering, inline renaming, and insert-between. Inserting between LX3 and
  LX4 gives you LX3.5 rather than renumbering the rest of the show.
- **Shows.** One production, one cue list. Creating one is a name and a button.
  This replaces building a Lovelace dashboard per production.
- **Effects as part of a cue** — chase, flash and strobe, previewed live on
  the rig and then saved as a numbered cue that fires from GO like any other.
- **Import from the Hue bridge.** A Hue room or zone holding scenes becomes a
  show, so previous productions come across rather than being retyped.
- **Release**, which stops every effect and returns every light to normal Home
  Assistant control. It is designed to work even when everything else is
  broken.

## How it talks to Hue

Two very different APIs, used deliberately. **Today everything goes over the
REST column**; the streaming column is the next milestone, and until it lands
the card says so in its status corner.

| | CLIP v2 REST | Entertainment streaming |
|---|---|---|
| Transport | HTTPS to the bridge | DTLS 1.2 PSK over UDP 2100 |
| Rate | ~10 light updates/sec per bridge | up to 25 fps, all lights in sync |
| Used for | discovery, pairing, static looks | effects |
| Limits | staggers visibly across bulbs | colour-capable Hue lights only, one area at a time per bridge |

While a stream is active the bridge ignores REST commands for lights in that
area, so the handover between the two is driven by cue content, never by the
operator. If the stream cannot be established the console falls back to REST,
says so on the card, and the show continues.

Lights that cannot be in an entertainment area — Hue white bulbs, third-party
Zigbee bulbs, switches, plugs — are first-class members of every cue and are
always driven through normal Home Assistant services.

## Not planned

No DMX, Art-Net or sACN output. No standalone web or mobile app outside Home
Assistant. No audio-reactive effects, no timecode sync.
