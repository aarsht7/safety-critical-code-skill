# Ruby profile

Adapt the numbered C baseline to the Ruby implementation, version, runtime, gems, and deployment. Managed execution normally allocates during operation; require runtime evidence before claiming otherwise.

1. Examine direct/mutual recursion, blocks, dynamic dispatch, method lookup, metaprogramming, and exception paths; document unresolved calls.
2. Bound loops, iterators, retries, queue work, and enumerator consumption with preset limits and explicit exhaustion behavior.
3. Trace object/array/string creation, blocks, gems, logging, interpreter/GC, and failure paths after initialization. Preallocating an application buffer does not establish runtime allocation freedom.
4. Apply the one-page measure to methods and substantial blocks or lambdas.
5. Count meaningful side-effect-free invariant checks and define recovery. Ruby has no built-in assertion statement equivalent to C's; identify the adapted mechanism and ensure essential validation is active in production.
6. Minimize globals, class/module variables, closure captures, and shared mutable state.
7. Validate external inputs, types, ranges, and nil values; check returns and handle raised exceptions. Justify ignored results.
8. The C preprocessor is absent in ordinary Ruby code. Separately review `eval`, generated code, conditional loading, native extensions, and environment-specific paths.
9. Ordinary Ruby references, blocks, and method dispatch are not literal C pointers/function pointers. Inspect callbacks, dynamic dispatch, and native extensions as adapted control-flow and memory concerns.
10. Run project-approved syntax checks, lint, type analysis where used, and static analyzers. Capture interpreter/tool versions, diagnostic settings, variants, and evidence of daily runs.
