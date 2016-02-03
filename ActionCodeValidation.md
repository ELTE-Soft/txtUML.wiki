With notes on model export status.

| Java type | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| Parameterized types | allow || done |

| Java expression | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| Bit operation on integer | disallow | disallow ||
| Arrays | disallow, use containers instead || it seems there are no multiplicity for variables |
| Lambda expressions | disallow || UML and lambdas? |
| Anonymous class declaration | disallow |||
| Casts | allow || no code need to be generated, since the model is dynamically typed, right? |
| Conditional expressions | allow || Needs an operation in `StdLib` |
| `instanceof` expression | allow || HOW? |

| Java control structure | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| For-each loops | allow, declare iterators for containers || Needs containers |
| do-while loops | allow || done |
| switch-case | disallow |||
| exception handling | disallow |||

| Java instructions | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| standard logging (`System.out.println()`...) | ? |||
| constructor invocation (`this(...)`) | allow || done |
| super ctor invocation (`super(...)`) | allow || done |
| early `return` | allow || done |
| `break`, `continue`, statement labels | disallow  |||
| local type declaration | disallow |||
| assertions | disallow || couldn't behave like in Java |
| synchronization | disallow |||

The classes in API actions must be type literals.

Unexpected things?