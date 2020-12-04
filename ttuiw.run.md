# ttuiw.run

## Tree T Under Implied Weights.

**ttuiw** is a script for TNT () that provides tools for exploring the effect of different concavity constants (k; Goloboff, 2003) on the phylogenetic analysis. It is intended to be used in Windows OS, by accessing the GUI of TNT. Trying to use this script in the TNT console will result in an error. It provides a relatively friendly user interface to conduct the analyses.

## Requirements

To correctly run `ttuiw.run`

## Main window

The window created by ttuiw.run has three sections.

### "k-values to explore..." section.

This section of the window determin

- **From**: this field detemines the initial value of the sequence of k-values to test. The value 0 indicates that the 

- **By**:

- **To**:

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

- Goloboff, P. A. (1993). Estimating character weights during tree search. Cladistics, 9(1), 83-91.
- 