- https://arxiv.org/pdf/1907.01466.pdf
- https://semaphoreci.com/blog/2017/04/20/flaky-tests.html

### Борьба с flaky

- отделение от других тестов
  - разметка в коде теста (Allure)
  - добавление в базу flaky тестов (Google, Chromium, [Azure DevOps](https://docs.microsoft.com/en-us/azure/devops/pipelines/test/flaky-test-management?view=azure-devops))
  - карантин (исключение теста из тестирования и заведение бага на разработчика тестов)
- переписывание кода теста (например на более низком уровне)
- исправление кода теста
- удаление теста

### Выявление flaky тестов

- перезапуск упавших тестов (поддержка в rspec, pytest, Jenkins, Azure Pipelines и много где ещё)
- Split up test suites
It can be common to split a single test suite into two, such as unit vs integration, and only use the unit test suite as a CI gate. This also helps keep build times manageable as high level tests tend to be slower. However, it means it does become possible for code that breaks the build to be merged, so extra vigilance is needed for monitoring the integration test results.
- история запусков (https://labs.spotify.com/2019/11/18/test-flakiness-methods-for-identifying-and-dealing-with-flaky-tests/)
- собирать покрытие кода ([DeFlaker](https://www.deflaker.org/get-rid-of-your-flakes/)) и сравнивать покрытие между запусками теста
- после изменений теста запускать его N раз и считать `Flakiness % = #failed runs / #total runs`
- считать Flakiness % для регулярных запусков тестов


### Google

- [Chromium Flakiness Dashboard HOWTO](https://www.chromium.org/developers/testing/flakiness-dashboard)
- [Flaky Tests at Google and How We Mitigate Them](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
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

### Allure

- https://docs.qameta.io/allure/#_flaky_tests:

> In real life not all of your tests are stable and always green or always red.
> A test might start to "blink"  i.e. it fails from time-to-time without any obvious reason.
> You could disable such a test, that is a trivial solution.
> However what if you do not want to do that? Say you would like to get more details on possible
> reasons or the test is so critical that even being flaky it provides helpful information?
> You have an option >now to mark such tests in a special way, so the resulting report
> will clearly show them as unstable.

----

- [Eradicating Non-Determinism in Tests](https://martinfowler.com/articles/nonDeterminism.html)