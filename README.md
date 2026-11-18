# snake-on-pygame

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-1f425f.svg)](https://www.python.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Successor: snake-arena](https://img.shields.io/badge/RL%20Successor-voaneves%2Fsnake--arena-brightgreen.svg)](https://github.com/voaneves/snake-arena) [![Status: Classic](https://img.shields.io/badge/Status-Classic%20%2F%20Legacy-lightgrey.svg)](https://github.com/voaneves/snake-on-pygame/commits/master)

> **Looking for Reinforcement Learning & AI agents on Snake?**  
> Check out the modern successor: **[voaneves/snake-arena](https://github.com/voaneves/snake-arena)** — a reproducible **Keras 3 + TensorFlow** benchmark comparing **14 RL algorithms** (DQN, PPO, MuZero, AlphaZero, DreamerV3, Rainbow, A2C, ACER, ACKTR, and more) in a unified environment with 1,383 pytest test cases and 25 Colab/Kaggle notebooks.  
> Built by **Victor Neves** — [GitHub Profile](https://github.com/voaneves) · [Portfolio (voaneves.com)](https://voaneves.com)

<p align="center">
  <img src="resources/images/snake_logo.png" alt="snake-on-pygame logo" />
</p>

Classic Snake game built with Pygame, playable by humans (with difficulty levels and a 10-game benchmark leaderboard) and controllable by RL agents via a Gym-like Python API.

## Table of Contents

* [1. Getting Started (Human Players)](#getting-started-human)
  * [1.1. Prerequisites](#prerequisites)
  * [1.2. Installing](#installing)
  * [1.3. Playing](#playing)
* [2. Getting Started (AI Agents)](#getting-started-ai)
  * [2.1. Environment API](#environment-api)
  * [2.2. Example Usage](#example-usage)
  * [2.3. Modern RL Successor (`snake-arena`) & Legacy `colab-rl`](#modern-rl-successor)
* [3. Contributing](#contributing)
* [4. License](#license)
* [5. Acknowledgments](#acknowledgments)

## 1. Getting Started (Human Players) <a name="getting-started-human"></a>

Play the game locally and compare your score against the repository leaderboard in [resources/scores.json](resources/scores.json).

### 1.1. Prerequisites <a name="prerequisites"></a>

- **Python 3.8+** (uses f-strings; Python 3.6+ syntax minimum)
- Dependencies declared in [`setup.py`](setup.py): `pygame`, `numpy`, and `pandas`

Install dependencies directly with `pip`:

```bash
pip install pygame numpy pandas
```

### 1.2. Installing <a name="installing"></a>

Clone the repository:

```bash
git clone https://github.com/voaneves/snake-on-pygame.git
cd snake-on-pygame
```

Or download it as a ZIP directly from GitHub (`Code` → `Download ZIP`).

![Download repo](resources/gifs/download_repo.gif)

### 1.3. Playing <a name="playing"></a>

From the repository root, run:

```bash
python snake.py
```

The Pygame GUI lets you choose between **PLAY** (single match), **BENCHMARK** (10 consecutive matches recording mean score and steps), and **LEADERBOARDS**, with three difficulty speeds (`EASY`, `MEDIUM`, `HARD`).

<p align="center">
  <img src="resources/gifs/gameplay.gif" alt="Single-player gameplay example" />
</p>

In **BENCHMARK** mode, your 10-game average score and step count can be saved locally to [resources/scores.json](resources/scores.json). Feel free to open a pull request or issue with your benchmark result.

## 2. Getting Started (AI Agents) <a name="getting-started-ai"></a>

`snake.py` exposes a `Game` class with a Gym-inspired `reset()` / `step(action)` / `render()` interface that works with any Python RL framework.

> For full training pipelines, vectorized/headless benchmarks, and 14 modern Keras 3 algorithms, use **[voaneves/snake-arena](https://github.com/voaneves/snake-arena)**.

### 2.1. Environment API <a name="environment-api"></a>

Useful attributes on `Game(player="ROBOT", ...)`:

- `game.nb_actions` — `5` (absolute actions: left, right, up, down, idle) or `3` when `relative_pos=True` (left, forward, right)
- `game.action_space` — equals `game.nb_actions`
- `game.observation_space` — `np.empty(shape=(board_size**2,))`
- `game.food_pos` — current `[x, y]` food coordinates
- `game.steps` — steps elapsed in the current episode
- `game.snake.length` — current snake length (starts at `3`)

Core methods:

```python
state = game.reset()                        # Reset episode and return initial board matrix
state = game.state()                        # Current (board_size, board_size) numpy array
state, reward, done, info = game.step(act)  # Advance one step (info is currently None)
game.render()                               # Optional: render the current state in Pygame
```

### 2.2. Example Usage <a name="example-usage"></a>

Run from the repository root (so `from snake import Game` resolves `snake.py`):

```python
import random
from snake import Game

game = Game(
    player="ROBOT",
    board_size=10,
    local_state=False,
    relative_pos=False,
)

for episode in range(5):
    state = game.reset()
    while not game.game_over:
        action = random.randrange(game.nb_actions)  # Replace with your agent's policy
        next_state, reward, done, info = game.step(action)
        # agent.train(state, action, reward, next_state, done)
        state = next_state
```

### 2.3. Modern RL Successor (`snake-arena`) & Legacy `colab-rl` <a name="modern-rl-successor"></a>

- **Recommended (Active):** **[voaneves/snake-arena](https://github.com/voaneves/snake-arena)** — Reproducible benchmark of 14 RL algorithms in Keras 3 + TensorFlow with 1,383 automated test cases and 25 Colab/Kaggle notebooks.
- **Legacy Archive (2020–2023):** **[voaneves/colab-rl](https://github.com/voaneves/colab-rl)** — Older TensorFlow/Keras notebook collection (`run_dqn.py`) originally built around `snake-on-pygame`.

<p align="center">
  <img src="resources/gifs/dqn_gameplay.gif" alt="Trained DQN agent gameplay on a 10x10 board" />
</p>

## 3. Contributing <a name="contributing"></a>

Contributions, bug fixes, and benchmark score PRs to [resources/scores.json](resources/scores.json) are welcome! Please open an issue or pull request in [`voaneves/snake-on-pygame`](https://github.com/voaneves/snake-on-pygame).

## 4. License <a name="license"></a>

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 5. Acknowledgments <a name="acknowledgments"></a>

* [@farizrahman4u](https://github.com/farizrahman4u) — For his [qlearning4k](https://github.com/farizrahman4u/qlearning4k) snake code, used as the initial base of this repository.
* [@chuyangliu](https://github.com/chuyangliu) — For his snake implementation that inspired the relative action mode.

---

More projects by **Victor Neves**: [github.com/voaneves](https://github.com/voaneves) · [voaneves.com](https://voaneves.com) · [LinkedIn](https://www.linkedin.com/in/voaneves/)
