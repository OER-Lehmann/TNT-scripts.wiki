# ttuiw.run

## Tree Traversing Under Implied Weights.

**ttuiw** is a script for TNT (Goloboff _et al._, 2016) that provides tools for exploring the effect of different concavity constants (k; Goloboff, 2003) on the phylogenetic analysis. It is intended to be used in Windows OS, by accessing the GUI of TNT. Trying to use this script in the TNT console will result in an error. It provides a relatively friendly user interface to conduct the analyses.

## Requirements

To correctly run `ttuiw.run` you must first have a loaded matrix in TNT and have enabled the use of macros (this can be done using the `macro=;` command). It is also advisable to have a large tree buffer (`hold;` command).

## Main window

The window created by ttuiw.run has three sections that allow the customization of the analysis and the outputs.

### "k-values to explore..." section.

This section of the window determines the sequence of k-values to test. The sequence must consist of integers and be increasing.

- **From**: this field determines the initial value of the sequence of k-values to test. A value of 0 indicates that the initial iteration of the analysis will be made with equal weights.

- **By**: this field determines the increment for each step of the sequence. Must be a positive integer.

- **To**: this field determines the final value of the sequence. Must be a positive integer. If this number is not exactly reachable by adding the increment to the initial value the sequence will end in the highest number reachable by adding the increment to the initial value that is smaller than the value specified in **To**.

Examples:

From 0, By 2, To 4 produces the following sequences of k-values: equal-weights, 2, and 4.
From 0, By 3, To 10 produces the following sequences of k-values: equal-weights, 3, 6, and 9.
From 3, By 5, To 20 produces the following sequences of k-values: 3, 8, 13, and 18.

### "Things to do..." section.

- **Robinson-Foulds dist.**:

- **Equal trees**:

### "Select search..." section:

In this section you can select the type of search you want to conduct. The available options encompass a wide range of search intensity, but are in now way THE ideal search parameters for every (or any) data set. They are a compromise of speed and overall reliability and as such their results should be carefully interpreted with ample context.

All the search options end with a call to `bb = tbr`, which mean that the TBR algorithm is applied to the trees resulting from the search in order to find any nearby equally-parsimonious trees.

- **Soft traditional**: . It is equivalent to the command `mult = repl 50 tbr hold 3; bb = tbr;`.

- **Normal traditional**: . It is equivalent to the command `mult = repl 100 tbr hold 3; bb = tbr;`.

- **Normal tradition + ratchet**: . It is equivalent to the command `mult = repl 100 tbr hold 3; rat = iter 50 nums 2; bb = tbr;`.

- **Default new techs, 3 hits**: . It is equivalent to the command `xmult = hits 3; bb = tbr;`.

- **Default new techs + drift, 5 hits**: . It is equivalent to the command `xmult = hits 5 drift 10 hold 2; bb = tbr;`.

- **Default new techs + more drift, 10 hits**: . It is equivalent to the command `xmult = hits 10 drift 20 hold 2; bb = tbr;`.

## Outputs

## References

- Goloboff, P. A. (1993). Estimating character weights during tree search. _Cladistics_, 9(1), 83-91.
- Goloboff, P. A. & Catalano, S. (2016). TNT, version 1.5, with a full implementation of phylogenentic morphometrics. _Cladistic_. DOI: 10.1111/cla.12160.
