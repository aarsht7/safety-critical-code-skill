# JavaScript profile

Adapt the numbered C rules to the actual JavaScript engine, deployment, modules, and build. A managed engine typically allocates during operation; do not mark the original allocation rule as satisfied without runtime evidence.

1. Inspect recursion, callbacks, promises, event handlers, and dynamic calls. An unresolved callback or exception/rejection path is a control-flow proof gap.
2. Bound loops, retries, event queues, and iterable consumption with a preset maximum and explicit cap behavior. Check numeric counter precision and the possibility of sparse or unbounded input.
3. Trace arrays, objects, strings, closures, logging, library calls, engine/GC behavior, and error paths after initialization. Preallocating an application array alone does not establish zero runtime allocation.
4. Apply the one-page measure to functions, methods, and substantial callbacks.
5. Count meaningful side-effect-free assertions and establish recovery. Do not depend on development-only assertions for production input validation.
6. Minimize closure capture, module/global mutable state, and object lifetime.
7. Validate types, lengths, ranges, and external inputs at runtime; handle returned errors, thrown exceptions, and rejected promises. Justify ignored results.
8. The C preprocessor rule is not literal JavaScript. Review bundler transforms, generated code, `eval`, dynamic imports, feature flags, and environment-specific builds separately.
9. C pointers are not ordinary JavaScript values. Treat the literal pointer rule as not applicable where absent; review callbacks, proxies, dynamic property lookup, and native extensions as separate analyzability concerns.
10. Use project-supported lint, type/check tooling where configured, and static analysis on actual engine/build variants; record warning and daily-run evidence. Lint success is not a proof of fixed memory or loop bounds.
