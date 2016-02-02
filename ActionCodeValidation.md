| Java type | Suggestion | Team decision |
| ------------ | ---------- | ------------- |
| Parameterized types | allow ||

| Java expression | Suggestion | Team decision |
| ------------ | ---------- | ------------- |
| Bit operation on integer | disallow | disallow |
| Arrays | disallow, use containers instead ||
| Lambda expressions | disallow ||

| Java control structure | Suggestion | Team decision |
| ------------ | ---------- | ------------- |
| For-each loops | allow, declare iterators for containers ||
| do-while loops | allow ||
| switch-case | allow for ints, but only if there is a `break` at the end of each case ||
| exception handling | disallow ||

| Java instructions | Suggestion | Team decision |
| ------------ | ---------- | ------------- |
| standard logging (`System.out.println()`...) | ? ||
| constructor invocation (`this(...)`) | allow ||
| super ctor invocation (`super(...)`) | allow ||
| early `return` | allow ||
| `break` | only in switch-case ||
| `continue` | disallow ||
| statement labels | disallow ||

Unexpected things?