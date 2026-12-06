# CARLA DQN Driving Agent

A deep Q-learning (DQN) agent that learns to drive in the [CARLA](https://carla.org) simulator without colliding and while staying in its lane. The agent sees only the front camera and chooses between steering left, straight or right.

## Features

- Double DQN with a target network, replay memory and an optional dueling head
- Observations are 4 stacked grayscale camera frames, so the network can see motion
- Reward for speed, distance driven and lane centring, with penalties for collisions, lane crossings and jerky steering
- Random weather and optional traffic (other cars) during training
- Evaluation on fixed-seed episodes, reporting collision rate, lane invasions and distance
- All settings in one YAML file, with command-line overrides

## Setup

1. Install and start a CARLA 0.9.x simulator (the default config expects it on `localhost:2000`).
2. Create a Python 3.8 to 3.10 environment and install the project:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

Set the `carla` version in `requirements.txt` and `pyproject.toml` to match your simulator.

## Usage

Check the connection, camera and sensors:

```bash
python scripts/sensor_demo.py --seconds 10
```

Train (models are saved to `models/`, logs to `logs/<run>/`):

```bash
python scripts/train.py --config configs/default.yaml
```

Evaluate a trained model (the report is written to `results/`):

```bash
python scripts/evaluate.py --model models/<run>-best.keras --episodes 20
```

Any setting can be overridden from the command line:

```bash
python scripts/train.py --set training.episodes=200 --set env.n_npc_vehicles=20
```

## Project structure

| Path | What it is |
|------|------------|
| `configs/default.yaml` | All hyperparameters and settings |
| `scripts/` | `train.py`, `evaluate.py`, `sensor_demo.py` |
| `src/carla_dqn/environment.py` | CARLA environment: reset, step, sensors |
| `src/carla_dqn/agent.py`, `models.py`, `replay_buffer.py` | DQN agent, networks and replay memory |
| `src/carla_dqn/reward.py` | Reward function |
| `src/carla_dqn/training.py`, `evaluation.py`, `metrics.py` | Training loop, evaluation and metrics |
| `tests/` | Unit tests that need no simulator |
| `docs/architecture.md` | How the pieces fit together |

## Tests

```bash
pytest
```

## Credits

Inspired by Sentdex's "Self-driving cars with Carla and Python" tutorial series.
