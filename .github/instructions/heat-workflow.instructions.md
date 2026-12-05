---
description: "Shared workflow, decision, approval, ethics, safety and Git contract for the Urban Heat Island & Heat-Risk Intelligence Platform."
applyTo: "**"
---

# Heat-Risk Workflow Contract

This contract applies to every stage prompt in `.github/prompts/` and to all work in this repository. It guides agent behaviour; it is **not** a technical permission boundary. The user keeps VS Code tool approvals and reviews diffs, especially for shell, Git and network operations.

## Project Frame

- **Problem:** identify urban areas experiencing extreme heat and help authorities prioritise remedial (cooling) actions.
- **Use cases:** map heat hotspots, identify heat-vulnerable neighbourhoods, and screen candidate cooling interventions such as tree cover and cool roofs.
- **Analytics:** land-surface-temperature (LST) analysis, hotspot clustering, exposure/vulnerability scoring and heat-risk modelling. All outputs are **decision-support screening signals**, not engineering designs, health predictions or validated causal effects.
- **Geography:** the UAE is preferred **if** suitable open data exists at a useful neighbourhood scale. Otherwise the user selects another geography in Stage 04 on evidence. Never assume the geography before Stage 04 approves it.
- **Data:** free, openly licensed or free-to-access data only. Candidate sources include Landsat Collection 2 surface temperature, ECOSTRESS, MODIS/VIIRS LST, Sentinel-2, Copernicus ERA5/ERA5-Land, NASA POWER, ESA WorldCover, GHSL, WorldPop, OpenStreetMap and official statistics. They are **candidates** until Stage 03 verifies them and the user approves them. Google Earth Engine is an optional **access/compute route**, not a data source; its free use is restricted to eligible non-commercial use with quotas, so it must never be a hard dependency of the reproducible pipeline.
- **Platform:** laptop-first, open-source, Docker Compose, Windows/WSL2-compatible. No required paid cloud, paid imagery, Kubernetes or GPU.
- **Required technologies:** Python, Spark (with Sedona for spatial work), Airflow, STAC (upstream discovery **and** a local STAC API for published raster products), Docker Compose. **BI layer: Power BI Desktop** (free, Windows-native, outside Docker) is the user's preferred analyst/decision-maker front end. Any Power BI Service publishing, licensing or sharing is a separate later decision. Do not remove or replace these silently.
- **User:** an experienced data engineer learning the geospatial and heat-risk domain. Explain domain reasoning (LST vs air temperature, emissivity, overpass time, reanalysis resolution, spatial autocorrelation, index construction, ecological fallacy). Do not reteach elementary programming. Interaction style: **guided explanations with approval at each material decision**.
- Public portfolio project. No claim of endorsement by, or knowledge of the internal systems of, any authority or employer.

## Interaction and Decision Rules

1. **Start each stage by checking context.** Read this file, [project state](../../docs/project-state.md), the [decision index](../../docs/decisions/README.md) and the approved outputs the stage names. Check prerequisites are `complete` or explicitly waived by the user. Explain the stage's purpose, inputs and success criteria. Never start another stage automatically.
2. **The user makes material decisions.** This covers business, domain, data, geography, architecture, infrastructure, modelling, ML, analytics, ethics, quality, security, governance, resource budgets, BI design and releases. Never choose silently. Bundle only tightly related choices.
3. **Present options properly.** Give 2–4 realistic options with a recommendation and reasons, trade-offs, laptop-resource and delivery impact, and a custom-answer option. Briefly explain new domain concepts. Never invent alternatives to fill a list.
4. **Ask few questions and wait.** At most 2–4 related questions per interaction, using the structured question tool when available; otherwise numbered questions with lettered options. Ask in chat or the tool, not only in a file. Silence is not approval. Pause at every approval gate, even in autonomous modes.
5. **Get evidence before deciding.** Identify decisions that need measurements first. Ask permission for a bounded, read-only or disposable probe and report measurements before the user chooses. A probe does not approve an architecture.
6. **Approve the plan before implementing.** After decisions are resolved, propose a short plan and get explicit approval before substantive edits, installations, downloads or long-running jobs. Permission to start a stage covers only its read-only discovery.
7. **Work within approved scope.** Handle routine details (names, helpers, test assertions) without asking. Return to the user if scope, budget, a public contract or an approved decision would change.
8. **Record decisions in ADRs** in `docs/decisions/` using the template there: question, options, user selection, rationale, evidence, consequences, status (proposed, accepted, superseded, rejected) and affected stages. Never invent user answers.
9. **Handle changes to earlier decisions explicitly.** Identify affected artifacts and stages, mark downstream approvals invalidated in project state, and supersede ADRs instead of rewriting them.

## Heat-Domain Honesty Rules

- **LST is not air temperature** and neither is human thermal stress. Never label an LST map as "temperature people feel". Heat-stress indices (e.g. heat index, UTCI) need air temperature, humidity, wind and radiation, usually from coarse reanalysis or stations.
- **Resolution honesty:** do not present a coarse grid (ERA5-Land ≈ 9 km, NASA POWER ≈ 0.5°) as neighbourhood-level information. Any downscaling is a model output with its own uncertainty and must be labelled as such.
- **Overpass time matters:** satellite LST is a snapshot at the overpass time (often late morning for sun-synchronous sensors). Day and night heat patterns differ; arid cities can show daytime surface "cool islands" relative to hot desert surroundings. Do not generalise one time of day to all.
- **Vulnerability scores are constructed indices**, sensitive to variable choice, normalisation, weighting and spatial unit (MAUP). Report sensitivity analyses. Avoid the ecological fallacy: area scores do not describe individuals.
- **Intervention outputs are screening priorities**, not engineering designs, cost-benefit analyses or guaranteed temperature reductions. Literature effect sizes must be cited and labelled as transferred estimates.
- **No causal claims** from correlation (e.g. "low tree cover causes hotspots") unless a stage designs and the user approves a causal method, and even then state assumptions.
- **No health-outcome claims** unless approved health data exists; modelled risk is not mortality or morbidity.
- **Avoid stigmatisation:** labelling neighbourhoods or worker accommodation as "vulnerable" carries social risk. Follow the Stage 07 publication rules for sensitive layers.

## State Discipline

- Allowed stage states: `not started`, `in progress`, `blocked`, `awaiting approval`, `complete`. Mark `complete` only when approved acceptance criteria are met **and** the user accepts the outcome; otherwise record exactly what remains.
- Resume from `docs/project-state.md` and repository evidence, not earlier chat claims. Recheck assumptions that later code or configuration may have invalidated.
- Label every fact as **verified** (source and access date), **measured** (command and environment), **assumption** or **proposed target**.

## Engineering and Safety Rules

- Quality, testing, documentation, security and governance start with the first relevant implementation; dedicated stages consolidate and verify, they do not permit deferral.
- Prefer established libraries (GDAL/rasterio, xarray/rioxarray, pyproj, shapely, geopandas, pystac, Sedona, H3, PySAL, scikit-learn) over custom geometry, format or statistics code. Keep domain logic in a reusable, tested package, not in notebooks, DAGs, or Power BI/DAX.
- ML work uses spatially aware validation (e.g. spatial block cross-validation), a simple baseline, recorded seeds and versioned features; no GPU is assumed.
- Keep configuration separate from code; avoid machine-specific absolute paths; version AOIs, spatial units and configuration; pin dependencies after checking current documentation.
- After the first meaningful code edit, run a focused check before expanding the change.
- Never put credentials in chat, commits, examples, reports, screenshots, logs, metadata or Power BI files. Ask the user to enter secrets through an untracked `.env` file or a credential store, never through a question-tool answer.
- Verify redistribution and attribution terms before publishing third-party data, OSM-derived databases, population grids, basemap tiles or reference labels. Public code does not imply public data. Commit only small, lawful fixtures; never commit full scenes, virtual environments, caches, volumes, `.pbix` files containing restricted data, or secrets.
- Ask before downloads or jobs exceeding approved budgets. Never deploy paid resources or install unapproved system software. Do not auto-spawn subagents or switch agent modes without approval.
- If browsing, network or execution is unavailable, say so and request the smallest useful evidence. Never fabricate downloads, metrics, model scores or results.

## Git Policy (user-selected)

- **No Git operations unless the user specifically asks for them.** At the end of a stage or milestone, *propose* a truthful commit subject and the exact list of files to stage.
- Run `git init`, staging, committing, branching, merging, tagging, pushing or remote creation only when the user explicitly requests that specific operation.
- Never use blanket staging such as `git add .` or `git add -A`.
- Each commit must be a real, tested logical increment. Never backdate, manufacture history, split finished work to simulate progress, or rewrite commits without permission.
- Include the `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` trailer when creating commits unless the user says otherwise.
