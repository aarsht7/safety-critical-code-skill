# SQL profile

SQL is declarative and dialect/engine dependent. Identify the database, dialect, procedural extensions, isolation level, indexes, query plan, and transaction boundaries. Map the C rules carefully; do not claim a query is literally compliant when a C construct has no direct equivalent.

1. Inspect stored procedures, triggers, user-defined functions, dynamic SQL, and recursive common table expressions for recursion and hidden execution paths. Record unresolved triggers or functions as a proof gap.
2. For procedural loops, retries, and recursive queries establish preset bounds and behavior on exhaustion. A result `LIMIT` alone does not bound rows scanned, recursive work, sort cost, locks, or execution time.
3. The engine may allocate memory, cache, or spill to disk during query execution. Treat the original no-allocation rule as a deviation if allocation is observed and unverified if engine behavior is unknown; an application query alone cannot establish whole-engine allocation freedom.
4. Apply the page measure to stored routines and substantial procedural blocks as an explicit adaptation; separately review complex queries and plans for comprehensibility.
5. Use meaningful declarative constraints and explicit error/recovery checks as adaptations, not as proof that the paper's average assertion count is met. Verify constraint and trigger behavior under the actual transaction and error modes.
6. Limit variable, temporary table, transaction, privilege, and mutable-state scope.
7. Validate parameters and check affected-row counts, returned values, errors, transaction commit/rollback results, and isolation assumptions. Parameterize external values; do not treat a successful query as proof the intended rows changed.
8. The C preprocessor is absent from ordinary SQL. Separately inspect migration templating, generated queries, dialect-specific branches, and deployment variants.
9. C pointer syntax is generally absent at SQL level. Review dynamic calls, extensions, native procedures, and the engine boundary separately; do not claim whole-system pointer compliance.
10. Use dialect-aware validation, static analysis, and reviewed query plans as adaptations to compilation. Record tool versions, database settings, applicable environments, and daily-run evidence; a plan or test run does not prove a global static work bound.
