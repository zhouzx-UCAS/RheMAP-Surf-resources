# RheMAP-Surf resources

This repository is a companion extension to
[RheMAP-Surf](https://github.com/HumanBrainED/RheMAP-Surf). It provides macaque
template surfaces, cortical maps, and spherical registrations for use in
[neuromaps-PRIME](https://github.com/childmindresearch/neuromaps-prime) and
for standalone surface resampling with Connectome Workbench.

## Contents

| Location | Contents |
| --- | --- |
| `surfaces/<space>/` | 50 template surface files and 48 curvature/thickness/sulc/cortexmask maps |
| `alignments/` | 60 registration spheres: 30 directed routes among the six main templates, for both hemispheres |
| `evaluation/` | [Evaluation notebook](evaluation/evaluation.ipynb), results, and 120 white matter reference surfaces |

There are 158 GIFTI resources across `surfaces/` and `alignments/`, plus 120 GIFTI reference
surfaces in `evaluation/`.

| Template | Mesh density |
| --- | --- |
| CIVETNMT | 41k |
| D99 | 41k |
| MEBRAINS | 101k |
| NMT2Sym | 41k |
| NMT2Asym | 41k |
| Yerkes19 | 32k |
| F99 | 74k |

The 41k CIVETNMT and D99 meshes were prepared with CIVET-Macaque
([Lepage et al., 2021](https://doi.org/10.1016/j.neuroimage.2020.117622)).
CIVETNMT is the population-average NMT surface. The mid-cortical surface of the
D99 subject ([Reveley et al., 2017](https://doi.org/10.1093/cercor/bhw248)) was
registered to that average mesh.
The MEBRAINS sphere comes from the official
[MEBRAINS v3.0 release](https://doi.org/10.25493/P7JR-DRG), and the NMT2Sym sphere
comes from [neuromaps-PRIME](https://github.com/childmindresearch/neuromaps-prime/blob/c14b65c547a40735f5a9df993d6efe97243ded6f/src/neuromaps_prime/resources/nodes/macaque/NMT2Sym.yaml).
Both supersede the corresponding spheres used in the original [RheMAP-Surf release](https://github.com/HumanBrainED/RheMAP-Surf).

CIVETNMT has no supplied pial surface. F99 includes only sphere and midthickness
surfaces. The `sulc` maps contain depth potential function (DPF) fields
(brain-slam 0.1.2, alpha=0.03). Thickness maps use FreeSurfer with neighborhood
size 20. For CIVETNMT, the midthickness surface was supplied in place of the
pial surface to FreeSurfer, and the resulting thickness estimates were doubled.

The `cortexmask` maps are consensus masks with `1=cortex` and `0=medial wall`.
The CIVETNMT and 41k D99 masks were reconstructed using an adaptation of the
[original RheMAP-Surf harmonization workflow](https://github.com/HumanBrainED/RheMAP-Surf/blob/main/preprocessing.md#step-4-harmonized-medial-wall-mask-extraction),
with the original D99 and Yerkes19 masks as references. The MEBRAINS, NMT2Sym, NMT2Asym, and Yerkes19 masks
were copied from [RheMAP-Surf](https://github.com/HumanBrainED/RheMAP-Surf/tree/main/surfaces/medialWallConsensus).

## Registration and resampling

Registration spheres are named
`src-<source>_to-<target>_den-<source-density>_hemi-<L|R>_sphere.surf.gii`.
For example, `src-D99_to-MEBRAINS_den-41k_hemi-L_sphere.surf.gii` maps the left
hemisphere from D99 41k to MEBRAINS 101k.

Each retains the source mesh and represents its correspondence in the target
spherical parameterization. For source-to-target resampling, use the registration
sphere as the current sphere and the supplied target sphere as the new sphere.
**Use the registration spheres with the matching template spheres supplied in
this repository.**
Use the source and target midthickness surfaces for area-corrected metric
resampling.

### Registration selection

We tested Multimodal Surface Matching (MSM) across all 60 hemisphere-specific
directions using individual cortical features and combinations of curvature,
thickness, and DPF. For the 24 directions among MEBRAINS, NMT2Sym, NMT2Asym, and
Yerkes19, the comparison included the original RheMAP-Surf
[MSM-curv](https://github.com/HumanBrainED/RheMAP-Surf/blob/main/msm_alignment_with_mean_curvature.md)
and [MSM-aprx](https://github.com/HumanBrainED/RheMAP-Surf/blob/main/msm_alignment_with_projected_features.md)
registrations. MSM-aprx aligns features sampled from volumetric patterns on
native and RheMAP-warped surfaces. Where the spherical parameterization had
changed, we transferred the original deformation spheres with Workbench's
[`-surface-sphere-project-unproject`](https://www.humanconnectome.org/software/workbench-command/-surface-sphere-project-unproject).
We also used this operation to derive an A-to-B candidate from a B-to-A registration by
projecting the native A sphere onto the registered B-to-A sphere and unprojecting
it onto the native B sphere.

Candidates were scored on the target cortex covered by the candidates being
compared. The composite score rewards agreement in the three cortical features
and penalizes point-to-point distances to both geometric references (see the [evaluation notebook](evaluation/evaluation.ipynb)). All 24
selected spheres among the four templates above derive from MSM-aprx. Of these,
11 are based on the original same-direction registrations, and 13 were derived
from the original opposite-direction registrations. The other 36
directions involve CIVETNMT or 41k D99. They use newly estimated surface
registrations because those meshes differ geometrically from their corresponding
volume templates. Selection was done separately for each direction and
hemisphere, so the two directions may be based on separately estimated registrations.

## F99–Yerkes19 legacy registration

The F99 74k spheres retain F99 vertex indexing and encode the published
F99-to-Yerkes19 registration from
[BALSA](https://balsa.wustl.edu/reference/show/976nz).

For F99-to-Yerkes19 resampling, use the F99 sphere as the current sphere and the
supplied Yerkes19 32k sphere as the new sphere. Exchange these roles for the reverse
direction. Both directions reuse these existing sphere files. See
[surfaces/F99/README.md](surfaces/F99/README.md) for provenance and references.

## Evaluation

The [evaluation notebook](evaluation/evaluation.ipynb) reports cortical feature
agreement, correspondence distances, spherical folds, and the composite score
for the 60 registrations in `alignments/`. It uses the supplied target cortex
mask for feature and distance summaries. Distances quantify agreement with two
white matter references, one warped with RheMAP and one further refined using
surface geometry. Validation against independent anatomical landmarks would
require separate data. See the notebook for metric definitions, figures, and
the score formula.

## Sources

[RheMAP-Surf](https://github.com/HumanBrainED/RheMAP-Surf) ·
[RheMAP-Surf dataset](https://doi.org/10.5281/zenodo.15642801) ·
[BALSA F99–Yerkes19 resources](https://balsa.wustl.edu/reference/show/976nz)
