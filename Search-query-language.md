### Базовые типы

*Интегральные значения* представляют собой натуральные числа от 0 до максимального значения, допустимого для конкретного поля.

*Дата и время* задается в формате [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601). Поддерживается только диапазон значений данного типа. Одиночные значения и списки не поддерживаются.

*Перечисления* представляют собой строковые литералы, имеющие специальное значение для данного поля. Список значений перечислений уникален для каждого поля.

*Строковое значение* представляет собой строковый литерал, не имеющий специального значения. Строки, состоящие из букв, цифр и символов <>[].;_, не требуют заключения в кавычки. Строки, содержащие символы, не входящие в перечисленный список, требуют заключения в кавычки. Сам символ кавычки (") недопустим в строковых литералах.

### Синтаксис запроса событий

| Поле | Имя в запросе | Базовый тип | Ед. значение | Диапазон | Список | Специальные значения
| :--- | :------- | :----- | :----- | :----- | :--------- | :------------ |
Формат отчёта| format | перечисление | [x] | [-] | testanything, subunit, junit
Дата и время | created | дата и время | [-] | [x] | [-] | 
Статус | status | перечисление | [x] | [-] | [-] | pass, skip, fail
Длительность выполнения тесткейса | duration | дата и время | [x] | [-] | [-] |
Исполнитель | submitter | строковый | [x] | [-] | [-] |
Название тесткейса | tc-name | строковый | [x] | [-] | [-] |
Название тестсьюта | ts-name | строковый | [x] | [-] | [-] |
Имя машины | hostname | строковый | [x] | [-] | [-] |

### Описание синтаксиса языка запросов в расширенной форме Бэкуса-Наура

```
time = .
status_opt = "status:" ["pass" | "skip" | "fail"] .
status = status_opt { status_opt } .
format_opt = "format:" ["junit" | "tap" | "subunit"] .
format = format_opt { format_opt } .
Search = { status } { format } { "from:" time "to:" time } .


L ::= expr | expr L
expr ::= term | binary_expr
binary_expr ::= term " " binary_op " " term
binary_op ::= "*" | "OR" | "AND"
include_bool ::= "+" | "-"
term ::= ([include_bool] [modifier ":"] (literal | range)) | ("~" literal)
modifier ::= (letter | "_")+
literal ::= word | quoted_words
quoted_words ::= '"' word (" " word)* '"'
word ::= (letter | digit | "_")+
number ::= digit+
range ::= number (".." | "...") number
letter ::= "A"..."Z" | "a"..."z"
digit ::= "0"..."9"
```

- Search syntax: [TFS](https://docs.microsoft.com/en-us/vsts/search/overview), [Twitter PEG](https://github.com/tweetdeck/twitter-search-query-parser/blob/master/grammar/query.peg), [GitHub](https://help.github.com/articles/searching-issues/), [Youtube](https://www.youtube.com/results?search_query=postgresql), [Google BNF](http://blog.case.edu/bmb12/2006/03/google_search_syntax_bnf)