<h1 align="center">ScoutNav: Look–Act Decoupling for Cost-Efficient Agentic Vision-and-Language Navigation</h1>

<p align="center">
  <strong>Bin Wang</strong><sup>1,2,5</sup>, Zihao Xin<sup>4</sup>, Tuo Chen<sup>4</sup>, Weihao Luo<sup>3</sup>, Lianyu Hu<sup>5</sup>,<br>
  Wentong Li<sup>4,†</sup>, Runmin Cong<sup>2</sup>, Wei Zhang<sup>2,†</sup>, Xudong Jiang<sup>5</sup>
</p>
<p align="center">
  <sup>1</sup>Shandong University of Technology &nbsp; <sup>2</sup>Shandong University &nbsp; <sup>3</sup>Ningbo University<br>
  <sup>4</sup>Nanjing University of Aeronautics and Astronautics &nbsp; <sup>5</sup>Nanyang Technological University<br>
  <sup>†</sup>Corresponding author
</p>
<p align="center">
  <img alt="Paper: Coming Soon" src="https://img.shields.io/badge/Paper-Coming%20Soon-green">
  <img alt="Code: Coming Soon" src="https://img.shields.io/badge/Code-Coming%20Soon-blue">
</p>

## News

- The ScoutNav project repository is being prepared. Code and paper links will be added upon release.

## Overview

<p align="center">
  <img src="assets/images/framework.png" width="100%" alt="ScoutNav framework: Scout, Decider and Harness">
</p>

**ScoutNav** is a training-free framework for cost-efficient vision-and-language navigation in continuous environments. Instead of invoking a powerful API vision-language model (VLM) in every tool round, ScoutNav decouples read-only evidence gathering from state-changing action selection. A local open-weight VLM, the **Scout**, queries depth and recalls past observations, while a stronger API VLM, the **Decider**, selects the navigation action. The harness packages the collected evidence, verifies motion feasibility, and locally repairs rejected waypoints while preserving the Decider's intended heading.

## Simulation Demos

The following qualitative visualizations are recorded rollouts on **R2R-CE val-unseen (Rand100)** with Gemini-3.8-Flash as the Decider. Each example shows a key decision-step observation, the final observation, and the top-down navigation trajectory. Orange denotes ScoutNav's trajectory and dashed blue denotes the reference path. Red marks the Decider's waypoint and green, where present, marks the locally repaired waypoint.

### Successful navigation

<p align="center">
  <img src="assets/simulation/episode_265.jpg" width="100%" alt="Episode 265: waypoint repair">
</p>

**Episode 265 — Intent-preserving waypoint repair.** When the intended doorway waypoint is rejected by the motion check, the Scout finds a reachable target in the same direction without another API call.

<p align="center">
  <img src="assets/simulation/episode_387.jpg" width="100%" alt="Episode 387: avoiding premature stopping">
</p>

**Episode 387 — Avoiding premature stopping.** The Decider continues past the kitchen island and stops 0.74 m from the goal (SPL = 1.00).

<p align="center">
  <img src="assets/simulation/episode_559.jpg" width="100%" alt="Episode 559: sequential landmark following">
</p>

**Episode 559 — Following sequential landmarks.** ScoutNav follows the red carpet through a sequence of rooms and stops 0.80 m from the goal (SPL = 1.00, nDTW = 0.97).

<details>
<summary><strong>Failure cases and limitations</strong></summary>

<p align="center">
  <img src="assets/simulation/episode_94.jpg" width="100%" alt="Episode 94: heading oscillation">
</p>

**Episode 94 — Heading oscillation.** Repeated forced moves and heading reversals produce an inefficient route, ending 3.19 m from the goal.

<p align="center">
  <img src="assets/simulation/episode_469.jpg" width="100%" alt="Episode 469: wrong landmark">
</p>

**Episode 469 — Wrong landmark.** The agent stops beside an earlier glass display instead of continuing along the intended route.

<p align="center">
  <img src="assets/simulation/episode_715.jpg" width="100%" alt="Episode 715: neighboring bedroom">
</p>

**Episode 715 — Entering a neighboring room.** The agent follows much of the reference route but enters an adjacent bedroom, stopping 3.74 m from the goal.

</details>

## Highlights

- **Look–Act Decoupling:** Assign read-only evidence gathering to a local VLM and action selection to a stronger API VLM.
- **Intent-Triggered Handoff:** Hand over control when the Scout proposes a move or stop, or exhausts its budget, without executing the proposed action. No learned router is required.
- **Evidence Packet and Scene Sketch:** Compactly transfer depth readings, recalled visual observations, and geometric free-space information to the Decider.
- **Intent-Preserving Waypoint Repair:** Locally search for an executable waypoint consistent with the Decider's intended heading after a geometric rejection.
- **Training-Free Efficiency:** Reduce expensive API inference rounds without navigation-specific training.

## Efficiency

<p align="center">
  <img src="assets/images/efficiency.png" width="85%" alt="Success rate versus oracle success rate and API token consumption">
</p>

On the same 100 evaluation episodes, ScoutNav reduces API token consumption by **48%, 55%, and 52%** with Gemini-3.8-Flash, GPT-5.5, and GPT-6-Astra, respectively, while maintaining competitive navigation success. Bubble sizes represent API tokens per episode.

| Decider | API-only cost / ep. | ScoutNav cost / ep. | API cost reduction |
|:---|---:|---:|---:|
| Gemini-3.8-Flash | $0.600 | **$0.328** | 45.3% |
| GPT-5.5 | $0.565 | **$0.282** | 50.1% |
| GPT-6-Astra | $1.873 | **$0.871** | 53.5% |

API cost is evaluated using model list prices without cache discounts; local compute costs are not included. GPT-6-Astra is evaluated at maximum reasoning effort.

## Experimental Results

### R2R-CE val-unseen (Rand100)

ScoutNav reaches **86.0% success rate** with GPT-6-Astra and **79.0% success rate** with Gemini-3.8-Flash. The comparison uses a fixed set of 100 episodes covering 10 scenes in the Habitat simulator. Selected results from the manuscript are shown below.

| Method | Decider / backbone | NE ↓ | OSR ↑ | SR ↑ | SPL ↑ | nDTW ↑ |
|:---|:---|---:|---:|---:|---:|---:|
| AgenticNav | Gemini-3.7-Flash | 3.5 | 78.0 | 76.0 | **66.5** | 69.4 |
| AgenticNav (reproduced) | Gemini-3.8-Flash | 3.8 | 81.0 | 77.0 | 61.0 | 69.9 |
| HarnessVLN | GPT-5.5 | 4.2 | 77.0 | 58.0 | 35.8 | 46.7 |
| ScoutNav | GPT-5.5 | 5.1 | 59.0 | 54.0 | 45.6 | 59.0 |
| ScoutNav | Gemini-3.8-Flash | 3.6 | 86.0 | 79.0 | 57.7 | 63.9 |
| **ScoutNav** | **GPT-6-Astra** | **2.8** | **88.0** | **86.0** | 66.1 | **70.5** |

NE is measured in meters; OSR, SR, SPL, and nDTW are reported on a 0–100 scale. Evaluation settings differ across published baselines. The Gemini-3.8-Flash and GPT-5.5 success-rate differences relative to their matched API-only runs are not statistically significant; the Gemini configuration exhibits a path-efficiency trade-off.

## Code

**Coming Soon.**

## TODO

- [ ] Release the paper link
- [ ] Release the inference code and documentation

## Citation

The formal BibTeX citation will be added when the paper is released.

<!-- Add the verified arXiv link, BibTeX record, and project-page link after publication. -->
