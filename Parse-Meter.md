The Parse Meter is a set of interactive overlay windows that display live combat data from ACT — damage, healing, deaths, and more — one measurement per window, drawn as ranked, coloured rows over the game. Windows are interactive: you right-click to choose what they show, click a row to drill into it, and hover a row for a finer breakdown.

## Metrics

Every meter window shows one **metric** — what its rows measure. You pick it from the window's right-click popup. Each metric reads one number off each combatant and the window ranks combatants by it.

**The seven core metrics:**

| Selection | Measures | Kind |
|---|---|---|
| **DPS** | Damage dealt, per second | rate |
| **HPS** | Healing done, per second (includes wards/absorbs) | rate |
| **Cures** | Number of cures and dispels | count |
| **Damage Taken** | Damage received | total |
| **Total Healing** | Total healing done | total |
| **Healing Taken** | Healing received | total |
| **Power Replenish** | Power restored | total |

**Metric kinds.** Each metric is one of three:
- **Rate** — a per-second figure (the total divided by the fight's length). *DPS, HPS.*
- **Total** — the running sum over the fight. *Damage Taken, Total Healing, Healing Taken, Power Replenish.*
- **Count** — a plain tally. *Cures.*

**How values display.** Rates and totals abbreviate large numbers as `K`/`M`/`B` at three significant figures — `1.24M`, `12.4M`, `124M`. Below 1,000 they round to a whole number with no decimals (`8`, `999`). A suffixed value is at most five characters wide (`9.99M`, `12.4K`, `1.24B`). Counts always print as plain integers, never abbreviated.

## Scope — who the rows are

Separate from *what* a window measures is *who* it measures. Each window has a **scope**:
- **Allies** — your side, matching ACT's mini-parse population.
- **Enemies** — the mobs.

Every metric reads sensibly under either scope. Damage Taken over allies is your group's incoming damage; over enemies it is the damage your group dealt *to* the mobs. Total Healing over enemies is the mobs' self-healing.

You never set scope as a separate control. Instead, the primary picker offers **named selections**, each pairing a scope and a metric under one label:

| Selection | Scope | Metric |
|---|---|---|
| **DPS** | Allies | DPS |
| **Damage Taken** | Allies | Damage Taken |
| **Enemy Damage Taken** | Enemies | Damage Taken |
| **HPS** | Allies | HPS |
| **Total Healing** | Allies | Total Healing |
| **Enemy Healing Done** | Enemies | Total Healing |
| **Healing Taken** | Allies | Healing Taken |
| **Cures** | Allies | Cures |
| **Power Replenish** | Allies | Power Replenish |
| **Deaths** | Allies | Deaths (a special metric — see [Deaths](#deaths--the-death-recap)) |

"Enemy Damage Taken" and "Damage Taken" are the same metric aimed at opposite sides — as are "Enemy Healing Done" and "Total Healing." The selection's label is the window's header identity: "Enemy Damage Taken," not the bare metric name.

## Which combatants show

Under the **Allies** scope, the row set mirrors ACT's mini parse. Before you have acted in a fight, ACT hasn't yet worked out who your allies are, so every combatant shows — including nearby mobs. The instant you engage, your allies link up and non-allies filter out. The unsourced-hit attacker ACT labels `"Unknown"` is always dropped.

Under the **Enemies** scope the filter is the exact inverse: it shows precisely the combatants that are *not* your allies — the mobs — with `"Unknown"` still dropped.

Rows sort descending by the primary metric, with a stable name tie-break. Percentages are each row's share of the displayed set's total, and the header total is that same sum.

## Primary and secondary

A window shows a **primary** metric and, optionally, one **secondary**:
- **Primary** — the metric you pick. It drives the bar length, the sort order, and the percent.
- **Secondary** — an optional extra number rendered as text on each row (for example, DPS as primary with Cures shown alongside). It carries no scope of its own; it inherits the primary's, reading its value off whatever population the primary already chose. A window shows at most one secondary at a time.

Selecting the same metric for both primary and secondary is allowed — it simply shows the value twice.

**Deaths is primary-only.** Deaths is an event timeline, not a per-combatant number, so it can only be a primary, never a secondary.

## The meter window

A meter window is a viewport onto the combat data. You can run **any number of windows over the same data** — a DPS window and an HPS window side by side is the common setup — and each is nearly free, since they share one data pipeline.

Meter windows are **interactive**, not click-through: you click them to choose data and drill into rows. This is their deliberate difference from the timer overlays.

**Moving and resizing.** When a window is **unlocked** (the default):
- **Move** it by dragging its header.
- **Resize the width** by dragging the right edge.
- **Set how many rows are visible** by dragging the bottom edge — it snaps to whole rows.

The top-left corner stays anchored while you resize, so repositioning is the header's job. **Locking** a window freezes its position and size — but only its geometry. The right-click popup, scrolling, the settings window, and row clicks all keep working while locked. Lock is toggled per window from its own popup and is remembered.

**The header.** A persistent strip across the top:
- On the **left** — the encounter's running **duration** (in grey) followed by the **primary selection's label** in white. This label is the window's identity. A long label trims with an ellipsis.
- On the **right** — a cluster aligned above the rows' columns: the **secondary metric's label** (grey), the metric's **total** (white), and the **⚙ cog** (grey) that opens the settings window.

A window with no secondary shows no secondary-label cell. A window with a cleared primary shows just the duration on the left and only the cog on the right.

The header is also the **drag handle**, and **right-clicking anywhere on the window opens the popup**.

There is no encounter or mob name in the header — the metric is the durable thing you park the window to read, so it holds the identity slot. Encounter identity is available through the [segment chip](#segments--picking-a-slice-of-combat) instead.

## Configuring a window

Configuration is split across two surfaces — a **right-click popup** for data and lifecycle, and a **settings window** (the cog) for appearance.

### The right-click popup

Right-click anywhere on a window to open the popup. It stacks two grids, **primary over secondary**, each laid out as **family columns**:
- **Damage** (red)
- **Healing** (green)
- **Utility** (blue)

The coloured family header sits over its entries, each on one line. The **primary** grid lists the named selections (including the "Enemy…" entries); the **secondary** grid lists the scope-free metrics (no "Enemy…" entries, since a secondary inherits the primary's scope).

Selections **toggle**: click to select, click the lit one to clear. There is no "None" — an unselected grid is simply off. Clearing the secondary removes its column. Clearing the primary shows nothing but the backdrop in the body, with the header persisting.

Below the grids sits a lifecycle cluster:
- **Lock** — freeze this window's geometry.
- **New meter** — open another window.
- **Remove meter** — delete this window and its config permanently. It is set apart and filled red. When only one meter remains, it is disabled (greyed out) — you cannot close your last window.

The popup is dismissed by a **✕** in its corner or by clicking away — never confusable with the destructive Remove.

### The settings window (cog)

The cog in the header opens the window's per-window settings, holding **appearance only**:
- **Row height**
- **Font** — family and size
- **Bold** and **Italic** — as checkboxes
- **Window opacity** — a slider with an editable type-in value
- **Backdrop opacity** — a slider with an editable type-in value
- **Class colors** — a checkbox; unchecking falls this window's rows back to neutral grey (see [Class colours](#class-colours))
- **Reset to defaults** — a button

Metric, secondary, and lock live in the popup, not here.

### Row count and the backdrop

A window reserves its configured visible-row count as a **persistent backdrop** — a dark region always drawn at the full reserved height, whether one combatant or the whole count is present. An empty meter reads as a barely-there rectangle that shows its size, and rows fill into it. Because the reserved height holds, you can size a meter *up* to make room for more rows even when only one ally is showing.

When there are more combatants than visible slots, the overflow wheel-scrolls (see below). Row **spacing** is fixed at zero — the rows touch, Details-style — and is not adjustable.

## Rows

Each row shows:
- The combatant's **name** on the left, trimmed with an ellipsis if long.
- On the right, right-aligned with no visible cell chrome and no column labels: the optional **secondary** value (in grey), the **primary value**, and the **percent** as the rightmost column.

The percent always sits in the same rightmost position, whether or not a secondary is shown. Number columns reserve a fixed width measured from the current font, so a digit appearing or disappearing shifts the text *inside* its cell and never nudges the columns sideways. When the font changes, the widths recompute.

There are **no rank numbers**. Each row is drawn over a **class-coloured proportional fill** (see [Class colours](#class-colours)) — a bar whose length reflects the row's value. A window is therefore not one colour: a DPS window shows each ally in their own class colour.

## Reading vs. glancing — the meter's look

A timer overlay is translucent so it doesn't block the playfield. A meter is the opposite — you park it where you *read* it, so it renders with vivid fill, readable light text, and zero row spacing.

**Two text tiers:**
- **Primary (white)** — the primary metric name, the header total, and each row's name and primary value.
- **Subordinate (light grey `#C4CAD6`)** — the header duration, the secondary label, the ⚙ cog, and each row's secondary value and percent.

Anything naming *the* number is white; anything qualifying or subordinate is grey.

**Two opacity knobs**, both per-window in the settings:
- **Window opacity** scales the whole window — bars, text, and backdrop together.
- **Backdrop opacity** scales just the dark backdrop, independently.

They compound, so turning the backdrop down while keeping window opacity up gives a faint backdrop with vivid bars — the dormant rectangle recedes and rows pop in bright.

## Multiple windows

Each window carries its own configuration — metric, position, size, lock, and appearance — and windows share nothing but the data. The same ally is the **same class colour in every window**, regardless of what each window measures.

The plugin tab's **Meter enabled** checkbox is a show/hide toggle over your saved windows: disabling closes them but keeps their configs, and enabling restores exactly the windows you had. The first time you ever enable it, it seeds one default DPS window.

**New meter** inherits the source window's **appearance** (row height, font, opacity) — your personal look, held constant across windows — but not its **data or geometry**: the metric resets to DPS, the secondary turns off, lock clears, and size and position start fresh at a cascade offset. So a new window carries your look but is its own metric, size, and place. You re-point it at another metric from its own popup — this is how a DPS window and an HPS window come to sit side by side.

## Scrolling

The window shows a fixed number of **row slots**, set by resizing its height. When a fight has more combatants than slots, the **mouse wheel shifts which ranks bind to the slots** — there is no scrollbar chrome, and the scroll position is not remembered between sessions. Scrolling is content interaction, so it works while the window is locked.

## Row animation

Bars glide toward their data-driven target width, recomputed each poll. Rows are **slot-keyed**: each visual row is a fixed rank slot, and combatants re-bind to slots as the sort order changes. An overtake reads seamlessly because the rising bar grows toward the falling one before the two swap slots. Rows fade in and out as combatants enter and leave.

## Drilling into a row

**Left-click a combatant row** to swap the window body in place from the combatant list to that combatant's **by-ability breakdown** for the current metric. Each ability that contributed gets a row showing:
- The ability **name**.
- Its **value**, in the metric's own format.
- Its **percent of that combatant's own total** — so the abilities sum to 100% of *that combatant's* number, not the encounter's.

The breakdown sorts descending by value, wears the drilled combatant's class colour, and has no secondary column.

**Getting back out:** the body is in either **list** or **drill** mode, and gestures are layer-aware:
- **Left-click** a combatant row (list) drills in. Left-clicking an ability row (drill) does nothing for now — it is reserved for a future per-ability detail window.
- **Right-click** goes up one layer: in list mode it opens the popup; in drill mode it returns to the list.
- Drilling works while the window is locked.

**While drilled**, the header's left identity swaps to the drilled combatant — prefixed with a back-hint chevron and suffixed with the metric, joined by a middot, e.g. `(3:24) ‹ Aeralik · DPS`. The duration stays, the secondary-label cell hides, and the total becomes that combatant's own total (the sum the breakdown percents are shares of). Returning to the list restores everything.

**Live behaviour.** The drilled breakdown refreshes each poll and freezes at the fight's final totals, exactly as the list does. If the drilled combatant leaves the current population — a new encounter starts, or ACT resets — the window auto-exits to the list rather than holding stale data. Drill state is not remembered across a reload.

## Hovering a row — the by-counterpart card

Mousing over a row opens a **floating card** beside the window, showing that row's number **broken down by counterpart** — whom the number involved on the other side of each swing:
- An **outgoing** metric groups by the swing's **victim** — whom this combatant hit, healed, cured, or fed power.
- An **incoming** metric groups by the swing's **attacker** — who hit or healed this combatant.

One rule covers all metrics and both scopes: a DPS row shows *what this ally hit*; a Damage Taken row shows *who hit this ally*; an Enemy Damage Taken row shows *which allies hit that mob*; an Enemy Healing Done row shows *whom that enemy healed*. Each row in the card wears its own counterpart's class colour, ranked by percent of the hovered combatant's total.

The card appears **immediately** on mouse-enter — no poll delay — and stays live while you keep the row hovered.

Two edge behaviours:
- **Deaths rows have no by-counterpart card** — a death is an event, not a contribution. A death's own hover lives on the Death Recap's per-second rows instead.
- **A zero-valued row still gets a card.** A 0-DPS healer is still a hoverable DPS row; its card shows the honest empty breakdown rather than nothing.

## Deaths & the Death Recap

Deaths is a **special metric**: instead of ranking combatants, it produces an **event timeline** — one row per death, ordered by time — and drilling a death opens a **recap**, a reconstructed second-by-second health track. Deaths lives in the Damage category (red) and is Allies-only.

### The death timeline (list mode)

The rows are the encounter's ally **death events**, one per death, earliest nearest the window's anchored edge. A combatant who dies twice yields two rows. Each row shows:
- **Left** — the victim's **name** with a per-combatant **death ordinal** `(N)`, so a repeated death is never ambiguous (`Aeralik (1)`, `Aeralik (2)`), then the **killing blow**: its ability name and damage in grey (`· Cleaving Strike 9.8K`).
- **Value column** — the **time of death**, as `M:SS` into the encounter.
- **Percent column + bar** — the death's **position in the fight**: the victim's class-coloured bar fills to `time-of-death ÷ current duration`, so an early death is a short bar and a late one nearly full, and the list reads as a staircase of when each death fell. Live, these fractions recede as the fight lengthens, then freeze at combat end. A degenerate zero-duration fight fills the bar fully rather than leaving it empty.

A Deaths window carries **no secondary column** — the killing-blow damage takes that slot.

The header reads `(duration) Deaths` on the left, and the right cluster shows the **death count** (the total, which equals the number of rows) and the cog.

The **killing blow** is the victim's last incoming damage swing at or before the death. If no such swing can be found — an environmental death, or a fully-absorbed final hit — the ability shows as a blank `—`; the name and time still stand.

### The Death Recap (drill)

**Left-click a death row** to swap the body to that death's recap; right-click returns to the list, with the same layer-aware, works-while-locked rules as the by-ability drill. The recap is a **one-row-per-second** health track over the **last 10 seconds** before the death, skipping seconds with no incoming event. Each row shows:
- **Left** — the relative time `−Ns … 0s`, in whole seconds. EQ2 logs at one-second resolution, so events in the same second share a `−Ns` label and are bucketed together.
- **`dmg` / `heals` columns** — that second's total **damage taken** (red) and **healing received** (green). A `0` shows in the column's colour when one didn't occur, never a dash — a green `0` means "no healing that second," which is exactly what a recap wants to show. There is no combined "net" column; the two numbers and the bar convey it.
- **`hp%` + bar** — the reconstructed health as a percentage, drawn as a **two-tone bar**: a dark current-HP bar fills to that percentage over the victim's class colour, the remainder showing through as missing HP. The bar drains toward full class colour at the killing blow.

**Health is reconstructed, not read** — EQ2 logs no health value. The recap walks backward from 0 at the death through each second's net (heals minus damage), expressing the result as a percentage of the victim's estimated max health, clamped to 0–100%. The whole track is an **estimate**, presented as such. Because a killing blow's overkill is unknown, absolute health numbers would read systematically high, so the recap shows only the **bar and `hp%`** — the honest relative story — and no raw absolute-health column.

The recap header promotes the clicked death — chevron, name, ordinal, and killing blow on the left, and the **time of death on the right**, mirroring its list-row position. Like the by-ability drill, the recap is live and transient: it refreshes each poll, freezes at final totals, auto-exits to the list if the death leaves the population, and is not remembered across a reload.

### Hovering a recap second

Mousing over a recap second-row opens a **floating card** showing **that second's incoming events, one per swing** — a chronological event log: `Source · Ability` on the left and a **signed amount** on the right (red `−` for damage taken, green `+` for healing received), with each row's bar scaled to the second's largest-magnitude event. There is no percent column. It answers "who damaged and who healed this combatant in that second." A swing with no clear source shows the ability alone.

Unlike the by-counterpart card, this hover reads a past second's historical events, so it is **static** — read once and left until the cursor leaves.

## Class colours

The meter colours each combatant **by class**. EQ2's combat log carries no class field, so class is **inferred** from the one thing the log does carry: the **ability names** a combatant casts.

**Colour at the subclass level.** EQ2's tree runs 4 archetypes → 12 subclasses → 24 final classes. Colour keys at the **subclass** — the twelve classes a player is told apart by (Warden vs. Fury is the same job with minor flavour). Each subclass has its **own fixed colour**. A combatant whose class isn't yet known is the neutral grey `#8B93A3`, and snaps to its colour the instant a recognised ability lands.

**Where colour appears.** Class colour is a combatant's identity, so it colours any row or view scoped to one specific combatant, and never a header or metric chrome:
- **Main rows** and **Deaths list rows** — each combatant's subclass colour, grey when unknown.
- **Row drill-down** — the whole body is one combatant, so every ability row wears that combatant's colour.
- **By-counterpart hover** — each row is a counterpart combatant, so each wears its own colour.
- **Death Recap** — the victim's colour is the row background across the whole track, with the two-tone health bar draining over it.

**Two exceptions keep their own colouring:**
- **Headers and the popup's family columns** — these are neutral anchors and metric axes, not combatant identity, so they are unchanged.
- **The recap-second hover** — its rows are a red-damage / green-heal event log, and that red/green *is* the signal, so it stays event-coloured rather than class-coloured.

### How inference works

Class is a **dictionary lookup**, not a guess. Each recognised ability name maps to exactly one subclass. As a combatant casts, the **first recognised ability commits** its subclass — and its final class too, when the tell is specific to one. Certain always-cast abilities are the earliest, most reliable tells and win any contradiction.

Committing does two things:
- Sets the combatant's **colour** — durable, and remembered between sessions.
- Marks it **confirmed for this fight** — so it is skipped for the rest of the encounter but **re-read at the start of the next one**. That per-fight re-read is what catches a between-fight class change.

### Warm start and staleness

Inferred classes persist in a learned name-to-class store, loaded when the plugin starts. A raider you saw last raid is coloured **immediately** from that store — before they cast anything this session — yet is still re-read until this session confirms them.

One rule handles every staleness source: **confident new evidence that disagrees wins (colour flips live and persists); an "unknown this fight" never overrides a remembered colour.**
- **Betrayal** stays within a subclass, so it never changes the colour — only the finer final-class detail drifts, and the rule corrects it.
- **Personas** (logging back in as a different class between fights) *can* change the subclass. The next fight re-reads the player, their new class's cast disagrees with the stored colour, and it flips and persists. There is a brief window right after a swap where the player shows their previous colour until their new class's first recognised cast — accepted deliberately, because greying everyone out on every quiet fight would be worse.
- A **remembered misguess** self-corrects the same way, and is guarded by only ever persisting confident results.

### Legibility

Two rules keep coloured rows readable:
- **A name outline** — every row's name is drawn with a crisp opaque dark stroke behind it, so white text reads over any fill, including light ones like Cleric-white or Rogue-yellow.
- **A minimum-alpha floor on the fill** — because fill opacity is a user knob, the floor keeps a class colour from dissolving into the backdrop when opacity is cranked low.

### Turning it off

Class colouring is on by default — it is the whole feature. A per-window **Class colors** checkbox in the settings (cog) window turns it off for that window, falling its rows back to the neutral grey `#8B93A3` that unknown combatants already wear, with the two-tone recap ground suppressed — the earlier monochrome look. This is a plain on/off switch, not an alternate palette.

### Not yet coloured

The design covers EQ2's symmetric 12-subclass / 24-final tree. The two off-pattern classes — **Beastlord** and **Channeler** — have no colour yet, so such an ally stays grey all session. Folding them in is planned for later.

## Segments — picking a slice of combat

A meter window shows one **segment** — a slice of combat time. The segment model is deliberately ACT's own encounter list, so anyone who reads ACT's encounter dropdown already understands it:

| Segment | What it is |
|---|---|
| **Current** | The live encounter — updating during combat, frozen at final totals after. The default. |
| **History** | Each past encounter, grouped by zone. |
| **Zonewide / Overall** | Everything since you zoned in — a top-level **Zonewide** that follows you across zones, plus each zone group's own static **All**. |

### The segment picker

A compact **segment chip** in the header opens a **flyout** listing every segment. At the top, outside the zone groups, sit two **live selections**:
- **Current** — the live encounter.
- **Zonewide** — the current zone's running "All," re-resolved each poll so it follows you across zones automatically.

Below them are the **zone groups**, each collapsible and leading with its own **All** aggregate, then its individual encounters. For the zone you're standing in, the group All and the top-level Zonewide are the same thing; they diverge only when you change zones — Zonewide follows you, the group All stays pinned to the former zone.

**Segment rows** show the fight's title and its duration only — no metric value, since duration alone identifies a fight ("the 2:14 pull"). The live Current fight has no finalised title yet, so its chip and row read **"Current."** Each past fight carries a small **win / partial / wipe** dot; a group All row carries no dot, since a merged aggregate has no single outcome. Zero-duration fights are hidden. The list scrolls at a fixed height and collapses older zones so it opens short even after a long session.

### Selection and the return-to-current knob

**Current** and **Zonewide** are live selections that update every poll; a **historical** pick (a past fight, or a past zone's All) is a look at frozen data.

A single flyout-footer knob — **`Return to Current when a fight starts`**, default **on** — governs what happens when new combat begins:
- **On** — the window snaps back to Current the moment a new fight starts, so any other pick is a transient look that yields to live combat.
- **Off** — the window stays on its selection through combat. This is how a **Zonewide board** stays zonewide through pulls, or how a window **parks on last night's boss kill** without the next trash pull yanking it away.

The knob applies uniformly to every non-Current selection, Zonewide included. **Picking Zonewide auto-unchecks the knob** in the same action — a Zonewide board is a persistent choice — and you can re-check it afterward for zonewide-between-pulls behaviour. Other selections leave the knob where you set it.

### Availability

Zonewide depends on ACT's **"Zone All listing"** option being on. When it is off, the flyout renders Zonewide and every group All entry **disabled**, and a window whose saved selection was Zonewide shows the dormant body with a one-line hint rather than binding to the wrong data.

### Persistence

Whether a window is on **Current** or **Zonewide** is remembered across reloads, along with the return-to-current knob. A **historical** pick is a transient peek and is *not* remembered — a reload opens the window on its saved mode. If ACT has culled a historical encounter you were viewing, the window falls back to Current rather than showing stale data.

### Every read follows the segment

A window's chosen segment drives *all* of its reads — the combatant list, and the deep reads behind drilling, hovering, and Deaths. Drilling an ally while viewing last pull reads *that pull's* abilities. When every window is on Current (the common case), they all share one live handle and behave exactly as before.
