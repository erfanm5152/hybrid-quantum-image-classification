# Hybrid Quantum–Classical Image Classification

A graduate machine learning project comparing two hybrid designs against classical CNN controls. Graduate coursework at Amirkabir University of Technology.

| Submission | Scope |
| --- | --- |
| [Hybrid image-classification experiments](experiment/) | Reproduce and compare hybrid image classifiers and classical CNN counterparts, then test transfer to additional image datasets. |

Each submission page explains the problem, implementation, data, execution path and evidence. Report excerpts and saved notebook outputs come from the original coursework. To reproduce a result, use the inputs and dependencies listed on its submission page.

## Inspect one circuit input

[The worked patch example](experiment/README.md#follow-one-patch-through-quanvolution) connects input pixels, rotation angles and the measured feature tensor. The experiment guide also explains which classical comparison corresponds to each hybrid design.

![How a two-by-two image patch becomes four quanvolution measurements](experiment/quanvolution-patch.png)

## Primary references

- Arsenii Senokosov, Alexandr Sedykh, Asel Sagingalieva, Basil Kyriacou, and Alexey Melnikov (2024). The course project reimplements the HQNN-Parallel and HQNN-Quanv architectures described in this paper and compares them with their classical CNN counterparts. [*Quantum machine learning for image classification*, Machine Learning: Science and Technology 5, 015040](https://doi.org/10.1088/2632-2153/ad2aef).

## Dataset links

- [Experiment data and access notes](experiment/README.md#data-access)
