# Ada / SPARK profile

Identify the Ada version, SPARK subset, target runtime, proof configuration, and project coding standard. Treat the numbered C rules as the baseline and record Ada/SPARK-specific adaptations.

1. Inspect direct/mutual recursion, dispatching calls, exceptions, tasking, and access-to-subprogram values. Unresolved dispatch is a call-graph gap even when code is in SPARK.
2. Establish preset bounds for loops, retries, task work, and traversal; use appropriate contracts, loop invariants, and variants with proof evidence. An intentional perpetual task needs a separate nontermination argument.
3. Trace allocators, storage pools, dynamic containers, tasking, runtime, and library/error paths after elaboration/initialization. A restriction or `SPARK_Mode` setting alone does not prove all transitive runtime behavior is allocation-free.
4. Apply the one-page measure to subprograms and substantial task bodies.
5. Count meaningful side-effect-free assertions/contracts and define recovery. Check assertion policies, proof assumptions, and actual production error behavior; a proof or disabled check is not automatically a recovery action.
6. Minimize declaration scope, package state, access visibility, and mutable shared state.
7. Validate parameters, ranges, discriminants, and contract assumptions; check return values and handle exceptions and status results. Document intentional discards.
8. The C preprocessor is not the Ada language. Separately review preprocessing if the project uses it, generated code, configuration pragmas, and relevant build variants.
9. Examine access types, dereference depth, access-to-subprogram values, foreign interfaces, and dispatch separately from the original C pointer syntax; preserve call-graph evidence.
10. Run project-approved compiler warnings and static/proof tools, such as the configured GNATprove workflow where applicable. Record versions, proof scope and assumptions, diagnostics, targets, and daily-run evidence; a proof of selected properties is not proof of every rule.
