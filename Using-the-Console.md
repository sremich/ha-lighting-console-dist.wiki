# Using the console

The card has two tabs. **Rig** is the setup you do once, when you hang the
lights. **Show** is what you use in the room, during a rehearsal or a
performance.

This page walks through both, in the order you would actually meet them. If
the card is not on a dashboard yet, start with
**[Adding the card](Adding-the-Card)**.

---

## 1. Build the rig

The rig is the set of lights the console treats as "the lights". It is a
deliberate, explicit list. Nothing outside it is ever touched — the console
does not turn off your kitchen because a cue did not mention it.

Open the **Rig** tab and press **Add lights**.

![The Rig tab, listing six fixtures with their entity IDs](images/rig.png)

Anything Home Assistant can turn on can be in the rig:

- Hue colour bulbs — the ones that can do everything, effects included
- Hue white bulbs
- Third-party Zigbee or Wi-Fi bulbs
- A practical lamp on a smart plug — a table lamp, a candle, a radio dial

Hue rooms and zones, and Home Assistant light groups, are never offered and are never rig members. A group is one broadcast that lands after every lamp's own command and repaints the whole stage in one colour, so a look recorded with a group in the rig plays back wrong. Add each lamp individually.

The console makes one zone of its own on the bridge, called "Lighting Console", holding the rig's Hue lights — leave it alone in the Hue app.

Each fixture shows the entity ID it came from and how the console will drive
it, so it is obvious at a glance what is in the show and what is not.

### Name them like a lighting plan, not like a house

The names come from Home Assistant, so rename them there — **Settings →
Devices & services → Entities**. It is worth doing properly before you
programme anything:

| Instead of | Use |
|---|---|
| `Lamp 3` | `Warm Wash SL` |
| `Hue color lamp 2` | `Cool Wash SR` |
| `Corner light` | `Cyclorama` |
| `Plug 1` | `Practical: Table Lamp` |

SL and SR are stage left and stage right — from the performer's point of
view, so stage left is on your right in the audience. Whatever convention you
use, use it consistently. At 22:00 in a technical rehearsal you want to read
the cue list, not decode it.

### The order is the chase order

Reorder the rig so it matches the stage, one side to the other. A chase walks
the rig in this order, so getting it right here means "chase across the stage"
needs no further thought later. The Rig tab has ↑ ↓ on each light to move it.

### Adding a bulb later

If you hang a new light after the rig is set up:

1. Pair it in the Hue app as usual.
2. In the console's **Rig** tab press **Re-read bridge** — this refreshes the
   list to find the new bulb.
3. Press **Add lights** and tick the new bulb to add it to the rig.
4. Re-record any cue that should use it. Open the cue with **Edit** and press
   **Re-record from the live rig** to capture the new light's state — a cue
   recorded before the bulb existed says nothing about it and leaves it as it
   was on GO.

---

## 2. Make a show

A **show** is one production and its cue list. Press **New show**, give it a
name, and it becomes the active show straight away.

Keep one show per production. The dropdown switches between them, showing each
one's cue count, so last year's pantomime stays intact while you programme
this year's.

Cues are numbered `LX1`, `LX2`, `LX3` and so on. If you have ever worked from
a paper cue sheet this will look familiar, which is the point. Any cue's
number can be changed to whatever you like once it exists.

### Or import what you already have

If your looks already exist as Hue scenes, press **Import from Hue**. Any Hue
room or zone holding scenes becomes a show, one cue per scene, in proper
cue-number order — so LX2 sorts before LX10, the way a human would write it
and not the way a computer would sort it.

The scenes are **copied into real cues**, not referenced. You can edit them
here afterwards, and you can tidy up or delete them in the Hue app without
losing your show.

### Freeing the bridge's scene headroom

The Hue bridge allows 200 scenes total, shared with any scenes made in the Hue
app itself. If the bridge is getting full, or old shows are eating headroom, a
Hue room or zone that has already been imported into a show gets a second
button in the Import dialog: **Delete its N scenes from the bridge**. Behind a
confirm that names the room and warns what will break, the console will delete
every scene for that room from the bridge. Before it does, the raw scene data
is written to Home Assistant's storage file `config/.storage/lighting_console.deleted_scenes`
(as {deleted_at, group {id, name}, scenes [raw…]}) for a human with a JSON
viewer, never read or restored by the console. Only that room's scenes are
deleted; the imported show is the restore — its looks compile back to the
bridge as the console's own scenes when the show is active. A room or zone
not yet imported shows no button, and the delete command refuses.

### Snapshot before you delete

Snapshot button beside New show copies the active show, cues and all, as an
inactive show named with the date and time — press it before deleting anything. Delete
has no undo. A copy protects your work while you try edits or simplifications.

---

## 3. Record cues

This is the part that surprises people, because it is simpler than they
expect. There is no light-by-light programming screen.

1. Set the lights however you want them, **by any means at all** — the normal
   Home Assistant light controls, the Hue app, a physical dimmer, a scene you
   already had.
2. Look at the stage. When it is right, press **● Record cue**.

![The Show tab: the GO button, Record cue, and a cue list](images/cue-list.png)

The console captures exactly what the rig is doing — colour, brightness, and
crucially **the lights that are off**. That last part is deliberate: a cue
that recorded only the lit fixtures would let the previous cue bleed through
it, and you would spend the evening wondering why the blackout was not black.

### Editing a cue

**Edit** on any cue row opens it. You get:

- **Cue number** — free text, so `LX12a` and `LX7.5` are both fine.
- **Name** — what the cue is *for*: "Act 1 open", "Sunset", "Blackout". Write
  these for whoever is operating in six months, quite possibly not you.
- **Fade** — how long the console takes to crossfade into this cue. Presets
  for the common times, or type any number of seconds. `0` snaps.
- **Re-record from the live rig** — replace this cue's look with what the
  lights are doing *now*, keeping its number, name and fade. This is the one
  you will use most in a technical rehearsal: nudge a level, re-record, move
  on.
- **Duplicate** — copy this cue straight after it as "<name> copy", with all
  its levels, effect parameters and fade. This is how you build variations of
  a look.
- **Insert a cue after this one**, and **Delete**.

Delete has no undo. If you might want a cue back, press **Duplicate** first to
keep a copy, or copy the entire show — the console can copy a whole show with
the WebSocket command `lighting_console/shows/duplicate`. A copied show costs
no bridge space until you make it active.

It also tells you how many of the rig's lights this cue has on — a quick
sanity check that you recorded the look you meant to.

### Cue numbers that behave like paper

Inserting a cue between LX3 and LX4 gives you **LX3.5**. It does not renumber
the rest of the show.

This matters more than it sounds. Once a cue list is written into a prompt
book and rehearsed, renumbering it is a small catastrophe — every mark in
every book is suddenly wrong. Paper cue sheets solved this decades ago with
point numbers, and so does this.

### Reordering

Drag a cue row, or use the **↑** and **↓** buttons. Neither renumbers
anything; they change the running order only.

---

## 4. Run the show

![The console mid-show, LX1 on stage and LX2 loaded into GO](images/cue-live.png)

- **GO** — fire the next cue, with its fade. The button always names the cue
  it is about to fire, so you can check it against the prompt book before you
  press it.
- **On stage** — what is up right now. The live cue is highlighted in the
  list.
- **Back** — return to the previous cue.
- **Goto** — press any cue's **number** in the list to jump straight to it.
  This is how you rehearse a scene out of order without walking the whole
  show.
- **Release** — stop everything and take the rig to black.

GO recalls a bridge scene, so every Hue lamp moves at once with the cue's fade. Compiling happens in the background after you record or edit a cue — usually about a tenth of a second per look. The status corner at the bottom of the card shows "N scenes", or a warning if the bridge could not fit them all, in which case that cue goes out per light and still works.

### About Release

Release is the panic button, and it is meant to be used like one. It stops any
running effect *first*, then blacks out, and hands every light back to normal
Home Assistant control.

It is built to work when nothing else does. If a cue has gone wrong, if an
effect is misbehaving, if you simply need the stage dark right now — press
Release. Nothing is lost: your cues are all still there, and GO picks up again
from wherever you point it.

---

## 5. Effect cues

An **effect cue** is a cue that moves. Press **+ Effect cue**.

![The effect cue editor, with Chase selected and its parameters](images/effect-cue.png)

Four effects ship today:

| Effect | What it does |
|---|---|
| **Chase** | Walks the lights in order, one at a time |
| **Flash** | Bumps the chosen lights, together |
| **Strobe** | Rapid on/off across the chosen lights |
| **Sequence** | Your own steps in order, each with lights and one colour |

The parameter form is generated from the effect itself, so each one shows
exactly its own controls — step time and direction for a chase, and so on.

Colours are per light — give a chase, flash or strobe one colour per lamp and
each lamp takes its own, cycling if there are fewer colours than lamps. One
colour lights everything in that colour. **★ save** next to a colour keeps it
on the show as a swatch, and a swatch fills the last colour slot so "+" then a
swatch builds a colour list without re-picking.

Chase has a **Fade in** as well as a **Fade out** — the on-transition between
steps and the off-transition. The default fade-in is 0.1 s.

### Choosing which lights

Pick the lights the effect drives, or leave it empty for the whole rig in rig
order. **Whole rig**, **All, in rig order** and **Reverse** are one click
each.

**The order you pick them in is the order a chase walks them.** Each chosen
light shows its position, so a chase can sweep down one side of the stage and
back up the other simply by picking them in that order.

### Try it before you commit

**Try it** runs the effect on the real rig, right now, so you can watch it and
adjust. **Stop** ends it. When it looks right, **Save as a cue** stores
exactly those parameters as a numbered cue in the list, and from then on it
fires from GO like any other cue.

An effect runs until the next cue or until you stop it. **Firing any cue stops
a running effect first**, so the blackout after a storm sequence is really a
blackout.

### Sequence

A sequence cue is your own steps in order. Each step has lights, one colour, a
hold time, fade in and fade out. The previous step's lights go out when the
next starts, unless the new step lights them too. One brightness knob controls
the whole effect. Loop on keeps cycling through the steps; off ends dark after
the last step. The step editor has **+ Add a step** and a **−** on each row to
delete it. A step with no lights chosen uses the whole rig. Use it when you
know the exact light path and timing — the exact beats of a song, for
instance — not the individual chase parameters.

### A note on speed, today

Effects currently go out over the normal Hue REST API, which accepts roughly
ten light updates a second across the whole bridge. That is fine for a chase
and adequate for a flash; a fast strobe across a large rig will look coarser
than the numbers suggest.

The Hue **Entertainment streaming** layer — which updates every light in an
area in the same frame, at up to 25 fps — is the next milestone. Until it
lands the card says so in its status corner, rather than pretending otherwise.

If effects feel sluggish on a big rig, one setting is worth knowing about:
**Settings → Devices & services → Lighting Console → Configure → Effect
performance**. It controls how many effect commands may be in flight to the
bridge at once (1 to 5, default 2). Higher is smoother; higher is also a
longer delay before the rig goes still when you stop. The default is a
measured compromise, so change it only if you have a reason to.

---

## Using the console on a tablet

On a touch screen GO, Back and Release are bigger and further apart. Every
control is fingertip-sized, and cue labels never wrap. Laptops keep the denser
layout. For rehearsal and performance, give the card its own dashboard in
panel view so it uses the full screen width.

---

## A suggested first hour

If you have just installed this:

1. Put the card on a dashboard of its own — see
   **[Adding the card](Adding-the-Card)**.
2. Add your lights to the rig, and rename them properly in Home Assistant.
3. Reorder the rig to match the stage.
4. Make a show.
5. Record four cues: a preset, an opening state, a mid-scene change, and a
   blackout. Give the blackout a 3-second fade.
6. Press Release, then GO four times, and watch it run.

That is a working show. Everything after it is refinement.

---

## See also

- **[Adding the card](Adding-the-Card)** — putting the console on a dashboard
- **[Installation](Installation)** — including the one restart that catches
  people out
- **[Troubleshooting](Troubleshooting)** — when something does not behave
