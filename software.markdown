---
layout: page
title: Software
permalink: /software/
---

I develop open-source, JAX-native scientific software for the systematic
exploration of the string landscape. The **StringJAX ecosystem** brings
together a family of interoperating, separately-versioned, separately-citable
Python packages that make the geometry &rarr; effective theory &rarr;
moduli-stabilisation pipeline *fast, differentiable, and reproducible* on
CPU, GPU, or TPU.

## The StringJAX ecosystem

### Packages

- **stringjax** ([GitHub](https://github.com/StringJAX/stringjax) &middot;
  [docs](https://stringjax.readthedocs.io)) &mdash; the umbrella. A thin
  metapackage that pins compatible versions of the member packages and
  routes new users to the right entry point.

- **jaxvacua** ([GitHub](https://github.com/StringJAX/jaxvacua) &middot;
  [docs](https://jaxvacua.readthedocs.io)) &mdash; Type&nbsp;IIB flux-vacuum
  engine. Periods, K&auml;hler potential, GVW superpotential, F-terms, ISD
  samplers and a linearised optimiser, Newton refinement, flux bounding,
  and conifold / coni-LCS limits.

- **stringforge** ([GitHub](https://github.com/StringJAX/stringforge) &middot;
  [docs](https://stringforge.readthedocs.io)) &mdash; data layer. Curated
  Calabi&ndash;Yau geometry databases (TDF / CICY / KKLT) plus the
  persistent vacua vault, served from HuggingFace and cached locally.
  Solver-light: a single `LCSDatabase(...).load_model(...)` call hands you
  a JAXVacua-ready model.

- **jaxpolylog** ([GitHub](https://github.com/StringJAX/jaxpolylog) &middot;
  [docs](https://jaxpolylog.readthedocs.io)) &mdash; JAX-native
  polylogarithms with custom JVPs that survive arbitrary-order autodiff
  down to $|z| \approx 10^{-30}$. Used by `jaxvacua` for worldsheet-instanton
  sums; standalone-useful for anything needing differentiable
  $\mathrm{Li}_s(z)$.

- **stringjax_tools** ([GitHub](https://github.com/StringJAX/stringjax_tools) &middot;
  [docs](https://stringjax-tools.readthedocs.io)) &mdash; shared
  JAX-helpers layer used across the ecosystem: rank-checked auto-vectorisation,
  cached `jit(vmap(...))` wrappers, static-argument JIT helpers, persistent
  compilation-cache setup, and configurable pytree registration for
  stateful model classes. Application-agnostic &mdash; no
  domain-specific conventions leak into the shared helper layer.

### Datasets (HuggingFace)

Hosted on Hugging Face under the [stringjax](https://huggingface.co/stringjax),
[kklt-cornell](https://huggingface.co/kklt-cornell) and
[aschachner](https://huggingface.co/aschachner) accounts.

- [**cy-database**](https://huggingface.co/datasets/aschachner/cy-database)
  &mdash; lazy parquet shards of precomputed Calabi&ndash;Yau threefold
  data, organised as sub-datasets:
  - `toric/` &mdash; all Calabi&ndash;Yau phases from triangulations of the
    Kreuzer&ndash;Skarke polytopes: 3,250,469,154 FRST phases over 3,764,169
    polytopes ($h^{1,1} = 1, \dots, 12$), plus 3,497,945 VEX (Wall) classes
    over 63,199 polytopes ($h^{1,1} = 2, \dots, 7$).
  - `tdf/` &mdash; all FRST phases of all double-favourable, trilayer
    polytopes in KS up to $h^{1,1} = 11$, plus GV data and $h^{1,2} = 2$
    conifolds.
  - `cicy/` &mdash; complete-intersection Calabi&ndash;Yau threefolds.
  - `kklt/` &mdash; curated index over TDF matching the working IDs of
    our current de Sitter constructions.

  Catalogues are ~10&nbsp;MB; individual model shards pull on demand via
  `stringforge` or plain `pandas` + `huggingface_hub`.

- [**vacua_vault**](https://huggingface.co/datasets/stringjax/vacua_vault)
  &mdash; flux vacua near conifold loci: 251,678 solutions of the Type&nbsp;IIB
  flux F-term equations across 1,536 conifold limits, the data of
  [arXiv:2612.31213](https://arxiv.org/abs/2612.31213). For each solution:
  geometry identifiers, quantised three-form fluxes, stabilised complex
  structure moduli and axio-dilaton, flux superpotential and numerical
  residuals. Parquet with a schema and checksums; CC&nbsp;BY&nbsp;4.0.

- [**deSitter-2026**](https://huggingface.co/datasets/kklt-cornell/deSitter-2026)
  &mdash; data release for
  [arXiv:2612.06295](https://arxiv.org/abs/2612.06295) (*A Landscape from a
  Polytope: One Million Candidate de Sitter Vacua*), hosted by the
  [kklt-cornell](https://huggingface.co/kklt-cornell) organisation:
  1,159,086 candidate de Sitter vacua. For each one it contains the fluxes, the point in moduli
  space, the vacuum energy and couplings, the control analysis, and the
  records of the checks made on it, together with the model files, a
  manifest and a validation record; readable as plain parquet. Licensed
  CC&nbsp;BY&nbsp;4.0.

### Status

All five packages are `pip install`-able, GPL-3.0, Python&nbsp;&ge;&nbsp;3.12,
run on CPU and GPU, and ship with quickstart notebooks in the docs. Happy
to demo on a call &mdash; [get in touch](/collaborators/).