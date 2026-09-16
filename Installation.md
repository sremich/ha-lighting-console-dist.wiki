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
6. Add the **Lighting Console** card to a dashboard — see
   **[Adding the card](Adding-the-Card)**.

The card is bundled inside the integration and served by it. There is no second
HACS repository to install and no Lovelace resource to register by hand. The two
always match versions, and the card shows both in its corner so a half-finished
update is visible immediately.

## Why the second restart is NOT required

Until 0.3.2, a first install required one more restart after adding the
integration, because Home Assistant only registers `/local` if `config/www`
existed before Home Assistant started — and the console created that directory
during its own setup, which was too late.

As of 0.3.2, the integration registers `/local` itself on a first install, so
the card is served from the moment Home Assistant answers, and no second restart
is needed. If you installed an earlier version and are seeing a notification
asking for one, that is harmless to act on — it clears itself once the card is
served. Upgrading to 0.3.2 removes the need.

## Manual installation

Download `lighting-console.zip` from the
[latest release](https://github.com/sremich/ha-lighting-console-dist/releases),
extract it into `config/custom_components/lighting_console/`, and restart. Then
add the integration at **Settings → Devices & services → Add integration**.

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
