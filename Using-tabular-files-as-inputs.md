## Content
Most of the vignettes in `heemod`, including `vignette("homogeneous", package = "heemod")`, `vignette("non-homogeneous", package = "heemod")` and `vignette("probabilistic", package = "heemod")`, provide input to heemod through the console. Models with large numbers of states and transition probabilities might be unwieldy to enter at the keyboard, and in that case, and possibly others, it may be convenient to specify model inputs in files and have those files read into the system.

This vignette demonstrates how to make and use files to input states, transition matrices, parameters, and other inputs to heemod. As an example, we will use the total hip replacement model from [Decision Modelling for Health Economic Evaluation](http://ukcatalogue.oup.com/product/9780198526629.do), which is discussed in `vignette("non-homogeneous", package = "heemod")`. It further introduces `run_models_from_files`, a function that reads those files and then runs a suite of analyses (including, depending on inputs, deterministic and probabilistic sensitivity analyses, and acceptability curve calculation) and optionally writes out results to disk.

## Expected File Inputs
To define a model in heemod, we have to provide the states, transition probabilities and model parameters at minimum. We show here how to provide these inputs via CSV, XLS or XLSX files. Hereinafter, these types of files are referenced as **tabular inputs**. (Optional additional tabular inputs will be discussed later.)

Each of these inputs must be provided in a separate file. We deliver links to these files to heemod via a specification file. This file acts as an ‘umbrella’ file atop of the single inputs. We first have a look at the specification file and then examine each input file separately.

*Warning for users of the XLS format:*  
The XLS (and XLSX) files are read in using package `readxl`. As of version 0.1.1 of this package, we are aware of the current issue: If an XLS file contains strings and numeric values in one column, the numeric values get rounded to 6 decimal places (regardless of the format or precission in the XLS file). We recommend, therefore, to use solely the CSV or XLSX format.

## Specification file
Let us look at the specification file first, read in simply as a .csv file:  
     specificationFile = system.file("extdata", "THR/THR_specification.csv", package = "heemod")
read.csv(specificationFile)