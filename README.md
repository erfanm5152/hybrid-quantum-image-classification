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

The course project reimplements the HQNN-Parallel and HQNN-Quanv architectures from [1] and compares them with their classical CNN counterparts.

[1] A. Senokosov, A. Sedykh, A. Sagingalieva, B. Kyriacou, and A. Melnikov, “Quantum machine learning for image classification,” *Mach. Learn.: Sci. Technol.*, vol. 5, no. 1, Mar. 2024, Art. no. 015040, doi: [10.1088/2632-2153/ad2aef](https://doi.org/10.1088/2632-2153/ad2aef).

## Dataset links

- [Experiment data and access notes](experiment/README.md#data-access)
