# PHP profile

Adapt the numbered C baseline to the PHP version, runtime, extensions, deployment, and request/worker lifecycle. The managed runtime normally allocates during operation; require runtime evidence before claiming otherwise.

1. Inspect direct/mutual recursion, dynamic method and function calls, callbacks, autoloading, and exceptions; unresolved calls are a call-graph gap.
2. Set and prove limits for loops, iterators, retries, pagination, and request work; handle limit exhaustion and numeric range issues.
3. Trace arrays, objects, strings, closures, extensions, logging, runtime/GC, and error paths after initialization. Source-level absence of explicit heap management is not allocation freedom.
4. Apply the page measure to functions, methods, and substantial closures.
5. Count meaningful side-effect-free assertions and define recovery. Assertion behavior can vary with configuration and version; use explicit production checks for essential validation.
6. Minimize global, static, captured, and shared mutable state.
7. Validate external values, ranges, and types at boundaries; check returns and handle exceptions and error indicators. Deliberate discards need justification.
8. The C preprocessor rule is not literal PHP. Separately review configuration-dependent includes, generated code, `eval`, extensions, and deployment variants.
9. PHP references and callable values are not automatically C pointers/function pointers. Review dynamic dispatch, callbacks, and native extensions as separate analyzability and memory concerns.
10. Run project-approved syntax checks, lint, type analysis, and source analyzers on supported versions/configurations. Record warnings and daily-run evidence; those checks do not prove fixed memory or static termination.
