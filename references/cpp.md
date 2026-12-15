# C++ profile

Map the numbered C baseline to the project's C++ version, ABI, runtime, and target; distinguish original requirements from project-approved adaptations.

1. Inspect recursion through constructors, destructors, operators, templates, and virtual calls. The C `goto` and nonlocal-jump restrictions apply to those constructs; analyze exception and destructor paths as additional control flow, not as an automatic ban from the paper.
2. Bound range-based loops, iterators, retries, and recursive template/runtime calls; show an analyzable cap and a defined overflow or exhaustion path. Treat intentionally perpetual schedulers separately.
3. Trace `new`, allocators, container growth, strings, exceptions, logging, and constructor/destructor paths after initialization. RAII manages lifetime but does not prove no allocation; account for stack and library/runtime behavior.
4. Apply the one-page function measure to functions, methods, constructors, operators, and substantial lambdas.
5. Count meaningful side-effect-free assertions with defined recovery. Build settings can remove `assert`; do not use it as the sole production check.
6. Limit object, member, and temporary lifetimes and mutable visibility; do not make locals global for convenience.
7. Check non-void results, exceptions, and validity of pointers, references, sizes, and ranges at interfaces. An ignored return needs the original exception rationale.
8. Apply the C preprocessor restrictions to C++ preprocessing; examine macros and every relevant conditional-build variant. Templates and `constexpr` are language constructs, not C preprocessor macros, though their instantiations and complexity still need review.
9. Restrict explicit pointer dereference and actual function pointers as in the baseline. Separately analyze virtual calls, callbacks, lambdas, and `std::function` for call-graph visibility and possible allocation; they are not automatically C function pointers.
10. Use strict project-supported compiler warnings and current C++ static analysis for each relevant compiler/target. Record daily-run evidence; compiler acceptance or a single clean build does not prove the rules.
