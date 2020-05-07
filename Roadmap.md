### TODO

- SubUnit v2 support: https://github.com/jwerle/libutf8
- GIT backend:
  - https://github.com/mhagger/git-test/blob/master/bin/git-test
  - libgit2 https://libgit2.org/libgit2/#HEAD/group/note/git_note_foreach
  - https://mirrors.edge.kernel.org/pub/software/scm/git/docs/user-manual.html#object-details
  - git-notes(1) https://git-scm.com/docs/git-notes
  - git: https://github.com/git/git
  - поддержать поля из описания коммитов: `Tested-by`. Так делает например [patchew](https://github.com/patchew-project/patchew): `Recognize various statuses (picking up "Reviewed-by", "Tested-by", etc.) of the patch series from the patch email and replies.`
- показывать 'transitions' - тесты с переходами в статусах: PASS -> FAIL, FAIL -> PASS etc
- показывать время выполнения теста и медиану по предыдущим запускам
- перейти на использование строк в парсерах, чтобы удобнее было фаззить
- ML https://github.com/attractivechaos/kann
- [`testres-contrib`](https://github.com/ligurio/snippets/tree/master/testres-contrib)
- ~~разделить код на `testres` и `testres.cgi`~~
- интегрировать тесты
  - https://github.com/ligurio/grammars/blob/master/testanything.lark
  - https://github.com/ligurio/grammars/blob/master/subunit_v1.lark
- документация:
  - добавить секцию про метрики ([slowest test](https://semaphoreci.com/blog/2015/11/20/semaphore-insights.html) and slowest_threshold, APFD, Average Time Execution, Mean Time to Diagnosis, total time spend, pass rate)
  - добавить секцию про графики (диаграмма "сгорания" тестов, график общего количества успешных и неуспешных тестов)
  - добавить секцию про поиск 
- разбирать JUnit c помощью своего парсера
  - https://github.com/kristapsdz/divecmd/blob/master/parser.c
  - http://mandoc.bsd.lv/cgi-bin/cvsweb/~checkout~/parse.c?rev=1.46&content-type=text/plain&cvsroot=docbook2mdoc     
  - https://github.com/ooxi/xml.c
  - https://dev.yorhel.nl/yxml
- мини-графики https://github.com/zserge/metric
- сортировка отчетов по дате
- импортировать парсер SubUnit на yacc/lex
- SVG favicon
- color bar в scroll-bar (быстро находить упавшие тесты в длинном репорте)

### Postponed

- прикрепленные файлы (`JUnit`, `SubUnit`)
  - https://wiki.jenkins.io/display/JENKINS/JUnit+Attachments+Plugin
  - https://kohsuke.org/2012/03/13/attaching-files-to-junit-tests/
- Страница "Список результатов":
  - [burndown chart](https://speakerdeck.com/sergeyb/razrabotka-kommierchieskogho-po-s-vysokoi-doliei-innovatsii-na-primierie-virtuozzo)
- тулбар: лого со ссылкой на индекс, Home, Insights, поле поиска
- Страница сравнения отчетов:
  - junit2html
    - https://inorton.gitlab.io/-/junit2html/-/jobs/110456698/artifacts/junit2htmlreport/tests/matrix-example.html
    - https://inorton.gitlab.io/-/junit2html/-/jobs/110456698/artifacts/junit2html-py36.xml.html
  - повернутые заголовки столбцов: https://hydra.nixos.org/static/css/rotated-th.css ([hydra](https://hydra.nixos.org/jobset/gnu/coreutils-master#tabs-jobs) и [buildbot](http://builds.wpt.fyi/#/console)) и https://jenkins.mono-project.com/job/test-mono-mainline-linux/
- [keyboard shortcuts](https://nedbatchelder.com/files/sample_coverage_html/cogapp_test_whiteutils_py.html)
  - next PASS, FAIL, SKIP
- поддержка [поиска](https://github.com/ligurio/recidive/wiki/Search-support) с синтаксисом
- Examples:
  - https://github.com/mehrdadrad/mylg
  - https://github.com/DarthSim/shorty
- Open Graph markup on the report page http://ogp.me/
- high-order functions? (foreach_report(reportq, print), foreach_report(reportq, search), ...)
- [выявление flaky тестов](Flakiness) (как?)
- Страница "Список результатов":
  - heatmap (see GitHub and https://bl.ocks.org/officeofjane/11b54880abcb6b844637cb1d7a120cd5)
- Страница "Детали отчета":
  - syntax highlighting of raw reports using highlight.js
  - добавление текста к отчету (комментарий, ссылка, свойство (UDA: [1](https://taskwarrior.org/docs/udas.html), [2](        https://taskwarrior.org/docs/terminology.html#uda)) или тег) или [ссылки на pastebin](https://docs.pytest.org/en/latest/usage.html#creating-resultlog-format-files)
  - cписок похожих тестовых прогонов и проблем:
    - по backtrace (сложно)
    - по названию теста
    - по похожести куска лога для теста
  - [print page CSS](https://www.w3schools.com/css/css3_mediaqueries.asp)
- поиск одинаковых репортов (rebucket support) [Compare stack traces](https://github.com/ligurio/recidive/wiki/Compare-stack-traces)
- анализ отчётов (Test Insights)
  - встроенный язык для пользовательских скриптов для анализа (LUA? TCL?)
  - пример: https://wpt.fyi/insights
- фильтры
  - https://git.zx2c4.com/cgit/tree/filters
  - авторизация
- search autocomplete [awesomplete](https://leaverou.github.io/awesomplete/), [typeahead.js](https://github.com/twitter/typeahead.js)
- [Release by tagging](https://github.com/ligurio/gromit/blob/master/.travis.yml) and badge "[release]: https://github.com/ligurio/recidive/releases/latest "Latest release"", https://github.com/ekanite/ekanite/releases
- Passwordless authentication via mail: [authboss](https://github.com/volatiletech/authboss), [passwordless](https://github.com/iamjem/go-passwordless-demo), [portier](https://portier.github.io/)
- поддержка дополнительных полей в JUnit (https://docs.pytest.org/en/latest/usage.html)
  - record_xml_attribute
  - record_property
  - add_global_property
- хранить результаты в sqlite
- загружать результаты из CMake (https://cmake.org/cmake/help/latest/manual/ctest.1.html#ctest-submit-step)
- децентрализация с [ActivityPub](https://activitypub.rocks/) (см. [ForgeFed](https://notabug.org/peers/forgefed/src/master/doc/README.md))

### Done

- ~~[issue.js](https://www.w3.org/TR/webdriver/issue.js), [bug-assist.js](https://w3c.github.io/webcomponents/explainer/bug-assist.js) (https://github.com/w3c/webcomponents/blob/gh-pages/assets/scripts/bug-assist.js) ([пример](https://www.w3.org/TR/webdriver/))~~
- ~~pass rate~~
- ~~прогресс-бар https://sogo.nu/bugs/roadmap_page.php~~
- ~~TGUID (see: [1](http://fuegotest.org/ffiles/Test-Standards-LC-2017.pdf), [2](https://elinux.org/images/6/60/Tips-for-Writing-Good-Tests-for-Linux-2018-03-ELC.pdf))~~
- ~~gprof-compatible output: [gprof2dot](https://github.com/jrfonseca/gprof2dot), [flamegraph](https://github.com/brendangregg/FlameGraph)~~
- ~~[Write an article about formats](https://gist.github.com/ligurio/6efa8576e175fa0fb5d04cfe5c85a2a5)~~
- Formats:
  - ~~[TAP (TestAnythingProtocol)](https://github.com/ligurio/go-tap)~~ [IETF draft](https://github.com/TestAnything/test-anything-protocol/blob/master/output/draft-vaidya-test-anything-protocol-00.txt)
  - ~~[JUnit](https://github.com/ligurio/go-junit)~~
  - ~~[SubUnit](https://github.com/ligurio/go-subunit)~~
- ~~Add support of formats to [highlight.js](https://highlightjs.org/):~~
  - ~~SubUnit - [Version 9.6.0](https://highlightjs.org/#news-96)~~
  - ~~TAP (TestAnythingProtocol) - [Version 9.5.0](https://highlightjs.org/#news-95)~~
- ~~Make EBNF notation for TAP and SubUnit~~
- ~~графики~~:
  - ~~https://github.com/ajstarks/svgo~~
  - ~~https://github.com/wcharczuk/go-chart~~
- ~~per testcase: APFD (Average Percentage of Fault Detected), среднее время выполнения (для прогнозирования)~~
- Страница "Список результатов":
  - ~~дата сбоку от таблицы с результатами~~ см. https://wpt.fyi/runs?label=master&from=2019-01-18T00%3A00
- Страница "Детали отчета":
  - ~~общий success rate~~
  - ~~самый медленный упавший тест~~
  - ~~total time spend~~
- ~~поддержка поиска по названиями тестсьютов и тесткейсов~~
- ~~переключить парсер SubUnit на cmake~~
- ~~переключить парсер TAP на cmake~~
- ~~импортировать парсер TAP на yacc/lex~~
- ~~в конец отчета (CTest)~~:
```
-------------------------------------------------------------------------------
Test Results:
  Failed       :      8
  Passed       :     40

или

154/161 Test   #5: TestSynchBarrier .........................   Passed   18.74 sec
155/161 Test #158: TestRdTkNinePatch ........................   Passed    0.10 sec
156/161 Test #150: TestPrimitivesColors .....................   Passed    2.42 sec
        Start 159: TestClientRdpFile
        Start 160: TestClientChannels
        Start 161: TestClientCmdLine
157/161 Test #157: TestPrimitivesYCoCg ......................   Passed    1.12 sec
158/161 Test #159: TestClientRdpFile ........................   Passed    0.13 sec
159/161 Test #160: TestClientChannels .......................   Passed    0.12 sec
160/161 Test #161: TestClientCmdLine ........................***Failed    0.12 sec
161/161 Test #156: TestPrimitivesYCbCr ......................   Passed    7.57 sec

98% tests passed, 3 tests failed out of 161

Total Test time (real) =  26.10 sec

The following tests FAILED:
          1 - SingleTest (Failed)
        134 - Test_x509_cert_info (Failed)
        161 - TestClientCmdLine (Failed)
```