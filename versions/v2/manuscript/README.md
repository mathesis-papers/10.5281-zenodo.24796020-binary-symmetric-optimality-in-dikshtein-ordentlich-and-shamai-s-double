# Binary symmetric optimality in the double-sided bottleneck

Build `note.tex` with Tectonic 0.17.0 using `tectonic note.tex`, or run `pdflatex note.tex` twice. The bibliography is included in the LaTeX source. The text is licensed CC BY 4.0.

Theorem 1 gives the information bottleneck value on a closed interval and characterizes the optimizing posterior laws at positive correlations in that interval. Its boundary-budget formula holds throughout the reduced crossover domain. Corollary 2 gives the comparison for channels with one symmetric posterior law at every crossover.

The linked Lean declaration `DoubleSidedBottleneckBSC.result` proves feasible attainment on a nonempty interval for each budget pair. `DoubleSidedBottleneckMoments.posterior_local_optimality` proves the finite posterior comparison for correlations up to and including the smaller bound \(1/(1+6M)\). The larger interval, its value formula and equality characterization, and Corollary 2 are given by the written proofs.
