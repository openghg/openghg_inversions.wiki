# Modern RHIME inversion pipeline plan for `openghg_inversions`

Prepared from the uploaded `flexible-inversions-refactor.md`, the current `devel` branch, the
existing `#370` refactor sequence, and the follow-up design issues around component reconstruction
and output generation. This revision updates the previous plan to use the RHIME naming, keeps
`InversionOutput` as the modern output name, and treats `hbmcmc` as the legacy pathway.

## 1. Current state

### 1.1 What the `#370` refactor achieved

The major PyMC-model construction refactor has moved much of the model graph out of one monolithic
`inferpymc(...)` body. The current runtime path is approximately:

- `hbmcmc.fixedbasisMCMC(...)` still orchestrates the whole production run: config interpretation,
  object-store lookup, filtering, basis application, canonical input construction, PyMC sampling,
  and output creation.
- `inversion_inputs.make_inv_inputs(...)` creates an xarray-first canonical dataset with variables
  such as `H`, `H_bc`, `mf`, `mf_error`, `site_indicator`, `sigma_freq_index`, and `min_error`.
- `hbmcmc.inversion_pymc.build_inferpymc_model(...)` builds the active PyMC model from that
  canonical dataset.
- `openghg_inversions.models.components` contains reusable PyMC graph helpers: linear components,
  sigma, offsets, likelihood, and model-data registration.
- `hbmcmc.inversion_pymc.sample(...)` returns an ArviZ `InferenceData`.
- `hbmcmc.inversion_pymc.inferpymc(...)` remains a compatibility entry point: it builds the modern
  model, samples to `InferenceData`, then adapts the result back to the legacy dict shape expected
  by old post-processing.

This is a useful intermediate state, but it is not yet a good landing zone for new scientific
models. The model construction is more modular, but the pipeline contract is still legacy.

### 1.2 Why `fixedbasisMCMC` is not the right model name

`fixedbasisMCMC` is a historical name. It contrasted a fixed number of basis functions with older
trans-dimensional MCMC work where the number of basis functions was variable. That contrast is no
longer useful for current OpenGHG inversion development.

Use **RHIME** as the model-family name.

In this plan:

- **standard RHIME** means a single primary species and a single flux sector;
- **multi-sector RHIME** means the same broad model form, but with multiple separately optimised
  flux sectors whose modelled-observation contributions are summed;
- `run_rhime(...)` is the modern public Python entry point for standard RHIME;
- `run_rhime_multisector(...)` is the modern public Python entry point for the first multi-sector
  RHIME implementation;
- `build_rhime_model(...)` and `build_rhime_multisector_model(...)` are the corresponding PyMC
  model builders and should live in `openghg_inversions.models`;
- `inferpymc(...)` and `build_inferpymc_model(...)` should be treated as compatibility names, not
  the names used for new development.

### 1.3 The `hbmcmc` submodule

The entire `hbmcmc` submodule should be scheduled for eventual deprecation. It can remain as the
compatibility layer for existing workflows, but new model families should not be implemented by
adding more branches or keyword arguments to `fixedbasisMCMC(...)`.

A practical deprecation rule:

1. keep `fixedbasisMCMC(...)` working for existing production scripts;
2. stop adding new model-family logic to it;
3. route new work through RHIME run functions and model builders;
4. add CLI entry points so batch scripts no longer call internal source files;
5. preserve legacy output generation through `LegacyInversionOutput` and adapters until modern
   PARIS/basic/debug outputs are sufficient.

### 1.4 Basis and output handling

The basis/output refactor under the earlier basis issues is partly complete:

- `BasisFunctions` and `BasisOperator` now exist;
- the basis wrapper can retain richer basis objects and can save DataTree-style artifacts;
- new post-processing can reproduce some legacy output products;
- `fixedbasisMCMC(...)` output handling has been cleaned into stages.

However, post-processing still frequently reconstructs or consumes legacy-shaped arrays. The new
basis objects are not yet the primary post-processing representation. This matters for multi-sector,
CO2/O2 tracer, and high-resolution inner-domain work because all three require more explicit
structure than one flat state-vector dimension.

### 1.5 `InversionOutput`

Keep the name `InversionOutput` for the modern output contract.

The current output object has accumulated legacy assumptions because it needs to support the
`fixedbasisMCMC(...)` path. The clean migration is:

1. introduce `LegacyInversionOutput` for the current legacy-shaped output contract;
2. update the legacy path to use `LegacyInversionOutput` internally;
3. define the modern `InversionOutput` around:
   - `InferenceData`,
   - canonical model inputs,
   - run/model specs,
   - basis objects/operators,
   - component-prepared data needed for reconstruction,
   - output/provenance metadata;
4. keep compatibility aliases only as needed to avoid immediate downstream breakage.

The modern RHIME path should not be built around `xouts`, `sigouts`, `Ytrace`, `YBCtrace`, or other
legacy sampler dictionaries.

### 1.6 PARIS outputs

The PARIS output route currently matters because production outputs are needed. The first useful
target is not to replace every post-processing function. It is to:

- construct a modern `InversionOutput` from RHIME model outputs;
- include sector-specific posterior flux outputs;
- include a total posterior flux trace or summary when sectors share a basis;
- route total outputs through PARIS creation;
- write sector diagnostics separately if the PARIS schema cannot tolerate a `sector` coordinate.

For the first multi-sector implementation, do not block on a perfect sector-aware PARIS schema. A
total PARIS product plus a sector diagnostic NetCDF is acceptable.

## 2. Terminology

Use these terms consistently in new code and docs.

### `source`

`source` is the OpenGHG metadata key used to retrieve flux data. It is essentially free-form and is
required for object-store lookup.

Example: a model sector may use a flux data product retrieved with `source="FF"` or another OpenGHG
source string.

### `sector`

`sector` is the model-level flux component that is optimised separately. It may map one-to-one to an
OpenGHG `source`, but it does not have to be identical to a data-provider sector taxonomy.

For OpenGHG/RHIME modelling purposes, sectors are things like:

- `FF`,
- `GPP`,
- `TER`,
- `Ocean`.

Each sector can have its own prior arguments and its own contribution to the modelled observations.

### `flux`

Prefer `flux` in new code and documentation.

The word `emissions` should only appear when describing legacy config keys, especially the old `.ini`
key `emissions_name`. New config/API surfaces should use `flux_sources`.

### `species`

Use `species` for the primary gas/tracer name used in object-store lookup and file naming.

For example, a standard RHIME run might have `species="co2"`.

### `tracer`

In this group’s terminology, a `tracer` is an additional species used to constrain the inversion. A
tracer inversion normally implies that the forward model for the tracer is linked to the forward
model for the primary species.

Examples:

- CH4 with a C2H6 tracer;
- CO2 with an O2 tracer.

A useful semantic rule is: a tracer has its own observations and sensitivity, but at least some of
its forward-model contribution depends on flux-sector state variables from the primary-species
model. This may need refinement for O2, but it is the right design starting point.

### `basis functions`

The term `basis functions` is entrenched in the project, even though these are best thought of as a
linear projection or dimension-reduction operator. The modern architecture should make the operator
explicit through `BasisFunctions` / `BasisOperator`, while preserving the group’s existing
terminology where needed.

## 3. End goal

The long-term goal is a modern inversion framework where `fixedbasisMCMC(...)` is no longer the
conceptual centre of the package.

The package should support:

- standard RHIME: one primary species, one flux sector;
- multi-sector RHIME: one primary species, multiple flux sectors;
- linked tracer RHIME: a primary species with one or more linked tracer species;
- isotope/tracer-ratio inversions;
- high-resolution inner-domain inversions;
- flexible model configuration without adding new keyword arguments to `fixedbasisMCMC(...)`;
- model construction from canonical xarray datasets and explicit model specs;
- sampling that returns `InferenceData` as the primary result;
- post-processing that consumes canonical inputs, basis objects, model specs, and `InferenceData`;
- sector- and tracer-aware PARIS outputs;
- reproducible pipelines where data gathering, basis application, model specification, sampling
  options, and post-processing settings can be serialised and re-run.

The following architecture is a target boundary map rather than a final class design:

```text
config file / Python API / CLI
        |
        v
RhimeRunSpec
        |
        +--> DataPlan
        |       raw object-store lookup, observation filtering, flux source lookup
        |
        +--> BasisPlan
        |       basis objects, basis operators, domain definitions
        |
        +--> ModelSpec
        |       species, sectors, priors, tracer coupling, likelihood options
        |
        +--> OutputSpec
        |       PARIS/basic/debug outputs, diagnostics, run-bundle options
        |
        v
PreparedInversionRun
        |
        +--> canonical physical inputs       xarray.Dataset or DatasetTree
        +--> basis objects/operators         BasisFunctions / BasisOperator
        +--> component-prepared data         e.g. sigma alignment indices
        +--> metadata and provenance
        |
        v
BuiltModel + model manifest
        |
        v
InferenceData
        |
        v
InversionOutput / PARIS outputs / saved run bundle
```

The important part is not the exact names of every class. The important part is the separation of
responsibility.

## 4. Design boundaries and how the milestones reach them

### 4.1 Data gathering versus model-component preparation

There is a real seam between inversion input gathering and model component construction.

Data gathering should own:

- object-store lookup;
- observation retrieval;
- flux source retrieval;
- boundary-condition retrieval;
- filtering;
- physical alignment of observations, footprints, fluxes, and boundary conditions;
- applying basis operators to flux/sensitivity inputs.

Model-component preparation should own arrays that are created because a specific model component
needs them. The clearest example is sigma:

- raw observations and site identifiers are data-preparation concerns;
- sigma grouping choices are model-spec concerns;
- `sigma_freq_index` and aligned indexing data are sigma-component preparation concerns;
- the PyMC sigma graph should consume prepared sigma data;
- post-processing should be able to reconstruct `sigma_aligned` from the trace and the prepared
  sigma data without requiring a large `pm.Deterministic` in every run.

This is the key lesson from issue `#397`: component functions are useful, but function-only
components make it hard to re-use internal calculations. The right direction is not necessarily a
large class hierarchy immediately. The first step can be narrow:

```python
sigma_data = prepare_sigma_component_data(inv_inputs, sigma_spec)
sigma_vars = add_sigma_component(model, sigma_data, ...)
sigma_aligned = reconstruct_sigma_aligned(idata, sigma_data)
```

Later, this can become a small component protocol:

```python
class ModelComponent:
    def prepare_data(...): ...
    def add_to_pymc(...): ...
    def reconstruct(...): ...
```

This helps PyMC and non-PyMC workflows because the setup steps before graph construction are often
universal.

### 4.2 Mathematical model spec versus PyMC execution strategy

The model spec should describe the mathematical model, not the exact PyMC implementation.

For multi-sector RHIME with shared basis functions, the mathematical model is:

```text
mu = sum_sector H_sector @ x_sector
```

There are multiple valid PyMC execution strategies for the same model:

1. loop over sectors and create separate `x_<sector>` variables;
2. use a single `x(sector, region)` latent and tensor contraction;
3. stack `sector` and `region` using `xr.DataArray.stack` and use one flat state vector;
4. use `array_ops.concat_gather_data_arrays`, `concat_gather_datasets`, or `concat_gather_datatree`
   for ragged/non-shared dimensions where `.concat` / `.stack` would create padded NaNs;
5. use a custom PyTensor operation for a more compact or faster graph.

The choice between these is an implementation strategy. It should not leak into the public
`RhimeModelSpec`.

For milestone 1, implement the robust/simple path first and leave the execution-strategy seam
visible. The simple path can loop over sectors or use a rectangular shared-basis `sector, region`
array. The optimisation path can use stacking or gather-concat later without changing the model
spec.

### 4.3 Shared versus non-shared basis functions

The first multi-sector RHIME implementation should assume shared basis functions across sectors.

That assumption matters because it makes the state space rectangular:

```text
x(sector, region)
H(sector, nmeasure, region)
mu_sector(sector, nmeasure)
mu(nmeasure) = sum_sector(mu_sector)
```

or, after stacking:

```text
state = sector × region
x(state)
H(nmeasure, state)
mu(nmeasure) = H @ x
```

This is also the case where constructing the total posterior flux is straightforward: reconstruct
each sector on the same region/grid basis and sum across `sector`.

Future non-shared-basis support is different. Each sector may have its own region coordinate and its
own `BasisFunctions` object. The input representation should then be a mapping like:

```text
sector -> SectorBasisInputs(H, basis, prior, coords)
```

The execution strategy can flatten those separate state vectors into one state dimension through a
concat/gather operation. The existing `array_ops` gather-concat helpers are directly relevant here:
they already avoid the common xarray failure mode where `xr.concat` or `.stack` produces padded NaNs
for ragged coordinates and then requires manual dropping.

The key requirement for milestone 1 is not to implement full non-shared basis support. It is to avoid
designing the shared-basis case in a way that prevents it.

### 4.4 Why milestone 2 is high-resolution RHIME, not CO2/O2

The high-resolution / 6 km model is the second milestone because it is time-critical and because it
is the same organisational failure mode as previous custom-model branches: someone needs a custom
model quickly, a branch diverges, and it never merges cleanly.

This does not mean the CO2/O2 tracer work should wait for milestone 2 to finish completely. The end
of milestone 1 should already provide the pattern needed for both:

- a modern run function;
- a modern CLI route;
- model builders in `openghg_inversions.models`;
- explicit run/model/output specs;
- prepared inputs that can be inspected before PyMC construction;
- component-prepared data independent of PyMC graph creation;
- modern `InversionOutput`;
- a documented extension boundary.

Milestone 2 then uses that pattern for the 6 km case and hardens the extension template so the CO2/O2
work can proceed in parallel.

## 5. Milestones

### [Milestone 1: RHIME pipeline and multi-sector tracer bullet](https://github.com/openghg/openghg_inversions/milestone/9)

**Purpose:** create the modern pathway that future model variants can use.

This milestone should be treated as the immediate Codex-ready milestone. It is not a full
architecture rewrite. It is a tracer bullet through the new architecture.

#### Scope

- Add `run_rhime(...)`.
- Add `run_rhime_multisector(...)`.
- Add a CLI entry point for RHIME runs.
- Add `build_rhime_model(...)` and `build_rhime_multisector_model(...)` under
  `openghg_inversions.models`.
- Add lightweight RHIME run/model/output specs.
- Route multiple flux sources and per-sector priors.
- Implement shared-basis multi-sector RHIME.
- Preserve sector outputs and create total outputs.
- Get enough PARIS output support for total outputs.
- Add `LegacyInversionOutput` and start modernising `InversionOutput`.
- Extract the first component-preparation seam using sigma as the test case.
- Document that `hbmcmc` and `fixedbasisMCMC` are legacy pathways.

#### Non-goals

- Full config-system redesign.
- Full component class hierarchy.
- Full non-shared-basis support.
- Full CO2/O2 tracer coupling.
- Full 6 km model.
- Removing `fixedbasisMCMC`.

#### Suggested implementation order

1. Add `models/rhime.py` with `build_rhime_model(...)` delegating to current component logic.
2. Add `pipelines/rhime.py` or similar with `run_rhime(...)`.
3. Add CLI entry point using the same run function.
4. Add `LegacyInversionOutput` and isolate the current legacy output path.
5. Add minimal `RhimeRunSpec`, `RhimeModelSpec`, `SectorSpec`, and output settings.
6. Add multi-sector input preparation with shared basis functions.
7. Add `build_rhime_multisector_model(...)`.
8. Add sector-aware `InversionOutput` methods and total flux reconstruction.
9. Route total outputs through PARIS creation.
10. Add the sigma component-preparation/reconstruction seam.
11. Add docs and smoke tests.

#### Codex handoff prompt

```text
You are working in openghg_inversions.

Implement milestone 1 of the modern RHIME inversion pathway.

Main goals:
- add run_rhime and run_rhime_multisector public functions;
- add build_rhime_model and build_rhime_multisector_model under openghg_inversions.models;
- add a console-script CLI entry point so users do not call hbmcmc/run_hbmcmc.py directly;
- keep fixedbasisMCMC working but treat it as legacy;
- introduce LegacyInversionOutput for the old output contract and reserve InversionOutput for the
  modern RHIME result;
- implement a shared-basis multi-sector RHIME prototype with per-sector priors and sector-aware
  outputs;
- add a narrow sigma component data-preparation/reconstruction seam.

Constraints:
- do not add new model-family logic to fixedbasisMCMC;
- do not remove existing legacy APIs;
- prefer flux_sources in new config/API examples;
- keep inferpymc/build_inferpymc_model only as compatibility names;
- use xarray dims/coords explicitly;
- write focused tests and run the available lint/type/test commands.
```

### [Milestone 2: high-resolution RHIME and parallel extension hooks](https://github.com/openghg/openghg_inversions/milestone/10)

**Purpose:** implement the 6 km / high-resolution case on the modern pathway and harden the extension
pattern before another custom branch diverges.

#### Scope

- Add explicit inner/outer domain specs.
- Prepare high-resolution inputs without hiding domain structure.
- Add a high-resolution RHIME model builder that composes inner and outer linear components.
- Preserve inner-domain posterior flux outputs.
- Produce the outputs needed for the June deliverable.
- Add a short developer guide showing how new model variants should be added.
- Identify what is already sufficient for CO2/O2 tracer work and what remains blocked.

#### Non-goals

- Full CO2/O2 linked tracer inversion.
- General arbitrary nested-domain framework.
- Full replacement of all legacy post-processing.

#### Suggested implementation order

1. Define an `InnerDomainSpec` or equivalent.
2. Build a prepared high-resolution input object that exposes inner and outer sensitivities/basis
   objects.
3. Add `build_rhime_inner_domain_model(...)` under `openghg_inversions.models`.
4. Add `run_rhime_inner_domain(...)` or a clearly named high-resolution run function.
5. Add output reconstruction for inner and outer domains.
6. Add minimal production output required for the 6 km deliverable.
7. Write the extension-template developer guide.
8. Add a small note showing how the CO2/O2 tracer model should build on the same pattern.

#### Codex handoff prompt

```text
You are working in openghg_inversions after milestone 1 of the RHIME pathway.

Implement the high-resolution / 6 km RHIME path without adding custom model logic to hbmcmc.

Main goals:
- define an explicit inner/outer-domain run/model spec;
- prepare canonical inputs that retain separate inner and outer sensitivity/basis structures;
- add a model builder in openghg_inversions.models that composes inner and outer linear components;
- add a run function and CLI route consistent with run_rhime;
- write outputs that preserve inner-domain posterior flux diagnostics and production outputs needed
  for the June deliverable;
- document the extension pattern so CO2/O2 tracer work can proceed in parallel.

Constraints:
- keep high-resolution data-loading rules out of generic PyMC components;
- keep model builders separate from data preparation;
- do not add this path to fixedbasisMCMC;
- use the same InversionOutput/PreparedInversionRun pattern as milestone 1.
```

### [Milestone 3: linked CO2/O2 tracer inversion](https://github.com/openghg/openghg_inversions/milestone/11)

**Purpose:** add the linked primary-species/tracer model needed for CO2/O2 work.

#### Scope

- Add primary-species/tracer specs.
- Represent oxidation-ratio or conversion-factor coupling by sector.
- Prepare species/tracer-specific sensitivity and observation data.
- Use shared sector states where scientifically appropriate.
- Add tracer-specific likelihood terms.
- Produce tracer-aware outputs.

#### Initial model form

A first linked model can use:

```text
x_sector(region)                         # one state per flux sector
mu_co2(nmeasure_co2) = sum_sector H_co2_sector @ x_sector
mu_o2(nmeasure_o2)  = sum_sector r_sector * H_o2_sector @ x_sector
```

where `r_sector` encodes the fixed conversion/oxidation relationship and sign convention.

The key requirement is that the latent state is not duplicated independently for CO2 and O2 when the
science says both should constrain the same sector state.

### [Milestone 4: component reconstruction and serialisable run bundles](https://github.com/openghg/openghg_inversions/milestone/12)

**Purpose:** make the design robust enough for post-processing, non-PyMC workflows, and reproducible
experiments.

#### Scope

- Generalise the sigma data-preparation seam.
- Add a small model-component protocol or equivalent.
- Reconstruct derived variables from `InferenceData` and model data.
- Save a run bundle containing specs, canonical inputs, basis metadata, component-prepared data,
  package versions, sampling settings, and output settings.
- Reproduce post-processing from a run bundle without re-reading raw object-store data.

### [Milestone 5: deprecate `hbmcmc` and legacy names](https://github.com/openghg/openghg_inversions/milestone/13)

**Purpose:** reduce maintenance burden after modern RHIME paths cover production needs.

#### Scope

- Audit public and semi-public `hbmcmc` functions.
- Classify functions as keep, wrap, deprecate, or remove.
- Add deprecation warnings after migration paths exist.
- Retire `inferpymc` as the conceptual model-builder name.
- Move docs and examples to RHIME APIs and CLI.
- Remove legacy adapters only on an agreed release timeline.
