# Comb Drift

*An algorithmic philosophy for Beescipline*

## The movement

**Comb Drift** holds that discipline is not a force but a *lattice* — a geometry already present in the
material, which repetition merely reveals. A bee does not decide the angle of a cell. The angle is a
consequence of thousands of identical, unremarkable deposits, each one laid against the last, until a
structure appears that no single bee intended and none could have drawn. The movement takes this as its
computational premise: **emergent order is the residue of unglamorous repetition**, and the algorithm's
job is to make that residue visible without ever drawing the lattice itself.

Nothing in this system is a hexagon. There is no hexagon anywhere in the code. There is only a field —
a continuous function over the plane that, at every point, holds a preferred direction. That field is
built from a honeycomb tiling of the plane, each cell carrying one of three axial orientations chosen by
a seeded hash, and the direction at any point is the *blend* of the cells around it, interpolated as
doubled angles so that opposing axes reinforce instead of cancelling. Thousands of thin lines are then
released into this field and simply follow it. The comb is never rendered. It is only ever inferred, the
way a magnetic field is inferred from iron filings — and that inference is the entire work.

## The computation

The field is the product of painstaking calibration. Pure axial snapping produces a diagram: rigid,
mechanical, dead. Pure noise produces smoke: organic, formless, forgettable. **Comb Drift lives in the
narrow band between them**, where a slow multi-octave drift perturbs the lattice just enough that lines
wander for a while, find an axis, run true along it for a stretch, and then slip to the next — the
visual signature of a habit kept, lost for a day, and resumed. Every one of those transition
probabilities was tuned by hand across hundreds of seeds. The balance is not a default; it is a
decision, refined the way a master refines a glaze.

Line weight sits below one pixel and opacity below four percent, because the image must be built the
way comb is built: by accumulation, never by statement. A single stroke is invisible. Two thousand
strokes, each following the same field from a different origin, produce density — and density, not
line, is the medium. Where the field is coherent the strokes stack into bright precise filaments; where
it is contested they scatter and the ground shows through. **The algorithm never draws a shape. It
arranges a probability, and the shape is what remains.**

## The cursor, and what it is for

A pointer entering the field does not scatter it. It applies a smooth Gaussian deflection that rotates
each stroke toward the radial away from the cursor — lines *bend*, continuously and reversibly, the way
a current parts around a stone and closes behind it. The field is not destroyed; it is briefly
re-expressed. This is the one place the system admits an outside force, and it was deliberately built to
be the gentlest interaction in the piece: the viewer learns that the structure yields without breaking,
which is the only honest thing this particular artwork can say about discipline.

## The quiet reference

Woven invisibly through the field are four faint radial bands, at normalised radii drawn from 7, 30,
100 and 365 — the milestone days the product counts. They are not rings and nothing marks them. They
only raise the field's coherence very slightly where they fall, so that strokes crossing those radii run
a little straighter and the accumulation reads a little brighter. Nobody will see four circles. Someone
who has kept a streak for a year may feel, without being able to say why, that the image is organised
around something. That is the whole intent: **the reference is load-bearing and invisible**, and it is
the mark of a master-level implementation that it never announces itself.

## Reproducibility

Every run is deterministic. The seed drives a mulberry32 generator, which drives the value-noise
permutation, the per-cell axis hashes, every stroke origin and every colour assignment. The same seed
yields the same artwork on any machine, forever — the plate from which any number of prints may be
pulled, each seed a different facet of one meticulously constructed system.

**Palette**: deep honey amber `#bc8200` against warm off-black `#0f0d0a` on a cream `#f7f6f2` ground —
the bee's own two colours, and the paper they are laid on.
