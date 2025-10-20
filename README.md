
# drl-smartcity-optimizer

**Smart City Infrastructure Optimization Using Deep Reinforcement Learning**

[![CI](https://img.shields.io/github/actions/workflow/status/kyle-wang/drl-smartcity-optimizer/ci.yml)]()
[![Docs](https://img.shields.io/github/actions/workflow/status/kyle-wang/drl-smartcity-optimizer/docs.yml?label=docs)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A reproducible research framework for multi-domain smart-city control: adaptive traffic signals, demand-response energy grids, water distribution pressure control, and waste collection routing—powered by **multi-agent DRL**, **graph neural networks**, and a **digital twin** simulator.

## ✨ Highlights
- **Multi-domain envs**: `traffic`, `energy_grid`, `water`, `waste` with coupled dynamics.- **Multi-agent DRL**: MAPPO, QMIX, and DQN baselines + centralized value functions.- **Graph encoders**: GNN-based policy/value nets with node/edge features.- **Multi-objective reward**: latency–energy cost–pressure violations–emissions with Pareto analysis.- **Digital twin loop**: ingest live-like telemetry; playback or accelerated sim.- **Portfolio coordinator**: cross-domain budget & constraint allocator.- **Reproducibility**: configs, seeds, CI, tests, and experiment registry.

## 📦 Install
```bash
# Option A: Docker
make docker-build && make docker-run

# Option B: Local (Python 3.10+)
python -m venv .venv && source .venv/bin/activate
pip install -e .[dev]
```

## 🚀 Quickstart
```bash
# Validate sample data schemas
python -m sc_drl.data.validators --traffic data/samples/traffic_edges.csv --energy data/samples/energy_nodes.csv

# Train MAPPO for traffic signals on a 5x5 grid network
python -m sc_drl.trainers.train_mappo --config configs/traffic_mappo.yaml

# Evaluate policy on coupled traffic+energy scenario with emissions constraint
python -m sc_drl.trainers.evaluate --config configs/coupled_eval.yaml --export outputs/schedule.csv
```

## 🧠 Problem & State/Action
- **Traffic**: junction-phase actions; state = queue lengths, delays, neighbors, time-of-day.- **Energy**: substation setpoints and DR signals; state = node load, prices, renewables forecast.- **Water**: pump/valve actions; state = pressures, flows, storage levels, demand forecast.- **Waste**: routing decisions; state = bin fill-levels, trip times, vehicle SOC.

See [docs/RL_FORMULATION.md](docs/RL_FORMULATION.md).

## 📊 Datasets
- Use schemas in `data/schema/`. Small samples included under `data/samples/`.- Synthetic generators in notebooks for benchmarking.

## 🔎 Evaluation
- KPIs: avg travel time, queue length, SAIDI proxy, energy cost, CO₂, pressure violations, service coverage, SLA breaches.- Stress: incident injections, demand spikes, sensor dropouts, price shock scenarios.- Details in [docs/EVALUATION.md](docs/EVALUATION.md).

## 🌐 Minimal API & Dashboard
- Start API: `uvicorn sc_drl.app.api_server:app --reload`
- Dashboard: `python -m sc_drl.app.dashboard`

## 🛡️ Reliability
- Unit tests: `pytest -q`.- CI: lint, type-check, tests.

## 📚 Citation
See [CITATION.cff](CITATION.cff).

## 📄 License
MIT — see [LICENSE](LICENSE).
