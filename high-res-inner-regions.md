# Research Summary: Inner-Domain Inversion

* PR [#359](https://github.com/openghg/openghg_inversions/pull/359)
* Issues [#360](https://github.com/openghg/openghg_inversions/issues/360), [#370](https://github.com/openghg/openghg_inversions/issues/370)
* PR [#389](https://github.com/openghg/openghg_inversions/pull/389)

## Executive Summary

This note recommends not merging PR [#359](https://github.com/openghg/openghg_inversions/pull/359) in its current form. The PR is aiming at the right scientific capability — a combined outer/inner inversion with a second high-resolution LPDM domain — but it currently introduces the feature through the wrong abstractions and with several model-level inconsistencies. In particular, it conflates outer and inner basis semantics, overloads the state-space dimensions, changes core data structures in a way that would break existing callers, and adds logic to the legacy PyMC path that is already being refactored elsewhere.

Section 1 is primarily background: it describes the current single-domain inversion flow from data retrieval through basis construction, input assembly, PyMC inference, and post-processing. That context is useful because it shows exactly where inner-domain support has to plug in, but the main decisions are downstream of that baseline.

From Section 2, the key conclusion is that PR #359 should be decomposed and reworked rather than reviewed as a single mergeable feature PR. The most important changes needed are:
- do not make `merged_scenario_data` return `xr.DataTree` unconditionally;
- do not apply the outer basis to the inner high-resolution footprint;
- give the inner state vector its own dimension (`nx_inner` / `inner_region`) rather than reusing `nx`;
- use the correctly masked outer contribution directly, rather than algebraically subtracting `H_inner` from `H`;
- avoid landing inner-domain work only in the legacy `inferpymc` path;
- defer or redesign post-processing changes until there is a clear representation for inner-domain outputs.

Section 3 shows that this work sits directly on top of two ongoing refactors:
- **Issue #360** is creating the `BasisFunctions` abstractions and cleaning up `fixedbasisMCMC` outputs. This is highly relevant because inner-domain inversion needs two basis systems in memory at once: one outer, one inner.
- **Issue #370** is moving the PyMC model onto the new builder/component path. This is highly relevant because the correct inner/outer model is naturally expressed as two linear components, whereas patching the old monolithic `inferpymc` path creates short-lived technical debt.

The practical implication is that inner-domain implementation should align with those refactors rather than cut across them. Some pieces can proceed now — especially forward-model validation and data-structure experiments — but the final inversion integration should target the new builder path, not the legacy one.

From Section 4, the biggest obstacles are architectural rather than purely algorithmic:
- there is no clean forward-model abstraction yet for a combined outer/inner scenario;
- current `fp_all` / `fp_data` dict plumbing makes nested structures fragile;
- the inner domain needs its own basis generation, not reuse of the outer basis;
- the current model code assumes a single `H` matrix and a single emissions state vector;
- post-processing is tightly coupled to the one-domain assumption;
- several existing helper functions and filters assume a plain `xr.Dataset` path and would regress if DataTree became the default structure.

Given those constraints, Section 5 presents three implementation routes:

### Option A — Forward-model-first, then basis, then PyMC

**Summary:** Build and validate the inner/outer forward-model pieces first, keep inner data separate from the outer pipeline, then add basis and PyMC integration in staged PRs aligned with #360 and #370.

**Pros**
- Lowest regression risk.
- Keeps outer-only runs stable.
- Produces small, reviewable PRs.
- Best alignment with the ongoing basis and builder refactors.
- Most scientifically defensible path because it validates the forward model before inversion coupling.

**Cons**
- Slower to reach a full working inversion.
- Requires waiting for some upstream refactor milestones before full integration.

### Option B — Minimal viable inner-domain inversion

**Summary:** Implement a working inner-domain inversion sooner by wiring inner `H` and `x_inner` into the existing code with minimal abstraction changes, accepting deliberate short-term technical debt.

**Pros**
- Fastest route to a runnable inner-domain inversion.
- Can demonstrate capability earlier if scientific urgency is high.
- Some data and basis work can proceed immediately.

**Cons**
- Adds code to paths that are already being replaced.
- Higher likelihood of rework once #370 Stage D lands.
- Greater risk of mixing temporary and permanent abstractions.
- Harder to review and maintain cleanly.

### Option C — Wait for refactors, then integrate cleanly

**Summary:** Delay inner-domain inversion integration until the basis and model refactors are further complete, then implement directly on the intended long-term architecture.

**Pros**
- Cleanest end-state.
- Avoids duplicate implementation effort.
- Fits naturally with dual-basis and dual-component model design.

**Cons**
- Slowest path.
- Blocks scientific progress on inner-domain work for too long if the feature is needed soon.

### Recommendations

Overall, the recommended path is now a **builder-path-first version of Option A**: continue with forward-model validation and a clean plain-Dataset inner/outer data structure, then add inner-basis handling and pipeline plumbing in small PRs, and integrate the dual-component inversion on the new model-builder path as PR [#389](https://github.com/openghg/openghg_inversions/pull/389) lands. With Stage D ready to merge, the main reason for carrying substantial new inner-domain logic in the legacy `inferpymc` path has largely disappeared.

Briefly on timeline: PR #389 (Stage D of #370) is expected to merge today, which changes the implementation tradeoffs materially. The remainder of April is therefore focused on getting CO2 multi-sector running on the builder path and avoiding further investment in legacy-path model changes unless needed as a short-lived stopgap. Early to mid May is focused on stabilization plus the remaining #360 structural cleanup that is most relevant to 6km support. The second half of May is then the right window for implementing 6km inner/outer support on the new model path in small slices. Early June is reserved for scientific validation, regression locking, and release preparation, with the rest of June kept as contingency for defects and release feedback.

## 1. Current Standard Inversion Flow<a id="sec1"></a>

End-to-end description of current inversion pipeline.

### Entry point: `fixedbasisMCMC` (`hbmcmc/hbmcmc.py:153`)

The function has 60+ parameters and orchestrates five sequential stages.

---

### Stage 1 — Data retrieval: `data_processing_surface_notracer` (`inversion_data/get_data.py:155`)

For each site:

1. Retrieves `ObsData`, `FluxData`, `BoundaryConditionsData`, `FootprintData` from OpenGHG object stores.
2. Constructs a `ModelScenario` (OpenGHG's object that joins obs, footprint, flux, BC) via `merged_scenario_data` (`inversion_data/scenario.py:7`).
3. Calls `ModelScenario.footprints_data_merge(calc_fp_x_flux=True, calc_bc_sensitivity=True)` which returns an `xr.Dataset` per site with:
   - `mf` – observed mole fractions
   - `mf_repeatability`, `mf_variability` – error components
   - `fp` – raw footprint (`lat`, `lon`, `time`)
   - `fp_x_flux` – `(fp * flux).sum("time") / n_measure` aggregated over time, then per-time-step product used downstream (see `_helpers.py:apply_fp_basis_functions`). Actually it is produced by ModelScenario as `fp*flux` per timestep with dims (`time`, `lat`, `lon`).
   - `bc_n/e/s/w` – N/E/S/W boundary condition sensitivities (`lat`, `lon`, `height`)
4. Adds combined `mf_error` via `add_obs_error` (in-place).

Result: `fp_all` dict. Keys: dot-prefixed metadata (`.flux`, `.bc`, `.units`, `.scales`, `.split_by_sectors`) plus one site-name key per site containing an `xr.Dataset`.

---

### Stage 2 — Basis functions: `basis_functions_wrapper` (`basis/_wrapper.py:16`)

Chooses one of:

- Load from file: `basis(domain, basis_case, basis_directory)` → flat `xr.DataArray` with integer labels per `lat/lon` cell (`basis/_functions.py:26`)
- Compute via quadtree: `quadtreebasisfunction` (`_functions.py:212`) — uses `(mean_fp * mean_flux)` as the splitting weight (`_mean_fp_times_mean_flux`, `_functions.py:165`)
- Compute via weighted/bucket: `bucketbasisfunction` (`_functions.py:278`) — same weight, splits by equal-value buckets
- Fixed outer regions: `fixed_outer_regions_basis` (`_functions.py:347`) — assigns InTEM regions to outer cells, runs inner-region algorithm only inside mask

Then calls **`fp_sensitivity`** (`basis/_helpers.py:9`) for each site:

```python
H[region, time] = sparse_xr_dot(basis_matrix, fp_x_flux.fillna(0.0), dim=["lat", "lon"])
```

where `basis_matrix` is the "dummies" encoding of the integer basis (via `get_xr_dummies`). `H` has dims `(region, time)`.

Then (if `use_bc`) calls **`bc_sensitivity`** (`basis/_helpers.py:112`):

- For `"NESW"` case: `H_bc[bc_region, time] = sum(bc_n/e/s/w, dims=["lat", "lon", "height"])`
- Otherwise: multiply BC sensitivities by a file-based basis and sum.

After this stage: `fp_data` = `fp_all` with `H` and `H_bc` added to each site dataset. Also sets `fp_data[".basis"]` to the flat basis DataArray.

---

### Stage 3 — Inversion inputs assembly: `make_inv_inputs` (`inversion_inputs.py:222`)

Called via the legacy wrapper `make_inv_inputs_legacy` (`hbmcmc.py:69`) which extracts numpy arrays and passes them to `mcmc.inferpymc`.

`make_inv_inputs` uses `concat_gather_datasets` to stack all sites along a `nmeasure` dimension, applies BC period transformation, creates `site_indicator`, `sigma_freq_index`, drops NaNs, adds `min_error`.

Returns `xr.Dataset` with: `H` (`nmeasure × region`), `H_bc` (`nmeasure × bc_region`), `mf`, `mf_error`, `site_indicator`, `sigma_freq_index`, `min_error`.

The legacy wrapper extracts `.values` and passes numpy arrays to `inferpymc`.

---

### Stage 4 — PyMC model: `inferpymc` → `build_inferpymc_model` (`inversion_pymc.py:847`, `779`)

Currently dispatches to `build_inferpymc_model_legacy` (default, `inversion_pymc.py:519`) or `build_inferpymc_model_components` (Stage C new path, `inversion_pymc.py:657`).

**Legacy builder** (`inversion_pymc.py:584–654`):

```python
with pm.Model(coords=coords):
    x = parse_prior("x", xprior, dims="nx")   # emissions scaling factors
    bc = parse_prior("bc", bcprior, dims="nbc")  # BC scaling factors
    sigma = parse_prior("sigma", sigprior, dims=("nsigma_site", "nsigma_time"))
    hx_data = pm.Data("hx", Hx, dims=("nmeasure", "nx"))   # sensitivity matrix H
    mu = pt.dot(hx_data, x)                                  # H @ x
    hbc_data = pm.Data("hbc", Hbc, dims=("nmeasure", "nbc"))
    mu += pt.dot(hbc_data, bc)                               # + H_bc @ bc
    eps = pt.sqrt(error^2 + (sigma * pollution_event)^power)
    y ~ Normal(mu, eps, observed=Y)
```

**Component builder** (`inversion_pymc.py:714–776`): Same structure but built via `add_linear_component`, `add_offset_component`, `add_inferpymc_likelihood_component` from `models/components.py`.

Sampling: NUTS for `(x, bc)`, Slice for `sigma`. Returns `trace` (arviz `InferenceData`), `xouts`, `bcouts`, `sigouts`, `Ytrace`, `YBCtrace`.

---

### Stage 5 — Post-processing (multiple paths, `hbmcmc.py:628–741`)

All paths go via `make_inv_out_for_fixed_basis_mcmc` (`postprocessing/inversion_output.py`) which creates an `InversionOutput` dataclass.

- `"hbmcmc"` (default): `inferpymc_postprocessouts` (`inversion_pymc.py:1061`) — legacy function that builds a full `xr.Dataset` with scale maps, country fluxes, etc. Directly accesses `fp_data[".basis"]`, `fp_data[sites[0]].lat/.lon`, `fp_data[sites[0]].release_lat/.lon` etc. at `inversion_pymc.py:1273–1280`.
- `"inv_out"`: returns `InversionOutput` object
- `"basic"`: `basic_output` from `postprocessing/make_outputs.py`
- `"hbmcmc_postprocessing"`: `make_legacy_hbmcmc_output`
- `"paris"`: `make_paris_outputs`

---

## 2. What PR 359 is Trying to Do, and How It Diverges<a id="sec2"></a>

PR #359 (`inner_domain_adaptation`) adds 486 lines across 10 files. The core idea is: run a second LPDM on a higher-resolution inner grid, get a separate `fp_inner`, compute `fp_x_flux_inner`, build `H_inner`, and solve `mu = H_outer @ x_outer + H_inner @ x_inner` in PyMC.

### Changes by file

**`inversion_data/scenario.py`** — `merged_scenario_data` now optionally takes `inner_footprint_data` and returns an **`xr.DataTree`** instead of an `xr.Dataset`. The DataTree has the outer scenario at `/` (root) and the inner scenario under `/inner`. A new helper `_mask_flux_to_inner_domain` regrids EUROPE-domain flux to inner grid coordinates and zeroes cells outside the inner domain footprint extent (using `nearest` interpolation). A separate `ModelScenario` is created for the inner domain using the masked flux.

**`inversion_data/get_data.py`** — Adds `inner_domain` and `inner_footprint_store` parameters, fetches a second `FootprintData` per site, passes it to `merged_scenario_data`. Also modifies `add_obs_error` to use `.ds.copy()` / `fp_all[site].ds = ds` assuming DataTree structure.

**`basis/_functions.py`** — In `_flux_fp_from_fp_all`, the footprint loop now prefers `fp_x_flux` over raw `fp` for each site, and regrids if grid dimensions don't match flux.

**`basis/_helpers.py`** — `fp_sensitivity` has a DataTree branch that:

1. Extracts `fp_x_flux_outer` from root node
2. Builds a bounding-box mask from inner lat/lon range
3. Zeros inner bounding box in outer `fp_x_flux` → computes `H` (outer)
4. Applies **the same outer basis function** to `fp_x_flux_inner` → computes `H_inner` (inner)
5. Writes both back into the DataTree

**`hbmcmc/hbmcmc.py`** — DataTree-aware `make_inv_inputs` loop: extracts obs from `.ds`, assembles `Hx_inner` by hstacking `H_inner` values, passes to `mcmc_args`. Also adds `inner_domain` / `inner_footprint_store` to `fixedbasisMCMC` signature. Default `output_format` changed from `"hbmcmc"` to `"paris"` (appears to be an accidental or WIP change).

**`hbmcmc/inversion_pymc.py`** — Old `inferpymc` (legacy API, not the new builder) gets `Hx_inner` parameter. When present:

```python
hx_outer_contrib = pm.Data("hx_outer_contrib", Hx.T - Hx_inner.T, dims=("nmeasure", "nx"))
hx_inner = pm.Data("hx_inner", Hx_inner.T, dims=("nmeasure", "nx"))
x = parse_prior("x", xprior, dims="nx")
x_inner = parse_prior("x_inner", xprior, dims="nx")  # same nx!
mu = (Hx - Hx_inner) @ x + Hx_inner @ x_inner
```

**`filters.py`** — DataTree-aware filtering; inner child is re-indexed to match filtered outer time axis.

### Where the PR diverges from intent or is internally inconsistent

1. **Wrong H_inner semantics**: `H_inner` is computed by applying the *outer* basis (e.g. ~100 regions at 0.5°) to the inner domain `fp_x_flux` (on a 6km grid). This is conceptually wrong. The outer basis is designed for the outer resolution; applied to a 6km grid it may not even cover the inner domain cells correctly, and the resulting region-to-sensitivity mapping is incoherent.

2. **State-space dimension collision**: `x_inner` is given `dims="nx"` (same number of outer basis regions). This means both `x` and `x_inner` have the same dimension — the model has `2 × nx` degrees of freedom with identical dimension names, which would cause coordinate conflicts in PyMC and makes the posterior state uninterpretable as inner-domain scaling factors.

3. **Wrong outer contribution formula**: The masked `fp_x_flux_outer` (already zeroed in the inner region) produces an `H` that already excludes the inner contribution. The `mu = (Hx - Hx_inner) @ x + Hx_inner @ x_inner` formula is trying to algebraically split H rather than using the pre-masked H directly. The correct formula with the masked outer H is simply `mu = H_outer @ x_outer + H_inner @ x_inner`.

4. **`merged_scenario_data` returns DataTree unconditionally**: When `inner_footprint_data is None`, the function still returns `xr.DataTree.from_dict({"/": scenario_combined})` rather than the plain `xr.Dataset`. This breaks all existing callers, which expect an `xr.Dataset`.

5. **`add_obs_error` broken for plain Dataset path**: The PR replaces `ds = fp_all[site]` with `ds = fp_all[site].ds.copy()` globally, which would crash on any plain `xr.Dataset` value since plain Datasets have no `.ds` attribute.

6. **Inner `ModelScenario` passes `bc=None`**: The inner domain scenario is created without boundary conditions. This is correct conceptually (inner domain BCs come from the outer domain), but no mechanism exists to ensure the outer domain correctly handles the boundary of the inner region — the zero-masking approach ensures no double-counting only if the outer footprint at those cells is truly negligible, which may not hold.

7. **No post-processing support**: None of the post-processing paths (`inferpymc_postprocessouts`, `InversionOutput`, `make_paris_outputs`) understand the inner domain. The new `xouts_inner` returned by `inferpymc` has nowhere to go.

8. **The PR touches the old `inferpymc` legacy API** (the function that `_make_coords` / raw ndarray path calls), not the new `build_inferpymc_model` builder. As `#370` progresses, these changes in the legacy path will need to be re-done in the builder.

9. **Bundling**: The PR mixes data retrieval, scenario construction, filtering, basis application, model changes, and parameter additions in a single diff, making it very hard to review in isolation or land partially.

---

## 3. How Issues 360 and 370 Intersect With Inner-Domain Work<a id="sec3"></a>

### Issue #360 (BasisFunctions class refactor)

The `BasisFunctions` class (`basis/basis_functions.py`) wraps a `BasisOperator` and flux, providing `sensitivity(fp_x_flux)` and `interpolate(state_vector)` methods. It's not yet used in the main pipeline.

**Relevant to inner domain**: Inner-domain support requires two separate basis systems:

- `outer_basis`: ~100 regions on the EUROPE grid
- `inner_basis`: potentially hundreds of regions on the 6km inner grid

The `BasisFunctions` class is the natural abstraction for storing both. The `sensitivity(fp_x_flux)` method called with the appropriate inner or outer `fp_x_flux` produces the correct `H_outer` or `H_inner`.

**What inner-domain work should wait for from #360**:

*   The original “retained `BasisFunctions` plumbing” dependency has effectively been cleared by [#362](https://github.com/openghg/openghg_inversions/issues/362), so inner-domain work no longer needs to wait for that specific foundation piece.
*   The remaining relevant #360 work is mainly the structural cleanup around outputs and basis handling (especially [#376](https://github.com/openghg/openghg_inversions/issues/376) and [#383](https://github.com/openghg/openghg_inversions/issues/383)), because inner-domain support should avoid deepening already transitional output/post-processing paths.

**What inner-domain work does NOT need from #360**:

- The forward-model validation and data retrieval stages (Stages A1–A2 in my stage plan below) can proceed independently.
- The actual inner-domain basis generation algorithm (a new `inner_basis_function` variant) can be developed independently of the PR plan in #360 as long as it returns a flat `xr.DataArray` in the same format.

### Issue #370 (PyMC model builder refactor)

Stages A–D focus on migrating `inferpymc`'s monolithic model to reusable `openghg_inversions.models` builder functions.

**Relevant to inner domain**: The inner/outer model requires two linear components:

```python
flux_outer = add_linear_component(H_outer, prior=xprior_outer, ...)
flux_inner = add_linear_component(H_inner, prior=xprior_inner, ...)
mu = flux_outer.output + flux_inner.output
```

This is exactly the architecture `add_linear_component` (`models/components.py`) is designed for. It already exists and is used by `build_inferpymc_model_components`. The inner-domain forward model is a natural two-component extension.

**What inner-domain work should wait for from #370**:

- **Stage D** (switch `inferpymc` to new builder): Once `inferpymc` calls `build_inferpymc_model_components` by default, adding inner domain is clean — just pass an extra `add_linear_component` call. Doing it before Stage D means patching the legacy `inferpymc` body (as PR #359 does), which will need to be redone. (Note: this PR has been merged #389)

**What inner-domain work does NOT need from #370**:

- All pre-inversion stages: data retrieval, masking, inner `ModelScenario`, inner basis generation, `H_inner` construction.
- A minimal working inversion with inner domain could be prototyped before Stage D if needed urgently, using the legacy path, with the explicit intent of rewriting it after Stage D.

---

## 4. Obstacles to Implementing Inner-Domain Inversion Support<a id="sec4"></a>

### 4a. No forward-model abstraction for combined inner/outer

`ModelScenario` (OpenGHG) is the right abstraction for a single domain. For inner/outer combined, we need something that:

- Runs two `ModelScenario.footprints_data_merge` calls
- Masks each to its proper domain
- Returns `(outer_ds, inner_ds)` with clearly labeled variables and no ambiguity about which grid each lives on

PR #359's DataTree approach is a low-level encoding that doesn't answer these questions cleanly. A thin `InnerOuterCombinedScenario` wrapper (or a pair of functions) would be cleaner and more testable.

### 4b. `fp_all`/`fp_data` dict plumbing

Every function in the pipeline (filtering, basis functions, `make_inv_inputs`, postprocessing) loops over `fp_all` keying on non-dot-prefixed entries. Each now needs `isinstance(v, xr.DataTree)` branches. This is fragile and makes each stage harder to review. The alternative (clean data structure) is `fp_all[".inner"][site]` as a parallel sub-dict alongside `fp_all[site]`.

### 4c. Basis function generation and application for inner domain

The outer basis was designed for the outer domain's grid resolution. The inner domain (e.g. 6km) has fundamentally different flux structure. Applying the outer basis to inner `fp_x_flux` produces regions that are meaningless in the inner context (each outer region at ~50×50km may span hundreds of inner cells, yet the basis was optimised for the outer flux pattern). The inner domain needs its own basis generation using the inner-domain `fp_x_flux` directly.

This requires:

- A `quadtreebasisfunction` or `bucketbasisfunction` call using inner-domain flux/fp
- A separate `inner_basis_data_array` with its own integer labelling (independent of outer region integers)
- `H_inner` with dims `(inner_region, time)` where `inner_region` is a different coordinate from `region`

### 4d. PyMC model construction coupling in `inferpymc`

The current `inferpymc` / `build_inferpymc_model_legacy` hard-codes the single-H-matrix structure. Adding inner domain requires:

- `H_inner` as a second `pm.Data` node
- `x_inner` as a second prior
- `mu += H_inner @ x_inner` in the forward model
- `nsigma_site` and `nbc` not affected, but `nx_inner` as a new coordinate

In the legacy path this is doable but produces a messy function. In the component builder (`build_inferpymc_model_components`, `inversion_pymc.py:657`), it is as simple as an additional `add_linear_component` call. (Note: the legacy path has been removed by #389.)

### 4e. Post-processing rigidity

`inferpymc_postprocessouts` (`inversion_pymc.py:1061`) uses:

- `Hx` (outer H matrix) to compute prior simulations and scale maps
- `fp_data[".basis"]` (outer basis) to reconstruct flux fields
- `fp_data[sites[0]].lat/.lon` for grid references
- Country flux calculations assume one flux field × one basis map

None of these work with inner domain without major additions. The newer `InversionOutput` / `InversionOutput.make_inv_out_for_fixed_basis_mcmc` (`postprocessing/inversion_output.py`) has no fields for inner-domain state vectors or fluxes. This is the biggest single gap.

### 4f. Assumptions incompatible with separate inner/outer footprint handling

- `_flux_fp_from_fp_all` (`basis/_functions.py:134`) collects footprints from `fp_all[site].fp` for basis generation; it doesn't know about inner domain fps. The PR tries to fix this by preferring `fp_x_flux`, but this mixes things up — the basis generation weights for the outer domain should not use the inner-domain `fp_x_flux`.
- `add_obs_error` (`get_data.py:36`) mutates `fp_all[site]` in place; it needs to operate on the root dataset only.
- `filtering` (`filters.py`) applies time-filters to `datasets[site]`; the DataTree approach (PR #359) re-indexes the inner child, but the inner and outer scenarios may legitimately have different coverage and re-indexing with `fill_value=0.0` is incorrect for mole fraction data.
- `hbmcmc.py:635–639`: site-drop check uses `fp_data[site].time.values.shape[0]`; PR #359 changes this to `fp_data[site].ds.time...` but the check should remain on the outer obs dimension.

### 4g. Dependency on OpenGHG APIs

The inner footprint must be ingested into an OpenGHG object store with a domain name that encodes the inner domain (e.g. `"EUROPE-6km"`). The `get_footprint_data` API call in the PR uses `domain=f"{domain}-{inner_domain}"` which requires:

- OpenGHG's `get_footprint` to accept compound domain strings (may or may not be true depending on version)
- The LPDM run to have been ingested with that domain string
- The inner flux data to be on the same `lat/lon` grid as the inner footprint (or handled by interpolation)

There's no guarantee that OpenGHG's `ModelScenario` handles a domain-mismatch between outer obs and inner footprint gracefully, since `ModelScenario` aligns the obs to the footprint time series — if the inner footprint has sparser time coverage, data will be lost.

---

## 5\. Staged Implementation Options<a id="sec5"></a>

### Recommended path — Option A: Builder-path-first, staged integration

**Summary:** Now that PR [#389](https://github.com/openghg/openghg_inversions/pull/389) is ready to merge, the best route is to keep inner/outer data handling separate from the current outer-only pipeline, validate the forward model first, and then add inner-domain inversion support directly on the builder path in small reviewable slices.

This is no longer just the cleanest route; it is also the most practical route. The main architectural blocker in #370 is being removed, so the cost of waiting for the builder path has dropped substantially, while the cost of adding more logic to the legacy path has increased.

**A1. Forward model validation and data structure (now / immediate next step)**

*   Write a function `get_inner_outer_data(site, ...) -> tuple[xr.Dataset, xr.Dataset]` returning `(outer_ds, inner_ds)` as separate plain Datasets.
*   Store inner data in `fp_all[".inner"][site]` to keep it separate from the outer pipeline.
*   No DataTree, no changes to existing outer-only behavior.
*   Validate combined forward-model behaviour before inversion coupling.

**A2. Inner basis generation (can start once the data structure is settled)**

*   Add a dedicated inner-domain basis function using inner-domain `fp_x_flux`.
*   Produce a separate `inner_basis_data_array` and `H_inner[inner_region, time]`.
*   Keep inner basis coordinates and state dimension distinct from the outer basis and `region`/`nx`.

**A3. Pipeline plumbing (small staged PRs)**

*   Extend basis/input assembly to carry optional inner-domain sensitivities alongside the existing outer path.
*   Keep outer-only runs unchanged.
*   Add regression tests confirming inner-absent runs behave identically to pre-change runs.

**A4. PyMC integration on the builder path (immediately after #389 lands)**

*   Add the inner-domain contribution as a second linear component on the builder path.
*   Use a distinct inner state dimension (`nx_inner` / `inner_region`) and separate prior handling.
*   Avoid introducing substantial new inner-domain logic into the legacy `inferpymc` path unless timing forces a short-lived bridge.

**A5. Post-processing and outputs**

*   Extend output structures only once there is a clear representation for inner-domain posterior state and flux products.
*   Keep this as a separate step rather than bundling it with model integration.

**Pros**

*   Best fit to the architecture that will exist after #389 merges.
*   Lowest long-term rework risk.
*   Keeps outer-only behaviour stable.
*   Produces smaller, easier-to-review PRs.
*   Makes scientific validation happen before inversion complexity is added.

**Cons**

*   Still requires sequencing and discipline across several PRs.
*   Some inner-domain outputs will lag behind the first working model integration.

### Option B — Short-lived bridge on the legacy path

**Summary:** Extend the legacy path just enough to obtain a runnable inner-domain inversion sooner, then replace that work after the builder-path integration is available.

This is understandable as a tactical response to schedule pressure, and some of the current work effectively sits in this category. However, with PR #389 expected to merge today, this should now be treated as a fallback rather than the default route.

**When it is justified**

*   If there is immediate scientific need for a runnable prototype before the builder-path slices can land.
*   If a short-term demonstration is more important than minimizing rework.

**Why it is no longer the preferred route**

*   It adds code to a path that is actively being retired.
*   It increases the chance of duplicating model logic across legacy and builder implementations.
*   It makes review and cleanup harder precisely when the architecture is becoming clearer.

**Pros**

*   Fastest route to a provisional prototype if urgent.
*   Can de-risk some scientific questions early.

**Cons**

*   Highest rework risk.
*   Harder to keep temporary abstractions from becoming permanent.
*   More likely to leave follow-up cleanup behind.

### Option C — Wait for everything, then integrate

**Summary:** Defer substantive inner-domain integration until the remaining #360 cleanup and builder-path adoption are further settled, then implement directly on the intended end-state.

This remains the cleanest theoretical route, but it is now less attractive as a planning option because it delays useful scientific and engineering progress without a clear compensating benefit.

**Pros**

*   Cleanest end-state.
*   Minimal duplicate implementation effort.

**Cons**

*   Too slow relative to the current timetable.
*   Unnecessarily delays validation and integration work that can now proceed safely.

### Recommended sequencing and dated milestones

*   **Today / this week:** PR #389 merges; treat builder-path integration as the default target for model changes.
*   **Remainder of April:** keep effort focused on builder-path CO2 multi-sector work and forward-model validation for inner/outer handling; avoid additional legacy-path investment except for tightly scoped stopgaps.
*   **Early to mid May:** stabilize the builder path and finish the remaining #360 structural cleanup most relevant to basis/output handling for 6km support.
*   **Second half of May:** implement 6km inner/outer support on the new model path in small PRs (data structure, basis, plumbing, model integration).
*   **Early June:** scientific validation, regression locking, and release preparation.
*   **Rest of June:** contingency for defects, review feedback, and release adjustments.

### Practical recommendation

The recommendation is therefore a builder-path-first **Option A**. Option B should remain available as a contingency if timing or scientific urgency demands a short-lived bridge, but it should no longer be presented as an equally attractive primary route now that Stage D is effectively at merge point. Option C is still useful as a statement of architectural preference, but it is no longer a realistic delivery strategy for the current timetable.

## 6. Testing and Validation Strategies<a id="sec6"></a>

### Unit tests (fast, no real data)

| Test | What it checks |
|---|---|
| `test_mask_flux_to_inner_domain` | Masked flux is zero outside inner extent; sum within inner extent is non-zero |
| `test_inner_basis_generation` | Inner basis has correct shape, integer labels starting from 1, no label gaps |
| `test_H_inner_shape` | `H_inner` dims are `(inner_region, time)` with `inner_region != region` |
| `test_outer_H_is_zero_in_inner` | `H_outer[:, inner_mask_cells]` sums to near zero when outer `fp_x_flux` is correctly masked |
| `test_H_outer_plus_H_inner_approx_H_full` | On synthetic data, `(H_outer + H_inner_regridded).sum(region) ≈ H_full.sum(region)` |
| `test_make_inv_inputs_with_inner` | Returns correct `H_inner` tensor shape; outer `H` unchanged |
| `test_inner_outer_pymc_model_build` | Model builds without error; has `x` with `nx` dims and `x_inner` with `nx_inner` dims |

### Integration tests (moderate, mock data)

- Run `data_processing_surface_notracer` with `inner_domain=mock_domain` using mocked OpenGHG store; verify `fp_all[".inner"][site]` structure.
- Run `basis_functions_wrapper` with inner domain option; verify both `fp_data[".basis"]` (outer) and `fp_data[".inner_basis"]` are present and structurally correct.
- Run `make_inv_inputs` end-to-end with inner domain; verify `H`, `H_inner`, `mf`, `site_indicator` all have consistent `nmeasure` dimension.
- Run full `fixedbasisMCMC(..., inner_domain=None)` (outer only) after all changes and confirm results are numerically identical to pre-change output (regression test via saved netCDF fixture).

### Regression tests (heavier, real or realistic data)

- Outer-only inversion on a standard domain (e.g. EUROPE, CH4, MHD 2014) should produce outputs matching a baseline fixture within floating-point tolerance.
- With inner domain added for the same period, the outer-domain posterior means should be similar (not identical — the model is more flexible) to the outer-only inversion. A gross divergence (`>2×` mean posterior scaling) suggests a coding error.

### Scientific validation (real data)

**Forward model validation (critical first step):**

- Pick a site near the inner domain boundary, e.g. a coastal UK site for a EUROPE + UK inner domain.
- Compute `mf_mod_outer = sum(H_outer, axis=0)` (prior prediction, `x_prior = 1`) and compare to `mf_obs`.
- Compute `mf_mod_inner = sum(H_inner, axis=0)` analogously.
- Check that `mf_mod_outer + mf_mod_inner` does not significantly exceed `mf_mod_full` (single outer inversion prior) — guards against double-counting.
- Compare `bc_mod = H_bc @ bc_prior` (boundary condition prior contribution) against baseline mole fractions to verify BC magnitudes are sensible.
- Visualise `fp_x_flux_outer` and `fp_x_flux_inner` on the same map: the outer should be zero inside the inner extent, the inner should be non-zero only within its extent.

**Posterior validation:**

- Run inner/outer inversion on a well-characterised period (e.g. UK CH4 summer 2015).
- Compare posterior `mf_mod = H_outer @ x_post_outer + H_inner @ x_post_inner + H_bc @ bc_post` vs `mf_obs`. Residuals should be smaller than outer-only inversion residuals (the inner domain adds resolution).
- Map `x_post_outer * flux_prior` (outer posterior flux field) and `x_post_inner * flux_prior_inner` (inner posterior flux field): the inner map should show spatially finer structure; the outer map should show a "hole" where the inner domain sits.
- Country totals: the sum of outer + inner posterior flux for the UK should be consistent with the outer-only posterior UK total (within posterior uncertainty).

---

## 7. Conceptual Sketch: Standard vs. Inner/Outer Process<a id="sec7"></a>

### Current standard process

```python
# For each site and observation time t:
fp_x_flux[t, lat, lon] = fp[t, lat, lon] * flux[t, lat, lon]

# Apply basis functions to get H:
basis_matrix[region, lat, lon] = 1 if cell (lat,lon) in region, else 0
H[region, t] = sum(basis_matrix[region,:,:] * fp_x_flux[t,:,:], dim=[lat, lon])

# PyMC model (stacked over sites and times as nmeasure):
x[region] ~ prior                    # emissions scaling factors
mu[nmeasure] = H.T[nmeasure, region] @ x[region]
bc[bc_region] ~ prior
mu[nmeasure] += H_bc.T[nmeasure, bc_region] @ bc[bc_region]
sigma ~ prior
y[nmeasure] ~ Normal(mu, eps)        # likelihood
```

### Proposed inner/outer process

```python
# Step 1: Outer domain — mask inner region to zero
fp_x_flux_outer[t, lat, lon] = fp_outer[t, lat, lon] * flux[t, lat, lon]
fp_x_flux_outer[t, inner_lat_cells, inner_lon_cells] = 0.0  # exclude inner domain

# Step 2: Inner domain — high-resolution
fp_x_flux_inner[t, lat_inner, lon_inner] = fp_inner[t, lat_inner, lon_inner] * flux_inner[t, lat_inner, lon_inner]
# flux_inner is the EUROPE-domain flux regridded (nearest-neighbour) to the inner grid

# Step 3: Build outer H from masked outer fp_x_flux
outer_basis[outer_region, lat, lon] = 1 if outer cell in outer_region, else 0
H_outer[outer_region, t] = sum(outer_basis * fp_x_flux_outer[t,:,:], dim=[lat, lon])

# Step 4: Build inner H from high-res inner fp_x_flux using inner-domain basis
inner_basis[inner_region, lat_inner, lon_inner] = 1 if inner cell in inner_region, else 0
H_inner[inner_region, t] = sum(inner_basis * fp_x_flux_inner[t,:,:], dim=[lat_inner, lon_inner])

# Step 5: PyMC model
x_outer[outer_region] ~ prior          # emissions scaling: outer domain
x_inner[inner_region] ~ prior_inner    # emissions scaling: inner domain
mu[nmeasure] = H_outer.T @ x_outer + H_inner.T @ x_inner
bc[bc_region] ~ prior_bc              # boundary conditions unchanged
mu[nmeasure] += H_bc.T @ bc
sigma ~ prior_sigma
y[nmeasure] ~ Normal(mu, eps)
```

**Key invariant**: The outer and inner footprints are produced by the LPDM on different grids. The masking of the outer domain (zeroing inner cells) ensures no double-counting of emissions. The inner basis is generated independently at the inner resolution. The two state vectors (`x_outer`, `x_inner`) have different dimensions (`outer_region` vs `inner_region`) and independent priors. The BC term is unchanged from the current model.

**What PR #359 gets wrong vs this sketch**:

- It uses the outer basis (via `apply_fp_basis_functions(fp_x_flux_inner, basis_func=outer_basis)`) rather than a separate inner basis, resulting in `H_inner` with `outer_region` dimensions.
- It computes `mu = (H - H_inner) @ x_outer + H_inner @ x_inner` instead of `H_outer @ x_outer + H_inner @ x_inner` (`H` is already the masked outer H, so the subtraction is double-masking).
- It gives `x_inner` the same `dims="nx"` as `x_outer`, making them indistinguishable in the model coordinates.

---

## File/Function Reference Index<a id="sec8"></a>

| Component | File | Key functions/classes |
|---|---|---|
| Main entry | `hbmcmc/hbmcmc.py:153` | `fixedbasisMCMC` |
| Data retrieval | `inversion_data/get_data.py:155` | `data_processing_surface_notracer` |
| Scenario building | `inversion_data/scenario.py:7` | `merged_scenario_data` |
| Obs error | `inversion_data/get_data.py:36` | `add_obs_error` |
| Basis wrapper | `basis/_wrapper.py:16` | `basis_functions_wrapper` |
| Basis algorithms | `basis/_functions.py:212,278,347` | `quadtreebasisfunction`, `bucketbasisfunction`, `fixed_outer_regions_basis` |
| `fp×flux` product | `basis/_functions.py:165` | `_mean_fp_times_mean_flux`, `_flux_fp_from_fp_all` |
| H construction | `basis/_helpers.py:9,79` | `fp_sensitivity`, `apply_fp_basis_functions` |
| BC H construction | `basis/_helpers.py:112` | `bc_sensitivity` |
| BasisFunctions class | `basis/basis_functions.py:33,176` | `FluxWeightedBasis.sensitivity` |
| BasisOperator | `basis/operators.py:187,609` | `BucketBasisOperator.sensitivity`, `MultiSourceBucketBasisOperator.sensitivity` |
| Inversion inputs | `inversion_inputs.py:222` | `make_inv_inputs` |
| Legacy inputs | `hbmcmc/hbmcmc.py:69` | `make_inv_inputs_legacy` |
| PyMC entry | `hbmcmc/inversion_pymc.py:847` | `inferpymc` |
| Model builder | `hbmcmc/inversion_pymc.py:519,657,779` | `build_inferpymc_model_legacy`, `build_inferpymc_model_components`, `build_inferpymc_model` |
| Model components | `models/components.py` | `add_linear_component`, `add_offset_component`, `add_inferpymc_likelihood_component` |
| Legacy postprocessing | `hbmcmc/inversion_pymc.py:1061` | `inferpymc_postprocessouts` |
| New postprocessing | `postprocessing/inversion_output.py:215` | `InversionOutput` |
| Filtering | `filters.py:134` | `filtering` |


## Updated timeline<a id="sec9"></a>

Updated timeline based on current status (#370 Stages A–C closed, Stage D in PR #389, Stage E optional; #360 has #376 and #383 still open) and your June/April deadlines:

- [x] Apr 14–18: finish #370 critical path
  - Prioritize review/merge of PR #389 (Stage D / issue #374).
  - Freeze new model-path changes until Stage D is merged (to avoid rework on legacy inferpymc path).
  - Treat #375 as non-blocking follow-up (defer unless needed for bugs/docs).
- [ ] Apr 18–30: CO2 multi-sector “running” milestone (not necessarily released)
  - Build directly on merged Stage D dataset-first model path.
  - Focus scope on runtime success + scientific sanity checks (not full packaging/release polish).
  - Parallel track: external code/API updates needed for CO2 multi-sector wiring.
- [ ] May 1–15: multi-sector hardening for June release
  - Stabilization pass: regression tests, edge-case fixes, output compatibility checks, docs updates needed for release readiness.
  - Keep model-architecture churn minimal; prioritize reliability.
- [ ] May 1–20: #360 structural blockers for 6km
  - Complete #376 (fixedbasisMCMC output cleanup) to reduce coupling before 6km integration.
  - Start/continue #383 (BasisFunctions in postprocessing) with fallback preserved.
- [ ] May 15–31: 6km inner/outer inversion implementation on new model path
  - Implement 6km integration only on Stage D builder path (not legacy path).
  - Land in small slices: forward-model/data structure → basis/H split → PyMC dual-component integration.
  - Keep postprocessing incremental with compatibility mode while #383 finalizes.
- [ ] Jun 1–15: 6km finalization + release prep
  - Scientific validation campaign (real-data runs), regression lock, docs/changelog, release checklist.
  - Ensure both deliverables are release-ready by June:
    - multi-sector inversion release
    - 6km final release
- Jun 15–30: buffer window
  - Reserved for late defects, release-candidate feedback, and any #375 cleanup that becomes necessary.

Key timeline change from previous plan: because PR #389 is already open, the best path is to pull 6km and multi-sector work onto the Stage D builder immediately after merge, instead of extending legacy inferpymc paths.
