# 8. Ground and tyres

[← Back to contents](../README.md)

Mud is the main opponent. In many games it is only a number that slows you down. We want the car to sit in it.

**8.1. Wheels sink. [In the test mod]** In mud, in deep mud and on a dirt road soaked by rain, the car goes down for real, and so do its axles.

**8.2. What decides how deep. [In the test mod]**

| Factor | Effect |
|---|---|
| Moisture | The strongest one. In one drive, lighter cars sat 40 cm deep in wet mud, while a 3.6 t car sank only up to 24 cm in almost dry mud |
| Speed | A rolling wheel sinks less than a standing one, so momentum carries you through |
| Spinning the wheels | Digs you in |
| Load on the wheel | More weight, deeper |

**8.3. Rain changes the road. [Decided]** A dirt road that was fine in the morning may be hard in the evening. It must stay passable, but become heavy work. Mud tyres exist for this. What else the weather can do is in [16](16-a-raid-that-changes.md).

**8.4. The place where only a winch helps. [Decided]** Somewhere on the route there should be clay in which the car really sits down, and only a winch or an anchor gets it out.

**8.5. Sideways matters too. [In the test mod]** A wheel sunk in mud also holds the car sideways. Without this the car slid off slopes as if on ice.

**8.6. Tyres are a choice, not a ladder. [Decided]** There are two kinds, all-terrain and mud-terrain, and no road tyres. A car on either of them must drive well. Mud-terrain bites a little more and behaves a little better on difficult, slippery ground. All-terrain and mud tyres, and tyre pressure, should each feel different in dry and wet mud. In dry deep mud, mud tyres sit deeper but pull better. In real life, crews run 32–36 psi on smooth gravel, 25–28 off-road and 15–26 on sand.

**8.7. Bigger tyres cost something. [In the test mod]** They give clearance, but they load the half shafts more and raise the car.

**8.8. Jungle clay. [Wanted]** A rainforest with stiff, sticky clay and deep ruts that change with the rain. Not mud you simply drive through.

**8.9. The ground as a shape. [Proposal, for our own game]** If the ground has a real surface that is pushed down and has its own strength, then "sitting on the axles" and "the rut holds you" come by themselves. This is the main reason to think about our own game one day: a mod cannot reshape the ground of another game.

**8.11. Is it easier to be first or last? [Proposal, after a player's comment]** A player noticed that driving through their own ruts in mud felt harder than driving through untouched mud. In the test mod the ground does not remember tracks, so there it was most likely an impression. But the thought is right, and our own game will work that way:

| Ground | What every next car does |
|---|---|
| Mud that has dried a little | Packs it. Rolling in a ready rut is easier, and the rut holds you sideways |
| Wet clay | Churns it. The rut gets deeper with every pass, and the last car sits on its axles where the first one got through |

Real life is like that: clay soil loses strength under wheels, so the army method tests it [before and after kneading](https://armyengineer.tpub.com/En5341a/En5341a0121.htm). We saw an excerpt from that page.

This gives a convoy decisions: follow the track or drive beside it on whole ground, send the heavy car first or last, lay a log road for everybody. And the way back along your own tracks becomes a different road.

## Surfaces and weather

**8.12. You should feel what you drive on. [The author's idea]** Earth, clay, gravel, a dirt road with stones: each behaves in its own way. The sun dries them, the rain soaks them, and the car slides forward and sideways differently. The main thing is to pass on everything a person feels at the wheel.

**8.13. One number is not enough. [Proposal]** Grip is only a part of it. A surface also differs in this:

| Property | What the driver feels |
|---|---|
| How it lets go | Softly and early on dry earth, at once on wet clay |
| What is left while sliding | Nearly the same on gravel, clearly less on wet earth |
| How it rolls | Throttle off: on a packed road you go on, in sand you stop |
| How far it lets you in | Clay, sand and snow let the wheel inside, rock does not |
| Roughness | Washboard shakes, stones rock the car, roots throw it up |
| Whether it sticks | Clay fills the tread, and a mud tyre becomes bald until it throws the lumps off |
| How it dries | Sand in a day, clay takes longer |

**8.14. Which surfaces we need. [Proposal]** Twelve for the first map and four for later.

| Surface | Dry | After rain |
|---|---|---|
| Packed earth | Holds well, dusty | Slippery, but you can pass |
| Clay road | Hard, almost like stone | Soap on top, hard below: you go sideways although you do not sink |
| Mud | A crust, soft below | The wheel goes in, momentum helps |
| Deep clay | Mud tyres get through | You sit on the axles, then the winch |
| Packed gravel | An even rustle, brakes worse than earth | Hardly changes, the water runs off |
| Loose gravel | The car floats and runs wide in a bend | The same |
| Dirt road with stones | Shakes, you pick your line | Slippery between the stones, the stones hold |
| Scree, big rocks | The stones move under the wheel | They slide on each other too |
| Rock slab | Holds best of all | Holds worse, and very badly where there is moss |
| River pebbles | They roll, the wheel digs | The same under water, and the stones are slick |
| Grass on a slope | Holds until you tear the turf | Slippery, and there is clay under the turf |
| Roots, leaves, wet wood | Throws the car up | A root across the slope takes the car sideways |

For later: sand, packed snow, loose snow, ice.

**8.15. There is wet and wet. [Proposal]** Moisture is two numbers, not one:

- **A film on top.** It appears within minutes of rain and dries within hours. It makes the road slippery.
- **Water inside.** It gathers for hours and leaves for days. It makes the road soft.

So the same clay gives four different roads:

| On top | Inside | What it is |
|---|---|---|
| Dry | Dry | You drive as on stone |
| Wet | Dry | The rain has just begun: slippery, but you do not sink |
| Wet | Wet | Soaked: both slippery and deep |
| Dry | Wet | The treacherous one: it looks like a crust, and the wheel falls through |

**8.16. How long it dries. [Calculated by the [FAO method](https://www.fao.org/4/x0490e/x0490e0c.htm)]** The top 10 cm of bare earth. The sun takes away 4.5 mm a day, as in the example of the method; for the shade of a forest we took a quarter of that, which is an estimate.

| Soil | To soak it with 5 mm of rain an hour | Half dry in the sun | In the shade |
|---|---|---|---|
| Sand | 2 hours | 1 day | 3–4 days |
| Sandy loam | 3–4 hours | Under two days | 7 days |
| Clay | 5 hours | 2–3 days | 10 days |

So the sunny side of a ridge and the forest side are two different roads. Waiting until noon helps against the film, but not against soaked clay. How much water runs down the slope and sinks deeper is not counted here.

**8.17. Warm and cold. [Proposal, after the first map]** There was frost at night: in the morning the clay carries the car like a road, and by noon it has let go. So leaving early is a decision too. Ice close to thawing is more slippery than in hard frost.

**8.18. Where to take the numbers. [Reference]** We did not find a ready library that could be taken whole. In pieces there is this:

- **Grip and rolling:** a [summary table](https://hpwizard.com/tire-friction-coefficient.html) from Wong's book and the Bosch handbook. Dry earth 0.68, wet 0.55, gravel 0.60, packed snow 0.20, ice 0.10. These are ordinary tyres, not off-road ones.
- **Sinking and ruts:** [Project Chrono](https://api.projectchrono.org/vehicle_terrain.html), an open program for vehicle simulation. It counts how the ground is pressed down and pushed up at the sides. It knows nothing about moisture.
- **Drying:** the FAO method from 8.16.
- **Other games:** we look at which properties they find necessary at all. [BeamNG](https://documentation.beamng.com/modding/levels/level_formats/groundmodels/), for example, has an open description. We do not take their numbers.

Wet grass, roots, loose gravel and the clay film are not in these tables. For them we put an estimate and tune it at the wheel.

**8.19. The world answers the car. [The author's idea]** A stone, a stump or a log is not a wall. If the angles of the car and the bite of its tyres allow it, you can climb it. The rules:

- **What you see is what you touch.** There are no invisible walls: the car stops against the stone, not against the air beside it.
- **Light things fly, heavy ones shift, rooted ones stand.** A barrel or a bench flies off, a boulder stays where it is.
- **A dry, even stone holds.** The tyre bites its edge, and from there the height of the stone and the angles of the car decide.
- **A mossy stone never holds.** The wheel slips off it on any tyres. You can see the moss in advance, so it is a choice and not a trap.

## How hard

**8.10. How punishing? [Open]** Fully wet mud without speed was unplayable in an early test, even on mud tyres. Now momentum gets you across a short piece. Where the limit should be is a question for players.
