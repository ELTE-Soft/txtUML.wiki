With notes on model export status.

| Java type | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| Parameterized types | allow || done |
| Any class that is not String, box, Object, is in API, is in model || disallow ||

| Java expression | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| Bit operation on integer | disallow | disallow ||
| Arrays | disallow, use containers instead | disallow  | it seems there are no multiplicity for variables |
| Lambda expressions | disallow | disallow  | UML and lambdas? |
| Anonymous class declaration | disallow | disallow  ||
| Casts | disallow | disallow | no code need to be generated, since the model is dynamically typed, right? |
| `instanceof` expression | disallow | disallow  | HOW? |
| Conditional expressions | allow | disallow for now | Needs an operation in `StdLib` |

| Java control structure | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| For-each loops | allow, declare iterators for containers | allow | Should work for txtUML Collection, transformed into ExpansionRegion |
| do-while loops | allow | allow | done |
| switch-case | disallow | disallow ||
| exception handling | disallow | disallow for now ||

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