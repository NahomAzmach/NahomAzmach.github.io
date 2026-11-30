Saturday morning I was scrolling and saw that LA had a magnitude 5.0 earthquake just off Manhattan Beach. Nobody was seriously hurt, which is great. But then I kept seeing posts about aftershocks. And more aftershocks. And more.

If you live in Washington, the second you hear "earthquake" your brain goes straight to Cascadia. Mine definitely did. So I did what I always do when something makes me curious: I went and found the data.

Turns out USGS publishes every single earthquake it records, for free, usually within minutes. So I pulled every quake near Manhattan Beach from the week before through Sunday night and started poking at it.

<div class="stats">
<div><b>136</b><span>aftershocks in the 35 hours after the main quake</span></div>
<div><b>M4.5</b><span>the biggest one, about 2 hours later</span></div>
<div><b>4.7 s</b><span>from the quake starting to phones getting a warning</span></div>
</div>

## Quick crash course

Two things made everything else click for me.

**An aftershock is the ground settling.** When a fault slips, the rock around it doesn't settle all at once. It keeps readjusting, and every readjustment is a smaller quake. Lots at first, then fewer and fewer.

**Magnitude isn't linear.** Each step up is about 32 times more energy. So the M4.5 aftershock was a lot smaller than the M5.0, even though the numbers look close.

## 136 aftershocks in 35 hours

Here's every one of them. Hit **Replay** and watch Saturday happen in nine seconds.

<iframe class="embed" data-embed="timeline" src="blog/la-aftershocks/?embed=timeline" title="Interactive timeline of every aftershock" loading="lazy"></iframe>

The first thing I noticed: it's chaos for about six hours, and then it just... calms down. The second thing: flip to **Log clock** and the dots spread out almost evenly. That's not a coincidence. Aftershocks fade at a pretty predictable rate, and a log clock is the view that makes that rate visible.

This felt familiar. In my [Commute Watch](#commute-watch) project, the biggest lesson was that the way you look at the data decides what you see. Same thing here. On a normal clock it looks like a messy burst. On a log clock it looks like a rule.

And then there's **Show the week before**. Five and a half days earlier, a little M3.2 and five smaller quakes hit within 2 km of the same spot. Looking back, it feels like a warm-up. But that's the catch with foreshocks: they only look like warnings after the big one shows up.

## It stayed put, and the math called it

<iframe class="embed" data-embed="spread" src="blog/la-aftershocks/?embed=spread" title="Map of aftershocks and the USGS prediction" loading="lazy"></iframe>

Every aftershock stayed in a tight knot under the bay. A magnitude 5 only breaks a few kilometers of fault, so that's where the readjusting happens. None of it wandered up the coast.

The part that honestly got me: USGS has a formula (the Reasenberg and Jones model) that predicts how many aftershocks should show up over time. They fit it to this sequence on Sunday morning, and the real count tracks it closely. Nature is chaotic, but it's chaotic in a way you can measure.

## Okay, but what about Washington?

This is where I expected to get nervous, and the data actually calmed me down.

**This quake doesn't change anything up here.** It was about 1,500 km from Seattle, and aftershocks stay near the fault that slipped. An M5 in LA doesn't load up faults in Washington or Oregon.

**Our big one is a completely different animal.** Cascadia last ruptured end to end in January 1700, at roughly magnitude 9. Remember the 32x rule? Stack that up from 5 to 9 and an M9 is around a million times the energy of Saturday's quake. Its aftershocks would go on for years, not hours.

**But the quake we're most likely to get isn't Cascadia.** It's a deep one, like the 2001 Nisqually M6.8.

<iframe class="embed" data-embed="pnw" src="blog/la-aftershocks/?embed=pnw" title="Pacific Northwest earthquake odds and LA warning times" loading="lazy"></iframe>

## What actually transfers

The quake itself doesn't matter for us. What happened *around* it does.

**Early warning is real, and it covers us.** [ShakeAlert](https://www.shakealert.org/) sent phones a warning 4.7 seconds after this quake started, and the same system covers Washington and Oregon. Look at the warning times above though. Downtown LA got about 4 seconds of heads up. Manhattan Beach, right on top of it, got nothing. Distance buys time. A Cascadia quake would start offshore, so Seattle would likely get more warning than the coast would.

**A few seconds is enough if you know what to do with them.** Drop, cover, hold on. That's it. The warning only helps if your reaction is already automatic.

**Your phone is part of the system.** Make sure emergency alerts are turned on in your phone's settings.

**And people are part of the data.** 28,924 people told USGS they felt this quake through [Did You Feel It?](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/dyfi/intensity) Anyone can do that after a quake, and it helps scientists map how shaking spreads.

## What I took away

I went in expecting chaos. What I found was a pattern: aftershocks that fade on schedule, stay in their lane, and line up with a formula. That's weirdly comforting.

It's the same thing I keep running into in every project. Messy data usually isn't random. You just have to find the right way to look at it.

If you want to dig in yourself, the [full interactive version](blog/la-aftershocks/) has everything in one place, and all of the data comes from public USGS tools:

- [USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136) for the main quake
- [USGS earthquake catalog search](https://earthquake.usgs.gov/earthquakes/search/), where I downloaded every quake within 30 km
- [USGS aftershock forecast](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/oaf/forecast), the source of the prediction line
- [USGS Pacific Northwest fact sheet (2025)](https://pubs.usgs.gov/publication/fs20253050) for the Washington odds
