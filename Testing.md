### Load testing

- ```ab -k -c 100 -n 1000 https://127.0.0.1:8080/testres.cgi?index```
- [siege](https://github.com/JoeDog/siege) (see [example](https://chromium.googlesource.com/infra/infra/+/master/appengine/monorail/benchmark/search-urls.txt)):

```
# This is a bunch of URLs that can be hit to measure performance.
# Use 'make siege' to run it.
# Or 'siege -c 4 -f search-urls.txt'
#
# Use one of these lines to choose the server and project.
INDEX_PAGE=https://127.0.0.1:8080/testres.cgi
${INDEX_PAGE}
${INDEX_PAGE}
${INDEX_PAGE}
${INDEX_PAGE}
${INDEX_PAGE}?show=c70544f32aeda4749ec75e71aaa3e3cc4ac0
${INDEX_PAGE}?show=2735fdac869d39938f6c993db754a57e6b3b80
${INDEX_PAGE}q=teardown
${INDEX_PAGE}q=init
```

### Fuzz testing

```
$ mkdir build
$ cd build
$ cmake .. -DCMAKE_C_COMPILER=afl-gcc
$ make
$ ..
$ mkdir AFL_IN AFL_OUT
$ cp ../samples/*-min.* AFL_IN
$ AFL_USE_MSAN=1 AFL_USE_ASAN=1 AFL_EXIT_WHEN_DONE=1 afl-fuzz -i AFL_IN -o AFL_OUT -- ../bin/testres -s @@
```

### HTML Tidy

http://www.html-tidy.org/

### Conformance Testing

- Test data from real projects:
  - [Test data in tap4j](https://github.com/tupilabs/tap4j/tree/master/tap4j/src/test/resources/org/tap4j/consumer)
  - https://github.com/ligurio/report-samples
- Grammar-based generation of test data using [Hypothesis](https://hypothesis.readthedocs.io/en/latest/extras.html#hypothesis-lark):
  - https://github.com/ligurio/grammars/blob/master/testanything.lark
  - https://github.com/ligurio/grammars/blob/master/subunit_v1.lark
- `xmllint xunit.xml > /dev/null` or `xmllint --schema xunit.xsd xunit.xml > /dev/null`