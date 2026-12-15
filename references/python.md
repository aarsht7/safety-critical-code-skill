# Python profile

Adapt the numbered baseline explicitly. Identify interpreter, version, runtime, dependencies, and deployment: a typical managed Python runtime allocates during execution, so do not claim the no-allocation rule passes without whole-runtime evidence.

1. Find direct/mutual recursion and dynamic calls, imports, decorators, generators, and exception paths; an unresolved callable is a call-graph gap.
2. Bound `for`, `while`, retries, iterator consumption, and generator work with a preset maximum and explicit exhaustion behavior. A finite-looking iterable or timeout is not a static proof of its work bound.
3. Account for interpreter, garbage collector, object creation, comprehensions, strings, logging, and libraries after startup. Record observed allocations as a baseline violation or unproven runtime behavior as unverified, not as not-applicable.
4. Apply the one-page function measure to functions, methods, and substantial nested functions.
5. Count meaningful Boolean assertions and define recovery. Python `assert` can be removed with optimization and raises on failure; use explicit input checks and error handling for required production behavior.
6. Keep state local where possible; review module globals, closures, mutation, and shared objects.
7. Validate external data, ranges, and types at boundaries; annotations are not runtime validation by themselves. Check meaningful return values and exceptions, and justify intentionally ignored results.
8. Python has no C preprocessor; report the literal rule as not applicable. Separately review conditional imports, generated code, `eval`/`exec`, and configuration-dependent paths.
9. C pointer syntax is not the ordinary Python programming model. Mark literal pointer restrictions appropriately, and separately assess dynamic dispatch, callbacks, extension modules, and unresolved call graphs.
10. Use the project's interpreter checks, type checker, linter, and source analyzer as an explicitly adapted toolchain. Capture versions, warnings, execution scope, and daily-run evidence; these checks do not prove fixed memory or static loop bounds.
