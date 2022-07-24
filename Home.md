# Frequently Asked Questions about Morphometrics-for-Mathematica
### by P. David Polly

![](https://pollylab.indiana.edu/software/GMMIcon.jpg)

## What is Morphometrics for Mathematica?

This software is an add-on package for Mathematica(c) by Wolfram, Inc. that performs basic geometric morphometrics functions (and non-GMM as well), including Procrustes superimposition, thin-plate spline graphics, Centroid Size calculation, Procrustes distance calculation, Mantel tests, Ancestral Node reconstruction, Euclidean Distance Matrix Analysis (EDMA), and import function for TPS files..

## How do I install Morphometrics for Mathematica?

1. Download the latest version of the package at https://github.com/pdpolly/Morphometrics-for-Mathematica  (right click on link to save as file)
2. Open the file in Mathematica
3. Under the File menu, choose “Install”
4. Under Type of Item choose “Package”, under source choose the file you just saved, under Install Name choose a short name for the package (e.g., “PollyMorphometrics”)
5. Once installed, enter the command “<<PollyMorphometrics`” to use the functions.
6. Use the function MorphometricsVersion[] to determine which version you have installed.

## Where is the documentation?

Morphometrics for Mathematica is documented in [the PDF user guide](https://github.com/pdpolly/Morphometrics-for-Mathematica/blob/main/Guide%20to%20PollyMorphometrics%2012.4.pdf) that is located in the repository.

## What features does Morphometrics for Mathematica have?

The package has functions for Procrustes superimposition; creating equally spaced semilandmarks around a digitized curve; flipping sets of landmarks; performing basic shape analysis with 2D or 3D landmarks; replacing missing landmarks with their bilateral counterparts; drawing  thin-plate spline shape models; performing Euclidean Distance Matrix Analysis (EDMA); calculating centroid sizes; testing for differences in shape using Mantel tests, RV coefficients, CR coefficients, shape MANOVAs, and two-block partial least squares (2B-PLS); performing multivariate regression with the proper adjustments for Procrustes superimposed data; projecting phylogenetic trees into morphospace to produce a so-called "phylo morphospace"; reconstructing ancestral shapes; and calculating the probability that a real fossil shape could be an ancestor under a Brownian motion model of evolution.

## Does this package have any dependencies?

Yes. Some functions in this package require that [Phylogenetics for Mathematica](https://github.com/pdpolly/Phylogenetics-for-Mathematica) also be installed. 

## How do I cite Morphometrics for Mathematica?

Polly, P.D. 2022. Geometric morphometrics for Mathematica. Version 12.4. https://github.com/pdpolly/Morphometrics-for-Mathematica

## The package includes a function for Phylogenetic Principal Components Analysis for geometric morphometric (and other) data.  Should I use it?

No. Not normally. Phylogenetic PCA (pPCA) does not do what most people think it does, namely it does not remove phylogenetic correlation from a PCA plot (in fact, it is mathematically impossible to remove phylogenetic correlation from a PCA). That said, there may be instances when a phylogenetic PCA is desirable, and this function will do it. But proceed carefully. You can find out more about what phylogenetic PCA does and does not do in [the paper we wrote about it](https://pollylab.indiana.edu/doc/papers/Polly%20et%20al.,%202013,%20Phylogenetic%20PCA.pdf) or, in a more succinct form, in [Liam Revell's original paper](https://onlinelibrary.wiley.com/doi/10.1111/j.1558-5646.2009.00804.x).
