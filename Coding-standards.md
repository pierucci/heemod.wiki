  * Try to divide the code in meaningful functions, write [bricks not monoliths](http://www.burns-stat.com/bricks-not-monoliths/).
  * When adding a feature think whether it can be a particular case of a more generic operation.
  * Keep the functions as simple as possible. _Instead of adding an option, think about what was forcing you to add that option_ (Doug McIlroy).
  * When appropriate, try to follow the [_tidy tools manifesto_](https://cran.r-project.org/web/packages/tidyverse/vignettes/manifesto.html).
  * Use Hadley Wickham [style guide](http://adv-r.had.co.nz/Style.html); use [snake_case](https://en.wikipedia.org/wiki/Snake_case) variable naming.
  * Write tests for all the features you add with the [`testthat` package](http://r-pkgs.had.co.nz/tests.html); test the package with `R CMD check --as-cran`.
  * Document all your functions with the [`roxygen` package](http://r-pkgs.had.co.nz/man.html). Use [`roxygen >= 0.6.0` syntax](https://blog.rstudio.org/2017/02/01/roxygen2-6-0-0/).
  * Only export functions needed by the user. For simplicity of use keep the number of exported functions as low as possible. Consider using generics.
  * Use S3 generics. Avoid S4.
 