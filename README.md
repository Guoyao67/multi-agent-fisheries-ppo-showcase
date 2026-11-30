
# Multi-Agent Sustainable Fishing Simulation & PPO

A Python reinforcement learning project exploring sustainable fisheries management through multi-agent simulation, Actor-Critic methods, and Proximal Policy Optimization (PPO).

Developed as part of COMP3411 (Artificial Intelligence) at the University of New South Wales (UNSW).

## Project Overview

This project investigates how multiple fishing vessels can make decisions in a shared environment while balancing economic rewards and the sustainability of fish populations.

The simulation models fish population dynamics, vessel actions, environmental interactions, and resource management.

Reinforcement learning techniques are used to study how fishing agents can learn policies in a dynamic, shared environment.

## Tech Stack

| Category | Technologies |
| --- | --- |
| Language | Python |
| Machine Learning | PyTorch, NumPy |
| Reinforcement Learning | PPO, Actor-Critic, MAPPO |
| Environment | Gymnasium |
| Development | Jupyter Notebook, VS Code |
| Core Concepts | Multi-Agent RL, GAE, CTDE |

## Part 1: Sustainable Fishing Environment

Developed and explored a fishing simulation environment incorporating:

- Fish population growth, ageing, natural death, and reproduction.
- Fishing vessel actions and movement.
- Collision detection and action validation.
- Local observations and available action masks.
- Fish consumption, market interactions, and resource updates.

The environment provides a foundation for evaluating fishing policies under changing ecological conditions.

## Part 2: Actor-Critic and PPO

Explored reinforcement learning using an Actor-Critic architecture.

### Actor Network

- Produces action preferences based on observations.
- Represents the agent's decision-making policy.

### Critic Network

- Estimates state values.
- Provides information for evaluating and improving the policy.

### PPO Training

Worked with:

- Rollout data collection.
- Discounted returns.
- Generalized Advantage Estimation (GAE).
- Advantage-based policy updates.
- PPO clipped objectives.

These components support policy learning while limiting excessively large policy updates.

## Part 3: Multi-Agent Reinforcement Learning

Extended the learning framework to multiple fishing vessels.

### Centralized Training, Decentralized Execution

Explored CTDE, where agents can use shared information during training while making decisions from their own observations during execution.

### Multi-Agent PPO

The project explored:

- Shared Actor policies across agents.
- Centralized Critic evaluation.
- Multi-agent rollout collection.
- Shared PPO training updates.
- Policy evaluation across multiple simulation scenarios.

## Part 4: Experimental Evaluation

The project notebook also documents evaluation work involving:

- Different fishing policies and training configurations.
- Market price comparisons.
- Fishing stock and economic performance.
- Vessel-level fairness and contribution analysis.

Training and evaluation artifacts are stored with the original project.

The experiments were used to investigate how policy choices influence resource usage and fishing outcomes.

## Skills Demonstrated

- Python simulation and environment design.
- Reinforcement learning with PyTorch.
- Actor-Critic neural network implementation.
- PPO and advantage estimation.
- Multi-agent learning and CTDE.
- Experimental evaluation and result interpretation.
- Jupyter Notebook-based scientific programming.

## Original Project Structure

The original project includes:

- `assignment2.ipynb` — Simulation, reinforcement learning implementation, and experimental analysis.
- `requirements.txt` — Python dependencies.
- `artifacts/task1/` — Environment and initial policy evaluation outputs.
- `artifacts/task2/` — Actor-Critic and PPO-related outputs.
- `artifacts/task3/` — Multi-agent training outputs.
- `artifacts/task4/` — Evaluation outputs.

## Source Code Availability

This public repository contains a portfolio-oriented overview of the project.

The complete Python implementation, experimental notebook, and training artifacts are maintained in a separate private GitHub repository to respect university coursework and academic integrity requirements.

## Author

**Guoyao Hu**

Bachelor of Computer Science (AI Major)  
University of New South Wales (UNSW)

[GitHub Profile](https://github.com/Guoyao67)

[Personal Portfolio](https://guoyao67.github.io/guoyao-portfolio/)
