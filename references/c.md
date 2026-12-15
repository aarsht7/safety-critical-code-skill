# C profile

Apply the original ten rules literally to the assessed C scope; use the numbers in `SKILL.md`.

1. Inspect direct and indirect calls and headers for `goto`, `setjmp`/`longjmp`, and recursion; examine every selected build variant. Do not prohibit a simple early error return.
2. Prove a preset iteration cap for each `for`, `while`, and `do` loop, including polling and list traversal. Account for unsigned wrap and counter range. A scheduler intentionally designed never to stop needs a static nontermination argument instead.
3. Set the initialization boundary and trace `malloc`, `calloc`, `realloc`, and indirect allocator use, including I/O, logging, and callbacks. Bound call stacks, variable-length arrays, and interrupt use; preallocation does not prove library paths allocate nothing.
4. Check function definitions against the one-page standard layout; ~60 lines is only a heuristic.
5. Count side-effect-free, meaningful Boolean assertions across functions. Reject vacuous tests and establish explicit recovery; C `assert` may terminate or disappear with `NDEBUG`, so it is not automatically suitable for a required recovery path.
6. Minimize variable, buffer, and mutable-state visibility and lifetime.
7. Validate parameters, lengths, and pointers in each function and check non-void results, including allocation, I/O, and cleanup. An explicit `(void)` discard needs the baseline's justification.
8. Check all macros and conditional directives; ban `##`, variadic and recursive macros, and incomplete syntactic expansions. Distinguish include guards from other conditional compilation and inspect each selected variant.
9. Inspect pointer dereference depth and dereferences hidden by macros or typedefs. Prohibit function pointers; unresolved callbacks also impede call-graph evidence.
10. Use the project compiler's most pedantic supported warning configuration, then at least one source analyzer on every development day; require zero warnings. Capture actual flags, versions, targets, variants, and results. A single `-Wall` build is not proof that all relevant warnings or daily analysis are enabled.
