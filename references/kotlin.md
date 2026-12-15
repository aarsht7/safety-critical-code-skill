# Kotlin profile

Adapt the numbered baseline to the actual Kotlin target, runtime, toolchain, and dependencies; Kotlin/JVM, Native, and JS have different allocation and failure behavior.

1. Inspect recursion, virtual/interface dispatch, lambdas, exceptions, and coroutine cancellation/suspension paths. An unresolved callable is a call-graph gap.
2. Prove preset maxima for loops, ranges, sequences, retries, and coroutine/channel work; handle limit exhaustion and arithmetic overflow.
3. Trace objects, collections, strings, boxing, closures, coroutines, libraries, and target-runtime allocation during operation. Kotlin null-safety and immutable `val` do not establish allocation freedom.
4. Apply the one-page measure to functions, methods, constructors, and substantial lambdas.
5. Count meaningful side-effect-free assertions with explicit recovery. Assertion behavior depends on the target and build; use checks that remain active for production validation.
6. Limit scope and lifetime of locals, captured variables, object fields, and shared mutable state.
7. Validate inputs and ranges, particularly platform types at interop boundaries. Check returns and exceptions; review `!!`, ignored results, and coroutine failure/cancellation handling.
8. Kotlin has no C preprocessor. Separately inspect generated code, compiler plugins, target-specific source sets, and build variants.
9. Distinguish native/interop pointers from Kotlin references and lambdas. Review interface dispatch, function values, and native bindings as adapted analyzability concerns.
10. Run target-specific strict compiler checks and project-approved static analysis; record versions, targets, warning settings, and evidence of daily runs.
