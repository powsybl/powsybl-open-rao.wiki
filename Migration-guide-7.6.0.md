# Migration guide — OpenRAO 7.6.0

# 🚨 Breaking changes for all users

## RAO Result v2.0

**Since 7.6.0**, and version **2.0** of the RAO result JSON format, `RaoResult` only holds the core result of the optimization: **the remedial actions activated in each state** (network actions, standard range actions and PST range actions).

All other results (computation status, costs, flows, angles, voltages, ...) can be recomputed from the optimal remedial actions. They are now provided as optional [powsybl extensions](https://powsybl.readthedocs.io/projects/powsybl-core/en/stable/) of `RaoResult`, which now implements `Extendable<RaoResult>`. Each RAO implementation only attaches the extensions it can actually fill in.

### New extensions

All in the `com.powsybl.openrao.data.raoresult.api.extension` package:

| Extension (Java class) | JSON name        | Content                                                    |
|------------------------|------------------|------------------------------------------------------------|
| `Metadata`             | `metadata`       | global and per-state computation status, execution details |
| `CostResult`           | `cost-results`   | functional cost of the optimal solution                    |
| `FlowResult`           | `flow-results`   | flows and margins on CNECs                                 |
| `AngleResult`          | `angle-results`  | angles on angle CNECs                                      |
| `VoltageResult`        | `voltage-results`| voltages on voltage CNECs                                  |

### What changed for consumers

The direct accessors of the 7.5.0 `RaoResult` (`getComputationStatus`, `getCost`, `getFlows`, `getMargins`, `getAngles`, `getVoltages`, ...) have been **removed**. Replacement:

| Before (7.5.0)                                   | After (7.6.0)                                              |
|--------------------------------------------------|------------------------------------------------------------|
| `raoResult.getComputationStatus()`               | `raoResult.getExtension(Metadata.class).getComputationStatus()` |
| `raoResult.getCost(instant)`                     | `raoResult.getExtension(CostResult.class).getCost(instant)` |
| `raoResult.getFlows(state, cnec)`                | `raoResult.getExtension(FlowResult.class).getFlows(state, cnec)` |
| `raoResult.getAngles(state, cnec)`               | `raoResult.getExtension(AngleResult.class).getAngles(state, cnec)` |
| `raoResult.getVoltages(state, cnec)`             | `raoResult.getExtension(VoltageResult.class).getVoltages(state, cnec)` |

Convenience default accessors delegating to the extensions (e.g. `getComputationStatus()`) are provided on `RaoResult` but are **deprecated since 7.6.0** — they throw an `OpenRaoException` when the relevant extension is absent. Move to the extensions as soon as possible.

Note that an extension can legitimately be absent (an implementation that cannot compute it simply does not attach it). Always check `raoResult.hasExtension(FooResult.class)` before reading it.

### What changed for custom RAO implementations

- Implement `Extendable<RaoResult>` and attach one extension per result family your implementation produces.
- The old internal result classes of `rao-result-impl` (`FlowCnecResult`, `AngleCnecResult`, `CostResult`, `Elementary*CnecResult`, ...) have been removed; build your results through the extension API. The `rao-result-api` I/O API (`Exporter` / `Importer`) is unchanged, but it now reads and writes the v2.0 format.

### Serialized results

- RAO results are now written in JSON format version **2.0**; files in version 2.0 cannot be read by earlier OpenRAO versions, and older files remain readable.
- Tools parsing the RAO result JSON directly must now read the `metadata`, `cost-results`, `flow-results`, `angle-results` and `voltage-results` top-level sections instead of the previous flat structure.

## MIP solver: SCIP by default, Gurobi supported

The default LP/MIP solver of the range actions linear optimization is now **SCIP** instead of **CBC**.

- Results can differ slightly between solvers (both are exact, but numerical paths differ). If you must preserve the previous behavior, set the solver explicitly:

```java
// keep the previous default (CBC)
raoParameters.getExtension(SearchTreeRaoParameters.class)
    .getRangeActionsOptimizationParameters()
    .getLinearOptimizationSolver()
    .setSolver(Solver.CBC);
```

- **Gurobi** is a new supported solver (`Solver.GUROBI`). Using it requires a Gurobi license. OpenRAO depends on OR-Tools 9.11 which only supports Gurobi 11, so use this version for now.

## RAO provider: a unique "OpenRAO" provider, unified `Rao` API

The providers registered under the names `SearchTreeRao`, `FastRAO` and `TimeCoupledRao` are replaced by a unique provider named **`OpenRAO`**, and the two entry points (`Rao` and `TimeCoupledRao`) have been merged into a single `Rao` API: `Rao.Runner` now accepts a `TimeCoupledRaoInput` directly. `TimeCoupledRao` and `TimeCoupledRaoProvider` are **deprecated since 7.6.0**.

```java
// before
RaoResult result = Rao.find("SearchTreeRao").run(raoInput, raoParameters).join();
TimeCoupledRaoResult tcResult = TimeCoupledRao.find("TimeCoupledRao").run(timeCoupledInput, raoParameters).join();

// after: single-timestamp
RaoResult result = Rao.find("OpenRAO").run(raoInput, raoParameters).join();

// after: time-coupled — same `Rao` entry point
RaoResult result = Rao.find("OpenRAO").run(timeCoupledInput, raoParameters).join();
```

- To call FastRAO, you need to set a FastRAO parameters extension in the RaoParameters from now on. 
- **`TimeCoupledRaoResult` is removed.** A time-coupled run returns a single `RaoResult` over all states of all timestamps: every `State` carries its timestamp (`state.getTimestamp()`, empty for single-timestamp runs), and per-timestamp values are provided through extensions such as `TimeCoupledCostResult` (`getCostResult(timestamp)`, `getCost(instant, timestamp)`, ...).

| Before (7.5.0) | After (7.6.0) |
|---|---|
| `TimeCoupledRaoResult.getIndividualRaoResult(timestamp)` | the single `RaoResult`, filtered by `state.getTimestamp()` |
| `TimeCoupledRaoResult.getCost(instant, timestamp)` / `getFunctionalCost` / `getVirtualCost` | `TimeCoupledCostResult` extension: `getCost(instant, timestamp)` / `getCostResult(timestamp)` |
| `TimeCoupledRaoResult.getGlobalCost(instant)` | `TimeCoupledCostResult` extension: `getCostResult(timestamp)` per timestamp |

## RAO interruption: `RaoStopCondition` replaces `targetEndInstant`

The `run` signatures take a `RaoStopCondition` instead of an `Instant targetEndInstant` (the latter is deprecated). `RaoStopCondition` is a functional interface returning a `RaoInterruptionKind`:

| Kind                         | Meaning                                                            |
|------------------------------|--------------------------------------------------------------------|
| `DO_NOT_STOP`                | run to completion (equivalent of the old default)                  |
| `AS_SOON_AS_RESULTS_AVAILABLE` | stop at the next point where a usable intermediate result exists |
| `AS_SOON_AS_POSSIBLE`        | stop immediately at the next checkpoint; an empty result may be returned |

```java
// before
RaoResult result = rao.run(raoInput, raoParameters, targetEndInstant, reportNode).join();

// after: no early interruption
RaoResult result = new OpenRao().run(raoInput, raoParameters, reportNode, RaoStopCondition.NO_OP).join();

// after: external cancellation
AtomicRaoStopCondition stopCondition = new AtomicRaoStopCondition();
CompletableFuture<RaoResult> future = new OpenRao().run(raoInput, raoParameters, reportNode, stopCondition);
stopCondition.sendStopSignal(RaoInterruptionKind.AS_SOON_AS_RESULTS_AVAILABLE);
```

Rules for custom implementations: a `RaoStopCondition` must be **non-blocking** and must **not throw exceptions**; an uncaught exception aborts the run via `OpenRaoException`.

## RAO algorithms moved to a single module/package

The CASTOR, FastRAO and MARMOT implementation classes have been consolidated: the `search-tree-rao` module content is merged into `rao-impl`, and the algorithm classes (e.g. `Castor`, `FastRao`, `Marmot`, `AutomatonSimulator`, `CastorContingencyScenarios`, ...) now live in `com.powsybl.openrao.raoimpl.algorithms`.

If you imported these implementation classes directly, update your imports. Public entry points (`Rao`, `TimeCoupledRao`, `OpenRao`) are unchanged in location or name apart from the provider-name change above.

## CRAC: `getThresholds()` removed

`getThresholds()` was removed from `FlowCnec`, `AngleCnec` and `VoltageCnec` (deprecated since 7.4.0).

| Before                                   | After                                            |
|------------------------------------------|--------------------------------------------------|
| `cnec.getThresholds()`                   | `cnec.getUpperBound(twoSides, unit)` / `cnec.getLowerBound(twoSides, unit)` |
| `threshold.getValue(Unit)` per threshold | one getter call per (side, bound)                |

## CRAC JSON v2.13

- **`Imax` is no longer allowed** in CRAC files: CNECs must be expressed with PATL/TATL-style upper/lower bounds. Regenerate affected CRAC files.
- **One unit per bound per side**: for a given side and bound (min or max), the value can only be defined in **one** unit. Defining e.g. the min of side 1 in both `AMPERE` and `MEGAWATT` is now rejected.
- Import of CRAC JSON files in previous versions still works.

As a consequence of the related internal rework, the in-memory footprint of a `FlowCnec` is reduced by ~55%.

## CRAC validator module removed

The `crac-util` CRAC validator and its usages in the CIM, CSE, NC and network CRAC creators have been removed. If you relied on this validator from your own code, it is gone: CRAC import no longer runs it, and no replacement API is provided in `crac-util` (the module itself is deleted). The RAO now correctly handles the relevant auto CNECs internally.

## CRAC JSON schema: nested `items` removed

The CRAC JSON schema definitions fixed a structural issue: nested `items` were removed in JSON references. If you consume the published CRAC JSON schemas (e.g. for client-side validation of CRAC files), refresh your copies — validators relying on the previous nested-`items` structure will misbehave.

## Virtualhubs: XSD version 33

The Virtualhubs configuration file importer now uses **version 33** of the Virtualhubs XSD. Upgrade your Virtualhubs configuration files to the v33 format; field names are also exposed as constants in a dedicated class if you process the file yourself.

## Sensitivity analysis: new powsybl-core per-component protocol

OpenRAO now consumes the new powsybl-core (7.5) sensitivity result API with per-component status and completion. Failure handling changes:

- An **incomplete** sensitivity result is rejected.
- A **failing base-case status** fails the computation.
- Contingency exceptions are **recorded** without constructing a synthetic completed result.
- Any **reported component failure invalidates its entire state**, even if other components converged.

Downstream consumers of the RAO reports/results may now see `FAILURE` statuses in situations that previously yielded partial values.

## NC counter trade

Counter trading actions (SSI profile CTRA) are now imported from NC profiles, and `RaoInput` carries a new `ctGlsk` field. NC imports that previously ignored these elements will now produce additional range actions; make sure your downstream handling of imported RAO inputs is not broken by the extra remedial actions, and use the enhanced countertrade range limits handling fixed in #2067.

## RAO parameters version 3.6

RAO parameters are now serialized in version **3.6**. The deserializer only accepts the current version, so **version 3.5 files are rejected** with an `OpenRaoException` ("RaoParameters version '3.5' cannot be deserialized. The only supported version currently is '3.6'"). Update the `"version"` field of your RAO parameters files to `"3.6"`. New in 3.6 (all optional, defaults preserve the previous behavior):

- `pre-solve-parameters` block (CASTOR): `max-preventive-search-tree-depth`, `max-curative-search-tree-depth`, `preventive-solution-usage`, `curative-solution-usage`.
- New `HYBRID` value for the PST model (`pst-model`); the default remains `CONTINUOUS`.

---

# 🔶 Deprecated

| Deprecated | Since | Replacement |
|---|---|---|
| `TimeCoupledRao` (and `TimeCoupledRaoProvider`) | 7.6.0 | the unified `Rao` API, which accepts a `TimeCoupledRaoInput` directly |
| `targetEndInstant` parameter of `Rao.run` / `TimeCoupledRao.run` signatures | 7.6.0 | `RaoStopCondition` (see above) |
| `RaoResult` convenience accessors (`getComputationStatus`, `getCost`, ...) delegating to extensions | 7.6.0 | the corresponding extension (`Metadata`, `CostResult`, ...) |

Deprecated members still work in 7.6.0 but must not be used in new code.

---

# ⚠️ Adaptations (non-breaking)

## Dependencies

- `powsybl-core` is bumped to **7.5.0**, `powsybl-entsoe` to **3.5.0**, `powsybl-open-loadflow` to **3.0.0**.
