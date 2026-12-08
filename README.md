# Aries

Aries is a Rust workspace exploring constraint-programming techniques for automated planning and scheduling.
Its core is the `aries-solver` crate (`solver/Cargo.toml`: "The Aries constraint programming solver for discrete
optimization."). The solver mixes techniques from constraint programming, SAT and SMT: finite-domain variables,
literals over variable bounds, explanation and clause learning, and native optional variables whose presence in a
solution is decided by a literal (`solver/README.md`). On top of the solver sit a disjunctive-scheduling CLI, a family
of PDDL/HDDL planning crates, a MiniZinc (FlattenZinc) interface, a `unified-planning` Python integration served over
gRPC, and benchmarking utilities. A small Elixir control plane (`paas/`, app `:aries_paas`, `paas/mix.exs`) wraps the
preserved `aries-plan` binary without rewriting the planner (`paas/README.md`).

The project originates with Arthur Bit-Monnot and the upstream repository at github.com/plaans/aries. This checkout is
github.com/seanchatmangpt/aries on branch `master`; `FORWARD_DEPLOYMENT.md` records that the upstream README,
authorship, license and governance statements remain authoritative.

## Getting started

Requirements: a Rust toolchain. The `paas/` sub-project additionally needs Elixir ~> 1.18 and a built `ggen` binary.
Python tooling is managed with `uv` (`pyproject.toml` declares `requires-python = ">=3.14"`; the UP plugin's
dependencies are in `planning/unified/requirements.txt`). Benchmark problems are Git LFS objects (`.gitattributes`
routes `*.zip` through LFS), so run `git lfs pull` before the `ci` recipes. External PDDL/HDDL domains are not tracked;
`planning/ext/init.sh` clones `tyr-ipc-domains` and `ipc2020-domains` into `planning/ext/pddl` and `planning/ext/hddl`.

### Building the workspace

The workspace (`Cargo.toml`, `resolver = "2"`) has 19 members. The exact build and test invocations used by CI are in
`.github/workflows/aries.yml`: workspace unit tests with `--all-targets`, repeated with the `aries-solver/i64` and
`aries-solver/i128` integer-width features; `--profile ci` builds of the `aries_fzn` and `pddl-parser` binaries (the
latter through `just ci-pddl-parse-all`); and a `--release` build of the `up-server` gRPC binary that is packaged for
PyPI. `planning/engine/README.md` also documents a global install of the `ape` CLI from `planning/engine/`.

Running the scheduling CLI once built (`examples/scheduling/README.md`; that README writes the third path as
`instances/flexible/...`, assuming the working directory is `examples/scheduling/`, and names the first two instances
with a `.txt` extension although the tracked files are `.osp` and `.jsp`):

```sh
./target/release/scheduler openshop examples/scheduling/instances/openshop/taillard/tai04_04_01.osp
./target/release/scheduler jobshop examples/scheduling/instances/jobshop/la01.jsp
./target/release/scheduler flexible examples/scheduling/instances/flexible/hu/edata/la01.fjs
./target/release/ape --help
```

Solver examples live in `solver/examples/` (`sudoku`, `nqueens`, `knapsack`, `ilp`, `sat`, `orienteering`);
`solver/README.md` walks through a small makespan model built on `aries_solver::prelude::*`.

### Justfile recipes (`justfile`)

The justfile sets `dotenv-load`, so `.env` at the repository root (PYTHONPATH entries for the UP plugin and submodule,
`UP_ARIES_DEV=true`, `MZN_SOLVER_PATH=aries_fzn/share`) is loaded for every recipe.

| Recipe | Purpose |
|---|---|
| `just ci` | Runs `ci-up-solve`, `ci-up-val`, `ci-ipc`, `ci-warm-up` in sequence |
| `just up-solve <problem>` / `just up-export <problem>` | Solve or dump one UP test case via `planning/unified/scripts/cli.py` |
| `just ipc-solve +<problems>` | Run `ci/ipc.py` on specific IPC problems (sets `ARIES_UP_ASSUME_REALS_ARE_INTS=true`) |
| `just fzn-build`, `just minizinc +args` | Build `aries_fzn`, copy it to `aries_fzn/share`, invoke MiniZinc with `--solver aries` |
| `just ci-pddl-parse-all` | Parse every `instance-1.*ddl` under `planning/ext/pddl` with the `pddl-parser` binary |
| `just ci-ape-val-opt`, `just ci-ape-solve` | Validate and optimise plans; check the problems listed in `ci/problems.toml` |
| `just bench-jsp`, `just bench-fjs` | Run `scheduler` with the `perf` profile over the instance lists in `benches.jsp` / `benches.fjs` (neither list file is tracked at HEAD, so both recipes need one supplied locally) |
| `just samply <bin> +args` | Profile a binary with samply |

### unified-planning integration

`planning/unified/plugin/` packages `up-aries`, which exposes the `aries`, `aries-opt` and `aries-val` engines to the
[`unified-planning`](https://github.com/aiplan4eu/unified-planning) library (classical, numeric over integers, temporal
and hierarchical planning; see `planning/unified/plugin/README.md`). Released versions ship platform binaries on PyPI
(`pip install up-aries`). For development, `source planning/unified/dev.env` sets `UP_ARIES_DEV=true` so the plugin
rebuilds the `up-server` gRPC binary from source. The `unified-planning` repository is a git submodule at
`planning/unified/deps/unified-planning`; the protobuf definition is `planning/grpc/api/src/unified_planning.proto`.
At this commit `planning/unified/plugin/up_aries/bin/` holds only `__init__.py`; platform binaries are release
artefacts, not tracked files.

### MiniZinc interface

`aries_fzn` (`aries_fzn/README.md`) solves FlattenZinc models. Add `aries_fzn/share` to `MZN_SOLVER_PATH` so MiniZinc
discovers `share/aries.msc`, then `minizinc --solver aries aries_fzn/examples/nqueens.mzn -D n=8`.

## Workspace crates

Package names below are the `name` fields of each `Cargo.toml`; the `Binary` column lists `[[bin]]` targets.

| Directory | Package | Binary | Role |
|---|---|---|---|
| `solver/` | `aries-solver` 0.6.0 | - | CP solver library: `core`, `model`, `solver`, `reasoners`, `backtrack`, `collections`, `lang`, `prelude` |
| `examples/scheduling/` | `aries_scheduling` | `scheduler` | CLI for jobshop, openshop and flexible jobshop; instances under `examples/scheduling/instances/` |
| `examples/sat/` | `aries_sat` | `aries-sat` | Minimal SAT solver on the `aries-solver` clause engine |
| `examples/smt/`, `examples/gg/`, `examples/knapsack/` | `aries_smt`, `aries_gg`, `aries_knapsack` | `gg`, `aries-knapsack` | Further solver examples (SMT integration tests, a forward-search PDDL planner, knapsack) |
| `aries_fzn/` | `aries_fzn` | - | Experimental MiniZinc / FlattenZinc interface |
| `planning/engine/` | `aries-plan-engine` | `ape` | APE: PDDL parsing, plan validation, plan optimisation, domain repair (`planning/engine/README.md`) |
| `planning/planx/` | `planx` | `pddl-parser` | Planning model and PDDL parser; `find_domain_of` domain-file conventions |
| `planning/timelines/` | `aries-timelines` | - | Overlay on `aries-solver` exposing tasks, conditions and effects for planning and scheduling |
| `planning/planning/` | `aries_planning` | - | Chronicle-based planning model (`chronicles`, `classical`, `legacy`, `parsing`) |
| `planning/planners/` | `aries_planners` | `planning-domain`, `aries-plan`, `aries-pddl-parser` | PDDL/HDDL planner CLI; the bedrock of the planning research until 2025, now deprecated in favour of APE |
| `planning/validator/` | `aries_plan_validator` | - | Plan validator (`validate_upf`) covering most UP features |
| `planning/grpc/api/`, `planning/grpc/server/` | `unified_planning`, `aries_grpc_server` | `up-server` | Protobuf bindings and the gRPC server used by the UP plugin (`planning/grpc/README.md`) |
| `utils/env_param/` | `aries-env-param` | - | `EnvParam`: solver parameters overridable through environment variables |
| `utils/datalog/` | `aries-datalog` | `grounding_benchmark` | Minimal Datalog engine designed for grounding planning problems |
| `bench/data/`, `bench/bench/` | `aries-bench-data`, `aries-bench` | `aries-bench` | Standard benchmark-result format and a CLI to aggregate, tabulate and plot results (`bench/README.md`) |

`paas/` is an Elixir/Mix project outside the Cargo workspace: Ash resources, an AshR2RML pipeline and a Reactor with a
single DO edge (`AriesPaaS.Steps.Actuate`) that shells out to `aries-plan`. `.github/workflows/aries-paas.yml` builds
the `aries-plan` binary, manufactures the public-ontology projection with a pinned `ggen`, then runs the Mix project
with warnings as errors. `paas/ontology/public-capabilities.ttl` defines individuals against SKOS, PROV-O, P-Plan, ODRL,
OWL-Time, QUDT, R2RML and SHACL.

## Documentation

- `doc/` is an mdbook (`doc/book.toml`, title "Aries Documentation"): variables, literals, optional variables,
  resources, SAT reasoning on optionals, and the STN / difference-logic theory (`doc/src/SUMMARY.md`).
- `docs/jira/` holds dated survey, migration and land-or-delete notes (`v26.9.19`, `v26.11.16`, `v26.11.17`).
- `ci/` contains the Python drivers behind the CI jobs: `sat.py`, `scheduling.py`, `gg.py`, `ipc.py`, `ape-solve.py`,
  `ape-val.py`, plus `pddl.sh` and `problems.toml`.
- `planning/scripts/aries_utils` is a `uv` workspace member (distribution `aries-utils`, import package `aries_utils`)
  with APE and validation helpers.

## Contributors

- Arthur Bit-Monnot (@arbimo): main author and maintainer
- Roland Godet (@Shi-Raida): numeric state variables in the automated planner, plan validator
- Nika Beriachvili (@nrealus): assumptions and incremental solving API, explanations
- Titouan Seraud (@titorau): MiniZinc interface (FlattenZinc solver)

The full list is in the upstream repository's contributor graph (github.com/plaans/aries).

## References

Aries is developed in an academic context; the solver and planner are the subject of the following publications.

- Solver core and scheduling
  - Arthur Bit-Monnot. *Enhancing Hybrid CP-SAT Search for Disjunctive Scheduling*, ECAI 2023.
    <https://hal.science/hal-04174800>
  - Arthur Bit-Monnot. *Revisiting Optional Variables in Lazy Clause Generation Solvers for Flexible Scheduling*,
    CP 2026. <https://doi.org/10.4230/LIPIcs.CP.2026.7>
- Automated planning
  - Arthur Bit-Monnot, Roland Godet. *Towards Canonical and Minimal Solutions in a Constraint-based Plan-Space
    Planner*, ECAI 2025. <https://hal.science/hal-05226061>
  - Roland Godet, Arthur Bit-Monnot, Charles Lesire-Cabaniols. *When Quality Matters: Constraint Programming for
    Automated Temporal and Numeric Planning*, ICTAI 2025. <https://hal.science/hal-05376434>
  - Arthur Bit-Monnot. *Experimenting with Lifted Plan-Space Planning as Scheduling: Aries in the 2023 IPC*.
    <https://hal.science/hal-04174737>
  - Nika Beriachvili, Arthur Bit-Monnot. *A Constraint Formulation for Domain Repair with Ground or Lifted Test
    Plans*, ICAPS 2026. <https://hal.science/hal-05581113v2>
  - Roland Godet, Arthur Bit-Monnot. *Chronicles for Representing Hierarchical Planning Problems with Time*,
    ICAPS Hierarchical Planning Workshop (HPlan). <https://hal.science/hal-03690713>

## License

Dual-licensed under either the Apache License, Version 2.0 (`LICENSE-APACHE-2`) or the MIT license (`LICENSE-MIT`) at
your option. Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this
repository by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional
terms or conditions.

## Repository status

| Item | Value | How it was derived |
|---|---|---|
| As-of commit | `b551538a51` | `git rev-parse HEAD` |
| Branch | `master` (remote github.com/seanchatmangpt/aries) | `git branch --show-current` |
| Primary language | Rust: 83651 `.rs` lines over 407 files | `git ls-files '*.rs' \| xargs wc -l` |
| Other source lines | `.py` 3033, `.proto` 932, `.ex`+`.exs` 780, `.yml` 548, `.sh` 113, `.ttl` 42 | `git ls-files '<ext>' \| xargs wc -l` per extension |
| Active source lines | 83651 (`.rs`) | `git ls-files '*.rs' \| xargs wc -l` |
| Tracked files | 1774 | `git ls-files \| wc -l` |
| Last commit | 2026-12-05T21:51:46-08:00, "chore: preserve in-flight work (sweep 2026-12-05)" | `git log -1 --format='%cI %s'` |
| README last changed | 2026-07-18 | `git log -1 --format=%cI -- README.md` |
| Status | active | 2 commits in the 30 days before 2026-12-08: `git log --since='30 days ago' --oneline \| wc -l` |

Evidence for the status word: the most recent commits are dated 2026-12-05 and 2026-11-16, both within 30 days of this
sweep. The repository has 2629 commits since the initial import on 2019-05-22 (`git log --oneline | wc -l`).
