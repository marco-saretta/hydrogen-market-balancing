# hydrogen-markets-balancing

Optimisation models for comparing the balancing regimes proposed for European hydrogen transmission networks, seen from the side of the shipper.

This repository is the quantitative follow-up to *Towards European hydrogen market design: Perspectives from transmission system operators* (Saretta, Raheli and Kazempour, Energy Policy, 2027; [doi:10.1016/j.enpol.2026.115634](https://doi.org/10.1016/j.enpol.2026.115634), [arXiv:2603.26451](https://arxiv.org/abs/2603.26451)). The question is simple to state: a shipper that injects or withdraws hydrogen in Belgium, Denmark, Germany or the Netherlands, when does it pay for an imbalance, how much, and how far does that depend on what other shippers do?

## Balancing regimes

Hydrogen pipelines hold little linepack, so each operator must decide how the system linepack flexibility (SLF) is shared. Part of it can be designated to individual users as an allowance (designated linepack flexibility, DLF). The rest can be kept as a common buffer, managed with helper and causer roles as in natural gas.

| | Netherlands | Denmark | Belgium | Germany |
| --- | --- | --- | --- | --- |
| Source | Hynetwork terms and conditions | Energinet proposal (2024) | CREG draft study (2026) | Bundesnetzagentur, WasABi |
| Design | full DLF | hybrid | tolerance per balancing group | shared (non-DLF) |
| Individual allowance | yes | pro rata to booked capacity | pro rata to booked capacity | none |
| Consequence depends on other users | no | yes | partly | yes |
| Helpers rewarded | no | no | possibly | yes |
| Balancing responsibility | shipper | network user | group of linked entry and exit points | balancing group |
| Main enforcement | instructions, forced trade | cut-off, then costs | surcharge, instructions, valve closure | balancing energy costs or penalty |

In short:

- **Full DLF.** A user that leaves its allowance faces consequences whatever the system does.
- **Hybrid.** A user is charged only when it is outside its allowance, in the same direction as the system, and the system is outside the SLF.
- **Tolerance per balancing group.** A surcharge applies whenever a group leaves its tolerance zone, and measures escalate when the system pressure leaves the normal zone. Groups cannot be netted against each other.
- **Shared.** There is no allowance. When the system leaves the green zone, causers pay on their whole position and helpers are paid.

All four are early-phase designs, and several details are still open.

## Status

Early stage. The model builds player, node and system positions over time, bounds node positions by capacity and the system position by linepack, and solves with a placeholder objective. Settlement rules and the shipper decision problem are not implemented yet.

## Getting started

Requires Python 3.13 (Hydra 1.3 does not run on 3.14) and [uv](https://docs.astral.sh/uv/). Models are written in [linopy](https://linopy.readthedocs.io/) and solved with [HiGHS](https://highs.dev/), which `uv sync` installs; no licence is needed.

```bash
uv sync                  # create .venv and install the package
uv run python main.py    # build and solve the model
```

Each run writes its resolved configuration, log and `model.lp` to `outputs/<date>/<time>/`.

## Configuration

Settings are managed with [Hydra](https://hydra.cc/) under `config/`:

| File | Contents |
| --- | --- |
| `model/default.yaml` | time steps, nodes and capacity bounds, linepack bounds, players and their nominations |
| `solver/highs.yaml` | default solver; options are passed directly to HiGHS |
| `solver/gurobi.yaml` | optional; needs `uv add gurobipy` and a licence, then `solver=gurobi` |
| `paths/default.yaml` | output locations |

Any value can be overridden on the command line:

```bash
uv run python main.py model.timesteps=168 solver.options.time_limit=60
```

## Layout

```text
main.py                          entry point
config/                          Hydra configuration
src/hydrogen_markets_balancing/
├── data_loader.py               configuration to labelled arrays (time, node, player)
├── model.py                     linopy model
└── logger.py                    console and file logging
```

## Licence

MIT. See [LICENSE](LICENSE).
