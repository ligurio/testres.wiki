[`git test`](https://github.com/ligurio/git-test) is a command-line script for running automated tests against commits in a Git repository. It is especially targeted at developers who like their tests to pass on *every* commit in a branch, not just the branch tip.

`git test` will test the commits in the specified range, reporting any failures. The results of running tests are also recorded permanently in your repository as Git "notes" (see [`git-notes(1)`](https://git-scm.com/docs/git-notes)). `testres` can use these notes as a backend. 

## Usage

First install `git test`:

```
$ git clone https://github.com/ligurio/git-test && cd git-test && make install`
$ git config --global alias.test '!git-test'
```

Then define the test that you would like to run; for example,

`$ git test add "make -j8 && make test"`

The string that you specify can be an arbitrary command; it is run with `sh -c`. Its exit code should be 0 if the test passes, or non-zero if it fails. The test definition is stored in your Git config.

By default, `git test run` tests `HEAD`:

`$ git test run`

One can even run tests for a range of commits:

```
git test run --retest bdcd9e8448bfd00bb61cfbe962f1cb492bdf881c d5de104492d97cb10666348bf2256eff8af5602b

Using test default; command: echo PASS
bdcd9e8448bfd00bb61cfbe962f1cb492bdf881c^{tree} known-good
Tree bdcd9e8^{tree} is already known to be good.

commit d5de104492d97cb10666348bf2256eff8af5602b (HEAD)
Author: Sergey Bronnikov <estetus@gmail.com>
Date:   Fri Jul 10 16:41:48 2020 +0300

    make: merge phony targets and introduce install target

PASS
d5de104492d97cb10666348bf2256eff8af5602b^{tree} good
Marked tree d5de104492d97cb10666348bf2256eff8af5602b^{tree} to be good

ALL TESTS SUCCESSFUL
```

With `git test` one can easily setup `pure man` continuous integration system.
- setup `git test` on a remote machine
- clone target Git repository to a remote machine
- setup pull and run `git test` and push for a repository using `cron(8)` with desired time slots
- [limit permissions](https://stackoverflow.com/questions/38864405/how-to-restrict-access-to-master-branch-on-git) for a user that will run push to a remote repository
- test results can be viewed locally with `git test results` or with web interface using `testres.cgi`

## Who else supports GIT as a storage

### Support raw notes

- [cgit](https://git.zx2c4.com/cgit/tree/cgitrc.5.txt)
- [Gitea 1.9.0+](https://blog.gitea.io/2019/07/gitea-1.9.0-is-released/)
- [kit: Kernel Improved Toolkit](https://github.com/dvyukov/kit)
- [GitHub](https://github.blog/2010-08-25-git-notes-display/) (support has been removed)

### Continuous integration and testing

- [cgit](https://git.zx2c4.com/cgit/tree/cgitrc.5.txt) supports test results saved to Git notes (patch pending).
- [git-testres](https://github.com/ligurio/testres)
- [git-test](https://github.com/mhagger/git-test)
- https://lore.kernel.org/workflows/CACT4Y+YSC5zkJNy2U7YyZM_FV2XO1aFQDjoUgm5ifAUNxvYu9g@mail.gmail.com/T/#u
- [Jenkins CI](https://plugins.jenkins.io/git-notes/)
- [google-git-notes-publisher-plugin](https://github.com/jenkinsci/google-git-notes-publisher-plugin)

### Bug tracking

- [git-bug](https://github.com/MichaelMure/git-bug)
- [git-dit](https://github.com/neithernut/git-dit)

### Code review

- [Gerrit](https://gerrit.googlesource.com/plugins/reviewnotes/%2B/master/src/main/resources/Documentation/refs-notes-review.md) - the code review data is stored in git-notes.
- [git-appraise](https://github.com/google/git-appraise) - the code review data is stored in [git-notes](https://git-scm.com/docs/git-notes) ([schema](https://github.com/google/git-appraise/tree/master/schema))
- [git-appraise-web](https://github.com/google/git-appraise-web)
- [git-appraise-eclipse](https://github.com/google/git-appraise-eclipse)