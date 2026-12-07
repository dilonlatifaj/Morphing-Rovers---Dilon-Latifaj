# Morphing Rovers – ESA SPOC2 Optimisation Challenge

An optimisation project based on the European Space Agency's **SPOC2 Morphing Rovers Challenge**, focused on improving autonomous rover navigation, terrain adaptation, and morphological mode switching.

## Project Overview

This project implements an optimisation pipeline for the ESA SPOC2 Morphing Rovers Challenge.

The objective is to develop an intelligent rover control system capable of navigating different terrain scenarios and reaching designated scientific samples as efficiently as possible.

The rover adapts to different terrain conditions by switching between four morphological modes. Its behaviour is optimised through machine learning, clustering, gradient-based optimisation, dynamic programming, and imitation learning.

This repository is based on the solution developed by **ML Actonauts**, which achieved second place overall in the ESA challenge.

The optimisation pipeline included in this repository achieves a fitness score of **1.6783 across 30 scenarios**, compared to 2.0211 achieved by the original submitted solution. Since lower fitness values indicate better performance, this represents an improvement in the overall optimisation results.

**Challenge:** [ESA SPOC2 – Morphing Rovers](https://optimise.esa.int/challenge/spoc-2-morphing-rovers/About)

## Challenge Objective

The challenge involves controlling autonomous rovers operating across 30 different terrain scenarios.

Each rover must navigate towards a designated sample while adapting its morphology and movement strategy to the surrounding terrain.

The main objectives are:

- Optimising four morphological modes to adapt to different terrain conditions.
- Identifying efficient navigation paths towards scientific samples.
- Finding optimal heading offsets for individual scenarios.
- Learning effective steering strategies.
- Optimising morphological mode-switching decisions.
- Minimising the overall fitness score across all scenarios.

## Optimisation Approach

The optimisation pipeline consists of several interconnected stages.

### 1. Terrain Analysis and Clustering

Terrain patches encountered along the rover's straight-line paths are analysed using a pretrained convolutional autoencoder.

The autoencoder extracts compact representations of terrain characteristics, which are subsequently grouped into four clusters.

Each cluster represents a different terrain category and is associated with one of the rover's four morphological modes.

### 2. Morphological Mask Optimisation

A separate morphological mask is optimised for each terrain cluster.

Gradient ascent is used to improve the rover's velocity function by adjusting the mask configurations.

The masks are then refined through an iterative process in which terrain patches are reassigned to the mode that provides the highest velocity.

### 3. Navigation and Heading Optimisation

Moving directly towards the target is not necessarily the fastest navigation strategy.

Instead, the rover can maintain a constant heading angle relative to the target, producing spiral-like trajectories that may allow it to travel over more favourable terrain.

The optimal heading offset for each scenario is determined through an iterative search process.

### 4. Steering Optimisation

The rover uses a neural network to determine its steering behaviour.

Two steering approaches are supported:

- **Wired steering:** The steering direction is directly connected to the network input.
- **Learned steering:** The network learns steering behaviour through imitation learning, using expert strategies as reference decisions.

The learned approach allows the rover to follow more complex trajectories that cannot be represented through simple wired steering.

### 5. Morphological Mode Switching

The rover can switch between its four morphological modes depending on the terrain beneath it.

However, switching modes introduces a restriction: after switching, the rover must remain in the selected mode for nine simulation steps.

Dynamic programming is used to determine efficient mode-switching schedules along the rover's route.

The neural network is then trained using imitation learning and a DAgger-style approach to reproduce these decisions.

## Results

The best optimisation run achieved a fitness score of **1.6783 across all 30 scenarios**.

| Metric | Result |
|---|---:|
| Total scenarios | 30 |
| Morphological modes | 4 |
| Best fitness score | 1.6783 |
| Original submitted fitness | 2.0211 |
| Samples reached | 28/30 |

A lower fitness score indicates better overall performance.

The best result was obtained from three different optimisation seeds, with fitness scores of 1.6783, 1.6818, and 1.6886.

## Visualisations

### Optimised Rover Morphological Masks

The following visualisation shows the four optimised morphological masks used by the rover to adapt to different terrain conditions.

![Optimised Rover Masks](assets/rover-masks.png)

### Rover Trajectories Across 30 Scenarios

The following visualisation illustrates the rover's optimised trajectories across the 30 challenge scenarios.

![Rover Trajectories](assets/rover-trajectories.png)

## Technologies and Methods

**Programming Language**
- Python 3.10+

**Libraries and Tools**
- NumPy
- PyTorch
- Matplotlib
- ImageIO
- uv
- YAML

**Machine Learning and Optimisation Techniques**
- Convolutional Autoencoders
- Clustering
- Gradient Ascent
- Dynamic Programming
- Imitation Learning
- DAgger
- Neural Networks
- Iterative Optimisation

## Installation

### Requirements

- Python 3.10 or newer
- Git
- uv package manager

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Morphing-Rovers---Dilon-Latifaj.git
```

### 2. Navigate to the Project Directory

```bash
cd Morphing-Rovers---Dilon-Latifaj
```

### 3. Install Dependencies

```bash
uv sync
```

## Usage

Run the complete optimisation pipeline using the default configuration:

```bash
uv run morphing-rovers run -c configs/default.yml
```

The optimisation process is controlled through the configuration file:

```text
configs/default.yml
```

Individual configuration parameters can also be overridden directly from the command line:

```bash
uv run morphing-rovers run -c configs/default.yml -s output_dir=runs/test -s imitation.n_runs=1
```

## Additional Commands

### Evaluate an Existing Chromosome

Evaluate the performance of a previously optimised chromosome:

```bash
uv run morphing-rovers evaluate artifacts/chromosomes/chromosome_2.0211.npy
```

Evaluate selected scenarios:

```bash
uv run morphing-rovers evaluate artifacts/chromosomes/chromosome_2.0211.npy --scenarios 0 5
```

Generate evaluation plots:

```bash
uv run morphing-rovers evaluate artifacts/chromosomes/chromosome_2.0211.npy --plot
```

### Submit a Solution

Generate a submission file from an optimised chromosome:

```bash
uv run morphing-rovers submit runs/default/best_chromosome.npy -o submission.json --name my-submission
```

### Run a Parameter Sweep

Evaluate different trajectory configurations to identify suitable heading strategies:

```bash
uv run morphing-rovers sweep -c configs/default.yml -s sweep.scenarios=null
```

### Export an Existing Solution

Export the best chromosome saved during an optimisation run:

```bash
just export
```

## Project Structure

```text
Morphing-Rovers---Dilon-Latifaj/
│
├── artifacts/
│   ├── autoencoder.pt
│   └── chromosomes/
│       ├── chromosome_2.0211.npy
│       ├── chromosome_2.0469.npy
│       └── chromosome_1.6783.npy
│
├── configs/
│   └── default.yml
│
├── assets/
│   ├── rover-masks.png
│   └── rover-trajectories.png
│
├── morphing_rovers/
│   ├── udp.py
│   ├── chromosome.py
│   ├── masks.py
│   ├── autoencoder.py
│   ├── routes.py
│   ├── experts.py
│   ├── imitation.py
│   ├── pipeline.py
│   ├── config.py
│   ├── cli.py
│   └── submission.py
│
├── tests/
├── pyproject.toml
├── uv.lock
└── README.md
```

## Testing

Run all tests:

```bash
uv run pytest
```

Run tests without the slower full 30-scenario evaluations:

```bash
uv run pytest -m "not slow"
```

## Acknowledgements

This project is based on the work of **ML Actonauts**, whose solution achieved second place overall in the European Space Agency's SPOC2 Morphing Rovers Challenge.

The original implementation and optimisation pipeline provided the foundation for this project.

Special thanks to the European Space Agency for organising the challenge and providing the opportunity to explore optimisation and autonomous rover control.

---

**Project:** Morphing Rovers – ESA SPOC2 Optimisation Challenge  
**Author:** Dilon Latifaj  
**Repository:** Morphing-Rovers---Dilon-Latifaj
