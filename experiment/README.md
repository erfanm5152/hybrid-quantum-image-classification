# Hybrid image-classification experiments

## Problem

Reproduce and compare hybrid image classifiers and classical CNN counterparts, then test transfer to additional image datasets.

## Approach

Implement a quanvolutional model and a parallel hybrid design with PennyLane and PyTorch. Compare each to its classical counterpart and record training, evaluation and generalization experiments, including runs involving CIFAR-10 and MedMNIST datasets.

```mermaid
flowchart LR
    A["Prepare an image split"]
    B["Encode patches or run parallel features"]
    C["Train the classifier and classical control"]
    D["Compare evaluation and transfer"]
    A --> B --> C --> D
```

### Experimental design

Quanvolution applies a circuit to local image patches and uses measurements as features. The parallel architecture combines a quantum branch with classical convolutional features. Compare each variant with its corresponding CNN run on the same split, preprocessing and training budget. A change in accuracy across different transfer datasets measures a different task from the within-dataset architecture comparison.

![Illustrative architecture paths for the two hybrid experiments](hybrid-designs.png)

### Follow one patch through quanvolution

![An illustrative 2 by 2 image patch encoded on four wires and measured into four output channels](quanvolution-patch.png)

The [notebook's QuanvolutionalLayer](notebook.ipynb) flattens a two-by-two patch, uses its four values times π as initial Y-rotation angles, then applies parameterized and entangling gates. The four Pauli-Z expectation values populate the four output channels at that patch's position. With one 28 × 28 image, no padding, a kernel of 2 and stride of 4, each output dimension is ⌊(28 − 2) / 4⌋ + 1 = 7. The diagram uses invented patch values and labels the four channels by index. The circuit outputs depend on its parameters.

## Results and examples

Read performance with the corresponding dataset, architecture and train/test split. The archived report describes the reference design, recorded comparisons and implementation differences.

![Archived visual comparison of classical and hybrid classification results](result-24.png)

Archived visual comparison of classical and hybrid classification results · archived submission, page 24.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, torchvision, PennyLane and MedMNIST. The [source paper](../README.md#primary-references) describes the two architectures. The [course report](report.pdf) documents the implementation choices and comparisons.

## Data access

The main classification experiments use [MNIST](https://www.tensorflow.org/datasets/catalog/mnist). The transfer runs include [CIFAR-10](https://cave.cs.toronto.edu/kriz/cifar.html) and [PathMNIST from MedMNIST](https://medmnist.com/). Use the exact preprocessing and subset recorded in each notebook section.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
- [report.pdf](report.pdf)
