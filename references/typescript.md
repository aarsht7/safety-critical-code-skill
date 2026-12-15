# TypeScript profile

Adapt the numbered baseline to the compiler configuration and actual JavaScript runtime. TypeScript types are erased; a type-check is not runtime validation or a guarantee about allocations.

1. Inspect recursion and indirect calls through callbacks, interfaces, promises, and dynamic imports; review throws and rejections. An unresolved call graph is a proof gap.
2. Establish a preset maximum for loops, iterators, retries, and queue processing; handle cap exhaustion and check runtime numeric precision and external collection size.
3. Trace allocation through arrays, objects, strings, closures, framework code, and the JavaScript engine/GC after initialization. Static types and preallocated application objects do not prove the runtime is allocation-free.
4. Apply the page limit to functions, methods, and substantial callbacks.
5. Count meaningful side-effect-free assertions with explicit recovery; development-only assertions and type assertions such as `as T` are not production validation.
6. Minimize mutable module/global state, closure captures, and object lifetimes.
7. Validate untrusted data and API boundaries at runtime despite types. Check results, thrown exceptions, and rejected promises; review `any`, non-null assertions, and discarded results.
8. The C preprocessor is absent as a TypeScript construct. Separately inspect compiler/transpiler transforms, generated code, bundler flags, and all relevant runtime variants.
9. Mark literal C pointer rules not applicable where the construct is absent; separately inspect callbacks, interface dispatch, native bindings, and dynamic imports for control-flow uncertainty.
10. Run project-approved TypeScript compilation, lint, and static analysis under the real compiler options and target configurations. Evidence of a clean type-check is not evidence of runtime memory bounds, static termination, or daily analysis.
