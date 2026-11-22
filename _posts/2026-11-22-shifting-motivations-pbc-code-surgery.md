---
title: Shifting Motivations for Pauli-Based Computation and Code Surgery
categories: [学术随笔 | Scholarly Notes]
tags: [量子计算 | Quantum Computation, 量子纠错 | Quantum Error Correction]
---

Recently, Pauli-based computation and quantum LDPC code surgery are becoming dominant approaches to fault-tolerant quantum computation.
However, tracing the history of these two concepts through the past 15 years, we observe several shifts in the motivations behind these concepts.

At the beginning of the 2010s, superconducting qubits and other hardware platforms motivated a major problem for fault tolerance: building an architecture under the restriction of a 2-dimensional nearest-neighbour (2DNN) structure.
The surface code, thanks to the 2D locality of its stabilizers, was then the best candidate for quantum codes.
For quantum operations on the surface code, there were two ways under consideration at that time, one based on planar code blocks and one based on defects, holes punctured from a large surface code patch.
The key difference comes from the realization of entangling gates—the CNOT gates in jargon.
For the planar-based architecture, CNOT gates are realized by transversal operations, which requires entangling qubits over long distances.
For the defect-based one, CNOT gates can be realized solely by local deformation of the codes: the defects are moved step by step in a local manner, and braided with one another to create entanglement.
The fully mature form of defect-based computation was marked by [Fowler et al., 2012](https://arxiv.org/abs/1208.0928), which provided a complete pedagogical presentation and a detailed analysis.
However, reserving space for defects and braiding them requires a huge space-time cost.
So a major question was then how one could make the planar-based computation local.

Lattice surgery, a technique for measuring products of Pauli operators on surface codes with only local physical operations, was first proposed by [Horsman et al., 2011](https://arxiv.org/abs/1111.4022) to resolve this problem.
With this technique, CNOT gates can be realized by introducing an ancilla code block and performing two consecutive measurements of some products of logical Pauli operators.
Universal fault-tolerant computation can thus be realized in the planar-based architecture with some other components, like transversal single-qubit gates and magic state distillation.

Four years later, [Bravyi et al., 2015](https://arxiv.org/abs/1506.01396) asked a question seemingly irrelevant to fault tolerance, but which would finally change the way people think about fault-tolerant quantum computation.
They asked: if one does not have enough quantum resources to complete a quantum computation task, how much classical computation is required to help that primitive quantum computer?
In later terminology, their motivation can be restated as a NISQ (noisy intermediate-scale quantum) one, in vast contrast to the fault-tolerant picture which assumes abundant quantum resources.
They proposed a new computation model for studying this problem, Pauli-based computation (PBC), in which measurements of Pauli operators are all you need if you have enough magic state resources—and even distillation of magic states itself can be performed in a Pauli-based way. [Litinski, 2018](https://arxiv.org/abs/1808.02892) realized that this model can be combined with lattice surgery to produce a more efficient architecture under 2DNN restrictions.
Compared to the former planar-based computation under the unitary circuit model, this architecture compiles out all Clifford gates, and makes long-range logical entanglement even more tractable.

At the same time, a revolution was under preparation from several trends.
On the theoretical side, the effort to construct high-rate quantum LDPC codes led to a series of valuable results from hypergraph product codes to lifted product codes.
On the experimental side, [Evered et al., 2023](https://arxiv.org/abs/2304.05420) first achieved a 99.5% fidelity for two-qubit gates on an atom array platform, the first time this platform achieved an error rate below the threshold for the surface code.
What made it better was that all-to-all connectivity of this platform made it possible to perform transversal CNOT gates, which are much faster than CNOT gates realized by lattice surgery.
However, the influence was not only that a new platform emerged that could realize the surface code more efficiently, but rather that the all-to-all connectivity made high-rate qLDPC codes no longer a dream.
Constructing full architectures based on qLDPC codes, as Fowler et al. and Litinski had done for surface codes, became a meaningful problem.

Did PBC and surgery die because of this revolution?
If it were still only surface code that was under consideration, then possibly yes, since transversal gates, fast and easy to execute, seemed to be much better.
However, the major problem for logical operations for qLDPC was that transversal gates are generally one-for-all: a single execution generally performs logical gates on all logical qubits in one code block, which is not what one expects when implementing a circuit.
Addressability of logical gates becomes the new question.

Fortunately, just two weeks before the final announcement of the discovery of good qLDPC codes, the lattice surgery technique was generalized to generic quantum LDPC codes to measure their logical Pauli operators [Cohen et al., 2021](https://arxiv.org/abs/2110.10794).
Since logical Pauli operators are always easily addressable in qLDPC codes, one can still perform PBC on such codes, with logical measurements provided by this generalized surgery technique.
These days, PBC architectures and the optimization of surgery protocols are attracting more and more interest, as one of the most promising ways towards fault-tolerant quantum computation with atom array platforms and qLDPC codes.

We can extract two motivation shifts from this history.
Pauli-based computation was first proposed under a NISQ-style question, but became the central logical-level computation model for fault-tolerant computation.
PBC with surgery was first proposed to address the problem of 2DNN restrictions, but survived into a new era of long-range connectivity and qLDPC codes, due to the new problem of logical addressability.
