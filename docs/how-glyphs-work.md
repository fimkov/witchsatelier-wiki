# How glyphs work

> A glyph is a ring with a sigil in its middle and signs around it. The sigil is the element; the signs say what it
> does. Nothing happens until the ring is closed, so witches leave a small gap and close it when they need the spell.
>
> *On Glyphs, the first page of A Witch's Primer*

The symbols themselves are on [Sigils and signs](sigils-and-signs.md); every known glyph is under [Spells](spells/index.md).

## The rules

| | |
| --- | --- |
| **Size** | A bigger ring is a stronger spell. |
| **Neatness** | A neat hand makes a stronger glyph that wears more slowly. |
| **Ink** | Some inks are stronger, last longer or resist water. See [Inks](inks-and-tools.md). |
| **Wear** | A glyph works for as long as it is whole. Rain washes ordinary ink away, feet scuff it, a rag rubs it out. |
| **Orientation** | A sign drawn the other way round does the opposite: Levitation presses down, Pull pushes, Crush mends. Columns turned inward lay the element flat along the surface instead of raising it. |
| **Striking out** | A straight line struck right through a sign switches it off, as if it were never drawn. A page that cannot be rubbed out can still be mended this way. |
| **Counting** | Some signs count: each Bolt is one shot, each Bird is one bird. |
| **Volleys** | A Convergence sign beside the Bolts draws the volley together: half the shots, each half again as heavy and reaching farther. Stone Spear, Flare Shot and Hurling Gale are drawn this way. |
| **Pictures** | A picture sign calls up the thing it shows, made of the element: a Horse over Water is a horse of water, and Fire, Wind, Earth and Light have horses of their own. |
| **Sign size** | Signs drawn big beside their ring make the spell stronger, small ones weaker: up to about a third either way. |
| **Lean** | A sign drawn longer on one side pulls the spell that way. |
| **Mixing** | Two kinds of shaping in one ring work side by side, if each is drawn at least twice. A single stray sign does nothing. |
| **Surface** | A glyph on a wall throws its spell sideways. Earth magic needs a surface: from a page, look at the block. |

## Shapes and reading

The sigils and signs are drawn as the old books draw them: see [Sigils and signs](sigils-and-signs.md). The small signs (Column,
Levitation, Direction) are drawn smaller than the others, as in the books. The reader is forgiving:

- New drawings are read only with the canon shapes, the ones the books draw. The marks that have no canon shape
  (Apple, Horse, Tread and Float) keep the one they have.
- Anything drawn before version 1.7.0 (walls, pages, plates, soles) remembers the shapes it was drawn with and keeps
  its meaning. Add more ink to it, though, and it is read again as a new drawing.
- A small gap left by a hurried hand still closes a large ring.
- The frame of a Window sign is never taken for an inner ring.
- Dots tell Earth from Fire, and Airy Forms from Wind.
- Hurried glyphs read better: a quick Crystal drawn as a lattice, rings drawn in pieces by an uneven hand, a hurried Wind without dots. Reading is about 1.6 times faster, with the same answers.
- Signs that look the same turned end over end (Bolt, Crosshair, Eye, Bend, Diamond, Float) are never read as reversed, so a hand-drawn Bolt does not flip its spell at random.
- A Repetition keeps its own circle and is not taken for a frame. A box round a cross reads as a Window. A strike drawn through a Column leaves the Column out. A puppet in the middle of a ring must be drawn as surely as one in the ring.
- A ring of two kinds of signs (Dispersions between Regions) does not pull the odd ones into the more common kind, and a small smudge among full-sized signs is no sign.

## Regions

<div class="card mini-row"><img class="icon big" src="../assets/signs/region.svg" alt=""><div><p>The <strong>Region</strong> sign, a little fork, does not move a spell: it says where the spell may happen. Draw it between the other signs.</p></div></div>

| Regions | The spell happens |
| --- | --- |
| Opening outward | Outside the ring: the middle is kept clear |
| Opening inward | Inside the ring only |
| A pair facing each other | On the ring line |
| All opening one way | On that side |

[Ring of Fire](spells/fire.md#ring-of-fire) is Fire with four Dispersion signs and four outward Regions: the flames run in
a ring around a safe centre.

## Nested glyphs

A ring inside a ring shapes the spell within. Draw a whole glyph, ring it again, and put signs in the band between
the two rings: **Repetition** keeps the glyph from wearing away, **Enlarge** makes it stronger, **Billowing** makes
everything around fall soft. Nothing works until the **outermost** ring is closed. See [Nested glyphs](spells/nested.md).

Nesting goes as deep as you like: rings inside rings inside rings. Every band adds its own layer to the spell at the
heart: a sigil drawn in a band adds its element, and shaping signs there add their shape. A pillar of fire ringed
with water rises as steam; ring it again and the next band adds its own layer on top. The game shows the effects of
up to seven layers.

## Mixed sigils

<div class="card-media wide"><video autoplay muted loop playsinline preload="metadata" poster="../assets/clips/floating_drops.jpg"><source src="../assets/clips/floating_drops.webm" type="video/webm"></video></div>

A second sigil does not have to stand in a band. Draw sigils among the signs, one on each side of the middle sigil,
and they mix their element into the spell as extra layers.

The old books draw it neatly. The middle sigil sits in a small ring of its own, and each extra sigil sits in a small
circle inside a **lune**: an arc cut across the rim of the main ring. A sigil in a lune counts just as one drawn
beside the middle sigil, and the arcs and small rings are not read as signs. A ring only counts as a frame when the
symbol inside reads well without it, so Wind Underfoot keeps its own circle.

<div class="shots"><img src="../assets/screens/floating_drops_page.jpg" alt="Floating Drops in On Wind and Feather: Wind in its own ring, Water in two lunes"></div>

Some pairs make spells of their own:

| Middle | Sides | Spell |
| --- | --- | --- |
| Wind (or Airy Forms) | Water | [**Floating Drops**](spells/wind.md#floating-drops): drops of water hang in the air round the ring. They put out burning creatures and fires and moisten farmland |
| Water | Fire | [**Rainflinger**](spells/water.md#rainflinger): rain and standing water are kept out of its reach |
| Anything but Light | Light | [**Beast Repellent**](spells/earth.md#beast-repellent): animals and hostile creatures are driven out of its reach. Tamed animals are left alone |

### Lune reactions

Some pairs do more than either alone: the second element reacts with the first. A lune that reacts is used up in the
reaction and adds no layer of its own, so Mud and Sandstorm raise no walls. *Notes on Self-Defence, Second Volume*
draws them all.

| Middle | Lunes | Spell |
| --- | --- | --- |
| Fire | Wind | [**Firestorm**](spells/fire.md#firestorm): with Pulls, a burning whirlwind that spins, lifts and burns |
| Water | Wind | [**Rime**](spells/water.md#rime): freezes what it touches and lays thin ice on water |
| Water | Earth | [**Mud**](spells/water.md#mud): the ground turns to mud that mires |
| Earth | Wind | [**Sandstorm**](spells/earth.md#sandstorm): a cloud of grit that blinds, hides and grinds |
| Earth | Fire | [**Molten Ground**](spells/earth.md#molten-ground): the ground glows red hot and burns whoever stands on it |
| Wind | Fire | [**Scorching Gale**](spells/wind.md#scorching-gale): hot wind in waves that melts ice, dries and singes |
| Light | Crystal | [**Prism**](spells/light.md#prism): the beam splits into three |

## Chains and triggers

<div class="card-media wide"><video autoplay muted loop playsinline preload="metadata" poster="../assets/clips/chain.jpg"><source src="../assets/clips/chain.webm" type="video/webm"></video></div>

Glyphs joined by a line of ink, drawn from the rim of one ring to the rim of another, are one chain. When one wakes,
the rest wake with it, even those whose own rings were left open, and each glyph in the chain makes all the others
stronger: many small linked glyphs beat one big one. The Raincleaver's blade is covered in them.

- **No Tread in the chain.** It lights in a wave along the lines, glyph after glyph, about a third of a second apart.
- **A glyph with a Tread sign** is a trigger. It works only while it is pressed: something standing on it (not its
  maker), or the block it is drawn on powered by redstone (a lever, button, pressure plate or redstone block next
  to it). Let go, and about two seconds later it waits again.
- **A Tread closed while someone stands in it** remembers them: from then on only they can press it.
- **A Tread turned inward** works the other way round: awake while nobody stands on it, quiet while it is pressed.
- **The rest of a chain with a trigger** waits for it: when the trigger is pressed they light in order along the
  lines, and when it is released they go back to waiting.

So chains make switches: a door of stone that opens on a lever, a trap under a plate, lights that come on when
someone walks in.

## Glyph arrows and dispensers

<div class="card-media wide"><video autoplay muted loop playsinline preload="metadata" poster="../assets/clips/glyph_arrow.jpg"><source src="../assets/clips/glyph_arrow.webm" type="video/webm"></video></div>

A glyph does not have to be drawn where it is cast.

- **Glyph Arrow.** Craft an arrow with a sheet of paper or a torn page that has a glyph on it. Shot from a bow,
  crossbow or dispenser, it casts the glyph where it strikes: on the face of the block it hits, or on the ground
  under the creature it hits. The strike closes a ring left open.
- **Dispenser.** Give a dispenser paper or a torn page with a glyph on it, and when it fires it casts the glyph from
  its own front and the page burns away. A blank page it throws out like anything else.

With no ink on the spot to keep it going, a spell cast this way lasts ten seconds at most.

## Spells in a fight

Since the Pact a witch does not fight, but she may defend herself. *Notes on Self-Defence* (see [Books](books.md#notes-on-self-defence))
gathers the glyphs for it: bolts of every element, Crystal's needles, shards and lances, the flash of Sunlit Spill, Stone Breaker, Ember Rain,
Stifling Air and Sand Cage. Its [Second Volume](books.md#notes-on-self-defence-second-volume) adds fifteen more: rings of fire,
waves and spikes, whips and slashes, whirlpools, updrafts, a falcon's dive, beams of light and the
[lune reactions](#lune-reactions).

- **Every hit is the caster's.** Kills are credited to the witch, and on a server with pvp off spells do not hurt or
  burn other players.
- **Friends are spared.** Spells leave the caster, the caster's tamed animals and villagers alone, and binding spells
  do not hold them.
- **Volleys count.** Hits that land while a creature is still flinching add up instead of being lost, up to two and a
  half times the first hit.
- **Throws and lifts** respect knockback resistance, and bosses are never lifted or thrown. A creature hurled into a
  wall is hurt by the wall.
- **Damage.** Spell damage grows with power on a gentle curve: a page attack hits about as hard as a diamond sword, and the biggest floor glyphs about twice that.
- **Falls.** Wind and lifts catch only the caster and their animals from a fall; enemies take their fall damage.
- **Soaked.** Water bolts soak what they hit: its fire goes out, no spell can set it alight while it drips, and it
  moves a little slower until it dries.
- **Flash.** [Sunlit Spill](spells/light.md#sunlit-spill) flashes every three seconds: hostile creatures lose their target for five seconds, and other
  witches caught in it are blinded for four.
- **Lash.** A Bend beside a Direction turns a beam of Water, Wind or Airy Forms into a lash:
  [Water Whip](spells/water.md#water-whip) and [Gale Slash](spells/wind.md#gale-slash).
- **Rings along the ground.** A Radial sign keeps fire gentle, but it sends water and earth running out along the
  ground as a ring, again and again: [Rising Wave](spells/water.md#rising-wave) and [Spike Ring](spells/earth.md#spike-ring).
- **From the hand.** Wind and its signs cast from a page work on the one creature under your aim:
  [Grasping Wind](spells/wind.md#gathering-wind) brings it to you, [Updraft](spells/wind.md#updraft) lifts it.
- **Turned back.** A [Crystal Ward](spells/signs-alone.md#crystal-ward) sends arrows and fireballs back faster, as
  your own, and a [Bird of Light](spells/light.md#birds-of-light) draws nearby monsters after it.
- **Rest.** Combat glyphs that last (on blocks, plates, gear and dropped pages) work for 20 seconds, then dim and rest for 40, then light again with a soft chime. Glyphs that do not fight never rest. A server can change both times, or turn resting off (`combatLimits`, `combatDurationSeconds`, `combatCooldownSeconds`).
- Spell fire never burns dropped items.
- A glyph whose caster is offline or in another dimension does not hurt players with pvp off, the caster's pets or villagers, and changes no blocks.
- [Stolen Breath](spells/forbidden.md#stolen-breath) and the [Water Cage](spells/water.md#water-cage) drown creatures over dry land, and a Whirlpool keeps taking breath from one flung above the surface; the undead, who do not breathe, are spared Stolen Breath.

## Windowways

<div class="card-media wide"><video autoplay muted loop playsinline preload="metadata" poster="../assets/clips/windowway.jpg"><source src="../assets/clips/windowway.webm" type="video/webm"></video></div>

Draw the Window sign alone in a ring on a wall, floor or door, then another somewhere else: they join, and you can
step into one and out of the other. A new window joins the last of yours still waiting. Joined windows share a rim
colour; a waiting one stays dark grey. Make the ring at least two and a half blocks across, or you will not fit. Through
a joined window you see the other side, with Sodium, Iris and shader packs too. You can hit, break and place blocks,
hit creatures and use blocks through an opened window, and arrows and thrown things fly through it.

### Waymarks

Draw signs around a Window and it bears a **mark**, the name of a place: any two signs or more, and a name of your own
is better than one copied from a book ([Waymarks](spells/signs-alone.md#waymarks)). Which signs and how many make the
name; where they sit and which way they face do not. Tread, Diamond, Crosshair, Weave, Collection, Float and the
Dancing Puppet keep their own work and name nothing.

| Window | What it does |
| --- | --- |
| **Sill** | The first window with a mark: where the mark lives |
| **Kin** | Its witch's second window with the mark: the two open both ways, like any joined pair |
| **Visitor** | Every other window with the mark: it opens one way, onto the Sill, once its witch has found that Sill |

- **A page held up.** Draw the whole window on paper (or copy a Sill into your grimoire) and the page is its key. Hold
  it a few steps before any marked window: the window turns, for a while, onto the Sill of the page's mark, however
  far away and in whichever world. Whoever follows close behind you comes too.
- Another witch's Sill answers your page, and your Visitors with its mark, only once you have stood by it a little
  while or come out of it.
- A Sill drawn mostly in blood ink lets no one through but its maker. A Tread in a marked window's ring keeps it shut
  until it is stood in or powered.
- A Sill you arrive at with no link of its own looks back the way you came for ten seconds, so you can return.
- A window that will not turn for you shudders and dims. Wipe a Sill away and the mark moves to its witch's next
  window that bears it, or else to the oldest one left.

Two windows facing each other open an endless corridor: a window seen through another window's far side shows its own far side. Stepping through never blinks, because the far place is already drawn when you arrive, and sounds from the far side are heard through an open window. Mobs see players through open windows, the rag rubs out the wall of a window too, and ink behind an opened window does not show through it. A window drawn on a giant block (Twilight Forest's giant obsidian) opens across its whole ring and leaves the rest of the block alone.

Game rules: `witchsatelierWindowwaysAcrossDimensions` (whether a mark can open onto a Sill in another dimension) and
`witchsatelierWindowwayDiscovery` (whether another player's Sill answers only after you have found it). The entity tag
`witchsatelier:windowway_blocked` keeps creatures from crossing (the Ender Dragon, the Wither and the Warden by default).

## Sylph shoes

<div class="card-media wide"><video autoplay muted loop playsinline preload="metadata" poster="../assets/clips/sylph_boots.jpg"><source src="../assets/clips/sylph_boots.webm" type="video/webm"></video></div>

Any shoes fly. Draw the sylph glyph on the soles of any boots: hold the boots in one hand and the pen in the other, and the guide shows faintly to be traced (hide it with its button or ++h++ to draw a different spell on your shoes). Each sole carries **two seals**, as in the manga:

- The **forefoot seal** holds you up. Alone, it lets you hover and drift slowly.
- The **heel seal** drives you, faster the bigger it is drawn. Alone, it throws you forward in a leap.

Worn shoes show their glyph, half on each sole. While you wear them, click your heels (jump twice) to fly as in creative: the heels click together on takeoff, the seals light up in flight with light running along their lines, and a flash opens large underfoot on the click. Jump to rise, sneak to sink. Click them again, or touch the ground, to land. Nothing flies under water, and water washes the glyph off unless its ink is waterproof.

- **Drifting.** Flight drifts gently with no push and coasts after one. Taking off out of a fall is one steady catch and climb.
- **Pushing.** Sprint pushes you along your look with the heel seal, with a wind-up, a trail of light and a gust. After a push the shoes keep about four fifths of its speed for a second and a half before they slow. Pushing against your flight brakes you at once, with a green jet from the soles. Three pushes, shown as small green marks under the crosshair, come back one by one, and all at once when you touch the ground; three quick pushes make a rush.
- **The cloud.** A small animated cloud rides under the soles and follows the legs.
- **Leaning.** At speed you lean into the wind, legs straight back and arms swept back. Braking, you lean back with the heels forward.
- **Misfires.** A sole glyph rolls for a misfire only on its first lift after it is drawn.

Shoes fly as fast as their witch has earned (the page *Swifter Soles* in *On Wind and Feather* tells it):

| | Speed |
| --- | --- |
| Any shoe glyph that flies | 7.5 blocks a second |
| A neat glyph: round ring, closed, signs of one size set evenly and drawn cleanly | up to 6.25 more |
| The habit of the wind | up to 6.25 more |

At most 20 blocks a second; rising and sinking quicken with it. No ink, not even blood, flies faster.

- **The habit of the wind.** Every block soared teaches your feet the wind, quickly at first and slowly at the end;
  after 40 kilometres it is whole. It is kept through death and on any pair of shoes. Look over shoes that carry a
  glyph to see how far it has come.
- **Wear.** Soaring wears the glyph, never the shoes: over some four hours aloft its ink fades until it wears off and
  the flight ends. Wipe the soles clean and draw it afresh.
- **The Witch's Shoes and reinforced soles are gone.** Shoes that had wider soles keep flying; their glyph is judged on the one sole shape.

## Glyphs on gear and tools

A glyph can be drawn on the helmet, chestplate, leggings or blade you wear and hold, and an earthwork on the head of a pickaxe or shovel. See [Glyphs on armour and weapons](glyphs-on-gear.md) and [Earthworks](earthworks.md).

## Ships

With **Create Aeronautics** (through Sable) installed, ships feel magic like everything else. A levitation glyph
under a ship lifts it off the ground and holds it up; reversed, it lets the ship sink gently. Wind spells push it. Glyphs on a ship act where the ship is.

Ink stays on its blocks when they are built into a ship, and when they come off it again: the glyph turns with them, and a lit one keeps burning. A glyph only partly on the moving blocks is cut at their edge. On moving Create contraptions glyphs sleep until it stops.

<div class="card-media"><video autoplay muted loop playsinline preload="metadata" poster="../assets/clips/aeronautics_lift.jpg"><source src="../assets/clips/aeronautics_lift.webm" type="video/webm"></video><video autoplay muted loop playsinline preload="metadata" poster="../assets/clips/flying_ship.jpg"><source src="../assets/clips/flying_ship.webm" type="video/webm"></video></div>

A **Windowway** aboard stays open while the ship is under way. It shows the deck from the land and the land from the deck, and you can walk through it both ways. Only as its wall becomes part of a ship does the view go dark for a moment.

<div class="card-media wide"><video autoplay muted loop playsinline preload="metadata" poster="../assets/clips/ship_window.jpg"><source src="../assets/clips/ship_window.webm" type="video/webm"></video></div>

Draw the flight glyph on a ship's underside and stand on its deck, and the ship goes where you look. Crouch and it
hangs still in the air.

## Contraptions

A glyph drawn onto a thing makes the thing do magic by itself: the only way people who are not witches can use magic
at all. Some hold their seal for good; most wear out and need a witch to restore them with pen and ink.
See [Artifacts](artifacts.md).

## For addon makers

Every time a closed glyph is read on the server, before its spell is cast, Witch's Atelier posts a `GlyphReadEvent`
(`com.fimkov.witchsatelier.api`) on the NeoForge event bus (there is no such event on Fabric). It carries who drew it (when known), whether it was drawn on
a block surface or a page, the strokes as read, the ink width and which way was up, the reading itself, and the shape
version the glyph was drawn under.
