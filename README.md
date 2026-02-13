# TD3 Stability Analysis and Robotic Extension (Reinforcement Learning Final Project)

This repository contains my Reinforcement Learning final project at Johns Hopkins University.

The project investigates stability mechanisms in Twin Delayed Deep Deterministic Policy Gradient (TD3) through empirical analysis and extends the approach to a robotic manipulation task.

---

## Overview

TD3 improves over DDPG by addressing overestimation bias and instability in continuous control.

Key mechanisms:

- Clipped Double Q-learning
- Target policy smoothing
- Delayed policy updates

Experiments were conducted on:

- BipedalWalker-v3 (continuous locomotion control)
- Kuka 7-DOF reaching environment (robotic extension)

---

## Key Findings

- TD3 successfully solves BipedalWalker-v3 with high performance.
- Long-horizon training (1M steps) reveals temporary performance collapse followed by recovery.
- Twin critics provide robustness against instability.
- Removing delay or target smoothing leads to faster initial learning but worse stability.
- Robotic task demonstrates transfer challenges and future opportunities (e.g., HER, representation learning).

---

## Repository Contents

- `Final Project.ipynb`  
  Main implementation and experiments.

- `TD3_Final_Project.pptx`  
  Presentation slides summarizing methods and results.

- `Taming_Instability_in_Continuous_Control__An_Empirical_Analysis_and_Robotic_Extension_of_TD3.pdf`  
  Final written report.

---

## How to Run

1. Install dependencies:

2. Open notebook in VS Code or Jupyter:

## Environment Setup

This project requires the following Python packages:

- torch
- gymnasium
- numpy
- matplotlib
- pickle (built-in)
- dataclasses (built-in)




