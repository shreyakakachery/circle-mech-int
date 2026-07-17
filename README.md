# Circle Experiment: Neural Ablation on a 2D Dataset

A minimal mechanistic interpretability experiment. Train a tiny MLP to classify 2D points inside a circle, then surgically silence individual neurons to watch the model's geometric understanding collapse in real time.

## Goal

To test whether targeted neuron ablation can produce measurably greater damage than a control ablation, and to trace the full geometric collapse of a network's decision boundary as neurons are knocked out one by one.

**Hypothesis:** silencing the most activated neuron for the `Inside` class will cause the decision boundary to physically collapse at that location, while removing a control neuron will have negligible effect.

## What's in the notebook

1. Dataset generation: 2,000 2D points labelled inside/outside a unit circle
2. Model training: an 8-neuron MLP trained to ~95%+ accuracy
3. Targeted ablation: identifies the top neuron for the Inside class, ablates it, and measures damage via Global Accuracy and a custom Leakage Rate metric
4. Advanced lesion studies: profiles all 8 neurons individually, then performs a cumulative knockout to trace the full degradation curve

## How to replicate

### 1. Clone the repo

```bash
git clone https://github.com/shreyakakachery/circle-mech-int.git
cd circle-mech-int
```

### 2. Create the environment

```bash
conda env create -f environment.yml
conda activate circle-mech-int
```

### 3. Run the notebook

```bash
jupyter notebook circle_experiment.ipynb
```

Run all cells from top to bottom. No external data or pretrained weights needed. Everything is generated and trained from scratch.

You can also view and run this notebook on [Kaggle](https://www.kaggle.com/code/shreyakakachery/circle-experiment).

## Key finding

Global accuracy is a poor diagnostic for structural damage. A single neuron ablation can leave overall accuracy nearly unchanged while causing a visible, localised collapse in the decision boundary. This is captured by the Leakage Rate metric.
