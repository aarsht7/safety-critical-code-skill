# Java profile

Adapt the numbered C baseline to the actual JVM/runtime, target, dependencies, and deployment. Ordinary JVM execution can allocate during operation, so the baseline's allocation rule requires whole-runtime evidence.

1. Inspect direct/mutual recursion, virtual calls, reflection, callbacks, and exception paths; identify unresolved dispatch as a call-graph gap.
2. Prove preset maxima for loops, iterators, retries, and queue work; check integer overflow and exhaustion behavior.
3. Trace object/array creation, autoboxing, strings, collections, exceptions, logging, runtime and GC after initialization. Preallocating application objects does not establish that the JVM allocates nothing.
4. Check methods, constructors, and substantial lambdas against the page measure.
5. Count meaningful side-effect-free assertions and define recovery. Java assertions may be disabled; use explicit production checks for invalid input and required recovery.
6. Minimize local, field, static, and mutable-object scope and lifetime.
7. Validate parameters, nullability, sizes, and ranges; check relevant return values and handle declared/unchecked exceptions. Justify ignored results.
8. Java lacks the C preprocessor; report the literal rule as not applicable. Review generated sources, annotation processors, runtime flags, and build variants separately.
9. Ordinary Java references and method dispatch are not C pointer dereferences or C function pointers. Analyze reflection, native interfaces, method references, and virtual calls as separate control-flow and memory concerns.
10. Use the actual compiler's supported strict warnings and project-approved static analyzers across target configurations; establish daily-run evidence. A successful build alone does not prove bounded memory or termination.
