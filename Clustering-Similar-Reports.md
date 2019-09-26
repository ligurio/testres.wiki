### Clustering by stack trace

- `C`, `kernel oops, python` crash duplication detection https://github.com/abrt/btparser
- `Python` a machine-learning based bug clone identification tool https://github.com/wintere/Flick
- ReBucket – A Method for Clustering Duplicate Crash Reports based on Call Stack Similarity
 [code](https://github.com/ZhangShurong/rebucket), [Extracting Structural Information from Bug Reports](https://groups.csail.mit.edu/pag/pubs/bettenburg-msr-2008.pdf)
- [The 'exploitable' GDB plugin](https://github.com/jfoote/exploitable)
- `Go` https://github.com/dgryski/go-rebucket
- `C` compare traces in re2 https://github.com/radare/radare2/blob/master/libr/util/diff.c#L162
- `Go` Bucket and triage on-disk crashes https://github.com/bnagy/crashwalk
- `Go` https://github.com/google/syzkaller/blob/master/pkg/report/linux.go
- https://github.com/naturalness/partycrasher
- `Python` [Another crash analysis and triage tool for American Fuzzy Lop (AFL) results](https://github.com/floyd-fuh/afl-crash-analyzer) 

### Parsing backtrace

- `Rust` [backtrace](https://crates.io/crates/backtrace/), [stacktrace](https://crates.io/crates/stacktrace/)
- `Python`: read [traceback](https://docs.python.org/2/library/traceback.html), [inspect](https://docs.python.org/2/library/traceback.html), use Sentry code to read?
- `JS` [node-stack-trace](https://github.com/felixge/node-stack-trace), [stacktrace.js](https://github.com/stacktracejs/stacktrace.js/)
- `Java` [exception-parser](https://github.com/Spirals-Team/exception-parser/)
- `C` kernel oops https://github.com/bartman/oops-code
- `C` kernel oops https://git.launchpad.net/ubuntu/+source/kerneloops/tree/

### Test Data

- https://git.launchpad.net/ubuntu/+source/kerneloops/tree/test
- A collection of publicly available bug reports https://github.com/logpai/bugrepo
- https://github.com/naturalness/partycrasher/tree/master/sample_crashes

------

- https://github.com/floyd-fuh/afl-crash-analyzer
- https://github.com/getsentry/symbolicator
- https://github.com/getsentry/symbolic


### Text processing

- https://github.com/hrs/python-tf-idf/
- http://www.tfidf.com/
- https://www.cs.cmu.edu/~mccallum/bow/

### Papers

- [A Guided Tour to Approximate String Matching](http://repositorio.uchile.cl/bitstream/handle/2250/126168/Navarro_Gonzalo_Guided_tour.pdf)
- [ReBucket – A Method for Clustering Duplicate Crash Reports based on Call Stack Similarity](https://www.microsoft.com/en-us/research/publication/rebucket-a-method-for-clustering-duplicate-crash-reports-based-on-call-stack-similarity/)
- ? [Crash de-duplication techniques used by honggfuzz](http://www.cs.cmu.edu/~rvantond/pdfs/scb-ase-2018.pdf)
- [The Unreasonable Effectiveness of Traditional Information Retrieval in Crash Report Deduplication](https://peerj.com/preprints/1705.pdf), [PartyCrasher](https://github.com/naturalness/partycrasher) (requires Elastic (ElasticSearch)) [PartyCrasher Data Format](https://partycrasher.readthedocs.io/en/latest/data-format.html)
- [Oops! What about a Million Kernel Oopses?](https://hal.inria.fr/hal-00838528/document)
- [The Art, Science, and Engineering of Fuzzing: A Survey](https://arxiv.org/pdf/1812.00140.pdf) --> `6.3 Triage`
- Cluebox https://www.usenix.org/legacy/event/wasl08/tech/full_papers/sandeep/sandeep_html/
- [How to Group Crashes Effectively: Comparing Manually and Automatically](https://pdfs.semanticscholar.org/62df/f2d5d540c98a4038a37972ae205848f7e111.pdf)
- (!) https://github.com/marco-c/crashsimilarity [From Word Embeddings To Document Distances](http://proceedings.mlr.press/v37/kusnerb15.pdf)
- [Extracting Structural Information from Bug Reports](https://groups.csail.mit.edu/pag/pubs/bettenburg-msr-2008.pdf)
- [Predicting recurring crash stacks](https://ieeexplore.ieee.org/document/6494917)

#### Алгоритм поиска кластера

- Текст ошибки и стек-трейс санитизируются:
  - Удаляются нестабильные части (пути, числа, время и тд)
  - Удаляются стоп слова
  - Удаляются знаки препинания
  - Удаляются дубликаты слов
  - Строка переводится в нижний регистр
  - Между словами оставляются только пробелы
- Вычисляется "сигнатура" падения:
  - Вычисляется общий хеш от строки текста падения + стектрейса
  - Вычисляются хеши от слов в строках для ошибки и для стектрейса
-  Производится поиск падения с таким же общим хешом.
  - Если нашли - то берем кластер, к которому относится падение, если нет - идем к п.4
- Производится поиск по спискам хешей с похожестью, заданной в конфигурации.
   - Для вычисления похожести используется [Jaccard index](https://en.wikipedia.org/wiki/Jaccard_index) 
   - Если нашли, берем кластер, к которому относится падение, иначе считаем, что ничего найти не удалось

Сужение окна поиска: Для сужения окна поиска мы ищем падение которое произошло в том же бранче и с таким же исходом. Также падение должно быть не слишком старое (настраивается в конфигурации).

Санитизация строк: На этапе санитизации сервис использует следующие регулярные выражения для определения нестабильных частей (Локальные пути, E-mail адреса, Урлы, Время, Гуиды, Слова с числами, Отдельные числа).