# Adding the card to a dashboard

Installing the integration does not put anything on your dashboard. Home
Assistant never edits dashboards for you, so this is a one-off manual step.

## The five clicks

1. Open the dashboard you want the console on.
2. Top right, press the pencil — **Edit dashboard**.
3. Press **+ Add card** (bottom right).
4. The picker opens on **By entity**. Switch to the **By card** tab and type
   `lighting` in the search box.
5. Choose **Lighting Console**, then **Save**, then **Done**.

![Home Assistant's card picker, filtered to "lighting"](images/add-card.png)

The card takes no configuration whatsoever. There is nothing to fill in, no
entity to select, and no options to set — everything it needs, it asks the
integration for.

## Or in YAML

If you edit dashboards in YAML, the whole card is one line:

```yaml
type: custom:lighting-console-card
```

In the picker, that is what **Manual** gives you.

## Give it a dashboard of its own

Strongly recommended, and it costs a minute:

1. **Settings → Dashboards → + Add dashboard → New dashboard from scratch.**
2. Call it **Console**. Give it an icon — `mdi:spotlight-beam` suits it.
3. Open it, edit it, and add the Lighting Console card as above.

Three reasons this is worth doing:

- The card is tall. On a shared dashboard it fights with everything else.
- During a show it is the only thing you want on screen.
- It puts the console one tap away in the sidebar and in the companion app,
  which matters when you are operating from the back of the room on a phone.

Turn on **Show in sidebar** and, if other people use your Home Assistant,
consider **Admin only** so nobody presses GO in the middle of Act 2.

## It works on a phone

The GO button is deliberately large, and a phone or a small tablet running
the companion app is a perfectly good way to operate a show. Nothing needs to
be installed on it beyond Home Assistant itself — the card is served by your
own instance, over your own network.

## If the card does not appear

**"Custom element doesn't exist: lighting-console-card"** on a brand-new
install means Home Assistant needs one more restart. This is expected once,
and only once — the console raises a notification telling you so. See
[Installation](Installation) for why, and [Troubleshooting](Troubleshooting)
if a restart does not fix it.

**The card is missing from the picker entirely** — the integration has not
been added yet. **Settings → Devices & services → Add integration →
Lighting Console.**
