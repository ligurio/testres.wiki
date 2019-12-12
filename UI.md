## Test results visualization

### Console UI

- testrepository https://wiki.openstack.org/wiki/Testr
- OpenStack (subunit2graph)
  - ([Subunit2SQL: Tracking Individual Test Results in OpenStack's CI System](https://www.youtube.com/watch?v=rGyDlExOs94))
  - https://docs.openstack.org/subunit2sql/latest/cli/graph.html#subunit2sql-graph

### Web UI

- Commercial software:
  - [vzt-results](https://habrahabr.ru/post/204292/) (Parallels) [скриншот](https://hsto.org/getpro/habr/post_images/a00/2b1/d7c/a002b1d7cd103ffa7e591c2c3fb90545.png)
  - KL Dashboard (Kaspersky Lab)
  - [StackViz](http://git.openstack.org/cgit/openstack/stackviz/) https://www.slideshare.net/masayukiigawa/openstack-upstreamci (slides 21, 22, 23)
  - [Odeneye](https://labs.spotify.com/2019/11/18/test-flakiness-methods-for-identifying-and-dealing-with-flaky-tests/) (Spotify)
  - Chromium
    - https://www.chromium.org/developers/testing/flakiness-dashboard
    - Chromium https://test-results.appspot.com/
  - Apple XCode https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/chapters/05-running_tests.html
  - MS TFS
    - [create test results chart](https://docs.microsoft.com/en-us/vsts/manual-test/getting-started/track-test-status)
    - [review test results](https://docs.microsoft.com/ru-ru/azure/devops/pipelines/test/review-continuous-test-results-after-build)
    - https://docs.microsoft.com/en-us/azure/devops/report/dashboards/configure-test-results-trend?view=azure-devops
    - https://docs.microsoft.com/en-us/azure/devops/pipelines/test/test-analytics?view=azure-devops
    - https://docs.microsoft.com/en-us/azure/devops/test/track-test-status?view=azure-devops
  - TestRail http://docs.gurock.com/testrail-integration/dashboards-introduction
  - Overload https://overload.yandex.net/39467
  - JMeter Dashboard https://jmeter.apache.org/usermanual/generating-dashboard.html
- Opensource software:
  - Rust https://perf.rust-lang.org/
  - tbot (embedded) http://xeidos.ddns.net/tbot/id_189/html_log.html
  - Linux Kernel
     - https://l4x.org/k/?byvernew
     - https://kernelci.org/
     - [kisskb](http://kisskb.ellerman.id.au/kisskb/)
     - [syzkaller dashboard](https://syzkaller.appspot.com/upstream)
  - OpenBSD http://bluhm.genua.de/regress/results/regress.html
  - Piglit https://people.freedesktop.org/~nh/piglit/results/all/index.html
  - BuildBot https://taskotron.fedoraproject.org/taskmaster/waterfall
  - Allure https://docs.qameta.io/allure/#_graphs, https://ci.qameta.io/
  - Mozilla https://treeherder.mozilla.org
  - Boost http://www.boost.org/development/tests/develop/developer/summary.html
  - FFmpeg http://fate.ffmpeg.org/
  - PostgreSQL Buildfarm https://buildfarm.postgresql.org/cgi-bin/show_failures.pl
  - ReactOS regression tests https://www.reactos.org/testman/
  - OpenResty https://qa.openresty.org/
  - Redis http://ci.redis.io/
  - NetBSD ATF
    - https://releng.netbsd.org/b5reports/i386/
    - https://www-soc.lip6.fr/~bouyer/NetBSD-tests/qemu/netbsd-8/
    - https://releng.netbsd.org/test-results.html
  - LTP ([source](https://github.com/linux-test-project/ltp/tree/master/pan/cgi)) http://www.lineo.co.jp/ltp/linux-4.3-results/result.html
  - LibVirt https://berrange.fedorapeople.org/libvirt-tck/results/libvirt-tck-f10-fixed.html
  - Buildbot http://toolchain.lug-owl.de/buildbot/
  - Linaro QA reports https://qa-reports.linaro.org/
  - OpenStack Rally http://artifacts.opnfv.org/logs/functest/huawei-us-deploy-vm-1/brahmaputra/2016-02-16_13-26-56/brahmaputra/rally/opnfv-neutron.html#/NeutronNetworks.create_and_list_routers/overview
  - Hydra https://hydra.nixos.org/jobset/gnu/datamash-master/evals
  - CDash https://my.cdash.org/
  - MESA CI https://mesa-ci.01.org/
  - OpenGL https://share.lunarg.com/opengl_request/home?limit=20;q=;mine=false;status=New,Testing,Complete;test_type=Report,Test
  - TestCube https://github.com/tobyqin/testcube
  - Intel GFX https://intel-gfx-ci.01.org/cibuglog/index.html
  - Web Platform Tests: [wpt.fyi](https://wpt.fyi/) and [source code](https://github.com/web-platform-tests/wpt.fyi)
  - Kubernetes https://k8s-testgrid.appspot.com/, https://storage.googleapis.com/k8s-gubernator/triage/index.html
  - QT https://testresults.qt.io
  - Canonical https://bileto.ubuntu.com/
  - QUIC https://quic-tracker.info.ucl.ac.be/
  - Wine https://test.winehq.org/data/, https://testbot.winehq.org/
  - WebGL https://www.khronos.org/registry/webgl/sdk/tests/webgl-conformance-tests.html