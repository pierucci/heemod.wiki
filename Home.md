# Coding standards for `heemod`

  * Try to divide the code in meaningful functions, write [bricks not monoliths](http://www.burns-stat.com/bricks-not-monoliths/).
  * Write tests for all the features you add with the [`testthat` package](http://r-pkgs.had.co.nz/tests.html).
  * Test the package with `R CMD check --as-cran`.
  * Document all your functions with the [`roxygen` package](http://r-pkgs.had.co.nz/man.html).
  * Only export functions needed by the user. For simplicity of use keep the number of exported functions as low as possible. Consider using generics.
  * Use S3 generics. Avoid S4.
  * Use Hadley Wickham [style guide](http://adv-r.had.co.nz/Style.html).
  * Use [snake case](https://en.wikipedia.org/wiki/Snake_case) variable naming.
 