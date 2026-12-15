# C# profile

Adapt the numbered C baseline to the selected language version, .NET runtime, native/AOT configuration, and target. Managed execution may allocate after startup; establish runtime evidence before claiming otherwise.

1. Inspect recursion, delegates, virtual/interface calls, reflection, `async`/`await`, and exception paths. Treat unresolved dispatch as a call-graph gap.
2. Bound `for`, `foreach`, `while`, retries, async queues, and iterator consumption; check overflow and cap exhaustion.
3. Trace object/array/string creation, boxing, LINQ, delegates, task creation, libraries, runtime, and GC during operation. Value types or stack use in one method do not prove whole-path allocation freedom.
4. Apply the one-page measure to methods, constructors, local functions, and substantial lambdas.
5. Count meaningful side-effect-free assertions with defined recovery. Diagnostic assertions may be conditional or absent in a build; do not make them the only production validation.
6. Limit local, member, static, captured, and shared mutable state.
7. Validate nulls, sizes, ranges, and inputs; check results and handle exceptions and task failures. Justify discarded results.
8. C# has conditional directives but does not use the C preprocessor in the same way. Mark the literal C rule's applicability explicitly; inspect conditional compilation, source generators, and relevant build variants as adaptations.
9. Inspect unsafe pointers and actual function-pointer constructs where used. Delegates, virtual calls, and interface dispatch are distinct constructs; examine their possible targets and allocation without calling them C function pointers.
10. Run strict project-supported build warnings and static analyzers for relevant configurations. Record diagnostic settings, versions, targets, and evidence of daily analysis.
