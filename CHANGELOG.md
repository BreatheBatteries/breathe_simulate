# Changelog

## [2.19.0] - 28/12/2026

### Added

- Projects hold your batteries and runs. Save a battery with `save_battery(project, name, base_battery, design)`, list, copy and delete them, and run one with `run_sim(..., project=..., battery=...)`; design values you pass change it for that run. `add_batteries_from_design_space` saves a battery for every point of a design space. Record a run in a project with `project=` and `run_name=` on `run_sim` or `run_ageing_sim`; `run_kpi` runs are recorded in their project. `list_project_runs` lists a project's runs, `download_project_runs` saves them (settings, KPIs and time series) as parquet files, and `load_project_runs` loads them into pandas.
- Save a changed size as a virtual format and reuse it: `save_virtual_format("tall_21700", "molicel_p45b", height_mm=75)`, then `designs=[{"format": "virtual_format/tall_21700"}]`. List and delete them with `list_virtual_formats` and `delete_virtual_format`.
- Change a battery's size in a design, like any other parameter: e.g. `designs=[{"designName": "longer", "length_mm": 300}]`. Cuboid cells take `length_mm`, `width_mm` and `thickness_mm`; cylindrical cells `diameter_mm`, `height_mm` and `innerDiameter_mm`; both take `housingThickness_mm`.
- Library batteries and components have readable names: `get_display_name("molicel_p45b")` gives "Molicel P45B", and `get_batteries(display_names=True)` lists each battery with its name. Ids are still what you pass to calls.
- `run_kpi(..., wait=False)` returns a job, like `run_sim`. `job.errors()` says why a job's simulations failed, grouped by reason. `get_eqm_kpis(...).sensitivities()` gives the sensitivity numbers as a table.
- Read a Discover project's results from Python: `get_project_results(project)` returns the project's results table, one row per virtual battery. `save_project_results` saves it to a parquet file, for very large projects.
- `project_results_download_link(project)` gives a link that downloads a project's full results file without signing in. It works once, for 24 hours.
- `list_kpis` now shows the result columns each KPI produces.
- Jobs: `run_sim(..., wait=False)` and `run_ageing_sim(..., wait=False)` return a `Job` with `status()`, `wait()` and `results()`, so you can start a simulation and collect it later. `get_job(id)` picks a job up again, and `list_jobs()` lists your recent ones.
- Artifacts: `list_artifacts`, `request_artifact`, `artifact_status` and `download_artifact` list, request and download the files a project can produce, such as time series.

### Changed

- Results and plots use clearer labels: sentence case with the unit in square brackets, e.g. "Gravimetric energy density [Wh/kg]", "Cathode thickness [µm]". Design inputs are unchanged. The old labels still work for looking up a row or column until 2.19.0, with a warning naming the new one.
- The SDK now connects to `https://api.breathebatteries.com` by default. You will be asked to log in once more. The previous address still works if you set it as `API_URL`.
- A format's housing material can be spelled `"aluminium"` or `"aluminum"`, `"pouch foil"` or `"pouch_foil"`, in any case; it is sent as the name the model stores.
- Project results now include every KPI output by default, one `<kpi name>__<output>` column each. Pass `columns="narrow"` for just the columns Discover's Explore page shows. Just after new results the full table can take a few minutes to be ready; the SDK waits for it. For large projects use `save_project_results`, which writes the file straight to disk.
- `pyarrow` is now installed with the package.

### Fixed

- `create_baseline_battery` refuses a component that isn't an existing library part (an inline definition, a misspelt name or a part of the wrong category) with a clear error, instead of saving a battery that fails later.
- Changing the format of an aluminium or pouch battery no longer fails with `Invalid material`.
- `download_designs` with no designs (just the base battery) no longer fails with `TypeError`.
- Logging in now uses the `API_URL` set in your `.env` file. You will be asked to log in once more.

## [2.17.0] - 28/11/2026

### Changed

- `ecm_options(use_cell_voltage_limits=False)` now needs both `upper_voltage_cutoff_V` and `lower_voltage_cutoff_V`, and raises an error if either is missing. If you don't need a custom window, leave `use_cell_voltage_limits=True` (the default): the ECM fit then uses your design's own voltage limits, the same as Breathe Discover's ECM KPIs.

## [2.16.0] - 14/11/2026

### Fixed

- ECM generation now fits the ECM against the same physics model `run_sim` uses for the cell, and holds the cell at each temperature of `temp_grid_degC` throughout the fit under isothermal fitting conditions.

### Removed

- `ecm_options` no longer accepts `heatTransferCoefficient`, `ambientTemperature_degC` or `initialTemperature_degC`; passing them raises a `TypeError`. Set the fit temperatures with `temp_grid_degC`. The `heatTransferCoefficient` setting of `run_sim` and `run_ageing_sim` is unchanged.

### Changed

- MATLAB parameter sets from `save_mat` record `ecmParams.meta.modelVersion` as `>=v1.0.0` (the Breathe Simulate ECM block versions they work with) and `modelParameterisationVersion` as `ECM_2RC_v6` (for a 2nd order fit). If your code checks for `_v5`, accept `_v6` too.

## [2.15.1] - 07/11/2026

### Fixed

- `compare_designs()` now works on batch results (from `run_sim` with a list of starting conditions). Batch results share the same KPIs in every simulation, so it draws one chart, and `"radar"` is supported too.
- You can pass a list of designs to `get_kpis`, `get_normalized_kpis`, `plot_radar` and `compare_designs`, on single and batch results. `get_normalized_kpis("My design")` works, with the Baseline as its first column. If a design name isn't found, the error lists the designs that are available.
- `compare_designs(designs=[...])` adds the Baseline when your list leaves it out, since every comparison is made against it.

### Changed

- Six KPIs now have readable names in KPI tables, comparison charts and the sensitivity heatmap: **Specific Heat Capacity [kJ/kg/K]**, **Thermal Conductivity In-plane [W/m/K]**, **Thermal Conductivity Through-plane [W/m/K]**, **Price [USD]**, **Price [USD/kWh]** and **Price [USD/kg]**. If your code looks these up by their old names (for example `kpis.loc["price_usd"]`), use the new names.

### Added

- A **Results** page in the API reference documents the results objects returned by `get_eqm_kpis`, `run_sim` and `run_ageing_sim`, with fuller descriptions of their methods. The `Cycler` step-builder methods and `enable_notebook_plotly` are documented too.
- Corrected spelling and wording in the example notebooks, and fixed text that didn't match the code.

## [2.15.0] - 05/11/2026

### Added

- Simulation results now show the design each run actually used: `results.design_parameters` lists the resolved N/P ratio, voltage limits and the anode and cathode porosity, thickness and loadings for every design. For example, if you set `NPratio` and a thicker cathode, you can read off the anode thickness that results.
- Run a Discover project's KPIs from Python. `list_kpis(project)` shows the KPIs the project defines and their settings; `run_kpi(project, kpi, ...)` runs one on a cell (with design changes) or on a Discover virtual battery and returns the results per design. Results are not saved to the project.
- Customers with a Breathe Discover account can find, create and edit their Discover projects from Python: `list_projects`, `get_project`, `create_project`, `update_project`, plus `list_design_spaces` and `list_kpi_sets` to see what can be linked. Look projects up by name or uuid. See the new example "Discover projects".

## [2.14.0] - 02/11/2026

### Added

- `save_mat()` on ECM results writes the fitted equivalent circuit model as a MATLAB `.mat` file for the Breathe Simulate ECM blocks. Load the file in MATLAB and set the block parameter `p` to `ecmParams`. An ECM fitted at an aged state records that state in the file.

## [2.13.0] - 02/11/2026

### Added

- `model.get_job_result(uuid)` picks up a running or finished simulation again by its job id, for example after a timeout, Ctrl-C or a kernel restart. It returns the raw result dict, not a results object. Pass `wait=False` to check once without waiting.

### Changed

- `run_sim` and `run_ageing_sim` now print the job id when they submit a simulation.
- `run_sim` and `run_ageing_sim` stop waiting after 20 minutes by default. The simulation keeps running, and the error tells you how to fetch it with `get_job_result`. For longer runs, such as long ageing campaigns, pass `timeout=datetime.timedelta(hours=2)` or `timeout=None` to wait without a limit.
- Pressing Ctrl-C while waiting prints the job id so you can fetch the result later.

## [2.12.0] - 28/10/2026

### Changed

- `preserveNpRatio` has been removed. Design values are now applied as given and the N/P ratio is recalculated from the electrode loadings. To keep a particular N/P ratio, set `NPratio`: the anode is set from the cathode, or the cathode from the anode if your design sets the anode thickness or loading. A design that still sets `preserveNpRatio` raises an error.
- `make_manufacturing_variations`: `preserve_np_ratio` is replaced by `np_ratio`. Pass a value to give every sample that N/P ratio; leave it out and the N/P ratio follows from the sampled electrodes.

### Added

- `np_adjusted` on simulation results names the electrode that was changed to meet `NPratio`, for each design that sets it.

### Fixed

- `get_eqm_kpis` now checks designs before sending them, as `run_sim` does, so typos and removed keys raise an error straight away.

## [2.11.0] - 27/10/2026

### Added

- Resolve a DCIR pulse finely with `Cycler.dcir(..., pulse_period_s=0.05)`: the solver period of the pulse step can be between 0.01 and 1 s. Left out, the pulse is solved at about one hundredth of its duration (a 10 s pulse at 0.1 s), and the rests stay at 1 s.

  ```python
  cycler_dict = cycler.dcir(I_app=-1.0, t_dur=10.0, t_rest_before=5.0, t_rest_after=100.0, V_min=2.5, V_max=4.2, pulse_period_s=0.05)
  ```

### Changed

- The time series in `run_sim` results now follows the steps of your protocol instead of one even grid over the whole run.
  - Each step keeps its own samples, so a short step between long ones keeps its resolution.

## [2.10.1] - 12/10/2026

### Fixed

- When a simulation fails, the error now tells you why. You get `Job <id> failed:` followed by the reason from the simulation service, for example a format that couldn't be found, instead of a generic "Unknown satus waiting for job" message.

## [2.10.0] - 09/10/2026

### Added

- Start a simulation from a known hysteresis state with `run_sim(initialHysteresis=...)`: `-1` for a cell that was last discharged, `+1` for one that was last charged, `0` for the mean open-circuit voltage, or anything in between for a cell that has partly relaxed. Combined with `initialSoC` it sets the resting voltage the simulation starts from; combined with `initialVoltage` it decides which branch of the OCV that voltage is read on, and therefore the state of charge the cell starts at. Pass a list to sweep several states in one call. See the new example notebook *Initial state and hysteresis*.

### Changed

- `initialVoltageOcvType` is deprecated in favour of `initialHysteresis` (`charge` / `mean` / `discharge` corresponds to `+1` / `0` / `-1`). Existing calls keep working.

## [2.9.0] - 09/10/2026

### Added

- Customers that have a Breathe Discover account can simulate a Discover virtual battery with `run_sim`: pass `virtual_battery_uuid` instead of `base_battery`. The virtual battery's own design is simulated, design changes included, together with its unmodified baseline cell as `"Baseline"`. In the results, the virtual battery's entry is named by its uuid. You need access to a Discover project the virtual battery belongs to and to the design components it uses. It can't be combined with `designs` or `formats`.

  ```python
  vb = api.get_virtual_battery("6b1f0a52-4f0e-4c1d-9a8e-3c2f6d7e8a90")
  results = api.run_sim(virtual_battery_uuid=vb["uuid"], cycler=cycler, initialSoC=1.0)
  ```

## [2.7.0] - 15/09/2026

### Added

- Pulse heating for cold cells: `generate_pulse_heating_lut` gives the largest zero-mean current pulse a cell can take at each state of charge and temperature without breaching its voltage cutoffs, its anode plating threshold or its cathode ceiling. Choose the pulse frequency and the limits, and get back a table you can inspect with `to_dataframe()` and `plot()`.
- `Cycler.pulse_heating` flies that table in a simulation. The amplitude follows the cell's own state of charge and temperature as it warms, so the applied current rises as the cell's resistance falls. The run stops at a target temperature or after a set duration.
- `generate_resistance_vs_frequency` shows how total cell resistance falls as the pulse frequency rises, from the DC value down towards the high-frequency floor. This is the reason pulse heating runs fast: the double layer shunts the charge-transfer path, leaving more headroom for a larger amplitude within the same voltage limits. Requires a cell with a fitted double layer.


## [2.5.4] - 24/08/2026

### Fixed

- Design parameters are checked before a simulation is sent. An unsupported key in a `run_sim` design used to fail part-way through with an unhelpful error; it now raises straight away, listing the supported design parameters and suggesting the intended one when it looks like a typo.
- The ageing state can be written the way `get_aged_ocv` spells it — `LAMPE`, `LAMNE`, `LLI`, in any capitalisation — inside a design dict. It is read as `lampe`/`lamne`/`lli` with a warning, rather than failing the simulation.
- `aluminumThickness_um` is accepted and read as `aluminiumThickness_um`, the name the simulation uses. The cell parameter list now shows the correct spelling.
- `separatorPorosity` removed from the cell parameter list. It was listed as a design parameter, but separator porosity comes from the cell's separator component and could never be applied to a design.

## [2.5.3] - 19/08/2026

### Changed

- Example notebook ECM Generation: truncated the thermal constants output.

## [2.5.2] - 18/08/2026

### Changed

- Example notebook ECM Generation updated: denser fit grids and new comparison plots.

## [2.5.1] - 16/08/2026

First published release containing the 2.5.0 changes below. No package changes beyond the release itself.

## [2.5.0] - 14/08/2026

### Added

- ECM generation: `generate_ecm` fits an equivalent circuit model (1, 2 or 3 RC pairs) to any cell design and returns look-up tables over SoC, temperature and C-rate, plus OCV curves and thermal constants. Configure the fit with `ecm_options`, inspect it with `to_dataframe()` and `plot_parameters()`, and round-trip it with `save()`/`load()`.
- Aged-cell ECMs: `run_ageing_sim(..., ecm=True)` fits the ECM at the end-of-campaign aged state, available as `result.ecm`. Compare against a fresh fit to see how the circuit parameters drift with degradation.
- Example notebook ECM Generation walks through a fresh fit and a fresh versus aged comparison.

### Changed

- Queued `run_sim` jobs no longer have a client-side time limit, matching `run_ageing_sim`.

## [2.3.0] - 06/08/2026

### Added

- `capacityVariationPercent` design knob on `run_sim` (-5 to +5): cell-to-cell capacity variation, matching the Simulink block parameter. See the cell parameter list and the run_sim docstring.
- Cell-to-cell capacity variation section in the Manufacturing Variability example notebook.

## [2.2.0] - 29/07/2026

### Added

- Degradation simulation: `run_ageing_sim` runs cycle-by-cycle ageing campaigns (baseline RPT, N ageing cycles, RPT, repeat) on degradation-calibrated cells, with SEI growth, lithium plating and mechanical damage mechanisms.
- `AgeingCycler` builds the ageing protocol: CC-CV cycling in voltage and/or SoC windows, calendar storage, fully custom cycles, and drive cycles from CSV with per-leg ambient temperatures and voltage/SoC guards.
- Power as an input alongside current: CSV power profiles (`type="power"`), power control arrays, and command strings in watts.
- `RptCycler` builds the check-up: user-defined capacity checks, HPPC-style DCIR pulse maps, configurable rests and conditioning, and an optional dedicated DVA cycle.
- `describe()`, `template()`, `preview()` and `plot_preview()` on both builders.
- Campaign controls: RPT cadence, stop criteria (SoH, DCIR, energy throughput, time, max cycles), SoC reference (latest RPT or beginning of life), phased schedules, and thermal controls matching `run_sim`.
- End-of-campaign performance test: any `run_sim` cycler executed on the aged cell, returned in `run_sim`'s format.
- `AgeingSimulationResults`: per-RPT, per-capacity-check, per-pulse and per-cycle tables, a labelled campaign timeseries with step filtering, DVA/ICA curves, fast-charge time over life (`charge_time_soc_window`) with an opt-in per-cycle charge analysis, the LLI split between SEI and plating, the per-cycle minimum anode potential, and plots for each.
- `get_operating_window(base_battery)`: the enforced limits for both simulation families, with an explicit answer when a cell has no degradation model.
- Calibration validity windows enforced on everything that runs. Campaigns outside the fitted range are rejected up front.
- Example notebook series: a first campaign, protocol design, results analysis, and performance testing fresh and aged cells.

##  [2.1.5] - 23/06/2026

### Fixed

- typo in example notebook

##  [2.1.4] - 23/06/2026

### Added

- `isothermal` flag on `run_sim`  runs the dynamic simulation at constant cell temperature (held at `initialTemperature_degC`, no self-heating or ambient exchange). Applies to every run in a batch sweep and is recorded in `input_parameters`.
- `electrodeArea_cm2` (cathode plate area) and `anodeCathodeAreaRatio` (anode/cathode coating-area ratio) exposed as read-only outputs in `get_design_parameters`. If passed back inside a design they are dropped with a guidance warning, they are geometry-derived, not settable knobs.

### Changed

- `heatTransferCoefficient` upper bound removed (was 1000 W/m²/K); any value `>= 0` is now accepted. Lower bound unchanged.

## [2.1.0] - 28/03/2026

### Added

- optional dynamic-analysis controls for anode potential, temperature, and SoC / voltage-based step profiles

## [2.0.1] - 19/03/2026

### Changed

- updated the registration link in the README

## [2.0.0] - 18/03/2026

### Changed

- `breathe_design` is now called `breathe_simulate`

## [1.8.1] - 03/03/2026

### Added

- deprecation warning for `breathe_design` which is now moving to `breathe_simulate`

## [1.8.0] - 25/02/2026

### Added

- Optional `initialVoltageOcvType` argument to `run_sim` to control how initial SOC for simulations is determined when using the `initialVoltage` argument

## [1.7.0] - 11/02/2026

### Added

- optional parameter`heatCapacity_kJkgK` to `run_api` to pass heat capacity to api

### Fixed

- Ensure DCIR values are positive

## [1.6.0] - 05/02/2026

### Changed

- significant improvements in simulation speed and flexibility

## [1.5.0] - 13/01/2026

### Added

- More flexible dynamic simulation with custom experiments and drive cycles

## [1.4.0] - 02/01/2026

### Added

- `run_sim` function now accepts initial voltage or SoC

## [1.3.3] - 10/12/2025

## Changed

- Renaming of variable names in dynamic results
  Available variables:
  Time [s]
  Voltage [V]
  Negative electrode potential [V]
  Positive electrode potential [V]
  Open-circuit voltage [V]
  Negative electrode open-circuit potential [V]
  Positive electrode open-circuit potential [V]
  Cell temperature [°C]
  SoC
  Negative electrode state of charge
  Positive electrode state of charge
  Current [A]
  Heat generation total [W]

## [1.3.2] - 03/12/2025

### Fixed

- Download design with no designs now completes successfully and downloads the Baseline design

## [1.3.1] - 03/12/2025

### Added

- `heatTransferCoefficient` parameter to dynamic simulations for better thermal control

## [1.3.0] - 01/12/2025

### Changed

- Improved performance of simulation functions

## [1.2.3] - 26/11/2025

### Changed

- changed some material names to lower case for consistency

## [1.2.2] - 17/11/2025

### Removed

- the example code from the README. The notebooks provide examples of how to use the API.

## [1.2.1] - 14/11/2025

### Added

- Added additional information to error messages, to help debugging/bug hunting

### Changed

- Update readme with details of sign up form to register for api access

## [1.2.0] - 13/11/2025

### Changed

- reduce minimum python version from `3.11` to `3.9`

### Fixed

- Bug that prevented `DCIR` simulations from running

## [1.1.0] - 02/10/2025

### Added

- Progress bar to show simulation progress
- Examples and utilities for performing Monte Carlo explorations of design variations. See the example notebook `10 Manufacturing Variability.ipynb`

### Removed

- Incorrect cell and link in the example notebook `01 Getting Started.ipynb`

## [1.0.2] - 25/09/2025

### Fixed

- Fixed possible timeout when running a large number of simulations at once

## [1.0.0] - 16/09/2025

- Breathe Simulate is released.
