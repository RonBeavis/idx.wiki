### Parent ion mass windowing

When a user sets the parent ion mass tolerance for a search (_e.g._ &plusmn; 20 ppm), they are using their experience and intuition to limit the search to a range of parent ion mass accuracies very likely to encompass all of the measurements. In practice, modern high resolution instruments can measure the parent ion mass to an accuracy much better than &plusmn; 20 ppm, but a combination of systematic errors can move the parent ion mass accuracy distribution away from being centered at 0 ppm in any particular experiment.

Using a parent ion mass accuracy that is much larger than the actual distribution can artificially inflate the number of false positive assignments in a result set, because the number of false positives per ppm is approximately the same across a limited tolerance range. Therefore, a result set created using &plusmn; 20 ppm will have twice as many false positives as a result set created using &plusmn; 10 ppm.

SE makes it easy to compensate for this effect by automatically finding the best range of mass accuracy in a result set. This windowing is performed in _display_ids.py_ using the _find_limits()_ method. The mass accuracy window determined by this algorithm is used to limit the results recorded in the output file. This limiting process applies the same accuracy window to parents determined from either A0 or A1 peaks.

![Parent ion windowing example](https://github.com/RonBeavis/SE/blob/master/img/windowing.png)

Figure 1. Parent ion mass accuracy distribution for &plusmn; 20 pm and the window selected by the algorithm (in yellow).

### Redundant peptide acceleration

Even in protein sequence collections that are considered to be _non-redundant_, there will be some peptides that are repeated. This feature detects repeated peptides and tracks them without repeating their analysis, taking care to deal with positional modifications properly. Therefore, the run-time for any collection of kernels will scale as less than what would be expected based on the total number of kernels in the collection. This behavior can reduce the time required for the calculation significantly when testing multi-species kernel collections.
