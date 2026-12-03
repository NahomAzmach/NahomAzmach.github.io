After my [last post](#note-la-aftershocks) about the LA quake, two more big ones hit in the next two days. Something about them bugged me, so I went back to the data.

Here's the setup:

- **Saturday, Los Angeles:** [M5.0](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136), about 13 km (8 miles) underground. Lots of aftershocks.
- **Sunday, Alaska:** [M7.4](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uee5) out in the Aleutian Islands, about 10 km down. Aftershocks, as expected.
- **Monday, southern Mexico:** [M6.8](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uei4) in Chiapas, the second strongest of the three. And then... basically nothing. Zero big aftershocks in the first three days.

Same planet, same weekend, totally different behavior. The difference? Mexico's quake started **139 km (86 miles) down**. The other two started near the surface.

## So I checked whether that's a pattern

I pulled every earthquake of magnitude 6.5 or bigger since 1990 from the [USGS earthquake catalog](https://earthquake.usgs.gov/earthquakes/search/): 1,468 of them once I took out quakes that were really just part of a bigger one's sequence. Then for each one, I counted the "big" aftershocks in the first three days.

Quick note on "big," since it's the only rule you need: to compare a small quake fairly with a huge one, I only counted aftershocks that were at most 2 steps smaller on the magnitude scale. So for Mexico's M6.8, anything M4.8 or bigger.

Here's how often big quakes had **no** big aftershocks at all, by how deep they started:

<div class="depthbars">
<div><span>0 to 20 km</span><i style="--w:26%"></i><b>26%</b></div>
<div><span>20 to 40 km</span><i style="--w:25%"></i><b>25%</b></div>
<div class="wa"><span>40 to 70 km</span><i style="--w:58%"></i><b>58%</b></div>
<div><span>70 to 150 km</span><i style="--w:78%"></i><b>78%</b></div>
<div><span>150 to 300 km</span><i style="--w:89%"></i><b>89%</b></div>
<div><span>300 to 700 km</span><i style="--w:67%"></i><b>67%</b></div>
</div>

Near the surface, only about 1 in 4 big quakes went quiet. Once you get to 70 to 300 km down, where Mexico's quake was, it's around 8 in 10. On average, a quake in the top 70 km produced about 14 times as many big aftershocks as one between 70 and 300 km.

So Mexico wasn't weird. It was normal for a deep quake. And this isn't me discovering something new: seismologists have been documenting it for decades, from [Frohlich in 1987](https://earthref.org/ERR/37015) to [Persh and Houston in 2004](https://www.seismosoc.org/Publications/BSSA_html/bssa_94-5/03191.html), who found aftershock production between 100 and about 300 km is more than ten times lower than for shallow quakes. It was still really cool to watch the pattern fall out of the raw data myself.

## Why would depth matter?

Near the surface, rock is cold, brittle and already full of cracks. When one fault breaks, it's like a crack spreading across a windshield: it sets off a bunch of smaller breaks around it. Those are aftershocks.

Deep down, the rock is hot and under enormous pressure. A break there doesn't leave that same web of fresh cracks, so there's less to set off afterwards. Exactly *how* rock breaks at those depths is [still an open question](https://www.seismosoc.org/Publications/BSSA_html/bssa_94-5/03191.html), which honestly makes it more interesting.

## Okay, what does this mean for us in Washington?

This is the part that actually matters up here.

**Our most likely damaging earthquake is a deep one.** Most of the damaging quakes in Washington's history, [Nisqually in 2001, Puget Sound in 1965 and Olympia in 1949](https://www.pnsn.org/outreach/earthquakesources), came from faults inside the ocean plate sinking under us, [typically 30 to 70 km down](https://pnsn.org/education/pnw-earthquakes/sources/deep). PNSN puts the odds of another one of M6.5 or bigger at [85% in the next 50 years](https://pnsn.org/education/pnw-earthquakes/sources/deep).

**Those deep quakes tend to go quiet afterwards.** Nisqually was an M6.8, [52 km down](https://pnsn.org/education/pnw-earthquakes/notable/nisqually), and in my data it had zero big aftershocks. Back then, [no aftershocks were recorded at all in the first 6 hours](https://webarchive.library.unt.edu/web/20090506174820/http://neic.usgs.gov/neis/eq_depot/2001/eq_010228), which is normally the busiest stretch. A 2021 UW and USGS study found Cascadia's deep quakes produce [less than half the aftershocks of the global average](https://washington.edu/news/2021/04/13/deep-earthquakes-within-the-juan-de-fuca-plate-produce-few-aftershocks) for their type.

**But not every Washington quake is deep.** We also have shallow faults, like the ones under Seattle, and the big Cascadia subduction zone offshore. Those start near the surface, which puts them in the busy top rows of that chart. After one of those, expect the ground to keep going for days.

So the practical version:

- After a **deep** quake (the Nisqually kind), the shaking is spread over a wide area, but repeat shocks are less likely.
- After a **shallow** one, assume more shaking is coming, and some of it can be strong.
- Either way, the first move is the same: drop, cover, hold on. And make sure emergency alerts are on for [ShakeAlert](https://www.shakealert.org/).

## What I took away

Last time, the lesson was that aftershocks follow a predictable fade. This time it's that *whether* they show up at all depends a lot on something you can't see from the surface. Three quakes, one weekend, and the most important number for each of them was how deep it started.

**How I did it:** USGS catalog, every M6.5+ worldwide from 1990 to Dec 3, 2026. I counted M4.5+ aftershocks within a distance scaled to each quake's size, in the first 3 days. The worldwide catalog misses some small aftershocks, especially right after a big quake, so these counts are minimums. The pattern held when I halved the distance, stretched the window to 10 days, or used only quakes since 2000.

**Sources:** [USGS: M5.0 Manhattan Beach](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136) · [USGS: M7.4 Aleutian Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uee5) · [USGS: M6.8 Chiapas](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uei4) · [Persh and Houston (2004)](https://www.seismosoc.org/Publications/BSSA_html/bssa_94-5/03191.html) · [PNSN: Deep earthquakes](https://pnsn.org/education/pnw-earthquakes/sources/deep) · [UW News: Cascadia's deep quakes and aftershocks](https://washington.edu/news/2021/04/13/deep-earthquakes-within-the-juan-de-fuca-plate-produce-few-aftershocks)
