The timer overlay draws your ACT ability timers as a live overlay on top of EverQuest 2, replacing ACT's native timer window with one built for raiding: calm timers stack in a quiet list, and the ones about to come due break out and escalate so the timing you need is the timing that stands out.

## Timer groups

The overlay is built from **timer groups**. A group is a self-contained instance of the whole overlay: its own calm list, its own escalation zone, its own settings, and its own remembered window positions. Everything on this page that talks about "the list" or "the center zone" is describing one group — each group has its own.

Two groups ship, and they map to ACT's two timer panels:

| Group | Fed by | Guild convention |
|---|---|---|
| **Panel A** | Timers flagged for ACT panel 1 | Fight / boss timers |
| **Panel B** | Timers flagged for ACT panel 2 | Personal cooldowns and buff durations |

Which panel a timer feeds is set per-timer in ACT's triggers window. Routing mirrors ACT exactly:

- A timer flagged for both panels appears in **both** groups.
- A timer flagged for neither panel is shown **nowhere**.

One thing is shared across both groups: a timer's colour. An ability keeps a single colour everywhere it appears (see [Timer colours](#timer-colours)), even while each group applies its own colour mode on top of it.

## The three timer states

Every timer is in one of three states, decided each moment by how much time it has left against its own **warning time** — the warning value you set on that timer's ACT trigger. The overlay never invents a threshold; it reads the one you already configured.

| State | When | How it looks |
|---|---|---|
| **Calm** | More time left than the warning time | A row in the side list |
| **Imminent** | Inside the warning window (time left at or below the warning time, but still above zero) | Escalated — see [Escalation](#escalation) |
| **Overdue** | Time left has passed zero while ACT is still reporting the timer | A LATE alert — see [The Overdue alert](#the-overdue-alert) |

A timer moves Calm → Imminent → Overdue as its time drains. When the ability fires again, it snaps straight back to Calm at full duration on the very next update — even if the previous, now-overdue timer is still lingering on ACT's side. You don't need to do anything for a reset to register; the overlay follows ACT's own reporting.

The overlay never shows a timer ACT is no longer reporting. Whether a timer appears, escalates, de-escalates, or clears all follow directly from what ACT reports moment to moment.

## The calm list

Calm timers sit in the side **list**, one row each, sorted soonest-to-expire. Each row is a horizontal bar showing:

- The timer's **name**.
- Its **countdown**.
- A **draining fill** that empties as time runs down, coloured by the timer's identity colour (see [Timer colours](#timer-colours)).

Rows enter, leave, and re-order the instant the underlying data changes — including the jump when a timer resets to full. There is no animated shuffle between positions.

## Escalation

Escalation makes the timers about to come due stand out from the calm ones. It is automatic — there is nothing to configure to turn it on — and each timer's own warning time is the threshold that triggers it.

Escalation is carried by **size, position, motion, and the LATE tag** — never by colour. A timer's colour is its identity (which ability it is), so it can be any palette colour, a custom colour, or greyscale, and urgency is signalled through the other channels so colour can never accidentally read as "urgent."

How an Imminent timer escalates depends on the **escalation style** you choose for the group:

- **Center radial** (default) — the timer leaves the list and is promoted into the group's center escalation zone as a big pulsing radial pie.
- **Highlight in place** — the timer stays in the list, escalated by a highlight outline instead. The center zone goes unused for pies, and overdue timers render as LATE-styled rows in the list.

### The radial pie

When a timer escalates to Imminent under **Center radial**, it becomes a pie that represents the **warning window**, not the whole ability duration:

- The pie is **full** at the moment it escalates (time left equals the warning time).
- It drains to empty as the time left reaches zero.

Because the pie tracks only the warning window, a 90-second timer with a 10-second warning gives you a full, fast-draining pie for those last 10 seconds — rather than a barely-moving sliver of the full 90.

The pie shows a large **seconds-left number** and the **timer name**, tinted by the timer's identity colour.

## The Overdue alert

When a timer's time passes zero while ACT is still reporting it, the ability is **late** — its predictable countdown is gone. The pie is dropped (a draining warning window makes no sense once time is negative) and replaced by a **pulsing LATE alert**:

- A **"LATE" tag** with a **count-up** of how far past due the ability is (for example, `LATE +5s`).
- Red, fast pulse, strong emphasis.

The lateness number is simply how far below zero the timer has gone.

**The alert lasts exactly as long as ACT keeps reporting the overdue timer** — which is governed by that timer's own remove setting in ACT:

- A timer set to remove at zero never shows a LATE state at all.
- A timer set to linger past zero shows LATE for exactly that configured window.

There is no minimum display time added by the overlay. A re-fire of the ability clears the LATE immediately as soon as ACT reports the new cast.

## The center escalation zone

Under **Center radial**, escalated timers leave the list and gather in the group's **center escalation zone**, near screen center. In a real raid, several timers routinely cross their warning time in the same stretch, so this is the normal case.

- Everything escalated shares the one zone — Imminent pies **and** Overdue LATE alerts together.
- They are arranged **most-urgent first**: Overdue ahead of Imminent, then soonest-to-expire.
- The layout is a **vertical stack** anchored near screen center, growing outward, capped at a small number of slots.

When more timers escalate than the zone has slots, the lowest-priority overflow timers **wait as escalated, highlighted rows in the side list** — visually promoted but not yet centered — and move into the zone in most-urgent-first order as slots free up.

Each timer group has its own center zone. Escalated timers converge within their group, never across groups.

## Moving the overlay

The overlay windows are click-through so they never intercept your mouse during play, so repositioning them takes an explicit mode. A **"Move overlay windows" checkbox** on the plugin's ACT tab unlocks every overlay window at once.

**While unlocked:**

- Each window shows move chrome — a dashed outline, a translucent fill, and a label chip naming the window (for example, "Panel A — list", "Panel B — escalation").
- You drag anywhere on a window to move it.
- The translucent fill gives even an empty window (a quiet list, an idle center zone) a visible, grabbable footprint.
- **Every** overlay window shows, regardless of each group's escalation style — a center zone that goes unused under Highlight in place still appears so you can position it before switching styles.

**Positions save on every drag and again when you re-lock**, so nothing is lost if something goes wrong while unlocked.

**Locked** (the default) hides the chrome and restores click-through.

Unlock mode **moves** windows; it does not **size** them. Sizing is done with exact numbers on the tab (see [Element dimensions](#element-dimensions)) — drag is for position, numbers are for size, so dimensions stay exact and reproducible rather than guessed.

### The placement grid

Unlocking also shows a full-screen **placement grid** as a positioning reference, pinned to your primary monitor. It is always click-through and cannot be moved.

- The lattice is **64 columns by 32 rows**, with cell size computed from your screen so it fits edge to edge at any resolution and its lines land on exact screen fractions.
- Brightness is a **three-tier hierarchy** that tells you where you are:
  - The **true center cross** (screen center) is brightest.
  - The **four quarter-center lines** (the quarter and three-quarter points across and down) are second brightest.
  - Every other line is uniformly faint.

The grid sits **beneath** the overlay windows — the windows you're positioning always draw above their reference. It appears with move mode and disappears when you re-lock.

Positions are remembered per group. An unset position falls back to the built-in default layout: Panel A's windows where they have always been, Panel B's beside or below them, without overlapping.

## Element dimensions

A group draws one **timer element** per timer, in one of three forms depending on state and escalation style:

- A **row** — calm timers, and everything under Highlight in place.
- A **radial** — imminent timers under Center radial.
- A **LATE card** — overdue timers.

Each form has real, per-group dimensions you set as numeric fields in that panel's group box on the tab:

| Setting | What it sizes | Default | Allowed range |
|---|---|---|---|
| **Row width** | Row width | 250 | 100–800 |
| **Row height** | Row height | 26 | 16–100 |
| **Radial size** | The pie's diameter | 110 | 40–400 |
| **Row spacing** | The vertical gap between rows | 4 | 0–50 |

Notes on how these behave:

- **The configured dimension always wins.** If text doesn't fit the row, it clips at the row bounds rather than forcing the row taller — the font setting and the height setting sit side by side, and reconciling them is your call.
- **The radial is one number, not width × height** — the pie is a circle. The LATE card derives its size from the radial (about 1.55× as wide).
- **Row spacing is a flat gap** — `0` means rows touch; rows never overlap.
- Changes apply live and persist like every other setting. **Text sizes never change with element dimensions.**

Window sizes are consequences, never something you set: the list window is as wide as its rows and as tall as their stack, and the center zone fits its pies and cards.

## Window growth direction

Each window has its own **grow direction — Down (the default) or Up**, set per window (a group's list and its escalation stack each carry their own):

- A **grow-down** window keeps its **top edge** anchored and extends downward as content appears.
- A **grow-up** window keeps its **bottom edge** anchored and extends upward — for placing a list above other UI.

Flipping the direction keeps the window visibly where it is — it changes how the window *grows*, not where it sits, converting from the window's actual on-screen position.

**Row order follows the anchored edge** so the most urgent timer stays put while calmer rows stack away from it:

- **Grow down** — soonest-to-expire at the **top**.
- **Grow up** — soonest-to-expire at the **bottom**.

This applies to **lists only**. The center escalation stack always keeps its most-urgent-first order under either growth direction — its grow setting governs the window's geometry, not the order of elements inside it.

## Timer colours

A timer's colour identifies **which ability it is**. ACT's own per-timer fill colour overwhelmingly sits at the default blue, so it fails as an identity — the overlay assigns colour itself instead.

### Colour source

Each group has a **colour source**, choosing where a timer's colour comes from:

| Colour source | Colour comes from |
|---|---|
| **Palette** (default) | The overlay's palette, assigned per ability |
| **Greyscale** | A fixed grey ramp, assigned the same way |
| **ACT colour** | The timer's own fill colour from ACT (softened) |

Palette and greyscale colours are designed and render exactly as designed. The greyscale ramp is a fixed accessibility mode.

### The palette

The palette is **global** — shared across both groups, because colour is ability identity: one ability, one colour, everywhere.

- It holds **1 to 16** colours.
- The default is a guild-approved set of **five**: sky, amber, teal, rose, and indigo.
- On the tab, the palette is a row of clickable colour swatches — each opens a colour picker — with add and remove (within the 1–16 bounds) and a reset-to-default button.
- Custom colours render **as-is**, exactly like the built-in ones — if you pick hot pink, you get hot pink.

### How colours are assigned

- **Colour is keyed by the timer's name — and nothing else.** The same ability keeps one colour even when cast by different boss variants or under different zone trigger sets. (If you name zone-variant triggers differently on purpose, they get different colours — renaming them fixes it.)
- **Assignment is first-fired order** — the first time a name fires in a session, it takes the next palette slot and keeps it for the life of the running plugin. That's stable across wipes, re-pulls, and boss versions.
- Once every palette slot is used, assignment **cycles** back through the palette.
- Assignment is **per your own ACT** — it is never synchronized between players. Taking a plugin update resets the assignment map, which is fine; colour consistency only matters across repeated attempts.
- The map is **global across both groups**, so a timer flagged for both panels keeps one colour in both — while each group still applies its own colour source to that shared slot.

Two different mobs casting the same ability get two separate rows that **share** the ability's colour — the same ability, so the same colour.

## Typography

Each panel carries a **font** applying to both of its windows, set from a **"Font…" button** in that panel's group box that opens the native font picker (family and size in one dialog):

- **Font family** — any installed Windows font, by name. The default is the system default.
- **Font size** — the default is today's look. The picker works in points; the label on the tab shows your choice in **points**, the same unit you picked in.

How the size is used across the overlay's text:

- **Row text, names, and both LATE roles** render at the base size as-is.
- Only the **radial's big seconds number** keeps a proportional boost (about 2.6× the base) — it's the focal glyph of an escalated timer.

Font and element dimensions are deliberately independent: **dimensions set how much space an element takes; the font sets how readable its text is.** Text never changes size when you change element dimensions.

## Diagnostic logging

A **debug logging** setting (a global option) records diagnostic detail about what the overlay is reading and doing. It's off unless you turn it on, and it's there to help investigate issues rather than to change anything you see on screen.
