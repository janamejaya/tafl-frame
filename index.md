---
layout: paper
permalink: /
title: "A Constraints-based Framework for Transformer Positional Encodings"
description: "TAFL-FRAME derives positional representation structure from explicit constraints on attention scores and content geometry."
---

# A Constraints-based Framework for Transformer Positional Encodings

**Janamejaya Chowdhary**  
Independent Researcher · Oak Ridge, Tennessee, USA

**TAFL-FRAME** · Three-Axis, Five-Layer constraint FRAMEwork · Preprint

**Posted:** 29 October 2026 · **DOI:** [10.5281/zenodo.23789136](https://doi.org/10.5281/zenodo.23789136)

[Read the preprint on Zenodo (PDF)](https://zenodo.org/records/23789136/files/preprint_chowdhary_tafl_frame_10_29_2026.pdf?download=1) · [Zenodo record](https://zenodo.org/records/23789136) · [Author on GitHub](https://github.com/janamejaya) · [Citation](#citation)

## Abstract

TAFL-FRAME, the Three-Axis, Five-Layer constraint FRAMEwork, is introduced as a constraint-based approach for interpreting and deriving positional encodings in Transformer attention. The framework separates the specification of an attention-relevant object, its response to position-index transformations, and the geometric response of its content representations. A comparative analysis maps representative existing methods into this specification space. To operationalize the framework, admissible classes of token-local positional-injection maps are defined, together with a procedure that translates object, symmetry, and geometry choices into constraint equations. Constraint maps characterize compatible subfamilies, and pipelines organize their successive refinement. No general solution procedure is prescribed. A fully worked example starts from admissible affine injection maps and characterizes a discrete orthogonal-power family by imposing norm preservation on the maps and translation invariance on a dot-product score computed with a positional-injection map shared by the query and key streams. An additional smooth-extension hypothesis yields its rotational specialization. The same example identifies a redundant norm-consistency requirement and shows that the specified scale-equivariance condition on the score forces position independence of the resulting maps at integer positions. The framework thereby supports both the characterization of admissible encoding families and the diagnosis of redundant or overly restrictive requirements.

## From attention constraints to positional representations

**Which mathematical structures are forced by the requirements placed on a positional encoding?**

TAFL-FRAME approaches this question by specifying an admissible class of content maps, an attention-relevant object, and the responses that the object and its content geometry should satisfy. The resulting equations determine which positional encodings remain compatible with the specification.

A central feature of the worked example is that **the discrete representation law is derived from the constraints**. The analysis begins with affine positional-injection maps,

<div class="equation">T<sub>p</sub>[φ] = φ M(p) + e(p).</div>

Exact norm preservation and translation invariance of a tied, bias-free, unmodulated dot-product score force position dependence through powers of a fixed orthogonal matrix. A compatible smooth extension then yields its continuous rotational form. This traces the representation structure to the requirements that produce it.

## How the structure emerges

The derivation distinguishes assumptions about individual content maps from constraints connecting different positions.

| Requirement | Consequence |
| --- | --- |
| Continuity in content and preservation of midpoint combinations | The positional map is affine in content: T<sub>p</sub>[φ] = φ M(p) + e(p). |
| Exact norm preservation for every content vector | The offset vanishes, e(p) = 0, and M(p) is orthogonal. |
| Translation invariance of the shared query/key dot-product score, without bias or score modulation | A fixed orthogonal step R determines the positional evolution: M(p) = R<sup>p</sup>M(0). |
| Removing the constant orthogonal reference factor M(0) | The positional factor P(n) = M(n)M(0)<sup>−1</sup> = R<sup>n</sup> satisfies P(m + n) = P(m)P(n). |
| A smooth orthogonal extension that preserves composition for real positions | P(t) = exp(−tA), with A<sup>⊤</sup> = −A. Its generator resolves into planar rotations in an orthonormal basis. |

The decisive step comes from score translation invariance. After norm preservation establishes orthogonality, comparing adjacent positions gives

<div class="equation">M(n + 1)M(n)<sup>⊤</sup> = M(2)M(1)<sup>⊤</sup> = R.</div>

The step matrix is therefore independent of position, giving M(n + 1) = RM(n). The composition law follows from the resulting powers of R. Here M(0) is the compatible reference factor constructed in the derivation; the representation is carried by P, rather than by the unnormalized M in general.

The discrete classification allows R in the orthogonal group O(d). A compatible smooth orthogonal extension exists for the orientation-preserving steps R in SO(d). The manuscript treats this extension as an additional hypothesis and keeps it separate from the discrete result. The rotation frequencies remain free parameters.

[Read the worked derivation: Section 5, pp. 57–65](https://zenodo.org/records/23789136/files/preprint_chowdhary_tafl_frame_10_29_2026.pdf?download=1#page=57).

## Three independently selectable axes

The framework separates the quantity being constrained from the transformation and geometric requirements placed on it.

| Axis | Design question | Examples |
| --- | --- | --- |
| **Object** | Which attention-relevant quantity is being constrained? | Position-conditioned representations, similarity scores, additive biases, and support masks. |
| **Symmetry** | How should the selected object respond to changes of the position indices? | Invariance or equivariance under translations, scalings, or affine index transformations. |
| **Geometry** | How should geometric properties of the content respond to position conditioning? | Norms, angles, distances, inner products, and blockwise geometric quantities. |

Symmetry and geometry constraints are independently optional. The specification also distinguishes a property imposed as a requirement from a property inherited from a particular construction.

The survey places representative methods, including sinusoidal encodings, RoPE, ALiBi, xPos, and context-adaptive approaches, within this common specification space. The formal development then focuses on token-local positional injection.

## What the framework provides

### A route from requirements to admissible encodings

Five layers organize the analysis. Foundational and computational requirements establish the admissible functional class. The object, symmetry, and geometry layers specify the desired responses. Modes distinguish query/key sharing, projection order, and score modulation.

Constraint maps translate a specification into equations and characterize the compatible subfamily. Constraint pipelines organize successive refinements and record whether a step narrows the family, is redundant, is incompatible, or removes positional nontriviality.

### A diagnosis of redundant requirements

In the worked example, exact norm preservation already ensures that the transformed norm is unchanged across positions. Adding translation-coupled norm consistency therefore leaves the family unchanged. The pipeline identifies this requirement as redundant.

### A diagnosis of positional collapse

Adding the specified scalar scale-equivariance requirement to the same score forces the encoding to become position independent at integer token positions. The pipeline records this collapse and retains the preceding nontrivial family. This conclusion concerns the example's stated requirements and score realization.

## Reading guide

| Interest | Where to start |
| --- | --- |
| Comparing existing positional encoding methods | [Section 1: three-axis framework and survey](https://zenodo.org/records/23789136/files/preprint_chowdhary_tafl_frame_10_29_2026.pdf?download=1#page=1) |
| Understanding the five layers and constraint modes | [Sections 2–3: framework and multi-level constraints](https://zenodo.org/records/23789136/files/preprint_chowdhary_tafl_frame_10_29_2026.pdf?download=1#page=16) |
| Formulating and composing constraint specifications | [Section 4: constraint maps and pipelines](https://zenodo.org/records/23789136/files/preprint_chowdhary_tafl_frame_10_29_2026.pdf?download=1#page=46) |
| Following the derivation of the orthogonal-power family and rotational specialization | [Section 5: fully worked example](https://zenodo.org/records/23789136/files/preprint_chowdhary_tafl_frame_10_29_2026.pdf?download=1#page=57) |
| Exploring limitations, architectural proposals, and mathematical connections | [Section 6: discussion](https://zenodo.org/records/23789136/files/preprint_chowdhary_tafl_frame_10_29_2026.pdf?download=1#page=65) |

## Scope and open directions

The contribution is a theoretical framework with a fully worked example. The framework specifies and organizes constraint equations; a general method for solving all such equations is left open.

The worked characterization uses affine maps, exact norm preservation, and a tied, bias-free, unmodulated dot-product score with translation invariance. Its continuous rotational form additionally uses the compatible smooth-extension hypothesis. Frequency allocation requires an additional criterion.

The discussion outlines heterogeneous, dimension-selective, and content-adaptive extensions. Their further formal development and empirical evaluation are directions for subsequent work.

## Citation

Janamejaya Chowdhary. 2026. *A Constraints-based Framework for Transformer Positional Encodings*. Preprint. Zenodo. [https://doi.org/10.5281/zenodo.23789136](https://doi.org/10.5281/zenodo.23789136).

```bibtex
@misc{chowdhary_tafl_frame,
  author = {Chowdhary, Janamejaya},
  title  = {A Constraints-based Framework for {Transformer} Positional Encodings},
  year   = {2026},
  doi    = {10.5281/zenodo.23789136},
  note   = {Preprint},
  url    = {https://zenodo.org/records/23789136}
}
```

