# Review evidence for the Power of Ten

Use this checklist alongside the rules in `SKILL.md`. Assess the selected code and relevant transitive behavior; a single matching search is a starting point, not a proof.

| Rule | Evidence to seek and common pitfalls |
| --- | --- |
| 1 | Examine source and the resolved call graph, including callbacks, library calls, and all relevant build variants. Search for direct and mutual recursion, `goto`, `setjmp`, and `longjmp`. An unresolvable indirect call prevents an acyclic-call-graph claim. |
| 2 | For each loop, identify its constant or statically provable maximum, including nested loops and retries; check counter overflow and the failure path when the limit is reached. A timeout alone does not establish an iteration bound. For an intentionally endless loop, establish nontermination instead; a possible `break`, return, or unhandled exit path defeats that claim. An unprovable required loop property is a rule violation. |
| 3 | Identify the initialization/operation boundary. Trace allocation and deallocation through project code, libraries, logging, and error paths; verify that no allocation occurs during operation. Check static storage and worst-case stack use, including interrupts and bounded call depth, against the target's memory budget. |
| 4 | Inspect each function in the paper's one-statement/declaration-per-line format. Record functions exceeding one printed page; approximately 60 lines is a screening heuristic rather than an exact proof. |
| 5 | Count meaningful assertions and functions in the assessed scope, then compute assertions divided by functions; the paper specifies an average, not two assertions in every individual function. Check that Boolean conditions have no side effects, are not statically always true or false, and lead to explicit recovery. Check production build behavior and distinguish assertion failures from routine validation of untrusted input. |
| 6 | Check variable, object, and mutable-state visibility and lifetime; move declarations inward where practical. Note unrelated uses of the same object. |
| 7 | Inspect every non-void call and every function's parameter validation, including library and cleanup calls. For an explicit `(void)` discard, verify and document why the same action is correct on both success and failure; an unexplained discard is not evidence of compliance. |
| 8 | Inspect expanded macros and conditional-compilation sites. Look for `##`, variadic and recursive macros, and expansions that are fragments rather than complete syntactic units. Account for include guards separately; justify other conditional directives and assess all resulting build variants. |
| 9 | Inspect pointer types and accesses for multiple levels of dereferencing, dereferences hidden by macros or typedefs, and function-pointer use. Consider effects on the call graph and on static analysis. |
| 10 | Capture compiler and analyzer names, versions, commands, enabled warnings, target/build variants, and results. Establish whether analysis runs each development day; one clean run is not proof of the recurring process. Missing tools, unchecked variants, suppressed warnings, and unexamined diagnostics are gaps, not clean results. |

## Review scenarios

- A loop that stops when a packet arrives but has no provable iteration cap violates rule 2, even if a test happened to finish. A retry limit must also have a defined exhaustion response.
- An operational error path that calls a library routine which allocates violates rule 3 even when the main path uses only preallocated buffers.
- A two-function call cycle violates rule 1 even if neither function calls itself directly. A function pointer also violates rule 9 and may prevent proving rule 1.
- A function returning an error code that is cast to `void` needs the rule 7 exception rationale; an unchecked failure with a different required response is a violation.
- A successful compilation with a warning disabled, or a single clean analyzer run with no evidence of daily analysis, does not establish rule 10 compliance.

When documenting a finding, identify the code location, applicable rule, concrete evidence, practical consequence, and proposed correction. State separately which properties were not established and which language-specific rules truly do not apply.
