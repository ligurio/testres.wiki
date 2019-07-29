### Chromium

- [Chromium Flakiness Dashboard HOWTO](https://www.chromium.org/developers/testing/flakiness-dashboard)

### Allure

- https://docs.qameta.io/allure/#_flaky_tests:

> In real life not all of your tests are stable and always green or always red.
> A test might start to "blink"  i.e. it fails from time-to-time without any obvious reason.
> You could disable such a test, that is a trivial solution.
> However what if you do not want to do that? Say you would like to get more details on possible
> reasons or the test is so critical that even being flaky it provides helpful information?
> You have an option >now to mark such tests in a special way, so the resulting report
> will clearly show them as unstable.

### Google

- Sebastian Elbaum, Andrew Mclaughlin, and John Penix, "The Google Dataset of Testing Results", https://code.google.com/p/google-shared-dataset-of-test-suite-results, 2014.
- [Advances in Continuous Integration Testing @Google](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/f8c51ece11389278d51fb5b96fd5570b60bd8ada.pdf)
- [Flaky Tests at Google and How We Mitigate Them](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
- [Who Broke the Build? Automatically Identifying Changes That Induce Test Failures In Continuous Integration at Google Scale](https://ai.google/research/pubs/pub45794)
- [The State of Continuous Integration Testing @Google](https://ai.google/research/pubs/pub45880)

### Microsoft

- [DeFlaker: Automatically Detecting Flaky Tests](https://www.jonbell.net/icse18-deflaker.pdf)
- [Winning with Flaky Test Automation](http://uploads.pnsqc.org/2016/papers/12.WinningWithFlakyTestAutomation.pdf)
- [Eliminating Flaky Tests](https://docs.microsoft.com/en-us/azure/devops/learn/devops-at-microsoft/eliminating-flaky-tests)

### Jenkins

- [Test Results Analyzer Plugin](https://wiki.jenkins.io/display/JENKINS/Test+Results+Analyzer+Plugin)
- [Flaky Test Handler Plugin](https://wiki.jenkins.io/display/JENKINS/Flaky+Test+Handler+Plugin) -  plugin is used to provide various support for handling flaky tests. It includes support for the latest version of the Maven surefire plug-in which produces additional data about test flakiness using the new "rerunFailingTestsCount" option. Finally it aggregates statistics of tests (passes, fails and flakes) over Git revisions.

### PyTest

- https://docs.pytest.org/en/latest/flaky.html

### Dropbox

[Athena: Our automated build health management system](https://blogs.dropbox.com/tech/2019/05/athena-our-automated-build-health-management-system/):
> To determine whether a test is flaky, we rerun it on a commit where it has passed before.
> The test is quarantined if it flaps from passing to failing across multiple hosts.
> To deal with environmental failures, the test is rerun on the latest stable commit.

----

- [Eradicating Non-Determinism in Tests](https://martinfowler.com/articles/nonDeterminism.html)