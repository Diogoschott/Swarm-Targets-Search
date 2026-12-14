# Swarm Targets Search

**Decentralized target search with drone swarms.**

A swarm of drones sweeps an area looking for targets (e.g. people in a search-and-rescue scenario) with no central controller and no shared network. Each drone decides on its own where to go next, talks only to the neighbors within radio range, and avoids obstacles and other drones in real time.

Undergraduate research project at **UDESC** (Brazil). 📄 *Paper in preparation.*

<p align="center">
  <img src="media/swarm-search.gif" alt="Simulation: 10 drones searching a 228 × 168 m area" width="760">
</p>

<p align="center"><sub>Simulation: 10 drones, 228 × 168 m area, 12 obstacles and 5 hidden targets.<br>Cells turn green once scanned; white rings are drones scanning; red marks are targets found.</sub></p>

## How it works

- **Cell-based search:** the area is split into cells sized to the camera's footprint. A drone flies to a cell, hovers, scans it with the camera and moves on.
- **Digital pheromone:** inspired by how insects coordinate, drones leave marks on the cells they have visited or claimed. Each drone keeps its own map and prefers the least explored cells nearby, so the swarm spreads out without anyone assigning tasks.
- **Local communication only:** drones exchange maps, obstacles and findings only with neighbors in range. Knowledge spreads through the swarm hop by hop, the way it would in the field.
- **Collision and obstacle avoidance:** motion is handled by Artificial Potential Fields (APF), with a hard safety distance between drones and obstacles.
- **Mission state machine:** each drone cycles through choosing a cell, flying, scanning and returning home when the area is covered.

## Results (simulation)

| Scenario | Value |
|---|---|
| Drones | 10 |
| Area | 228 × 168 m (144 cells of 19 × 14 m) |
| Obstacles / targets | 12 / 5 |
| All targets found | **~137 s** |
| Full coverage (100% of cells) | **~178 s** |
| Minimum drone-to-drone distance | 3.8 m (safety limit: 3 m) |
| Minimum drone-to-obstacle distance | 5.2 m |

## Stack

- **Python**: search algorithm, APF controller and a custom 2D swarm simulator
- **pytest**: automated test suite (170+ tests)
- **ROS 2 (Humble)**: nodes for running each drone's controller on board
- **Raspberry Pi 4**: Ubuntu 22.04, one board per robot

## Status

- [x] Search algorithm and APF controller
- [x] Swarm simulator with communication range, sensing and metrics
- [x] ROS 2 nodes running on Raspberry Pi 4
- [ ] Communication between boards over an ad-hoc network
- [ ] Field tests with robots
- [ ] Computer vision for target detection

## Source code

The source code will be released once the associated paper is published.

---

Diogo Schott · [diogoschott.github.io](https://diogoschott.github.io) · [LinkedIn](https://www.linkedin.com/in/diogo-schott-do-amaral-4b19052b2/)
