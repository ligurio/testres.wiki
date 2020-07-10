[`git test`](https://github.com/ligurio/git-test) is a command-line script for running automated tests against commits in a Git repository. It is especially targeted at developers who like their tests to pass on *every* commit in a branch, not just the branch tip.

`git test` will test the commits in the specified range, reporting any failures. The results of running tests are also recorded permanently in your repository as Git "notes" (see [`git-notes(1)`](https://git-scm.com/docs/git-notes)). `testres` can use these notes as a backend. 

## Usage

First install `git test`:

`git clone https://github.com/ligurio/git-test && cd git-test && make install`
`git config --global alias.test '!git-test'`

Then define the test that you would like to run; for example,

`$ git test add "make -j8 && make test"`

The string that you specify can be an arbitrary command; it is run with `sh -c`. Its exit code should be 0 if the test passes, or non-zero if it fails. The test definition is stored in your Git config.

By default, `git test run` tests `HEAD`:

`$ git test run`

Point `tesres` to a Git-directory with test results:

`$ testres -s GIT_DIRECTORY`

## Who else supports GIT as a storage

- `test results` [git-testres](https://github.com/ligurio/testres)
- `test results` [git-test](https://github.com/mhagger/git-test)
- `bug tracking` [git-bug](https://github.com/MichaelMure/git-bug)
- `code review` [Gerrit](https://gerrit.googlesource.com/plugins/reviewnotes/%2B/master/src/main/resources/Documentation/refs-notes-review.md) - the code review data is stored in git-notes.
- `code review` [git-appraise](https://github.com/google/git-appraise) - the code review data is stored in [git-notes](https://git-scm.com/docs/git-notes) ([schema](https://github.com/google/git-appraise/tree/master/schema))
- `continuous integration` https://lore.kernel.org/workflows/CACT4Y+YSC5zkJNy2U7YyZM_FV2XO1aFQDjoUgm5ifAUNxvYu9g@mail.gmail.com/T/#u
- `code review` [git-appraise-web](https://github.com/google/git-appraise-web)
- `code review` [git-appraise-eclipse](https://github.com/google/git-appraise-eclipse)
- `code review` [google-git-notes-publisher-plugin](https://github.com/jenkinsci/google-git-notes-publisher-plugin)
- ~~[GitHub](https://github.blog/2010-08-25-git-notes-display/)~~ - show notes
- [Gitea 1.9.0+](https://blog.gitea.io/2019/07/gitea-1.9.0-is-released/) - show notes
- See also: [kit: Kernel Improved Toolkit](https://github.com/dvyukov/kit)