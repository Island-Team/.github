<div align="center">

<a href="https://os-island.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Island-Team/.github/master/assets/island-team-banner-dark.svg">
    <img src="https://raw.githubusercontent.com/Island-Team/.github/master/assets/island-team-banner.svg" width="100%" alt="Island Team — We aim for what’s out of reach. A butterfly opens its wings between a human hand and a robotic hand.">
  </picture>
</a>

**Rapid robot deployment with IsOS**

[Website](https://os-island.com) · [IsOS source](https://github.com/Island-Team/isos-aether) · [First deployment](https://github.com/Island-Team/isos-aether/blob/master/docs/start.md) · [中文](https://github.com/Island-Team/isos-aether/blob/master/README_cn.md)

</div>

We build **IsOS (Island OS)**, an open-source platform for adapting robot software to new tasks, machines, and environments. A saved graph connects devices, models, and controls so teams can reuse the parts they’ve already tested.

## How IsOS works

Imagine a robot trying to pick up a red cup. A milk carton blocks the table camera’s view, but an overhead camera can see the rim. If both cameras supply the same image format, the team can switch the graph to the overhead view for the next run and keep the detector and planner. Before the arm moves, the team still needs to check how positions in the new image map to the table.

- The **IsOS manager** records which software and connections each run uses and supervises the running processes.
- **Embodied Intelligence (EI)** uses observations to plan a move and sends the proposal to EOS.
- **Embodied OS (EOS)** checks device readiness, sensor data freshness, and motion limits before sending a command to the arm. It reports the arm’s response back to EI.

[Run the software demo](https://github.com/Island-Team/isos-aether/blob/master/docs/start.md) to build, apply, and launch a graph, inspect the run, and stop it. The demo requires no robot or simulator.

## Explore our work

- [IsOS architecture](https://github.com/Island-Team/isos-aether/blob/master/docs/architecture.md) — follow observations, commands, and feedback through the system.
- [MuJoCo simulation](https://github.com/Island-Team/isos-mujoco-sim) — run robotics experiments in simulation.
- [YOLO-v11 training pipeline](https://github.com/Island-Team/YOLO-v11-training_pipeline) — train object detectors.

## Our team

A shared passion for artificial intelligence, robotics, and life brings us together. Our work begins with dreams that seem out of reach. Mathematics gives us a common language and the freedom to experiment lets us test new ideas.

“Island” is simply our name. It has no particular meaning.

**Agent** and **MachineLearning** develop planning software and models. **Arm**, **Base**, and **Hardware** build the physical systems. **FrontBackend** develops the web tools and services.

<div align="center">

[Website](https://os-island.com) · [Repositories](https://github.com/orgs/Island-Team/repositories) · [Contact](mailto:ashexlv278@gmail.com)

</div>
