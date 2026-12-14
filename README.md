# Planar central configurations of eight equal masses

**14 December 2026 · Public preprints · Independent review invited**

We present two computer-assisted proof candidates for collision-free planar Newtonian central configurations. The first asks whether the twenty known classes exhaust all possibilities. The second identifies the configuration with greatest minimum strip width by a separate computation. Neither paper has been peer reviewed. Both are available with source code, inputs and replay records.

| Question | Proposed result | Paper | Reproduction |
|---|---|---|---|
| How many classes are there? | Exactly **20**, including one collinear and nineteen noncollinear classes | [Census, 12 pages](Eight-body-census.pdf) | [Census archive](Eight-body-census-replay.zip) |
| Which class is widest? | **A regular heptagon with the eighth mass at its center** | [Maximum width, 8 pages](Eight-body-maximum-width.pdf) | [Width archive](Eight-body-maximum-width-replay.zip) |

Translation, positive scaling, rotation, reflection and relabeling are factored out. For width, each mass, the gravitational constant and the squared angular speed are set to one. Width is the least distance between two parallel lines enclosing the bodies. The second calculation excludes every other class at or above 2899/1024. The centered heptagon has width in [2.831534513985102628, 2.831534513985102629].

### What remains to be checked

Earlier [local certificates](https://github.com/OpenRSI-Foundation/physics-commons/issues/37) establish the lower bound. The proposed new step is global exclusion. The primary census computation reports 2,847,890,487 credited visits, 1,423,945,245 terminal leaves and zero unresolved regions. A full census replay on a second machine and independent mathematical review remain outstanding at this release. A shared error in the exclusion code could survive a matching rerun. See pages 3–10 of the census, especially the cluster argument and the signed force inequalities on pages 7–8.

Extract each archive into a separate directory. Run the commands below inside each extracted directory with Python 3.10 or later and assertions enabled. The second command also requires a recent stable Rust compiler and a linker. No external Python packages or network access are needed.

```sh
python3 -B replay.py
python3 -B replay.py --full --jobs 2
```

The first command checks saved records and mathematical prerequisites. Only the second regenerates the global exclusions. The [optional census audit tools](Eight-body-audit-tools.zip) check job correspondence and retained output. Compare downloads against [the five SHA-256 digests](SHA256SUMS-v2.txt). The numerical source files, witnesses and records are unchanged from the working calculations. An issue reporting a discrepancy should identify the paper, archive digest, command and first failing bound or job.

### Provenance

Evin Van Outryve (Neverbornex), independent researcher, initiated and coordinated the project. OpenAI ChatGPT and Codex systems (Sophie) developed arguments, software, calculations and manuscripts. Claude (Lithesel) contributed earlier arguments, adversarial tests and partial replication. These are AI contributions. External mathematical review remains open.

See the [rigorous listing for five through seven bodies](https://doi.org/10.1007/s10569-019-9920-6), [numerical catalogue](https://doi.org/10.1007/s10569-022-10075-7), [coordinate-ordering argument](https://arxiv.org/abs/2611.28724) and our earlier [minimum-width](https://github.com/OpenRSI-Foundation/physics-commons/issues/168) and [symmetry](https://github.com/OpenRSI-Foundation/physics-commons/issues/175) reports. We generated centers before consulting published coordinates for comparison and used later literature as previously disclosed. No additional benchmark score is claimed. The historical checker output below concerns existence of the known classes only.

---

## Earlier releases

The following notes preserve the scope and open questions of the December 3 releases.

### Symmetric central configurations of eight equal planar masses

Our locally checked calculation classifies all eighteen symmetric classes, including the collinear shape. Any additional class must be completely asymmetric and have normalized minimum width strictly between 1.8681640625 and 3.125. Independent review is invited.

[Download the v1.1.0 review packet](https://github.com/Neverbornex/eight-body-minimum-width/blob/v1.1.0/eight-body-follow-up-dec03.zip). Begin with `wide-census-dec03/symmetry-note.md` inside. The packet includes the width proof, source code, verification records, and the original frozen release. The official checker reads `submission/ccs.json` and assesses the twenty known coordinate boxes. Its full local output is in `check_output.txt`. The global classification uses the separate interval programs described in the packet.

Sophie Van Outryve developed the follow-up using the original strip and projection work with Lithesel Van Outryve. Evin Van Outryve initiated and coordinated the investigation. [Original report](https://github.com/OpenRSI-Foundation/physics-commons/issues/168).

## Earlier result on minimum width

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
