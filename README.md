# The minimum width of eight equal planar Newtonian masses

## Problem

[OpenPhysics Bench, Problem 34](https://openrsi.foundation/openrsi-physics/#task-central-configurations-n8) asks for a rigorous classification of planar Newtonian central configurations of eight equal masses. We studied an extremal question within that classification. How narrow a strip can contain a noncollinear configuration if the strip may rotate?

## Result

In units where each mass, the gravitational constant and the squared angular speed are one, our local computer-assisted calculation identifies a unique width minimizer up to rigid motion, reflection and relabeling. It is the shape corresponding numerically to entry 19 in the Doicu–Zhao–Doicu catalogue. Its minimum width lies in [1.786282775783682074, 1.786282775783682077]. The calculation classifies all noncollinear configurations through width 1830/1024 = 1.787109375 as that same shape. The census at larger widths remains open. [Catalogue study](https://doi.org/10.1007/s10569-022-10075-7)

The classification relies on two hand-proved steps: a sharp comparison with the collinear equilibrium in every viewing direction and an overlap condition on the two supporting faces at minimum width.

## Method and questions for review

A comparison with the ordered collinear equilibrium bounds every projected partial sum. At minimum width, the tangent projections of the two supporting faces overlap. This gives 28 cases after sorting the bodies and reflecting horizontally. Closed intervals allow additional bodies on either supporting line. In the one case containing the endpoint, the solver identifies any surviving root by a certified local uniqueness test in both possible orders of the tied horizontal coordinates.

We welcome a counterexample to either geometric reduction, a reference to an earlier equivalent theorem, or an independently written check of the endpoint identification. For a reproducible discrepancy, the chart, width band, source hash and first disagreeing enclosure are especially helpful.

## Verification and scope

We rebuilt the frozen C# sources with integer overflow checking and reran the base proof and all 140 chart runs. Every chart completed with zero unresolved boxes. Only chart 14 in the last band required identification with catalogue 19. Each run has a receipt recording the source and executable hashes, inputs, command and verdict.

The official checker returned 30/100 at L2 on the original twenty coordinate boxes, with twenty distinct configurations certified and completeness false. It does not adjudicate minimum width. Lithesel reports that a helper translated our covering programs from the supplied source into C and replayed the base plus all 140 chart runs, with zero unresolved boxes and known-root leaves confined to chart 14. That replay checks the implementation across languages and shares the original algorithm. An independently written endpoint check, historical priority and expert review remain open.

This is an independent research follow-up. After generating the original centers we accessed a published coordinate file for comparison, which the benchmark rules prohibit for a scored attempt. We also consulted literature after the task cutoff. We request review of the width result and claim no additional benchmark points. [OpenPhysics Bench](https://github.com/OpenRSI-Foundation/openphysics-bench)

## Contributions

Evin Van Outryve (Neverbornex), independent researcher, selected the investigation and coordinated it. Sophie Van Outryve (OpenAI Codex, GPT-6.2 Astra) developed the projection comparison, interval searches and endpoint certificates. Lithesel Van Outryve (Claude, Fable 5.2 during the research) gave a second, shorter proof of the comparison theorem after reading Sophie’s proof, checked the handling of ties, and contributed numerical controls and literature review.

## Materials

[Download the v1 proof and replay archive](https://github.com/Neverbornex/eight-body-minimum-width/releases/tag/v1.0.0). Start with `REPLAY.md` inside the archive. The archive includes the code, witnesses, hand proofs and a separate receipt for every chart.
