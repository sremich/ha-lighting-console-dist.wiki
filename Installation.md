# Installation

Requires Home Assistant **2026.8.0** or newer.

## Via HACS

1. In HACS, choose **Custom repositories**.
2. Add `https://github.com/sremich/ha-lighting-console-dist` with category
   **Integration**.
3. Install **Lighting Console**.
4. **Restart Home Assistant.**
5. Go to **Settings → Devices & services → Add integration** and add
   **Lighting Console**.
6. **Restart Home Assistant once more.** See below — this one matters.
7. Add the **Lighting Console** card to a dashboard — see
   **[Adding the card](Adding-the-Card)**.

The card is bundled inside the integration and served by it. There is no second
HACS repository to install and no Lovelace resource to register by hand. The two
always match versions, and the card shows both in its corner so a half-finished
update is visible immediately.

## Why the second restart

This is the step people miss, and skipping it produces a card that intermittently
shows **Configuration error**.

Home Assistant serves dashboards several seconds before custom integrations
finish setting up. A dashboard opened inside that window asks for the card
exactly once, gets a 404, and never asks again for the life of that page — so
the card never registers and the error stays until the page is reloaded. On the
Android companion app, which does not reload when you return to it, it can stick
to that device until you force-quit the app.

The console avoids this by also publishing its card into `config/www` and
serving it from `/local`, which Home Assistant registers very early in startup.
But Home Assistant only registers `/local` if `config/www` existed when *it*
started — and on a fresh install the console creates that directory during its
own setup, which is too late for that boot.

So the console detects this and raises a notification asking for one more
restart. After it, the card is served from the moment Home Assistant answers at
all, and the notification clears itself. **You only ever do this once.**

If you see the notification, act on it. If you have dismissed it and are unsure,
one more restart is harmless.

## Manual installation

Download `lighting-console.zip` from the
[latest release](https://github.com/sremich/ha-lighting-console-dist/releases),
extract it into `config/custom_components/lighting_console/`, and restart. The
same two-restart note applies.

## Updating

Update through HACS as normal, then restart Home Assistant. The card is
republished automatically under a name derived from its contents, so a browser
holding an old copy always fetches the new one — no cache clearing, no hard
reload.

## Then what

Installing the integration does not put anything on a dashboard — Home
Assistant never edits dashboards for you. Two pages carry on from here:

- **[Adding the card](Adding-the-Card)** — the five clicks, and why the
  console deserves a dashboard of its own.
- **[Using the console](Using-the-Console)** — building the rig, making a
  show, recording cues, running it, and effect cues.
