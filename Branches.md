`heemod` branches follow the *git flow* branching model. Everything is explained [here](http://nvie.com/posts/a-successful-git-branching-model/). Consider using the `git-flow` extension, described [here](http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/).

In practice, if you want to fix a bug or add a feature:

  * If you don't have write access to the repository, do a [[pull request|Pull requests]].

If you have write access:

  * Create an issue on the topic on Github.
  * Create a `feature` or `bugfix` branch with `git-flow`.
  * Call if `issue_*` where `*` is the ID of the issue you just created.
  * Do your stuff.