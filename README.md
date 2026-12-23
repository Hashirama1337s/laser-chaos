# A chaotic invariant set in the loss-modulated class-B laser: a certified proof

**The standard equations of a laser whose losses are wobbled provably contain chaotic motions, yet in our long simulations at the same settings the laser settles into a rhythm that repeats every 16 wobbles (a numerical observation, not proved).**

![Chaos hidden in a laser: Chaos provably lives in this model, yet long simulations settle into a rhythm. Every 16 periods, the rhythm repeats (numerical, not proved).](brand/header.svg)

[![DOI 10.5281/zenodo.23422901](brand/doi.svg)](https://doi.org/10.5281/zenodo.23422901) ![Licence: text and data CC BY 4.0, code MIT](brand/licence.svg) [![Moki & Julio lab map](brand/lab.svg)](https://github.com/Hashirama1337s)

Moki & Julio · 2026 · version 1.0.1

**Read** [TECHNICAL.md](TECHNICAL.md) · **PDF** [paper.pdf](paper.pdf) · **Re-run** `bash reproduce.sh` · **Check** [proof/design_chain.txt](proof/design_chain.txt)

## In plain words

**The question.** In 1982 a group in Florence drove a laser into chaos by wobbling how much light leaks out of it. Two short equations describe such a laser. Do the equations themselves contain chaos?

**The analogy.** Picture a model railway with a short loop and a long loop that meet at one junction. Write down any endless timetable of "short" and "long", and some train runs exactly that. Our track is 24 tiny boxes of laser states, and each wobble moves the train on by one box.

**The surprise.** The chaos is real but hidden. All 25 starting points we tried in simulation settle into a calm rhythm that repeats every 16 wobbles. At this setting, none of our long simulations stays in the chaos that the proof guarantees.

**What nobody knew.** As far as our dated search found, nobody had proved chaos in these equations, at any setting.

**Where we are.** Proved at one published setting: infinitely many repeating motions exist. Two separately written programs check the chain, though they share one numerical library. The 16-wobble rhythm is only seen in simulation. Not yet reviewed by a human expert.

**Why it matters.** What a simulation shows and what a proof guarantees can be different things.

**Magic-trick line.** Laser equations that look perfectly calm in simulation still hide a motion for any timetable of short and long loops you write down.

**Ceiling line.** One setting only, and nothing is proved about what a typical run does.

<details>
<summary><b>The longer story: credits, exact numbers and every miss</b></summary>

**The question.** In 1982 a group in Florence drove a CO2 laser into chaos by wobbling, over and over, how much light
leaks out of it. Two equations describe such a laser: one for the light, one for the stock of excited molecules ready to
emit. A 2025 review by Oppo writes them as its Eq. (27) and studies them by simulation. Do the equations themselves
contain chaos?

**The analogy.** A model railway laid out as a figure-eight: a short loop and a long loop, joined at one junction. Write
down any endless timetable of "short" and "long", and some train runs exactly that. Here the track is 24 tiny boxes of
laser states, and each wobble moves a train on one box: 6 boxes make the short loop, and the long loop adds an
18-box detour. Each piece of track is a proved fact: one wobble stretches each box right across the next, overhanging
both ends. Where the picture breaks: nobody switches the track. Where a train starts fixes its whole timetable, and
the proof shows only that some starting state fits each timetable. And a train set down at any of the 25 places we
tried ends up, in simulation, circling a different track altogether.

**The surprise.** The chaos is real but hidden. All 25 starting points we tried settle into a calm rhythm that repeats
every 16 wobbles, and near it, states draw together instead of flying apart. That rhythm is a numerical result, not
part of the theorem. The box-chaining theorem is Zgliczyński and Gidea's (2004).

**What nobody knew.** As far as our search of 2026-10-16 found, including about 600 papers citing the key earlier
works, nobody had proved chaos in these equations, at any setting.

**Where we are.** At the review's own settings the equations provably contain a chaotic set: infinitely many repeating
motions, and route patterns that multiply by about 1.055 per wobble. Every calculation returns a range guaranteed to
contain the true value, rounding included; two separately written programs check the whole chain and reject
deliberately broken boxes. What it does not do: the two programs share one numerical library, so a bug inside it would
affect both; and one early coarse trial had already passed on this design before the pass rules were fixed in writing,
which is recorded. Nothing here is peer reviewed; full limits below.

**Why it matters.** What a simulation shows and what a proof guarantees can differ: here a proved chaotic set sits right
beside the calm rhythm the simulations find.

**Magic-trick line.** A laser that every simulation we ran shows ticking in a calm 16-wobble rhythm provably hides
motions that follow any timetable of short and long loops you care to write down.

**Ceiling line.** One setting of the equations only. The theorem says nothing about what a typical run does, or how
fast nearby states separate, and the 16-wobble rhythm is seen in simulation, not proved.

</details>

If you want to build on this:
from `design/`, `python period16.py` (numpy and scipy) prints a point of the 16-wobble rhythm and its two multipliers,
`[0.63977308 0.00101663]`. Both are below 1, so nearby states are pulled in; proving that is an open door below.

## At a glance

*The exact claims, for specialists. Terms are explained in "How it works" and "Words you will meet".*

- **Theorem.** There are 24 pairwise disjoint h-sets A0, …, A5, C18, …, C35 in the (y, W) plane (exact definitions in
  [`proof/design_chain.txt`](proof/design_chain.txt)) such that P satisfies the 25 covering relations
  A0 ⇒ A1 ⇒ … ⇒ A5 ⇒ A0 and A5 ⇒ C18 ⇒ … ⇒ C35 ⇒ A0 (Zgliczyński–Gidea).
- **Consequences.** Every S/L itinerary is realised; every periodic one by a periodic orbit (periods are multiples of
  6); P on the invariant set Λ is semi-conjugate onto the subshift of finite type of the graph, so
  h_top(P) ≥ ln r ≈ 0.0537 per period (h_top(P⁶|Λ) ≥ 0.322), and P²⁴ has a horseshoe on part of Λ.
- **Checkers.** Checker A (CAPD Lohner sets; adapted from our Ueda checker): 5,736 enclosures and 276 disjointness tests,
  23 s, VERIFIED, also at Taylor orders 10 and 14. Checker B (written from [`independent/SPEC.md`](independent/SPEC.md)
  only): 5,200 integrations, 36 s, VERIFIED.
- **Controls.** Checker A rejects six broken designs, checker B three; a blind seat sampled all 25 links on about
  2.3 million points (non-rigorous) and found no violation.
- **Not claimed.** Chaotic long-run behaviour at these parameters (numerically a period-16 cycle); hyperbolicity or
  non-attraction of Λ; Lyapunov exponents; the existence of the guiding saddle and homoclinic orbits; other parameters.

Full theorem, margins per link, the period-16 evidence, controls and prior work: [TECHNICAL.md](TECHNICAL.md).

![Strobe picture of the laser: 24 proof-box markers along an arc, the 16 green rings of the simulated rhythm (numerical, not proved) beside them, and a zoom showing two boxes at true size](figures/laser-proof-boxes-and-rhythm.svg)

*The laser seen once per wobble of its losses, at the review's setting m = 76/1250. Blue diamonds and orange squares mark where the 24 proof boxes sit (6 on the short loop A0-A5, 18 on the long detour C18-C35); they are far too small to see at this scale, so the right panel shows A0 and C18 at true size. Green rings: the 16 strobe points of the stable rhythm that long simulations settle into (numerical, not part of the theorem). The proof says the boxes carry chaotic motions; it does not say which motion a simulation will show.*

## What we do not claim

- That the long-run behaviour at these parameters is chaotic. Numerically it is a stable period-16 cycle. The caption
  of the review's Fig. 15(a) describes the motion there as asymptotically chaotic; we do not know how that figure was
  computed.
- That the chaotic set Λ is hyperbolic or non-attracting; anything about Lyapunov exponents or "almost every orbit".
- That the guiding saddle orbit and homoclinic orbit exist; the theorem only gives a periodic orbit inside the A-boxes.
- Anything at other parameter values. The rejected control at m = 0.0590 shows that *this design* fails there, nothing
  more.
- Both checkers use the CAPD library, so a bug inside CAPD would affect both; the controls guard against that only
  partly.
- One earlier coarse trial run (4 pieces instead of 64) had already passed on this design before the pass criteria
  were hashed; that is recorded.

## How it works

### The idea

Look at the laser once per wobble, like a strobe light that flashes once per modulation period. Each flash shows a
point in a plane: log-intensity across, inversion up. The rule that takes one flash to the next is the
**stroboscopic map** P.

The route map has a six-box loop A0 to A5, which sits on a numerically found six-period cycle, and an 18-box excursion
C18 to C35, which follows a numerically found orbit that leaves that cycle and comes back.

```mermaid
flowchart LR
  A0 --> A1 --> A2 --> A3 --> A4 --> A5
  A5 --> A0
  A5 --> C["C18 → C19 → ... → C35<br/>(18 boxes, one wobble each)"]
  C --> A0
```

Write any motion as a string of two blocks: **S**, six wobbles round the A-loop, and **L**, 24 wobbles (A0 to A5, then
the 19-wobble excursion back to A0). The theorem: for **every** endless string of S and L blocks, in any order, there
is an exact solution of the equations that follows it.

### A worked example

The equations, in log-intensity y = ln I and inversion W, are

```
dy/dτ = W + (m/ε) cos(ωτ)
dW/dτ = μ − (1 + εW)(1 + e^y)
```

with the review's values μ = 2 (the pump), ε = 0.04 (a small number set by how fast the inversion decays compared
with how fast light leaks out), ω = 1.1 (the wobble frequency) and m = 0.0608 (the wobble depth). The proof uses them
as the exact fractions 2, 1/25, 11/10 and 76/1250.

**Finding the boxes (not part of the proof).** Simulations show a six-period saddle orbit through (y, W) ≈ (−5.13286,
1.36542), where I ≈ 0.0059. Over six wobbles it stretches nearby states by about 9.072 in one direction and squeezes
them by about 0.00704 in the other. Shooting out along the stretching direction gives an orbit that makes one large
excursion over wobbles 24-31 and returns: a numerical homoclinic orbit. A0-A5 sit on the saddle orbit; C18-C35 sit on
that excursion.

**Each link is three checks.** For a link N ⇒ M, after one wobble: the left edge of N lands strictly beyond one side of
M, the right edge strictly beyond the other side, and the whole image of N stays strictly inside M's thickness. With
"the 24 boxes do not overlap", these are the conditions of a theorem by Zgliczyński and Gidea (2004).

**A worked example.** For the first link, A0 ⇒ A1, checker B proved spare margins of 1.33e-03 (left edge), 1.25e-03
(right edge) and 1.87e-03 (thickness), in the target box's own units. All 75 margins of the 25 links are positive; a
single zero or negative one would sink the proof.

**How fast the patterns multiply.** An S lasts 6 wobbles and an L lasts 24, so the number of allowed patterns grows by a
factor r ≈ 1.05518 per wobble, the largest root of x^24 = x^18 + 1. That gives the **topological entropy**: at least
ln r ≈ 0.0537 per modulation period.

![Number of closed box-routes against their length n, on a log scale, rising from 6 at n = 6 to 2,381,268 at n = 240](figures/laser-repeating-routes.svg)

*How many different box-routes close up after n wobbles, counted exactly from the proof's route map (log scale; routes exist only for multiples of 6). Each route is followed by an exact solution that repeats after n wobbles, and different routes give different starting states: 6 for n = 6, 30 for n = 24, 3,780 for n = 120, 2,381,268 for n = 240. The count grows by about 1.05518 per wobble, the largest root of x^24 = x^18 + 1.*

**The hidden rhythm (numerical).** Newton's method on 16 wobbles converges to the cycle. Its two multipliers (how much a
small offset grows or shrinks per trip round the cycle) are 0.63977 and 0.00102, both below 1, so numerically it is
stable. A sweep of the wobble depth m found the largest Lyapunov exponent (the average rate at which nearby motions
separate) negative up to m = 0.0606 and positive from m = 0.0610, apart from one window at 0.0638. Attracting chaos
therefore seems to start just above the review's value.

![Dot chart of the Lyapunov exponent at 18 wobble depths: negative up to 0.0606, positive from 0.0610 apart from one dip at 0.0638; the proof's setting 0.0608 is marked](figures/laser-lyapunov-sweep.svg)

*Largest Lyapunov exponent from long simulations against the wobble depth m (numerical, not proved). Below zero, nearby motions draw together; above zero, they fly apart. At the proof's setting m = 0.0608 simulations settle into a stable 16-wobble rhythm (multipliers 0.640 and 0.00102). The exponent is negative up to m = 0.0606 and positive from m = 0.0610, apart from one window at 0.0638. Dots: the 18 sampled depths; nothing is drawn between them.*

## Reproduce and reuse

Questions this lets you answer:

- Does the proof check out on my machine, from the published files alone?
- Does the checker reject boxes that are wrong?
- What does the laser actually do in the long run at these settings, and where does attracting chaos begin?

**Re-run everything** (Linux or WSL, g++ ≥ 11, CMake, git). The script downloads and builds the CAPD library at a
pinned commit, then runs both checkers and every control. On Windows, clone with `-c core.autocrlf=false` so the shell
script keeps its Unix line endings.

```
git clone -c core.autocrlf=false https://github.com/Hashirama1337s/laser-chaos
cd laser-chaos
bash reproduce.sh
```

It exits with status 0, printing `REPRODUCE: ALL RESULTS AND CONTROLS AS STATED`, only if every proof verifies and every
negative control is rejected. If you already have CAPD built at commit `03dc5628203334b214bb7d9fd63788a175521005`,
`CAPD_DIR=/path/to/capd bash reproduce.sh` skips the build.

**See the hidden rhythm** (non-rigorous; Python with numpy and scipy, from inside `design/`):

```
cd design
python period16.py
```

prints a point of the period-16 cycle and the multipliers `[0.63977308 0.00101663]`. `sweep.py` runs the Lyapunov
sweep in m, and `scan.py` tries 25 starting points.

**Rebuild the boxes from scratch** (non-rigorous design step, numpy and scipy):

```
cd design
python design.py out.txt 1.4 2.0 0.008 1.15 2.0
cmp out.txt ../proof/design_chain.txt     # no output: byte for byte the design that was proved
```

Change the numbers to try other box sizes, then run the checkers on your file. The choice of charts, box sizes and
splitting can only make a check fail, never pass falsely. The five broken designs in `proof/controls/` (a flipped link,
a too-thin A0, a too-wide C27, a shifted C25, C18 on top of A0), plus a run at m = 0.0590, show what a rejection looks
like.

## Words you will meet

- **Class-B laser** - a laser described by two rate equations, one for the light intensity and one for the population
  inversion.
- **Population inversion** - the stock of excited molecules ready to emit light.
- **Stroboscopic map** - the state sampled once per modulation period, as under a strobe light.
- **Chaos (as proved here)** - a set of motions that can follow any pattern from a list of allowed patterns, with
  positive topological entropy.
- **Topological entropy** - how fast the number of distinguishable patterns grows per period, on a log scale.
- **h-set** - a thin box in the state plane with a "stretch" direction and a "squeeze" direction.
- **Covering relation (N ⇒ M)** - one period stretches box N right across box M, past both ends, while staying inside
  M's thickness.
- **Interval arithmetic** - computing with ranges that are guaranteed to contain the true value, rounding included.
- **Lyapunov exponent** - the average rate at which nearby motions separate; negative means they converge.
- **Negative control** - a deliberately broken input that the checker must reject.

## Open doors

What this work leaves open, and what we noticed along the way but did not follow up, for anyone who wants to take the next step.

- **Prove the 16-wobble rhythm.** Every long simulation we ran at the review's settings settles onto a cycle that
  repeats every 16 wobbles, while the review's figure caption describes the motion there as chaotic. A rigorous proof
  that this cycle exists and pulls nearby states in would settle what the laser does in the long run at that point.
  *Status:* UNTESTED observation from this work (seen in simulations, not proved). *Start here:* `design/period16.py`
  (a point of the cycle and its multipliers 0.63977 and 0.00102), `checks/blind_seat/longrun.txt` and
  `checks/blind_seat/floquet.txt`, and the interval checker in `proof/` as a model for validated integration.
  *Ceiling:* a proved statement of the long-run behaviour at the review's own parameter point, next to the proved
  chaotic set.
- **Find where lasting chaos begins.** Our sweep of the wobble depth m found the largest Lyapunov exponent (the average
  rate at which nearby motions separate) negative up to m = 0.0606 and positive from m = 0.0610, apart from a regular
  window at m = 0.0638. Re-running the long-run check with m = 0.0607, 0.0608 and 0.0609 gives cycles of period 8, 16
  and 32. Where exactly this period-doubling cascade ends was not pinned down. *Status:* UNTESTED observation from this
  work (numerical sweep only). *Start here:* `design/sweep.py` and `design/sweep.txt`, and
  `checks/blind_seat/longrun.py` with its parameter `M` changed. *Ceiling:* a sharp, checked map of the last steps of the
  period-doubling cascade in a standard laser model.
- **Look again at the review's other settings.** At the review's second chaotic example (ω = 0.47, m = 0.080, its
  Fig. 15(b)) our short Lyapunov estimate is clearly negative, about −0.54 per period, which points to regular motion
  there too. At the settings of its Fig. 14(a) and (b), our default starting point lands on a larger period-3 orbit
  that coexists with the orbits the review shows. Neither was followed up. *Status:* UNTESTED observation from this
  work. *Start here:* the last three lines of `design/sweep.txt`, `design/figs.py` and `design/figs.txt`, and the "Model
  check" paragraph of [TECHNICAL.md](TECHNICAL.md). *Ceiling:* a clear picture of which long-run motions coexist at the
  review's example settings, with the chaotic ones separated from the regular ones.
- **Prove the guiding cycle and its loop exist.** The 24 boxes were laid along a six-wobble saddle cycle and an orbit
  that leaves it and comes back, both found by simulation. The theorem does not claim either one exists; it only gives
  some periodic orbit inside the six A-boxes. *Status:* UNTESTED observation from this work (found numerically, not
  proved). *Start here:* `design/orb6.py` (the cycle, stretching about 9.072 and squeezing about 0.00704 over six
  wobbles), `design/homo.py` and `design/homo.txt` (the loop). *Ceiling:* a proof that the chaotic set is organised by
  one saddle cycle and its returning loop, as the design assumed.

## How to cite

```
Moki & Julio (2026). A chaotic invariant set in the loss-modulated class-B laser - a certified proof. Version 1.0.1. Zenodo. https://doi.org/10.5281/zenodo.23422901
```

The DOI always resolves to the newest archived version. Version 1.0 is 10.5281/zenodo.23422903. Machine-readable: [CITATION.cff](CITATION.cff).
Licences: text, figures and data are CC BY 4.0 (`LICENSE`); code is MIT (`LICENSE-CODE`). CAPD is used under its own licence and is not redistributed.

Release note - v1.0.1: adds Open doors and figures; no change to the certified results.

## Related projects

- [ueda-chaos](https://github.com/Hashirama1337s/ueda-chaos): a proof of chaotic motions in Ueda's forced oscillator
- [rikitake-chaos](https://github.com/Hashirama1337s/rikitake-chaos): a proof of chaotic motions in Rikitake's two-disc dynamo
- All projects: [the Moki & Julio lab map](https://github.com/Hashirama1337s)

---

*Prepared with AI assistance; what was checked, and by what, is stated above.*
