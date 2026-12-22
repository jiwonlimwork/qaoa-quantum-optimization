# QAOA for Max-Cut: Solution Quality, Circuit Depth, and Sampling Cost

**Research question:** How does the number of QAOA layers affect solution quality, the probability of sampling an optimal cut, and computational resources relative to classical baselines?

**Key result:** Across 24 matched graph instances, the mean expected approximation ratio changed from **0.8334 (p=1) to 0.9412 (p=3)**. Mean single-shot optimal-solution probability changed from 0.3401 to 0.6697. Greedy local search achieved a mean best-cut ratio of 1.0000. These are small-scale CPU-simulation results, not evidence of hardware quantum advantage.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jiwonlimwork/qaoa-quantum-optimization/blob/main/qaoa_maxcut_benchmark.ipynb)

![Mean expected approximation ratio by depth](qaoa_outputs/depth_quality.png)

| QAOA layers | Mean expected ratio | Mean P(optimal) | Mean best-of-1,024 ratio | Mean RZZ gates | Median CPU time (s) |
|---:|---:|---:|---:|---:|---:|
| 1 | 0.8334 | 0.3401 | 1.0000 | 10.5 | 0.1397 |
| 2 | 0.9095 | 0.5485 | 1.0000 | 21.0 | 0.3433 |
| 3 | 0.9412 | 0.6697 | 1.0000 | 31.5 | 0.4798 |

## Experimental design

- 4, 6, 8, and 10 vertices/qubits; two connected graph generators (ring with chords and recursive spanning tree with extra edges); three seeds per size and family.
- 24 matched graph instances × 3 QAOA depths = 72 quantum-classical optimization runs.
- Parameterized Qiskit cost and mixer circuits; exact statevector expectation; SciPy COBYLA with two seeded starts and a 90-evaluation cap per restart.
- Exact enumeration establishes the optimal cut. Uniform random sampling and eight-restart greedy local search provide classical reference methods.
- Report expected approximation ratio, optimal-solution probability, best-of-1,024 ideal samples, actual optimizer evaluations, logical circuit depth, gate counts, and CPU runtime.
- Check the Qiskit circuit probabilities against an independently implemented cost phase and mixer on an example graph.

![An example optimal cut](qaoa_outputs/example_maxcut.png)

## Depth, sampling, and resource trade-offs

The 24 cases contain 19 distinct labeled edge lists: the six 4-node cases are the same complete graph. Excluding these six cases, the mean expected ratios are 0.8031, 0.8796, and 0.9216 for p=1, 2, and 3, respectively. The depth trend remains in this sensitivity check.

Depth p=3 improved expected ratio relative to p=1 in 24/24 matched cases. Relative to p=2, p=3 produced a lower expected ratio in 2/24 cases under the fixed evaluation cap. The experiment therefore distinguishes model expressivity from finite-budget optimizer performance.

![Quality and optimal-solution probability by graph size](qaoa_outputs/quality_by_size.png)

Uniform random expectations averaged 0.6478, while its best-of-1,024 sampled ratio averaged 1.0000. Large shot budgets can make the best sampled solution saturate even when the probability distribution differs substantially. The graph below computes the mean chance of observing at least one optimum at several equal ideal shot budgets, excluding parameter-training cost.

![Optimal solution sampling sensitivity](qaoa_outputs/shot_sensitivity.png)

Greater depth also increases logical gate counts and can increase simulation time. Timing values are from one captured CPU run, and should not be interpreted as quantum device execution times or speedup.

![CPU timing and logical circuit resources](qaoa_outputs/runtime_resources.png)

## Reproduce the experiment

1. Open [qaoa_maxcut_benchmark.ipynb](qaoa_maxcut_benchmark.ipynb) in Colab or Jupyter.
2. Select a CPU runtime and run the installation cell, followed by the remaining cells.
3. The notebook creates CSV results, visualizations, environment metadata, and a result archive.

No external dataset, IBM account, credentials, or quantum processor is needed. For local use, run `pip install -r requirements.txt`. These versions reproduce the captured environment; Colab package versions may vary.

## Repository contents

- **qaoa_maxcut_benchmark.ipynb** — English notebook with complete captured experiment outputs.
- **requirements.txt** — pinned dependencies for the reference execution.
- **qaoa_outputs/** — graph edge lists, per-run results, classical baselines, optimizer records, summary tables, shot-sensitivity data, figures, and environment information.

## Limitations

This is an exploratory educational portfolio study on small synthetic graphs. Some seeds may yield repeated or isomorphic topologies. The exact statevector calculation requires exponential storage and is not finite-shot quantum training. The same QAOA evaluation cap does not equalize every method's computational budget. The greedy heuristic is not a state-of-the-art solver. Real hardware noise, compilation, queue times, and error mitigation are not evaluated. No scalable or hardware quantum advantage is claimed.

## References

- Farhi, Goldstone & Gutmann (2014), [A Quantum Approximate Optimization Algorithm](https://arxiv.org/abs/1411.4028).
- [IBM Quantum QAOA tutorial](https://quantum.cloud.ibm.com/docs/en/tutorials/quantum-approximate-optimization-algorithm).
