---
title: "Solving a Maze with Q-Learning and a Deep Q-Network"
excerpt: "ECE 653 course project, University of Miami<br/>Two reinforcement learning agents that learn the shortest route through a maze, one with a table and one with a neural network, and a study of when each one fails.<br/><img src='/images/projects/rl-maze/value-maps.png' alt='Learned value of every maze cell for both agents' style='max-width:420px;width:100%;margin-top:0.5em'>"
collection: projects
permalink: /projects/rl-maze/
---

**ECE 653: Neural Networks** · University of Miami · Prof. Mingzhe Chen<br>
Individual project · [Code on GitHub](https://github.com/williamchansantos/rlmaze)

<figure>
  <img src="/images/projects/rl-maze/value-maps.png" alt="Learned value and chosen move in every cell for both agents, next to the exact solution" style="max-width:760px">
  <figcaption>What each agent learned in one training run, next to the exact solution. Numbers are the estimated future return from each cell and arrows are the move the agent would choose. Dashed cells are the ones where that move is not on a shortest path.</figcaption>
</figure>

## Overview

In reinforcement learning, an agent learns by trial and error, guided only by rewards. Here it has to find the shortest route through a 5 × 5 maze. Every move costs 1 point, hitting an obstacle costs 10, and reaching the goal earns 10.

I solved the maze in two ways: tabular **Q-Learning**, which stores one value for every cell and action, and a **Deep Q-Network (DQN)**, which replaces the table with a neural network. I then tested how the learning rate, discount factor, and exploration rate affect each one.

## What I did

* **Q-Learning agent:** implemented the random-versus-learned action choice (ε-greedy) and the update rule for a table of 25 cells by 4 actions.
* **DQN agent:** designed the network in PyTorch (two hidden layers of 64 ReLU units, 6,084 parameters) and implemented the target values it trains on, using random batches from a replay buffer of past moves.
* **Experiments:** wrote a script that changes one setting at a time and trains every configuration with five random seeds, 100 training runs in total.
* **Evaluation:** after every training episode, ran the agent once with no random moves to check whether it follows a shortest path. This measures what it has learned, which the training reward alone does not show.
* **Comparison with the exact solution:** computed the true value of every cell with value iteration and compared both agents against it.

The course provided the maze window, the environment rules, and the training loop.

## Results

Both agents learned a shortest route of 8 moves with the default settings.

<figure>
  <img src="/images/projects/rl-maze/trained-q-learning.png" alt="The trained Q-Learning agent reaching the goal in 8 moves" style="max-width:100%">
  <img src="/images/projects/rl-maze/trained-dqn.png" alt="The trained DQN agent reaching the goal in 8 moves" style="max-width:100%">
  <figcaption>The trained Q-Learning agent (top) and DQN agent (bottom), one picture per move. The agent is red, obstacles are black, and the goal is yellow. The routes differ but have the same length.</figcaption>
</figure>

| Default settings, average of five runs | Q-Learning | DQN |
|:--|:--|:--|
| Episodes until it reliably follows a shortest path | 31 | 53 |
| Shortest-path checks passed, last 100 episodes | 100% | 99.6% |
| Cells from which it follows a shortest path (of 21) | 20 | 14 |
| Computing time per move | about 8 µs | about 1.5 ms |
| Training time, 500 episodes | about 0.06 s | about 20 s |

<figure>
  <img src="/images/projects/rl-maze/learning-rate.png" alt="Training reward and share of runs following a shortest path for four learning rates" style="max-width:760px">
  <figcaption>Effect of the learning rate. The lower panels show the share of runs that follow a shortest path. Too small a rate slows both agents, and too large a rate (0.01, dotted) stops the DQN from learning at all. An asterisk marks the default.</figcaption>
</figure>

## What I learned

* **The simpler method won.** For a maze this small, the table was more than 150 times faster per move, more stable, and worked with every setting I tested except the smallest learning rate. A network makes sense when there are too many states to list in a table.
* **The DQN needs suitable settings.** It never learned the route with a learning rate of 0.01, and it failed in two of five runs when it started with almost no exploration.
* **A stuck DQN stays stuck.** In the failed runs, the agent repeats the same few moves until they fill its replay buffer. The goal reward disappears from its training data, so nothing points it back toward the goal. The table escapes this because each failed move lowers only its own entry until another action looks better.
* **Training reward can mislead.** Q-Learning already had a stable shortest path after about 31 episodes, but its training reward still averaged about −48 because most of its moves were random. Judging by reward alone would have hidden that.

<figure>
  <img src="/images/projects/rl-maze/exploration-rate.png" alt="Training reward and share of runs following a shortest path for four starting exploration rates" style="max-width:760px">
  <figcaption>Effect of the starting exploration rate. With 0.01 (solid blue), the table still learns, but two of the five DQN runs never do.</figcaption>
</figure>

## Limitations and next steps

These results come from one small maze, with settings changed one at a time, so they show trends and not the best possible configuration. The starter code's target network also shares its weights with the network being trained, so it does not have the stabilizing effect a separate copy is meant to have. The next steps would be to give the DQN a truly separate target network and to try larger mazes, where a table stops being practical.

**Tools:** Python, PyTorch, NumPy, Matplotlib, Pygame
