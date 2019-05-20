[`git test`](https://github.com/mhagger/git-test) is a command-line script for running automated tests against commits in a Git repository. It is especially targeted at developers who like their tests to pass on *every* commit in a branch, not just the branch tip.

`git test` will test the commits in the specified range, reporting any failures. The pass/fail results of running tests are also recorded permanently in your repository as Git "notes" (see [`git-notes(1)`](https://git-scm.com/docs/git-notes)). `testres` can use these notes as a backend. 

## Usage

First define the test that you would like to run; for example,

    git test add "make -j8 && make test"

The string that you specify can be an arbitrary command; it is run with `sh -c`. Its exit code should be 0 if the test passes, or nonzero if it fails. The test definition is stored in your Git config.

By default, `git test run` tests `HEAD`:

    git test run

Point `tesres` to a Git-directory with test results:

    testres -s GIT_DIRECTORY
```