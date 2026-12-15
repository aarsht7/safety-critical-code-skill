# Review evidence shared by all languages

Use with the common rules and only the profile for each language actually in scope. Evidence must cover relevant callees, runtime behavior, targets, and configurations. A search result or passing test is a lead, not a proof.

| Rule | Evidence and review questions |
| --- | --- |
| 1 | Examine source and resolved call graphs, including callbacks and library calls, for recursion and nonlocal flow. Flag unresolved indirect calls as a proof gap. |
| 2 | For each loop, identify the preset maximum and static proof; inspect nested loops, counter overflow, retries, and behavior when the cap is reached. A timeout alone is not an iteration proof. For an intentional endless loop prove nontermination; exits defeat it. |
| 3 | Identify the initialization/operation boundary. Trace allocations through all operational paths, libraries, runtimes, logging, and errors; account for stack/interrupt use and the target memory budget. Absence of an explicit allocator call proves little in a managed runtime. |
| 4 | Inspect functions in one-statement/declaration-per-line format against one printed page. Around 60 lines is a screening heuristic. |
| 5 | Divide meaningful assertions by functions in the assessed scope; the paper specifies an average, not two in every function. Check side effects, static vacuity, recovery, release-build behavior, and separate validation of untrusted input. |
| 6 | Check object visibility, lifetime, mutable state, and reuse for unrelated purposes. |
| 7 | Examine call results and parameter validation, including library and cleanup paths. A deliberate discard needs evidence that the same response is correct on success and failure. Adapt the meaning of non-void only explicitly for the language. |
| 8 | For C preprocessing examine macros, includes, conditional directives, and every affected build variant. For an absent C preprocessor say so; separately inspect analogous language mechanisms rather than treating them as the same rule. |
| 9 | For C inspect dereference depth, hidden dereferences, and function pointers. For other languages distinguish literal pointers from references or callbacks; inspect unresolved dispatch as an analyzability issue. |
| 10 | Capture tool versions, commands, enabled warnings, targets, results, and evidence of daily analysis. A single clean run does not establish a recurring process. Missing tools, unchecked variants, suppression, and unexamined diagnostics are gaps. |

For every issue identify location, rule, evidence, consequence, and correction. Report unproven properties, deliberate deviations, language-specific adaptations, and genuinely absent constructs separately.
