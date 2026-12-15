# Swift profile

Adapt the numbered baseline to the Swift version, target, runtime, compiler mode, and libraries. ARC and runtime-managed allocation require whole-path evidence for the original memory rule.

1. Inspect recursion, protocol and class dispatch, escaping closures, concurrency, and thrown-error paths; unresolved dynamic targets limit call-graph evidence.
2. Bound loops, sequences, retries, and asynchronous work. Verify numeric overflow behavior, collection limits, and exhaustion handling.
3. Trace object and collection creation, string operations, closure captures, reference counting, libraries, and failure paths during operation. ARC manages lifetimes; it does not prove no allocation or deterministic timing.
4. Apply the page measure to functions, methods, initializers, and substantial closures.
5. Count meaningful side-effect-free assertions with defined recovery. Build configuration can affect assertion behavior; explicit validation and errors must remain active where required.
6. Limit variable and object scope, captures, global state, and shared mutable state.
7. Validate optionals, ranges, and external inputs; check return values and `throws` results. Review force unwraps and forced error handling for explicit failure behavior.
8. The C preprocessor is not a Swift construct. Separately assess Swift conditional compilation, generated code, native interop, and target variants.
9. Inspect unsafe pointers and C interop against the applicable pointer policy; distinguish Swift references, closures, and protocol dispatch from literal C function pointers.
10. Run the project's strict supported compiler warnings and source analyzers for every relevant target and configuration. Record results and evidence of a daily process.
