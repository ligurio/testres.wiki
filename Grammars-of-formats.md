#### Test Anything Protocol

Grammar in an EBNF ([source](https://github.com/TestAnything/testanything.github.io/blob/master/tap-ietf-draft.md#grammar)):

```
Program ::= Statement
Statement ::= Plan Directive? Description?
              | "TAP version" Num
              | Status Num? "-"? Description? Directive?
              | Comment
              | BailOut
              | YAML

Status ::= ( "ok" | "not ok" )
Directive ::= "#" ( "TODO" | "SKIP" )
Word  ::= '"' .* '"' | [^-] .+
Plan ::= Num ".." Num
Num ::= [0-9]+
Comment ::= [^#]
BailOut ::= "Bail out!"
Description ::= '"' .* '"' | [^-] .+

YAML ::= Start Data End
Start ::= ( "\n---" | "" )
End ::= ( "\n..." | "\n---" | "" )
Data ::= (Scalar | Sequence | Mapping )
Scalar ::= (Number | String | Date | Boolean | Nil)
Sequence ::= ( "[" Data ("," Data)* "]" | OptionalTab "-" Data ("\n" OptionalTab "-" Data)* )
Mapping ::= ( "{" Key ":" Data ("," Key ":" Data)* "}" | Tab Key ":" Data ("\n" Tab Key ":" Data)* )
OptinalTab ::= Space*
Tab ::= Space+
String ::= '"' .* '"' | [^-] .+
Number ::= ("+" | "-")? [0-9]* ("." [0-9]+)?
Date ::= [0-9][0-9][0-9][0-9] "-" [0-1][0-9] "-" [0-3][0-9] ( [0-2][0-9] ":" [0-5][0-9] ":" [0-5][0-9] )?
Boolean ::= "true" | "false"
Nil ::= "~"
Space ::= " "
```

### SubUnit v1

Grammar in an EBNF:

```
Program ::= Statement
Statement ::= Test ":" "test" Label
              | Status ":" "test" Label Details
              | "progress" ":" Action
              | "tags" ":" Tag
              | "time" ":" Date

Test ::= ( "test" | "testing" )
Status ::= ( Test | Success | "failure" | "error" | "skip" | "xfail" | "uxsuccess" )
Test ::= ( "test" | "testing" | "test" | "testing" )
Success ::= ( "success" | "success" | "successful" | "successful" )
Label ::= '"' .* '"' | [^-] .+
Details ::= ( Bracketed | Multipart )
Action ::= ( "push" | "pop" | "[+|-]X" )
Tag ::= 
Date ::= [0-9][0-9][0-9][0-9] "-" [0-1][0-9] "-" [0-3][0-9] ( [0-2][0-9] ":" [0-5][0-9] ":" [0-5][0-9] "Z" )?

Name ::= UTF8*
Bracketed ::= '[' CR UTF8-lines ']' "CR"
Multipart ::= '[ multipart' CR PART* ']' "CR"
Part ::= PartType "CR" Name "CR" PartBytes "CR"
PartType ::= "Content-Type: type/sub-type(;parameter=value,parameter=value)"
```

----

- [Draw Railroad Diagrams](http://bottlecaps.de/rr/ui)
- [ISO 8601 EBNF](https://github.com/nharren/ISO-8601/blob/master/doc/ISO%208601.ebnf)
- [Diet YAML EBNF](https://openbohemians.github.io/diet-yaml/)