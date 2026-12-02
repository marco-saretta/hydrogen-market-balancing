# Hydrogen market balancing regimes

Repository for the working paper *Know Your Zone: What European Hydrogen Balancing Regimes Mean for Shippers* (working title), prepared for the 23rd International Conference on the European Energy Market ([EEM27](https://eem27.de/), Dresden, September 2027).

It contains the code for a study of the balancing regimes being designed for European hydrogen transmission networks, seen from the side of the shipper.

## Regimes

Hydrogen pipelines hold little linepack, so each operator must decide how to share it among shippers. Four proposals are compared:

- Netherlands (Hynetwork): every shipper has its own designated linepack flexibility and is charged whenever it leaves it.
- Denmark (Energinet): designated shares pro rata to booked capacity, but a shipper outside its share is charged only when the system is out of balance in the same direction.
- Belgium (CREG draft study): a tolerance zone for each balancing group of linked entry and exit points, a surcharge outside it, and stricter measures when system pressure leaves its normal range.
- Germany (Bundesnetzagentur, WasABi): no individual allowance; when the system leaves its green zone, shippers that cause the imbalance pay and those that help are paid.

All four are drafts or early-phase designs, and several details are still open.

## Repository structure

```text
main.py                            entry point
config/                            Hydra settings (model, solver, paths)
src/hydrogen_markets_balancing/
├── data_loader.py                 settings to labelled arrays
├── model.py                       optimisation model (draft)
└── logger.py                      logging
```

## Status

Work in progress. The model in `src/` is an early draft and will change.

## Usage

Requires [uv](https://docs.astral.sh/uv/), which installs Python 3.13 and the dependencies. Models are written in [linopy](https://linopy.readthedocs.io/) and solved with the open-source [HiGHS](https://highs.dev/) solver.

```bash
uv sync
uv run python main.py
```

Settings can be overridden on the command line, for example `uv run python main.py model.timesteps=168`. Each run writes its configuration, log and model file to `outputs/`.

## Authors

- Marco Saretta, Technical University of Denmark and Ramboll Denmark
- Ander Martinez Alonso, Technical University of Denmark

## Licence

MIT. See [LICENSE](LICENSE).
