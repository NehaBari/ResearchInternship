# ResearchInternship


## Project Goal

The goal of this research internship was to investigates the generalization
behavior of shallow neural networks under different training
conditions using a student teacher framework. The study explored how dataset size can influence the generalization property of a neural network.

## Research Objectives

  Investigate the relationship between training dataset size
  and neural network generalization.
  Explore learning behavior with ReLU and sigmoid activations.
  Study network specialization through order parameters.

## Methodology
We used a student teacher network where the student network learns from the weights of the teacher network. 

## Data
Synthetically generated Gaussian input data.
The training dataset size is controlled by the parameter
$\alpha$, defined through:

$$P = \alpha KN$$

where:

  $P$ is the number of training samples.
  $K$ is the number of hidden units.
  $N$ is the input dimensionality.
  $\alpha$ controls the training dataset size.


## Getting Started

### Prerequisites

  MATLAB
  Git (optional)

### Clone the Repository

```bash
git clone https://github.com/NehaBari/ResearchInternship.git
```

### Run the Experiment

Navigate to the repository in MATLAB and execute:

```matlab
cd code
RELUMain
```

The main script runs a learning rate sweep and generates
plots of generalization error and order parameters over
training iterations.


## Result

  Generalization error list saved as MATLAB simulation results



## Author

Neha R Bari Tamboli
