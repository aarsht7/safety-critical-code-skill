# Go profile

Adapt the numbered C baseline to the Go version, target, runtime, and build tags. Automatic allocation and garbage collection require whole-runtime evidence for the original memory rule.

1. Inspect direct/mutual recursion, interface methods, function values, goroutines, `defer`, and panic/recovery paths; document unresolved calls and concurrent control flow.
2. Bound `for`, `range`, retry, channel-processing, and goroutine creation with preset limits. Define behavior when limits are reached and account for integer overflow and channel closure.
3. Trace `make`, `new`, slice growth via `append`, maps, interfaces/boxing, goroutines, logging, libraries, and runtime/GC after initialization. Stack variables can escape to the heap; source-level absence of `new` is not proof.
4. Apply the page measure to functions, methods, and substantial closures.
5. Count meaningful, side-effect-free invariant checks and define recovery. Since Go has no built-in assertion statement, describe the adapted check mechanism and do not claim literal assertion conformance without evidence.
6. Minimize package globals, captured variables, shared state, and variable lifetimes.
7. Validate parameters and check returned values, especially `error`; a blank identifier or deliberate discard needs a documented reason. Propagate errors and handle cleanup failures.
8. The C preprocessor is absent. Separately inspect build tags, generated code, and platform-specific variants.
9. Distinguish Go pointers and function values from the original C rules, and inspect `unsafe`, pointer dereferences, interfaces, and callbacks for analyzability. Do not equate language memory safety with proof of bounds or control flow.
10. Run project-approved builds, `go vet`, and additional static analysis for selected targets/build tags. Capture versions, warnings, results, and daily-run evidence; those tools alone do not prove allocation freedom.
