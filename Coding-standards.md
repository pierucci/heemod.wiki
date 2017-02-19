  * Try to divide the code in meaningful functions, write [bricks not monoliths](http://www.burns-stat.com/bricks-not-monoliths/).
  * Use Hadley Wickham [style guide](http://adv-r.had.co.nz/Style.html).
  * Use [snake_case](https://en.wikipedia.org/wiki/Snake_case) variable naming.
  * Write tests for all the features you add with the [`testthat` package](http://r-pkgs.had.co.nz/tests.html).
  * Test the package with `R CMD check --as-cran`.
  * Document all your functions with the [`roxygen` package](http://r-pkgs.had.co.nz/man.html). Use `roxygen >= 0.6.0` syntax.
  * Only export functions needed by the user. For simplicity of use keep the number of exported functions as low as possible. Consider using generics.
  * Use S3 generics. Avoid S4.
 