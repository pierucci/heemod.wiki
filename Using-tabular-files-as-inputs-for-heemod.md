## Content
Most of the vignettes in `heemod`, including `vignette("homogeneous", package = "heemod")`, `vignette("non-homogeneous", package = "heemod")` and `vignette("probabilistic", package = "heemod")`, provide input to heemod through the console. Models with large numbers of states and transition probabilities might be unwieldy to enter at the keyboard, and in that case, and possibly others, it may be convenient to specify model inputs in files and have those files read into the system.

This vignette demonstrates how to make and use files to input states, transition matrices, parameters, and other inputs to heemod. As an example, we will use the total hip replacement model from [Decision Modelling for Health Economic Evaluation](http://ukcatalogue.oup.com/product/9780198526629.do), which is discussed in `vignette("non-homogeneous", package = "heemod")`. It further introduces `run_models_from_files`, a function that reads those files and then runs a suite of analyses (including, depending on inputs, deterministic and probabilistic sensitivity analyses, and acceptability curve calculation) and optionally writes out results to disk.

## Expected File Inputs
...