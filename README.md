# hydrogen-markets-balancing

Code for a study of the balancing regimes being designed for European hydrogen transmission networks, seen from the side of the shipper. It follows *Towards European hydrogen market design: Perspectives from transmission system operators* (Saretta, Raheli and Kazempour, Energy Policy, 2027; [doi:10.1016/j.enpol.2026.115634](https://doi.org/10.1016/j.enpol.2026.115634), [arXiv:2603.26451](https://arxiv.org/abs/2603.26451)).

## Regimes

Each operator decides how much of the system linepack flexibility is designated to individual users and how much is kept as a shared buffer. Four proposals are studied.

| Zone | Design | Source |
| --- | --- | --- |
| Netherlands | designated flexibility for every user | Hynetwork terms and conditions |
| Denmark | designated share pro rata to booked capacity, rest shared | Energinet proposal (2024) |
| Belgium | tolerance zone per balancing group, surcharge outside it | CREG draft study (2026) |
| Germany | shared linepack; causers pay, helpers are paid | Bundesnetzagentur, WasABi |

All four are early designs, and several details are still open.

## Status

Work in progress. The model in `src/` is an early draft and will change.

## Usage

Requires [uv](https://docs.astral.sh/uv/), which installs Python 3.13 and the dependencies. Models are written in [linopy](https://linopy.readthedocs.io/) and solved with the open-source [HiGHS](https://highs.dev/) solver.

```bash
uv sync
uv run python main.py
```

Settings live in `config/` ([Hydra](https://hydra.cc/)) and can be overridden on the command line, for example `uv run python main.py model.timesteps=168`. Each run writes its configuration, log and model file to `outputs/`.

## Licence

MIT. See [LICENSE](LICENSE).
