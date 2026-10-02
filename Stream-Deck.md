# Controlling from a Stream Deck

Run the console from a [Bitfocus Companion](https://bitfocus.io/companion) page on a Stream Deck (or Companion's on-screen emulator, or any surface Companion supports). It talks to Home Assistant through Companion's stock Home Assistant module and the console's services. Nothing else is installed.

Tested with Companion 5.0.7 and the `homeassistant-server` module 2.0.3.

## Set up

The deck file (`lighting-console.companionconfig`) and the step-by-step setup guide, including troubleshooting, are in the repository's [`docs/companion`](https://github.com/sremich/ha-lighting-console-dist/tree/main/docs/companion) folder. In short: import the deck into Companion, then give its `ha` connection your Home Assistant URL (for example `http://homeassistant.local:8123`) and a long-lived access token. Keep that token private: a Companion export contains it in clear text.

## The keys

```
STATUS   BACK    CURRENT   GO ▸ next   .
.        .       STOP FX   .           RELEASE (hold)
```

| Key | What it does |
|-----|--------------|
| **GO** | The only green key. Fires the next cue; shows that next cue's label and name. |
| **BACK** | Goes back one cue. |
| **CURRENT** | Display only: the cue on stage, its name and the show. Turns amber while an effect is running. |
| **STOP FX** | Stops the running effect. |
| **RELEASE** | **Blackout.** Hold for 1 second: stops any effect, turns the whole rig off and puts the show back to the top. A quick tap does nothing, on purpose. |
| **STATUS** | Blue **OK** when Companion is connected to Home Assistant and the console is loaded. Red **OFFLINE** when the connection is down or the console's sensor is unavailable. |

## From Home Assistant automations

The same services are available to any automation or script:

- `lighting_console.go` — fire the next cue
- `lighting_console.back` — go back one cue
- `lighting_console.goto` — fire a cue by id or by label (e.g. "LX5"); a label shared by two cues is refused, use the id
- `lighting_console.release` — blackout: stops any effect, turns the whole rig off and puts the show back to the top
- `lighting_console.stop_effect` — stop the running effect, leaving the lights as they are

`sensor.lighting_console_cue` reports the cue on stage (`unknown` until the first GO, and again after a release), with attributes for the next cue, the show and whether an effect is running.
