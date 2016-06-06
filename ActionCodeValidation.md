With notes on model export status.

| Java type | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| Parameterized types | disallow for now | disallow for now ||
| Any class that is not String, box, Object, is in API, is in model || disallow ||
| Object class || I cannot find a reason to use it | ? | Cannot be exported | 

| Java expression | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| Bit operation on integer | disallow | disallow ||
| Arrays | disallow, use containers instead | disallow  | it seems there are no multiplicity for variables |
| Lambda expressions | disallow | disallow  | UML and lambdas? |
| Anonymous class declaration | disallow | disallow  ||
| Casts | disallow | disallow | `ReclassifyObjectAction` probably has different semantics |
| `instanceof` expression | disallow | disallow  | Could be exported with ` ReadIsClassifiedObjectAction`, but only for Model classes |
| Conditional expressions | allow | disallow for now | Needs an operation in `StdLib` |

| Java control structure | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| For-each loops | allow, declare iterators for containers | allow | Should work for txtUML Collection, transformed into ExpansionRegion |
| do-while loops | allow | allow | done |
| switch-case | disallow | disallow ||
| exception handling | disallow | disallow for now ||

| Java instructions | Suggestion | Team decision | Notes |
| ------------ | ---------- | ------------- | --- |
| constructor invocation (`this(...)`) | allow || done |
| super ctor invocation (`super(...)`) | allow || done |
| early `return` | allow | disallow for now | cannot be implemented correctly (no forking in structured activity nodes) |
| `break`, `continue`, statement labels | disallow  | disallow ||
| local type declaration | disallow | disallow ||
| assertions | disallow | allow but no model elements are generated | couldn't behave like in Java |
| synchronization | disallow | disallow ||

The classes in API actions must be type literals.